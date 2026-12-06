# Kinga — Build Phases

> Companion to [`README.md`](./README.md) (what and why) and [`STRUCTURE.md`](./STRUCTURE.md) (system and repository layout).
> Rule of the plan: **every phase ends in a gate.** If the gate fails, we stop, fix, or kill. We do not drift into the next phase.

---

## 0. Overview

| Phase | Name | Duration (indicative) | Core question it answers |
|---|---|---|---|
| **0** | Validate | Weeks 0–6 | Is there a buyer, a data path and a legal path? |
| **1** | Core engine (shadow-first MVP) | Weeks 6–16 | Can we score events fast and explainably, without touching production flows? |
| **2** | Intelligence | Months 4–7 | Does the model beat rules on a real backtest at acceptable friction? |
| **3** | Network | Months 7–10 | Does the consortium create value no single institution can get alone? |
| **4** | Scale and harden | Months 10–14 | Can we run it as critical infrastructure and expand? |

Timelines assume a small team (see §7). Solo builders should treat durations as roughly 2× and cut scope, never gates.

**Guiding principles**
1. **Shadow before enforce.** Prove value read-only before anyone lets us block a transaction.
2. **Rules first, models second.** Ship explainable rules; add ML where a backtest proves lift.
3. **Privacy is a feature, not a phase.** Legal and security work starts in Phase 0 and never stops.
4. **Degrade, never fail.** Every dependency (telco, Redis, model) has a timeout and a defined fallback.
5. **One interface contract.** Protobuf + shared feature spec. No service talks to another in an ad-hoc way.

---

## Phase 0 — Validate (Weeks 0–6)

**Objective:** Remove the existential risks *before writing production code*.

### Workstreams

**A. Customer discovery (target: 15 conversations, 5 deep ones)**
- Segments: digital lenders, MFBs, 2–3 SACCOs (and the core-banking/USSD vendors serving them), 2 tier-2/3 banks, 1 payment aggregator.
- Questions: What fraud types cost you most? How do you detect them today? What data do you already log? What would you pay to cut losses by X%? Who signs? How long does a pilot take to approve?
- Output: a ranked list of fraud typologies by cost, a pricing hypothesis, and **3 named design partners** willing to run shadow mode.

**B. Data-access path (telco)**
- Establish how an institution (or we, as their processor) can access the Safaricom SIM-swap signal: terms, quotas, onboarding, whether a third party can call it on the institution's behalf.
- Open conversations with Airtel and Telkom. Ask about any standardised (CAMARA-style) API plans.
- Output: written confirmation of at least one live signal path, or a documented proxy plan (see below).

**C. Legal and compliance**
- Engage a Kenyan data-protection advocate. Deliverables: processor/controller roles; DPA-compliant data-processing agreement template; DPIA template; opinion on **consortium sharing** (what can be shared, on what basis, with what safeguards).
- ODPC registration plan.
- Check CBK expectations for outsourced fraud/cyber services and what clients must disclose or approve.

**D. Technical spikes (timeboxed to 1 week each)**
- Latency spike: Go gateway → Redis → stub scorer, measure p99.
- Tokenisation spike: HMAC-based indicator tokens, rotation, collision analysis.
- Data format spike: what a typical SACCO/MFB/lender event log actually looks like (get real samples, anonymised).

### Deliverables
- Discovery report (≤ 10 pages) with typology ranking.
- Signed LOIs from 3 design partners for shadow-mode pilots.
- Telco access memo.
- Legal opinion and DPA/DPIA templates.
- Spike write-ups (3 short ADRs).

### Exit gate (all must pass)
- [ ] ≥ 3 design partners commit to shadow mode and to sharing at least 6 months of historical event and confirmed-fraud data.
- [ ] A realistic telco-signal path exists **or** the proxy plan is credible (below).
- [ ] Legal opinion says the single-tenant product is compliant and describes a viable consortium design.
- [ ] Spike p99 within budget on a laptop-class VM.

