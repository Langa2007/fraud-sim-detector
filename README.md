# Kinga

**A real-time fraud and account-takeover intelligence platform for Kenyan financial services.**

Kinga sits between an institution's digital channels and the moment money moves. It combines telco signals, device and behavioural evidence, beneficiary and mule-network context, configurable policy, and a privacy-preserving consortium to decide whether to allow, step up, hold, or block a sensitive event.

The project is designed for banks, mobile-money and wallet operators, payment aggregators, SACCOs, microfinance institutions, and digital lenders. It is API-first: the primary product is a fast, explainable assessment service backed by a tamper-evident evidence trail, not a replacement fraud dashboard.

> **Status:** this repository is an engineering prototype and shadow-mode pilot foundation. It is not a production-certified fraud system, and no partner backtest or Phase exit gate is represented as passed.

## What Kinga does

For each sensitive event—login, onboarding, SIM or device change, beneficiary addition, transfer, loan application, limit change, or agent-float movement—Kinga produces:

- **Decision:** `ALLOW`, `STEP_UP`, `HOLD`, or `BLOCK`
- **Risk score and band:** calibrated by the configured model or rule-only fallback
- **Reason codes:** explainable reasons ranked by configured weight
- **Recommended actions:** step-up, review, hold, notification, or proceed
- **Degraded status:** whether a dependency timed out or a signal was unavailable
- **Evidence reference:** a hash-chained record covering event, features, signals, and decision
- **Policy and model versions:** the exact configuration used to produce the result

The online path is split into a public Go gateway and a Rust decision engine:

```mermaid
flowchart LR
    Channel[App, USSD, agent, or loan channel] --> Gateway[Go gateway]
    Gateway --> Engine[Rust decision engine]
    Engine --> Rules[Rules and policy]
    Engine --> Features[Device and velocity features]
    Engine --> Telco[Telco and CAMARA signals]
    Engine --> Graph[Graph and consortium lookup]
    Rules --> Decision[Decision and reasons]
    Features --> Decision
    Telco --> Decision
    Graph --> Decision
    Decision --> Evidence[Hash-chained evidence]
    Decision --> Response[API response]
    Response --> Case[Outcomes and case review]
```

## Repository capabilities

| Area | Implemented repository capability | Commercial or operational status |
|---|---|---|
| Assessment API | Go gateway, HMAC authentication, validation, idempotency, rate limiting, metrics, evidence | Development/staging foundation |
| Decision engine | Rust policy loading, starter rules, score bands, deterministic reasons, optional ONNX model inference | Shadow mode only |
| Features | Tenancy-scoped in-memory device history and velocity features; shared feature contract | Process-local, not a production feature store |
| Telco | Deterministic simulator and ordered CAMARA-compatible failover | No live partner access assumed |
| ML | Chronological training, calibration, fixed-FPR threshold, ONNX export, Rust inference | No approved partner-labelled lift established |
| Outcomes and cases | Tenant-authenticated outcome ledger, case assignment/disposition, evidence export | Local JSONL implementation |
| Consortium | Rust keyed tokeniser, Go contribution and lookup APIs, confirmations, TTL decay, disputes | Pilot foundation; no live consortium |
| Graph | Token-only Python batch builder and Go snapshot serving | No recurring production refresh |
| Synthetic data | Kenyan fraud typologies and separate label sidecars | Pipeline testing only, not fraud-performance evidence |
| Evidence | Hash-chained local JSONL records and verification tool | No external anchoring in the default path |
| SDKs | Standard-library Go, Python, and JavaScript clients | Thin request-signing clients |
| Operations | Docker Compose, Prometheus rules, Grafana dashboard, runbooks, on-prem engine guide | Scaling and certification gates remain open |

Details of the product roadmap, implementation phases, and exit gates are in [PHASES.md](./PHASES.md). System boundaries and repository ownership are in [STRUCTURE.md](./STRUCTURE.md).

## How the system is used

1. An institution normalises an event into the canonical assessment schema.
2. The gateway authenticates the tenant and verifies the exact signed JSON body.
3. The gateway obtains tenant-scoped features and applicable telco signals.
4. The Rust engine evaluates policy rules and, if configured, ONNX model inference.
5. The gateway resolves the response action and writes a hash-chained evidence record.
6. A flagged event can create or update a case; reviewer outcomes feed the label ledger.
7. Confirmed indicators can be tokenised and contributed to a governed consortium.

### Example assessment request

`POST /v1/assess`

```json
{
  "tenant_event_id": "evt_demo_001",
  "event_type": "funds_transfer",
  "occurred_at": "2026-10-31T22:14:09+03:00",
  "channel": "mobile_app",
  "subject": {
    "msisdn": "+254700000001",
    "account_ref": "acct_demo",
    "customer_ref": "cust_demo"
  },
  "device": {
    "device_id": "device_demo",
    "ip": "197.0.0.1",
    "app_version": "1.0.0"
  },
  "transaction": {
    "amount": 250000,
    "currency": "KES",
    "rail": "pesalink",
    "beneficiary": {
      "type": "bank_account",
      "ref": "beneficiary_demo"
    }
  }
}
```

