# Kinga — System and Repository Structure

> Companion to [`README.md`](./README.md) (what and why) and [`PHASES.md`](./PHASES.md) (when).
> This document answers: **what are the parts, which language owns each, how do they talk, and where does everything live in the repo.**

---

## 1. Language decision (Go vs Rust vs Python, and why not Java)

### The short answer

> **Go is the spine, Python is the brain, Rust is the sharp edge.**
> Many hands work in parallel because each language owns a *lane* with a hard contract between lanes.

| Language | Role in Kinga | Why it fits | Watch-outs |
|---|---|---|---|
| **Go** | Public API gateway, ingestion, telco connectors, orchestration (step-up), case service, tenant admin, consortium API | Very fast builds, great concurrency for I/O-heavy fan-out (telco calls, webhooks), single static binary, easy hiring, simple ops | GC pauses are small but non-zero; less expressive types than Rust |
| **Rust** | Decision core (rules evaluator, policy resolver, ONNX model runtime), feature runtime hot path, tokeniser/crypto | Predictable latency (no GC), strong type system for rule correctness, memory safety on the security boundary, embeddable as a library for **on-prem** installs | Slower compiles than Go, steeper learning curve, smaller hiring pool |
| **Python** | Feature engineering, model training, evaluation, backtesting/replay analysis, graph batch jobs, synthetic data, notebooks | Best ML and data ecosystem, fastest research loop | Not on the hot path; deploy models as ONNX, not as Python services |
| **TypeScript** | Investigator console and developer docs site | Standard for web UIs | Keep thin; no business logic |

### Why not Java here
You dislike its build time, and you don't need it: Go gives similar enterprise ergonomics (strong typing, mature libraries, easy services) with near-instant builds. Java would add JVM tuning and startup overhead for no unique benefit in this system.

### Honest note on Rust build times
Rust can compile slowly too. Mitigations (all baked into the repo):
- Keep the Rust surface **small** (a few crates, not the whole system).
- Use a Cargo **workspace** with split crates so incremental builds touch little.
- `cargo check` in the inner loop; full builds only in CI.
- `sccache` + a fast linker (`mold` on Linux, `lld` elsewhere); `cargo-nextest` for tests.
- Release builds only for deploys.

### The "start simple" rule
If the team is small: **build everything online in Go first, including the rules engine.** Introduce Rust when one of these is true: (a) profiling shows the decision core misses its latency budget, (b) you need an **embeddable on-prem** core, (c) you want the tokeniser/crypto isolated in a memory-safe component. Python stays offline throughout.

---

## 2. System architecture

```mermaid
flowchart TB
    subgraph Clients["Institution side"]
      CH[Channels: app / USSD / agent / loan app]
      SDK[Kinga SDKs]
    end

    subgraph Edge["Edge (Go)"]
      GW[gateway<br/>auth, idempotency, rate limit]
    end

    subgraph Core["Online decision path"]
      ENG[engined (Rust)<br/>rules + policy + ONNX runtime]
      FS[(Redis<br/>hot features, counters)]
      TEL[telco-connectors (Go)<br/>Safaricom, Airtel, Telkom, CAMARA, simulator]
      CONS[consortium (Go)<br/>indicator lookup]
      TOK[tokenizer (Rust)<br/>keyed hashing]
    end

    subgraph Async["Async plane"]
      BUS[[Event bus<br/>NATS JetStream -> Redpanda]]
      ING[ingest (Go)<br/>batch + stream]
      ORCH[orchestrator (Go)<br/>step-up, webhooks]
      CASE[casesvc (Go)]
      GRAPH[graph jobs (Python)<br/>+ serving index]
      EVI[(evidence log<br/>append-only, hash-chained)]
    end

    subgraph Stores["Data"]
      PG[(Postgres<br/>system of record, RLS)]
      OBJ[(Object store<br/>archives, model artifacts)]
      CH2[(ClickHouse<br/>analytics, Phase 4)]
    end

    subgraph ML["ML plane (Python)"]
      FEAT[feature pipelines]
      TRAIN[training + evaluation]
      REG[model registry -> ONNX]
    end

    CON[console (TypeScript)]

    CH --> SDK --> GW
    GW --> ENG
    ENG <--> FS
    ENG <--> TEL
    ENG <--> CONS
    CONS <--> TOK
    ENG --> BUS
    BUS --> EVI
    BUS --> ORCH
    BUS --> CASE
    BUS --> GRAPH
    ING --> BUS
    GRAPH --> CONS
    EVI --> PG
    CASE --> PG
    GW --> PG
    BUS --> CH2
    FEAT --> TRAIN --> REG --> OBJ
    OBJ --> ENG
    CON --> GW
    CON --> CASE
```