### Kill / pivot criteria
- No institution will share historical data → pivot to a pure SDK/rules product or stop.
- No telco signal path *and* no credible proxy → reposition as behavioural + graph intelligence, and re-price.
- Legal says consortium is not feasible in any form → ship as single-tenant intelligence and drop the network moat (and re-evaluate the whole thesis).

**Proxy plan if telco access is delayed:** score on device binding, OTP-resend patterns, USSD session anomalies, SMS-delivery-to-new-device timing, velocity, beneficiary novelty. Weaker, but ships and generates labels.

---

## Phase 1 — Core Engine, Shadow-First MVP (Weeks 6–16)

**Objective:** A working `POST /v1/assess` that scores real (or replayed) events in shadow mode, explains every decision, and logs a tamper-evident evidence trail.

### Scope (in)
- **Gateway (Go):** API keys + request signing, tenant resolution, idempotency, rate limits, schema validation, OpenAPI.
- **Ingest (Go):** batch (CSV/Parquet/SFTP) and streaming ingestion; normalisation to canonical event schema; MSISDN normalisation (E.164).
- **Decision core (Rust):** rules DSL evaluator, policy resolver, reason-code generation, deterministic output, timeouts and degraded mode.
- **Feature runtime:** velocity counters, baselines, device history (Redis hot store, Postgres durable).
- **Telco connector (Go):** Safaricom adapter if access is confirmed; otherwise a **simulator adapter** with the same interface; plus a connector interface spec for CAMARA-style adapters.
- **Evidence log:** append-only, hash-chained records (event → features → signals → rules → decision).
- **Console v0 (TypeScript):** decision explorer, rule/policy view, shadow-mode report.
- **Replay harness (Python/Go):** replays historical logs through the engine and compares with known fraud labels.
- **Synthetic data generator (Python):** realistic Kenyan mobile-money/bank patterns for dev and load tests.
- **Observability:** OpenTelemetry traces, Prometheus metrics, structured logs, dashboards.

### Scope (out, deliberately)
ML models, graph, consortium, step-up orchestration, case management, multi-region.

### Repository implementation status

The repository now has a runnable Go gateway and a separate Rust rules/policy engine, with a fixture-backed telco connector, in-memory hashed first-seen/velocity features, local hash-chained evidence, CSV/Parquet-to-replay conversion, synthetic events, and replay reporting. This is a Phase 1 foundation, not a passed gate. Durable Redis/Postgres/NATS integration, scheduled SFTP/stream ingestion, live telco access, the TypeScript console, production observability, and design-partner backtests remain open. The current feature history is process-local and must not be treated as a durable baseline store.

### Starter rule set (examples; tuned per tenant)
- SIM swap < 24h **and** new device **and** new beneficiary above amount threshold → `STEP_UP`.
- ≥ N outbound transfers to ≥ M new beneficiaries within T minutes → `HOLD`.
- Balance drain > X% within T hours outside 90-day baseline → `HOLD`.
- Account age < D days **and** high inbound fan-in then rapid outbound → mule suspicion flag.
- Weekend/night multiplier on thresholds (because that is when attacks cluster).

### Deliverables
- Running engine in a staging environment, reproducible via `docker compose up`.
- Shadow-mode report for each design partner: "what Kinga would have flagged vs. what became confirmed fraud".
- Load test report; runbooks for the three most likely incidents.

### Exit gate
- [ ] p99 `assess` latency ≤ 150 ms at the target RPS with telco signal on a timeout budget.
- [ ] Replay on design-partner history yields measurable catch rate on confirmed fraud at an agreed false-positive ceiling.
- [ ] 100% of decisions carry reason codes and an evidence record that verifies end-to-end.
- [ ] ≥ 2 design partners move from shadow to **advisory** (alerts to their team) or equivalent.

### Kill / pivot criteria
- Rules alone catch almost nothing on real history → the data is too thin or the typology is wrong; go back to discovery.
- Latency budget unachievable with telco dependency → move to async-prefetch architecture before continuing.