The HTTP contract is defined in [schemas/openapi/openapi.yaml](./schemas/openapi/openapi.yaml). Canonical event validation is in [schemas/events/assessment.schema.json](./schemas/events/assessment.schema.json).

### Request authentication

Every assessment is signed with the tenant's secret:

```text
HMAC-SHA256(secret, unix_timestamp + "." + exact_request_body_bytes)
```

Send:

- `X-Kinga-Key`
- `X-Kinga-Timestamp`
- `X-Kinga-Signature`
- `X-Kinga-Tenant` when required by the caller contract
- `Idempotency-Key`, exactly equal to `tenant_event_id`
- `Content-Type: application/json`

The timestamp window is five minutes. See [authentication documentation](./docs/api/authentication.md) and [SDK documentation](./sdk/README.md).

## Quick start

Requirements:

- Go
- Rust and Cargo
- Docker with Compose
- Python 3 for synthetic data and replay tools
- `just` and `buf` for the full development workflow

### Run directly

Start the Rust engine:

```sh
KINGA_POLICY_PATH=policies/default.json cargo run --manifest-path engine/Cargo.toml
```

In another terminal, start the Go gateway:

```sh
KINGA_API_KEYS='demo:demo-key:demo-secret' \
KINGA_ENGINE_URL=http://127.0.0.1:8090 \
go run ./services/gateway/cmd
```

The gateway listens on `http://127.0.0.1:8080`. Check it with:

```sh
curl http://127.0.0.1:8080/healthz
curl http://127.0.0.1:8080/readyz
```

The public gateway can call the default engine timeout of 100 ms. A decision-dependency failure produces a `503` or degraded response according to the current gateway fallback.

### Run with Docker Compose

Docker Compose requires disposable development secrets:

```sh
KINGA_API_KEYS='demo:demo-key:demo-secret' \
KINGA_TOKEN_KEYRING='{"active":"local-v1","previous":[],"keys":{"local-v1":"0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"}}' \
KINGA_TOKENIZER_CALLER_KEY='local-caller-key-change-me' \
KINGA_CONSORTIUM_ADMIN_TOKEN='local-admin-token-change-me' \
docker compose up --build
```

These values are for local development only. Never reuse example keys or tokenising keys outside disposable environments.

## Generate and replay data

Generate reproducible canonical events and labels:

```sh
python3 tools/synth/generate.py \
  --count 1000 \
  --out synthetic.jsonl \
  --labels-out synthetic.labels.jsonl
```

Replay against a running gateway:

```sh
python3 tools/replay/replay.py \
  synthetic.jsonl \
  --labels synthetic.labels.jsonl
```

Synthetic labels test replay mechanics and scenario coverage. They do not establish real-world recall, false-positive rate, or financial loss reduction.

Convert institution-style CSV input or run the replay ingester:

```sh
python3 tools/ingest/csv_to_jsonl.py input.csv events.jsonl
python3 tools/replay/replay.py events.jsonl
```

Verify the append-only evidence chain:

```sh
go run ./tools/evidence-verify data/evidence.jsonl
# or:
just verify-evidence data/evidence.jsonl
```