### Two planes
- **Online decision path (synchronous, ≤ 150 ms p99):** gateway → engined → (Redis, telco, consortium) → response.
- **Async plane (eventual):** evidence log, graph updates, case creation, step-up delivery, analytics, retraining.

The initial Phase 1 repository uses a private versioned HTTP/JSON request boundary between the Go gateway and Rust engine (`schemas/engine/`). It is a development transport; migrate it to the protobuf/gRPC contract above before operating these services as independently scaled production services.

### Latency budget (p99 target 150 ms end-to-end)

| Hop | Budget |
|---|---|
| Gateway (auth, validation, idempotency) | 8 ms |
| Feature lookup (Redis) | 10 ms |
| Telco signal (cached/prefetched, hard timeout) | 60 ms |
| Consortium/graph lookup | 15 ms |
| Model inference + rules + policy | 10 ms |
| Response + async enqueue | 7 ms |
| **Reserve** | **40 ms** |

The telco call is the dominant risk. Mitigations: **prefetch on SIM-change events**, short-TTL caching, a hard per-call timeout, and a tenant-configurable **fail-open / fail-closed / fail-step-up** policy. The response carries `degraded: true` when a dependency timed out.

### Core design rules
1. **Idempotent by default.** Every request carries `tenant_event_id`; replays return the original decision.
2. **Deterministic decisions.** Same inputs + same policy/model version ⇒ same output. Required for evidence and replay.
3. **Append-only evidence.** Each record includes the hash of the previous one (tamper-evident). Periodic anchoring in Phase 4.
4. **No raw PII on the consortium path.** Tokenisation happens at the edge of the consortium service; raw values never leave the tenant boundary.
5. **Shadow mode is a first-class flag**, not a code branch: decisions are computed and logged but not returned as enforceable actions.
6. **Every dependency has a timeout and a fallback.**

---

## 3. Contracts between lanes (how many hands stay in sync)

| Contract | Format | Between | Notes |
|---|---|---|---|
| **Service RPC** | Protobuf + gRPC (managed with `buf`) | Go ↔ Rust, Go ↔ Go | Breaking-change checks in CI |
| **Public API** | OpenAPI 3 (generated from proto where practical) | Clients ↔ gateway | Versioned `/v1` |
| **Events** | Protobuf messages on the bus | all services | Schema registry via `buf` + versioned topics |
| **Feature spec** | `schemas/features/*.yaml` | Python (train) ↔ Rust/Go (serve) | **Single source of truth**; codegen emits Python/Rust/Go accessors. Prevents train/serve skew. |
| **Model artifact** | ONNX + `model.json` (feature order, thresholds, version, metrics) | Python → Rust | Signed; loaded via `ort` crate |
| **Policy** | Declarative YAML/JSON rules (human-readable) | Console/Go → Rust | Versioned; compiled and validated at load time |

### Policy example (human-readable, versioned)

```yaml
policy_version: "2026-10-28.3"
tenant: "acme-microfinance"
mode: enforce            # shadow | advisory | enforce
on_dependency_timeout:
  telco: step_up         # fail_open | fail_closed | step_up
rules:
  - id: swap_new_device_new_beneficiary
    when:
      all:
        - sim_swap_age_minutes: { lt: 1440 }
        - device_first_seen: true
        - beneficiary_first_seen: true
        - amount: { gt: 50000 }
    action: STEP_UP
    reason: SIM_SWAP_RECENT
  - id: balance_drain
    when:
      all:
        - drain_ratio_2h: { gt: 0.7 }
        - hour_of_week_risk: { gte: 0.6 }
    action: HOLD
    reason: BALANCE_DRAIN_PATTERN
```