---

## Phase 2 — Intelligence (Months 4–7)

**Objective:** Beat the rule baseline with a measured ML lift, and close the loop from outcomes back into the system.

### Repository implementation status

Phase 2 now has a versioned shared feature order, a time-ordered Python gradient-boosted training pipeline, a separate Platt calibration split, a fixed-FPR operating threshold selected before the held-out test window, ONNX export and Rust inference, tenant-key-authenticated outcome submission, append-only hash-chained outcome and case ledgers, tenant-scoped case assignment/review actions, and JSON evidence exports that verify the source evidence chain. The evaluator writes recall, FPR, precision, PR-AUC, KSh-weighted loss/friction, channel/event-type slices, and per-feature PSI. See [`docs/ml/phase-two-model-loop.md`](./docs/ml/phase-two-model-loop.md).

These are engineering capabilities, not a passed Phase 2 gate. The engine remains shadow-only. No partner-labelled dataset or real held-out lift is present in this repository. Tenant-isolated model serving, durable shared storage, weekly retraining orchestration, the live reviewer console, SLA automation, step-up delivery, PDF evidence packs, and automatic rollout/rollback controls remain open. Synthetic labels are for pipeline mechanics only.

### Scope
- **Feature platform:** single feature spec (YAML) → codegen for Go/Rust/Python to prevent train/serve skew.
- **Model v1 (Python):** gradient-boosted trees (e.g. LightGBM/XGBoost) over tabular features; calibrated probabilities; export to **ONNX**; served inside the Rust core.
- **Evaluation framework:** time-based splits, recall at fixed FPR, PR-AUC, cost-weighted loss in KSh, per-segment fairness/friction slices, drift monitors.
- **Labelling workflow:** `/v1/outcomes` API + console queue; confirmed fraud, false positive, unknown; reviewer audit.
- **Case management (Go + console):** queues, assignment, SLAs, notes, release/hold actions, export.
- **Step-up orchestration (Go):** USSD push, SMS callback, in-app challenge via tenant callback; Swahili/English templates; timeouts and escalation.
- **Evidence packs:** one-click export (PDF/JSON) with decision inputs, policy/model versions, actions taken, timeline.
- **Shadow → enforce migration kit:** staged rollout (0% → 5% → 25% → 100% of a segment), kill switch, automatic rollback on friction spikes.

### Deliverables
- Model v1 with a published evaluation report per tenant.
- Case console in daily use by at least one partner's fraud team.
- First enforced (not just advisory) flow at one partner.

### Exit gate
- [ ] Model beats best rule baseline by an agreed margin on a held-out *future* time window (not random split).
- [ ] False-positive friction within the partner's agreed limit; human release SLA met.
- [ ] Labelled-outcome loop running weekly with ≥ 1 retrain/evaluate cycle completed.
- [ ] First paying customer (even at pilot price).

### Kill / pivot criteria
- No lift over rules → stay rules-first, invest in graph/consortium instead of model complexity.
- Customers refuse enforcement → remain advisory/evidence product and re-price.

---

## Phase 3 — Network (Months 7–10)

**Objective:** Build the consortium and graph that no single institution can replicate.

### Scope
- **Tokenisation service (Rust):** keyed hashing for MSISDN, account refs, device IDs, beneficiary refs; key rotation; per-network salt/pepper; strict API that never returns raw values.
- **Consortium service (Go):** contribute/query indicators, confidence, decay/TTL, minimum-independent-confirmations threshold, dispute/removal workflow, per-member contribution accounting.
- **Graph engine (Python batch + Go/Rust serving):** entity graph (subject ↔ device ↔ SIM ↔ beneficiary ↔ account); mule-likelihood features; community detection; batch jobs feeding online lookups.
- **Governance:** consortium charter, data-sharing agreement, member onboarding rules, audit rights, incident process. This is a legal and product artefact, not just code.
- **Privacy-enhancing upgrades (as warranted):** private set intersection for sensitive lookups; differential privacy on any published statistics.
- **Mule-risk module for agents/wallets:** float movement anomalies, agent-collusion patterns.