## Core APIs

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/healthz` | Liveness |
| `GET` | `/readyz` | Gateway readiness, including engine readiness |
| `GET` | `/metrics` | Prometheus metrics |
| `POST` | `/v1/assess` | Assess a sensitive event |
| `POST` | `/v1/outcomes` | Submit a reviewer or confirmed-fraud outcome |
| `POST` | `/v1/cases` | Create a review case |
| `GET` | `/v1/cases` | List tenant cases |
| `POST` | `/v1/cases/{case_id}/review` | Assign or disposition a case |
| `GET` | `/v1/cases/{case_id}/evidence` | Export case and verified evidence JSON |
| `POST` | `/v1/tokenize` | Tokenise an identifier |
| `POST` | `/v1/consortium/indicators` | Contribute a tokenised fraud indicator |
| `GET` | `/v1/consortium/indicators/{namespace}/{token}` | Look up an independently confirmed indicator |
| `GET` | `/v1/evidence/verify` | Verify the evidence chain |

The OpenAPI document is the public HTTP contract. Engine-to-gateway development RPC schemas are under [schemas/engine/](./schemas/engine/). Protobuf sources under [proto/](./proto/) are managed with Buf and may be used for future service migration.

## Development workflow

The repository has a Go gateway, Rust engine and tokenizer, Python research and replay tools, and an intended JavaScript console/SDK. TypeScript is not used in this repository.

```sh
just build
just lint
just test
just gen
```

Useful targets include:

```sh
just engine
just tokenizer
just synth 1000 synthetic.jsonl
just replay synthetic.jsonl
just train data/labelled.jsonl models/current
just verify-evidence data/evidence.jsonl
```

Run the ML pipeline only with approved, tenant-authorised data. Synthetic labels must not be presented as a model-performance baseline.

## Configuration and storage boundaries

Important environment variables:

| Variable | Purpose |
|---|---|
| `KINGA_POLICY_PATH` | Rust starter-policy JSON path |
| `KINGA_API_KEYS` | Comma-separated `tenant:key-id:secret` credentials |
| `KINGA_ENGINE_URL` | Gateway decision-engine URL |
| `KINGA_REDIS_URL` | Redis idempotency backend; unset uses process-local cache |
| `KINGA_MODEL_PATH` | Optional ONNX model artifact |
| `KINGA_MODEL_CARD_PATH` | Optional model card override |
| `KINGA_EVIDENCE_PATH` | Append-only evidence JSONL path |
| `KINGA_OUTCOME_PATH` | Append-only reviewer outcome JSONL path |
| `KINGA_CASE_PATH` | Append-only case JSONL path |
| `KINGA_CONSORTIUM_PATH` | Append-only consortium indicator JSONL path |
| `KINGA_TOKENIZER_URL` | Rust tokenizer URL |
| `KINGA_TOKEN_KEYRING` | Versioned network tokenisation keyring |
| `KINGA_TOKENIZER_CALLER_KEY` | Private gateway-to-tokenizer caller key |
| `KINGA_CONSORTIUM_ADMIN_TOKEN` | Governance action token |

Current storage is deliberately local or process-local:

- Evidence and outcomes are JSONL ledgers.
- Feature history, idempotency, and assessment locks are not shared across replicas.
- The graph is a batch snapshot.
- Redis is optional and does not make horizontal operation safe on its own.
- Postgres, NATS/Redpanda, durable feature history, and shared transaction state are not complete in this prototype.

Do not horizontally replicate the gateway or run the active stores with multiple writers until the persistence and ownership model is implemented.

## Privacy and security

Kinga's consortium design is token-first:

- Raw identifiers remain tenant-local where possible.
- Consortium requests use keyed HMAC tokens rather than raw PII.
- Network token versions support controlled overlap and rotation.
- An indicator is visible only after the configured independent-member threshold is met.
- Indicators expire or lose confidence according to TTL and decay configuration.
- Dispute and removal operations are separate from ordinary contribution writes.
- Evidence records are hashed and chained, with optional signed external anchoring.

Production use requires a Kenyan legal and data-protection review, DPIA, processor/controller agreements, key-management procedures, tenant isolation, and approval of the specific institution data flow. See [privacy and consortium whitepaper](./docs/whitepaper/privacy-and-security-consortium.md) and [consortium governance](./docs/governance/phase-three-consortium.md).

Report vulnerabilities according to [SECURITY.md](./SECURITY.md).

## Important limitations

- No live telco, Safaricom, Airtel, or Telkom integration is assumed.
- The Phase 1 latency budget and partner backtests are not complete.
- Synthetic data cannot prove real fraud lift.
- Local ledgers cannot safely back active-active replicas.
- No live legal opinion or ODPC registration is established by the codebase.
- The console is not the primary implementation surface and should not be considered a production investigator UI.
- A model is not allowed to silently replace the rules engine unless a valid configured model and card are loaded.
- KES is the only fully established model currency in the starter implementation.

## Documentation map

| Document | Covers |
|---|---|
| [PHASES.md](./PHASES.md) | Product and engineering roadmap, phase scopes, gates, and kill criteria |
| [STRUCTURE.md](./STRUCTURE.md) | System architecture, language ownership, contracts, stores, and repository layout |
| [schemas/openapi/openapi.yaml](./schemas/openapi/openapi.yaml) | Public HTTP API |
| [docs/api/authentication.md](./docs/api/authentication.md) | Signing, HMAC, tenant identity, and idempotency |
| [docs/ml/phase-two-model-loop.md](./docs/ml/phase-two-model-loop.md) | Dataset, calibration, training, evaluation, and ONNX deployment |
| [docs/graph/phase-three-graph.md](./docs/graph/phase-three-graph.md) | Graph snapshot generation and serving |
| [docs/governance/phase-three-consortium.md](./docs/governance/phase-three-consortium.md) | Consortium governance and key rotation |
| [docs/phase-four-readiness.md](./docs/phase-four-readiness.md) | Phase 4 readiness and remaining external gates |
| [docs/runbooks/](./docs/runbooks/) | Operational runbooks |
| [docs/adr/](./docs/adr/) | Architecture decisions |
| [sdk/README.md](./sdk/README.md) | Go, Python, and JavaScript client usage |