---

## 4. Data stores

| Store | Purpose | Phase |
|---|---|---|
| **Postgres** | Tenants, policies, cases, labels, consortium indicators (tokenised), evidence index; **row-level security per tenant** | 1 |
| **Redis** | Hot features, velocity counters, device history, telco-signal cache, idempotency keys | 1 |
| **NATS JetStream** | Simple durable event bus to start (Go-friendly, small ops footprint) | 1 |
| **Object storage (S3-compatible)** | Evidence archives, model artifacts, batch drops | 1 |
| **ClickHouse** | High-volume analytics, backtests, dashboards | 4 |
| **Redpanda/Kafka** | Replace NATS if throughput/retention demands | 4 |
| **Graph store** | Start as Postgres + in-memory index built by Python jobs; evaluate a dedicated graph DB only if queries justify it | 3 |

### Core entities (simplified)
`tenant` · `api_client` · `subject_token` (hashed msisdn / account / device) · `event` · `signal` · `decision` · `reason` · `evidence_record` · `case` · `label` · `consortium_indicator` · `policy` · `model_version`

---

## 5. Security architecture

- **Transport:** TLS everywhere; **mTLS** between services; request signing (HMAC) on the public API plus API keys scoped per tenant.
- **Secrets/keys:** Vault/KMS; per-tenant data-encryption keys; separate consortium network keys with scheduled rotation.
- **Data:** field-level encryption for MSISDN/account refs; Postgres RLS; no cross-tenant joins.
- **Tokeniser isolation:** runs as its own Rust service with a narrow gRPC interface (`Tokenize`, `Match`); never logs inputs; no outbound network.
- **Supply chain:** pinned dependencies, `cargo-deny`, `govulncheck`, `pip-audit`, SBOMs, signed container images.
- **Audit:** all admin actions logged; evidence log hash-chained.
- **Abuse protection:** rate limits per tenant and per subject; anomaly alerts on API usage (we can be a target).

---

## 6. Deployment topology

| Stage | Topology |
|---|---|
| **Dev** | `docker compose up` (Postgres, Redis, NATS, all services, telco simulator) |
| **Staging (Phase 1)** | Single small cluster/VM set, synthetic + shadow data |
| **Production (Phase 2+)** | Kubernetes (or Nomad/ECS if the team prefers), 2+ nodes, managed Postgres, Redis with replicas |
| **Phase 4** | Multi-AZ, optional multi-region, on-prem package for the Rust core |

> **Residency:** confirm Kenyan data-residency and CBK outsourcing expectations with counsel before choosing hosting. Design so the region is a deployment parameter, not an assumption.

Infra as code with Terraform; GitOps for deploys; blue/green or canary releases for the engine.

---

## 7. Repository layout (monorepo)

One repo, clear lanes, shared contracts. CODEOWNERS enforce lane ownership.