### Deliverables
- Live consortium with ≥ 5 members (mixed institution types), signed under the charter.
- Measured "cross-institution saves": fraud caught only because another member had flagged the indicator.
- Published privacy and security whitepaper.

### Exit gate
- [ ] Legal sign-off on the production consortium design (not just the Phase 0 opinion).
- [ ] ≥ 5 active members contributing; ≥ X% of members' high-risk decisions use a consortium hit.
- [ ] Demonstrable lift: model + graph + consortium beats model alone on cross-institution fraud.
- [ ] Zero material data-protection incidents; dispute process exercised end-to-end.

### Kill / pivot criteria
- Members won't contribute (free-rider problem) → add contribution-linked access/pricing, or abandon the network and sell single-tenant intelligence.
- Regulator objects → pause sharing, operate tenant-only until resolved.

---

## Phase 4 — Scale and Harden (Months 10–14)

**Objective:** Operate as critical infrastructure and widen coverage.

### Scope
- **Multi-telco and standards:** Airtel/Telkom adapters; CAMARA adapters (SIM swap, device swap, number verification, location verification) as telcos expose them.
- **Reliability:** multi-AZ/region failover, zero-downtime deploys, chaos tests, SLOs (e.g. 99.95% availability) and error budgets, 24/7 on-call.
- **Throughput and analytics:** event bus (Redpanda/Kafka) and ClickHouse for analytics at volume; cost controls.
- **Security and certification:** external penetration tests, ISO 27001 / SOC 2 readiness, secrets and key-management hardening, tamper-evident log anchoring.
- **On-prem / embedded core:** package the Rust decision core as a library/binary for institutions that cannot send data out.
- **Regional expansion groundwork:** Uganda and Tanzania typology packs, local telco adapters, multi-currency, localisation.
- **Developer experience:** SDKs (Go, Python, JS), sandbox with synthetic fraud scenarios, docs site, status page.

### Deliverables
- SLO dashboard and incident postmortems in the open (to customers).
- Third-party pen-test report with findings closed.
- At least one on-prem deployment.
- Second-country pilot or LOI.

### Exit gate
- [ ] SLOs met for 90 days.
- [ ] Pen-test criticals/highs closed.
- [ ] Revenue covers infrastructure and core team costs.
- [ ] A second revenue segment (e.g. banks beyond pilot, or on-prem licence) beyond the first.

---

## 6. Cross-cutting tracks (run in every phase)

| Track | Always doing |
|---|---|
| **Security** | Threat model per service, dependency scanning, secrets management, least privilege, incident runbooks. |
| **Privacy** | DPIA kept current, data inventory, retention enforcement, subject-rights process. |
| **Quality** | Replay-based regression tests, golden-decision tests, property tests on the rules engine, model evaluation gates in CI. |
| **Customer success** | Weekly review of false positives, tenant policy tuning, partner fraud-team training. |
| **Cost** | Per-tenant unit economics (cost per 1,000 assessments), telco call quotas and caching strategy. |

---

## 7. Team shape and ownership (many hands, clear lanes)

| Role | Primary language | Owns |
|---|---|---|
| **Backend/platform engineers (2)** | Go | Gateway, ingest, connectors, orchestrator, case service, tenant service, consortium API |
| **Systems engineer (1)** | Rust | Decision core, rules engine, feature runtime, model runtime, tokeniser |
| **Data/ML engineers (1–2)** | Python | Feature spec, training, evaluation, graph batch jobs, synthetic data, replay analysis |
| **Frontend engineer (1, part-time ok)** | TypeScript | Investigator console |
| **Security/compliance lead (part-time)** | n/a | Legal liaison, DPIA, pen tests, certification |
| **Founder/product** | n/a | Discovery, design partners, pricing, governance |