```
kinga/
├── README.md
├── PHASES.md
├── STRUCTURE.md
├── justfile                      # single entrypoint: just build | test | lint | gen | up
├── .github/
│   └── workflows/                # per-lane CI with path filters
├── CODEOWNERS
│
├── proto/                        # CONTRACTS (source of truth)
│   ├── buf.yaml
│   ├── buf.gen.yaml
│   └── kinga/v1/
│       ├── assess.proto
│       ├── events.proto
│       ├── consortium.proto
│       ├── tokenizer.proto
│       └── telco.proto
│
├── schemas/
│   ├── features/                 # feature spec YAML -> codegen for Go/Rust/Python
│   ├── events/                   # canonical event JSON Schemas
│   ├── policy/                   # policy JSON Schema + examples
│   └── openapi/                  # public API spec
│
├── services/                     # GO lane
│   ├── go.work
│   ├── gateway/                  # public API, auth, idempotency, rate limit
│   ├── ingest/                   # batch (CSV/Parquet/SFTP) + stream ingestion
│   ├── telco/                    # connectors behind one interface
│   │   ├── connector.go          # interface + contract tests
│   │   ├── safaricom/
│   │   ├── airtel/
│   │   ├── telkom/
│   │   ├── camara/               # CAMARA-style standardised adapter
│   │   └── simulator/            # deterministic fake telco for dev/CI
│   ├── orchestrator/             # step-up (USSD/SMS/in-app), webhooks, retries
│   ├── casesvc/                  # cases, queues, labels, evidence export
│   ├── tenantsvc/                # tenants, keys, policies, billing meters
│   ├── consortium/               # indicator contribute/query, thresholds, disputes
│   ├── internal/                 # shared Go libs (logging, otel, config, errors)
│   └── Dockerfile.*
│
├── engine/                       # RUST lane
│   ├── Cargo.toml                # workspace
│   ├── rust-toolchain.toml
│   ├── deny.toml                 # cargo-deny policy
│   ├── crates/
│   │   ├── kinga-types/          # shared types, generated from proto
│   │   ├── rules/                # policy DSL parser + evaluator
│   │   ├── features/             # feature runtime (generated accessors + compute)
│   │   ├── model-runtime/        # ONNX inference via `ort`
│   │   ├── decision-core/        # orchestrates rules + model + policy -> decision
│   │   ├── evidence/             # hash-chained record builder/verifier
│   │   └── tokenizer/            # keyed hashing, rotation, match API
│   └── bins/
│       ├── engined/              # gRPC server (tonic): Assess()
│       └── tokenizerd/           # gRPC server: Tokenize()/Match()
│
├── ml/                           # PYTHON lane
│   ├── pyproject.toml            # managed with uv
│   ├── kinga_ml/
│   │   ├── features/             # feature pipelines (reads schemas/features)
│   │   ├── training/             # model training (LightGBM/XGBoost)
│   │   ├── evaluation/           # time-split eval, recall@FPR, cost-weighted, fairness slices
│   │   ├── graph/                # mule detection, communities, graph features
│   │   ├── synth/                # synthetic Kenyan mobile-money/bank event generator
│   │   ├── replay/               # replay historical logs, compare vs labels
│   │   └── registry/             # export ONNX + model.json, sign artifacts
│   ├── pipelines/                # scheduled jobs (retrain, graph build)
│   ├── notebooks/                # exploration only; never imported by prod code
│   └── tests/
│
├── console/                      # TYPESCRIPT lane
│   ├── package.json
│   └── src/                      # decision explorer, cases, policy editor, shadow report
│
├── sdk/
│   ├── go/
│   ├── python/
│   └── js/
│
├── tools/
│   ├── codegen/                  # feature spec -> Go/Rust/Python accessors
│   ├── loadtest/                 # k6 / ghz scenarios
│   ├── chaos/                    # fault injection scripts (telco timeouts, Redis loss)
│   └── evidence-verify/          # standalone verifier for evidence packs
│
├── deploy/
│   ├── compose/                  # docker-compose for dev
│   ├── k8s/                      # Helm charts / kustomize
│   └── terraform/
│
├── testdata/
│   ├── golden/                   # golden decisions (inputs -> expected outputs)
│   └── scenarios/                # named fraud scenarios (SIM swap + drain, mule fan-out, ...)
│
└── docs/
    ├── adr/                      # architecture decision records
    ├── runbooks/
    ├── legal/                    # DPIA, DPA templates, consortium charter (private repo if needed)
    └── api/
```

### Dependency rules (enforced in CI)
- `services/*` may depend on `proto/` and `services/internal/`. **Never** on `engine/` source (only via gRPC).
- `engine/*` may depend on `proto/`/`schemas/`, never on `services/`.
- `ml/*` reads `schemas/` and writes artifacts; **never** imported by `services/` or `engine/`.
- `console/` talks only to the public API and `casesvc` through the gateway.
- Shared contracts live only in `proto/` and `schemas/`; changes need review from every consuming lane's CODEOWNERS.

---

## 8. Build speed and developer experience

You hate slow builds; the repo is designed around that.

| Lane | Inner loop | CI | Tips |
|---|---|---|---|
| **Go** | `go build`/`go test` (seconds) | Path-filtered; module/build cache | `go.work` for multi-module; `air` for hot reload |
| **Rust** | `cargo check` + `cargo nextest` | Release build only on main/tag | Small workspace, `sccache`, `mold`/`lld`, split crates, avoid heavy proc-macros |
| **Python** | `uv run pytest` | Cached venv | Keep training out of CI critical path; nightly eval job |
| **TS** | `vite` dev server | Cache `node_modules` | Keep UI thin |

**One command surface:**

```bash
just up          # compose: postgres, redis, nats, services, telco simulator
just gen         # buf generate + feature codegen
just test        # all lanes (path-aware)
just replay      # run replay harness against testdata or a partner sample
just loadtest    # k6 scenario against local stack
just lint        # go vet/golangci-lint, clippy, ruff, eslint
```

**Rule:** a new contributor should get a green `just up && just test` on a fresh machine in **under 30 minutes**.

---

## 9. Testing strategy

| Layer | Tests |
|---|---|
| **Rules engine (Rust)** | Unit + **property tests** (e.g. monotonicity: adding risk never lowers risk band), fuzzing of policy parser |
| **Decision determinism** | Golden files: same input + versions ⇒ byte-identical decision |
| **Connectors (Go)** | Contract tests against the telco simulator; timeout/retry behaviour |
| **Replay/regression** | Replay curated scenarios and anonymised partner history; fail CI if recall@FPR drops |
| **Model gates (Python)** | Time-split evaluation thresholds, calibration checks, fairness/friction slices, drift checks |
| **Chaos** | Kill Redis, delay telco 2s, drop bus; assert `degraded` responses and policy fallbacks |
| **Load** | k6/ghz at 2× target RPS; p99 budget enforced |
| **Security** | SAST, dependency audit, secret scanning, authz tests (tenant isolation), pen tests (Phase 4) |
| **Privacy** | Tests that tokeniser never returns/logs raw inputs; retention job tests |

---

## 10. Observability

- **Tracing:** OpenTelemetry across gateway → engined → telco/consortium, with `tenant_event_id` as the trace attribute.
- **Metrics:** Prometheus: latency histograms, degraded rate, telco timeout rate, decision mix per tenant, model/policy version in use.
- **Logs:** structured JSON, **no raw PII**, correlation IDs.
- **Product telemetry:** per-tenant friction and prevention dashboards (what customers actually buy).
- **Alerting:** SLO-based (burn rate), plus fraud-specific alarms (sudden decision-mix shifts, label backlog).

---

## 11. Initial ADR list (write these first)

1. **ADR-001:** Language split and lane contracts (this document's §1 and §3).
2. **ADR-002:** Canonical event schema and MSISDN normalisation.
3. **ADR-003:** Evidence-log design (hash chaining, anchoring, retention).
4. **ADR-004:** Shadow/advisory/enforce modes and kill switch semantics.
5. **ADR-005:** Fail-open vs fail-closed vs step-up policy for dependency timeouts.
6. **ADR-006:** Tokenisation and consortium privacy model (hashing, thresholds, rotation, disputes).
7. **ADR-007:** Bus choice (NATS now, Redpanda later) and migration path.
8. **ADR-008:** Hosting, residency and key-management approach.

---

## 12. Glossary

- **Assess:** one real-time risk evaluation of a sensitive event.
- **Shadow / advisory / enforce:** compute-only / alert-only / action-taking modes.
- **Step-up:** extra verification triggered by risk (out-of-band challenge).
- **Indicator:** a tokenised, confirmed-fraud identifier contributed to the consortium.
- **Evidence pack:** exportable, verifiable record of a decision and its inputs.
- **CAMARA:** open standard (Linux Foundation / GSMA Open Gateway) for telco network APIs such as SIM swap.
- **Mule account:** account used to receive and move illicit funds.