**Solo or two-person variant:**
1. Build in **Go** first (everything online), including the rules engine.
2. Use **Python** for backtests and models (offline).
3. Introduce **Rust** only for (a) the tokeniser and (b) the decision core once profiling or on-prem requirements justify it.

---

## 8. Phase-to-component matrix

| Component | P0 | P1 | P2 | P3 | P4 |
|---|---|---|---|---|---|
| Gateway / tenancy | spike | ✅ | ✅ | ✅ | hardened |
| Decision core (rules) | spike | ✅ | ✅ | ✅ | on-prem build |
| Model runtime (ONNX) | — | — | ✅ | ✅ | ✅ |
| Telco connectors | access memo | Safaricom/sim | ✅ | ✅ | multi-telco, CAMARA |
| Evidence log | — | ✅ | packs | ✅ | anchored |
| Case management | — | — | ✅ | ✅ | ✅ |
| Step-up orchestration | — | — | ✅ | ✅ | ✅ |
| Graph | — | — | — | ✅ | ✅ |
| Consortium / tokeniser | spike | — | — | ✅ | ✅ |
| Analytics store / bus | — | basic | basic | ✅ | ClickHouse + stream |
| Certification | — | — | — | prep | ✅ |

---

## 9. Metrics to track from day one

- Assess latency p50/p95/p99, error rate, degraded-mode rate.
- Telco-signal timeout rate and cache hit rate.
- Recall at fixed FPR (per tenant, per typology).
- KSh prevented vs. KSh of legitimate value delayed.
- False-positive complaints per 10,000 decisions; mean time to release.
- Label coverage (share of decisions with confirmed outcomes) and label latency.
- Consortium: members, indicators, cross-institution saves, disputes upheld.
- Unit cost per 1,000 assessments.

---

## 10. Immediate next 10 actions (this month)

1. Draft the 15-institution target list and book the first 5 calls.
2. Retain a Kenyan data-protection advocate; brief them on the consortium concept.
3. Request Safaricom SIM-swap API access details through an institution contact; open Airtel/Telkom conversations.
4. Collect 2–3 anonymised real event-log samples from prospects.
5. ✅ Implemented; CI validation pending: repository-wide Go/Rust/Python/JavaScript checks, Buf lint/format/build and PR breaking-change checks are wired into [CI](.github/workflows/ci.yml); [Buf-managed service contracts](proto/README.md), generation config, and `just gen` are in place; `just lint` exposes the same local checks. The current gateway still uses the documented HTTP/JSON development transport; moving live service calls to gRPC remains a later migration.
6. ✅ Complete: [canonical event schema](schemas/events/assessment.schema.json) and [ordered model feature contract](schemas/features/v1.json) are defined, with KES-only amounts, timestamp-offset semantics, required transaction fields, missing-value behavior, and feature-versioning rules documented. `kinga.features.v1` is the maintained contract.
7. ✅ Implemented and smoke-validated: deterministic, canonical event JSONL plus a separate label sidecar for five policy-aligned fraud patterns. The replay tool accepts the sidecar and reports per-typology results; live gateway replay and partner-data validation remain pending. See [synthetic-data guide](docs/runbooks/synthetic-data.md).
8. ✅ Spike implemented; measurement pending: optional Redis-backed gateway idempotency, a deterministic stub scorer, and a signed concurrent latency runner are available. Follow [the latency-spike guide](docs/runbooks/latency-spike.md) to run and record the measurement.
9. ✅ Implemented; validation pending: Rust HMAC tokenisation with network/tenant domain separation, active/previous key versions and alias output, startup keyring validation, and a Go keyring create/rotate/retire CLI. Run the tokenizer and CLI tests before treating this action as validated.
10. ✅ Complete: [ADR-001 runtime/language split](docs/adr/ADR-001-phase-one-runtime.md), [ADR-002 canonical event schema and MSISDN normalisation](docs/adr/ADR-002-canonical-event-schema-and-msisdn.md), and [ADR-003 evidence-log design](docs/adr/ADR-003-evidence-log-design.md) are written and marked Accepted.
