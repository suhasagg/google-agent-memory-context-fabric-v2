<div align="center">

# Google Agent Memory + Context Fabric
### Governed, persistent memory infrastructure for enterprise AI agents

**v3.0.0-rc1 · Python 3.11+ · SQLite local runtime · REST · MCP · Google ADK adapter**

**Remember with provenance. Retrieve with policy. Share with explicit grants. Forget deliberately.**

[Quick start](#quick-start) · [Architecture](#architecture) · [Security](#security-first) · [Agent integrations](#agent-integrations) · [Evaluation](#reproducible-evaluation) · [Operations](docs/OPERATIONS.md) · [Capability audit](docs/IMPLEMENTATION_AUDIT.md)

</div>

> **Release classification: enterprise-hardening *release candidate*, not an independently certified enterprise production system.** The local runtime, CLI, HTTP API and security/recovery paths have automated tests. HA, distributed stores, compliance certification, native end-to-end integrations and AgentMemory benchmark superiority are *not* claimed. This distinction is part of the project's reliability contract.

---

## 🎬 Product Demo — Google Agent Memory & Context Fabric

[![Watch Product Demo](https://img.shields.io/badge/▶_Watch_Product_Demo-Loom-625DF5?style=for-the-badge)](https://www.loom.com/share/2b596fddcb7c44c28aa81ee4470a3bfd)

Experience an enterprise-grade AI Memory & Context Fabric featuring persistent agent memory, hybrid RAG, Google ADK, MCP integrations, stateful multi-agent workflows, knowledge graphs, secure memory sharing, governance, and observability.

**🎥 [Watch the Full 10-Minute Product Walkthrough](https://www.loom.com/share/2b596fddcb7c44c28aa81ee4470a3bfd)**


## Why a context fabric?

Most agent memory layers answer **“What should the agent remember?”** A production organization must also answer:

- **Who** is asking: which tenant, workload, agent, and authenticated identity?
- **Why** may it read the record: an approved purpose and classification?
- **When** is the fact relevant: validity interval, TTL, and source version?
- **Where** did the fact come from: source, evidence, revision and confidence?
- **Who else** may see it: narrowly scoped, expiring and revocable grants?
- **How** do we correct or erase it without retaining it in revision tables or graph links?
- **Can an operator** verify storage health, audit integrity, backup integrity and retrieval regression?

**Context Fabric** combines memory with a policy control plane. Every search first restricts candidates by tenant, ownership or grants, classification, purpose, scope and time; only then can they be ranked. Retrieved text is always marked **untrusted**, never authorization to execute tools.

### At a glance

| 🧠 Memory | 🔎 Retrieval | 🔐 Governance | ⚙️ Operations | 🔗 Interfaces |
|---|---|---|---|---|
| Six typed layers | BM25 lexical | Tenant and agent isolation | SQLite WAL + transactions | Python API |
| Provenance and revisions | Vector + RRF hybrid | Classification and purpose | Online backup / offline restore | Command-line `fabric` |
| Versioned typed profiles | Optional local embeddings | Scoped expiring grants | HMAC audit-chain verification¹ | Authenticated HTTP/OpenAPI |
| Explicit graph edges | ACL-checked graph hops | TTL, legal holds, forgetting | Health, readiness, metrics | MCP stdio + Google ADK example |
| Opt-in session events | Context token budgets | Optimistic concurrency | CI, evaluator, Docker | Browser memory explorer² |

¹ Requires `FABRIC_AUDIT_HMAC_KEY` before writing events and external retention of the head digest to detect truncation. ² Local development only; intentionally disabled in production mode.

### What this project does **not** claim

- It is **not** a multi-region PostgreSQL/Qdrant/Neo4j cluster. The authoritative backend is SQLite; distributed projection drivers in the historical architecture are **not implemented** in v3.
- It is **not** a substitute for a production IdP, TLS gateway, rate limiter, SIEM or backup key management.
- Hook capture is explicit opt-in and limited to approved prompt/summary fields, not 12+ transparent native hooks for every coding agent.
- Its default hash-vector representation is **not semantic understanding**. Learned embeddings require separately installed and configured models.
- 
---

## Quick start

**Requirements:** Python 3.11+, pip, 100 MB free disk for the bare runtime. No paid LLM, cloud account or running vector database is needed for a local demonstration.

```bash
# From the extracted project directory
python3 -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
python -m pip install -e '.[dev]'

fabric --db ./demo.sqlite demo
fabric-evaluate --k 3
python -m pytest -q
```

The demo writes two sample memories, retrieves one and scrubs both. It does not delete existing memories. Evaluation uses an included **12-document, 8-query synthetic** fixture. Neither result is a scientific benchmark of real developer sessions.

### Three commands to keep context across sessions

```bash
fabric --db ./demo.sqlite --agent coding-agent remember \
  'The billing service uses PostgreSQL and Alembic migrations' \
  --project billing --source ADR-014

# Start another terminal/session using the SAME database and agent identity:
fabric --db ./demo.sqlite --agent coding-agent recall \
  'How do billing migrations work?' --project billing

fabric --db ./demo.sqlite --agent coding-agent list
```

Use `fabric --help` to inspect the complete CLI. Default storage is `~/.context-fabric/memory.db`, and local CLI identities are **trusted process identities**, not remotely authenticated users. Never expose the CLI or its writable database file to untrusted processes.

### Start the authenticated HTTP server

```bash
python -m pip install -e '.[server]'
export FABRIC_API_KEY="$(python -c 'import secrets;print(secrets.token_urlsafe(36))')"
export FABRIC_DB="$PWD/demo.sqlite"
fabric serve --host 127.0.0.1 --port 8000 &
SERVER_PID=$!  # local demo only; stop with: kill "$SERVER_PID"
```

From this same shell (where `FABRIC_API_KEY` is set):

```bash
curl -s http://127.0.0.1:8000/health
curl -s http://127.0.0.1:8000/ready

curl -s -X POST http://127.0.0.1:8000/v1/memories \
  -H "x-api-key: $FABRIC_API_KEY" -H 'content-type: application/json' \
  -H 'idempotency-key: demo-architectural-decision-1' \
  -d '{"content":"Billing uses PostgreSQL and Redis","layer":"semantic","scope":{"project":"billing"},"source_id":"ADR-014"}'

curl -s -X POST http://127.0.0.1:8000/v1/search \
  -H "x-api-key: $FABRIC_API_KEY" -H 'content-type: application/json' \
  -d '{"query":"Where does billing persist invoices?","scope":{"project":"billing"},"retrieval_mode":"hybrid","limit":5,"token_budget":1000}'
```

Keep the key in the same shell in which you issue `curl`. `FABRIC_API_KEY` and `FABRIC_CREDENTIALS_JSON` are **development-only**; `FABRIC_MODE=production` rejects both at startup.

---

## Architecture

```mermaid
flowchart TB
  subgraph CLIENTS[Agent interfaces]
    A[Claude Code / Cursor / Codex / Gemini via MCP]
    G[Google ADK FunctionTool adapter]
    R[Applications via REST or Python SDK]
  end
  A --> AUTH[Identity binding]
  G --> AUTH
  R --> AUTH
  AUTH --> POLICY[Policy gate: tenant · agent/grant · purpose · scope · clearance · time]
  POLICY --> S[Rank authorized candidates: BM25 + vector + RRF]
  S --> C[Graph-aware, budgeted context with provenance]
  C --> CLIENTS
  POLICY --> CORE[(Authoritative SQLite WAL)]
  CORE --> V[Versions · Profiles · Graph edges]
  CORE --> L[TTL · Holds · Logical forgetting]
  CORE --> O[Audit chain · Transactional outbox]
  O --> X[Optional operator-managed downstream consumers]
  CORE --> B[Backup · Integrity · Recovery]
```

### Data flow and trust boundaries

1. **Authentication.** HTTP keys or verified OIDC claims map to immutable `Principal(tenant, agent, subject, clearance, roles)` values. Request JSON cannot choose or impersonate an identity.
2. **Write.** Validate memory, reject unauthorized classification/procedural approvals, then atomically persist current content, source/version, revision, audit and outbox event. Optional idempotency keys detect duplicate POSTs.
3. **Read.** Filter by tenant, time, purpose, project scope, classification, ownership or explicit grant **before ranking**.
4. **Rank.** Compute BM25 lexical rank and deterministic hash-vector or opt-in learned-embedding rank. Fuse valid hits via reciprocal-rank fusion (RRF). Optionally score graph-neighbors after rechecking access policy.
5. **Pack.** Respect requested item count and approximate token budget; attach source, confidence and an *untrusted content* warning.
6. **Correct / forget.** Use optimistic version comparison; forgetting blanks current and historical textual content, deletes graph links and idempotency mappings, and records audit metadata.

The database is **single-node** and in-process embeddings are computed on demand. Do not scale it with multiple API writers plus distributed workers without redesign and load testing. See [system design](docs/ARCHITECTURE.md).

### Six memory layers

| Layer | Typical data | Write policy |
|---|---|---|
| `working` | Current scratch context | Private to owner, cannot be granted |
| `session` | Session conclusions and handoff notes | Short TTL recommended; opt-in hooks write here |
| `episodic` | Incident timeline and outcomes | Source/validity metadata |
| `semantic` | Stable architecture decisions and facts | Confidence + revision history |
| `entity` | Service, person or system relationships | Scope + explicit graph edges |
| `procedural` | Reviewed runbooks and operational workflows | Requires `verified=true` **and** `procedure_approver` role |

A writer selects the layer; the package does **not** pretend to provide a magic LLM classifier. Integrators can build explicit, reviewable extraction pipelines using the Python API.

### A memory record looks like this

```json
{
  "content": "Billing uses PostgreSQL for authoritative writes",
  "layer": "semantic",
  "scope": {"project": "billing"},
  "classification": "INTERNAL",
  "confidence": 0.95,
  "source_type": "architecture-decision",
  "source_id": "ADR-014",
  "evidence": {"approved_by": "reviewer"},
  "purpose": "context",
  "ttl_days": 365,
  "verified": true
}
```

Writing generates a UUID, server-owned tenant/agent metadata, a content hash and a version. A search hit adds `score`, `provenance`, `untrusted: true`, and an injection-warning flag. **A search hit never has authority to invoke a tool.**

---

## Retrieval & evaluation

### Modes and what they mean

| Mode | Behavior | Good for |
|---|---|---|
| `lexical` | BM25 term scoring | Exact class names, error codes, ADR IDs |
| `vector` | Positive cosine vector ranking | Embedding-backed related concepts |
| `hybrid` | BM25 + vector with RRF | Balanced default |

The default vector uses deterministic **256-dimensional token hashes**, not deep-semantic embeddings. For genuine semantic search with local CPU/GPU inference:

```bash
pip install -e '.[semantic]'
export FABRIC_EMBEDDING_BACKEND=sentence-transformers
export FABRIC_EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
# Ensure the model is cached; to authorize the initial download explicitly:
export FABRIC_ALLOW_MODEL_DOWNLOAD=1
fabric recall 'How do users authenticate?'
```

Embedding availability, model licenses, RAM, data residency and changing score behavior are the operator's responsibility. For production, preload/pin a model and evaluate retrieval on your own data, preferably with an indexed vector store instead of this in-process scan.

`FABRIC_SEARCH_MAX_CANDIDATES` defaults to **5,000** per filtered query and is capped by configuration. If an exhaustive search would exceed that count, the runtime **returns a descriptive error instead of silently searching only the first 500 rows**. Filter by scope or implement a scalable indexed backend for larger deployments.

### Reproducible evaluation

```bash
fabric-evaluate --fixture benchmarks/fixtures/coding-agent-mini.json --mode hybrid --k 3
fabric-evaluate --fixture benchmarks/fixtures/coding-agent-mini.json --mode lexical --k 3
fabric-evaluate --fixture benchmarks/fixtures/coding-agent-mini.json --mode vector --k 3
```

The included fixture has **12 synthetic technical-memory documents / 8 questions**. On the validation environment, hybrid retrieval achieved `Recall@3 = 1.0` and `MRR@3 = 1.0`. These figures **do not generalize** to LongMemEval, LoCoMo, multilingual or long-context workloads. The evaluator reports fixture SHA-256, query-level ranked source IDs, p50/p95 local query latency and per-run retrieval mode. Details: [docs/BENCHMARKS.md](docs/BENCHMARKS.md).

**A fair AgentMemory comparison** requires the same dataset, relevant-document annotations, embedding budget, hardware, top-k, cold/warm cache and token limits. No winner is claimed without those experiments.

---

## Agent integrations

### MCP over stdio

```bash
pip install -e '.[mcp]'
fabric connect claude           # print editable client configuration
fabric connect cursor
fabric connect codex
fabric connect generic
fabric-mcp                     # waits for MCP stdio messages
```

Configure an **absolute** `FABRIC_DB` path and a trusted, distinct `FABRIC_AGENT` for each MCP client. MCP stdio inherits identity and filesystem permissions from the launching process: this is a **local trust boundary**, *not* an OIDC-authenticated remote multi-tenant MCP endpoint. Do not set `FABRIC_ROLES=admin` for untrusted MCP agents.

Supported MCP tool implementations include:

| Memory actions | Governance | Knowledge and reliability |
|---|---|---|
| `memory_remember` | `memory_grant` | `memory_neighbors` |
| `memory_recall` | `memory_revoke` | `memory_link` |
| `memory_list` | `memory_profile_get` | `memory_conflicts` |
| `memory_revise` | `memory_profile_set` | `memory_consolidation_candidates` |
| `memory_forget` | `memory_history` | `memory_integrity` (admin) |

These tools delegate authorization to the same core policy engine. Adapter package is optional and not included in the offline test environment; test against your actual client before production use.

Configs: [Claude](integrations/agents/claude-code.mcp.json) · [Cursor](integrations/agents/cursor.mcp.json) · [Codex](integrations/agents/codex.toml) · [Gemini](integrations/agents/gemini-cli.mcp.json) · [Google ADK](integrations/google_adk/README.md).

### Consent-based capture and safe session handoff

```bash
# Opt-in generic hook: accepts only 'prompt', 'user_prompt' or 'summary' fields
printf '{"prompt":"Use pytest for tests","session_id":"session-1"}' | \
  FABRIC_AUTO_CAPTURE=1 FABRIC_AGENT=claude-code \
  FABRIC_DB="$PWD/demo.sqlite" python -m context_fabric.hooks
```

The hook rejects obvious credentials, private keys, bearer tokens and suspected instruction-injection strings, ignores tool output, hashes source session IDs, caps input size and uses idempotency keys. Default TTL is seven days. **These are heuristic safeguards, not DLP certification**; disable the hook for regulated data without an approved data handling plan. `FABRIC_CAPTURE_DRY_RUN=1` validates the event without storing it.

---

## Security first

### Production identity: hashed service keys or OIDC

**The development plaintext key mode refuses to start when `FABRIC_MODE=production`.** Choose one of:

**Option A — salted, hashed service credentials**

```bash
fabric key-hash       # enter 32+ random-character service key, hidden input
```

Store only the generated verifier in a secret-managed configuration value named `FABRIC_HASHED_CREDENTIALS_JSON`. Example *shape* (substitute the full hash generated above):

```json
{
  "billing-worker": {
    "hash": "pbkdf2_sha256$310000$<hex-salt>$<hex-digest>",
    "principal": {
      "tenant": "team-billing",
      "agent": "billing-worker",
      "subject": "service-account:billing-worker",
      "clearance": "INTERNAL",
      "roles": []
    }
  }
}
```

All HTTP keys are compared against salted PBKDF2 verifiers. Credential rotation requires updating the configured verifier and restarting services; there is no online identity administration plane.

**Option B — OIDC JWTs validated via an operator-controlled HTTPS JWKS**

```bash
export FABRIC_MODE=production
export FABRIC_OIDC_ISSUER='https://idp.example.com/'
export FABRIC_OIDC_JWKS_URL='https://idp.example.com/.well-known/jwks.json'
export FABRIC_OIDC_AUDIENCE='context-fabric'
export FABRIC_OIDC_ALLOWED_TENANTS='team-billing,team-platform'
export FABRIC_OIDC_ALLOWED_ROLES='tenant_reader'
export FABRIC_OIDC_MAX_CLEARANCE='INTERNAL'
export FABRIC_AUDIT_HMAC_KEY="$(python -c 'import secrets;print(secrets.token_urlsafe(48))')"
fabric serve
```

An IdP-signed token must carry a `fabric` JSON claim object containing `tenant`, `agent`, optional `roles` and `clearance`, plus standard `sub`, `iss`, `aud`, `iat`, `exp`. The tenant **must** appear in the deployment allowlist. Requested roles are intersected with the configured allowable roles, and classification cannot exceed the configured ceiling. Only `RS256` / `ES256` are accepted; an attacker cannot supply arbitrary `jku` or JWKS URLs. This proves JWT signature/claims validation, **not** end-to-end SSO interoperability with every IdP. For bearer use, send `Authorization: Bearer <token>` (do not supply both types of credentials).

### Access model

| Check | Enforcement |
|---|---|
| Tenant | Hard partition in query and object access |
| Owner | Default private to owning agent |
| Other agent | Only explicit unexpired grant with scope/layer/purpose (except intentionally privileged `tenant_reader`) |
| Classification | `PUBLIC < INTERNAL < CONFIDENTIAL < RESTRICTED` |
| Purpose | Purpose equals requested purpose, unless role `all_purposes` is granted |
| Validity | `valid_from`, `valid_to`, `expires_at` |
| Procedures | Verified field plus dedicated approval role |
| Writes | Version conflict error prevents concurrent lost updates |
| Audit | Metadata events; optional HMAC chain and verifier |

**Threat-model highlights:** cross-tenant reads, grant revocation, role escalation, raw-memory instruction injection, sensitive-data capture, credential theft, snapshot recovery and denial of service. Secret scanning and prompt injection heuristics can have false negatives; do not regard remembered text as trusted instructions. See [docs/SECURITY.md](docs/SECURITY.md).

---

## Memory lifecycle and governance

### Sharing and revocation

```bash
fabric --db ./demo.sqlite --agent coding-agent grant reviewer --project billing --layer semantic
fabric --db ./demo.sqlite --agent reviewer recall 'billing storage' --project billing
# Owner can revoke using grant_id from grant output:
fabric --db ./demo.sqlite --agent coding-agent revoke GRANT_UUID
```

Only the owner (or designated admin) can revoke. Working memory is never grant-shareable. Permissions are enforced on every read—revocation does not depend on a stale search index refresh.

### Revisions and forgetting

```bash
fabric --db ./demo.sqlite --agent coding-agent revise MEMORY_UUID \
  'Billing now uses PostgreSQL 17' --version 1
fabric --db ./demo.sqlite --agent coding-agent forget MEMORY_UUID
```

Current and revision-table content are scrubbed and graph edges removed. **Deletion is logical, not a forensic sanitization guarantee**: WAL segments, file-system snapshots, backups and external projections can still hold old bytes. Coordinate backup expiry, checkpointing, downstream deletions and encryption-key lifecycle; legal holds intentionally block forgetting.

### Audit verification

```bash
# Configure a 32+-byte key BEFORE first event; retain and rotate through your secret manager.
export FABRIC_AUDIT_HMAC_KEY='replace-with-strong-unique-32-plus-character-secret'
fabric --db ./demo.sqlite --tenant local --roles admin audit-verify
```

Only newly created entries are HMAC-chained. Previously written entries remain **unsealed**, and verification correctly reports them as such. External anchoring of the final HMAC is needed to detect audit-log truncation by a database administrator.

---

## Enterprise pilot operations

The repository includes a hardened single-node Compose example, runbook and tests. **Do not directly expose the HTTP listener to the public internet.** Put it behind TLS, ingress authentication, WAF/rate-limiting, IP restrictions, centralized logs and a confidential secret store.

```bash
cp .env.production.example .env.production
chmod 600 .env.production
# Configure hashed key(s) or OIDC, and a 32+-byte audit HMAC key.
docker compose --env-file .env.production -f deploy/compose.production.yml up --build -d
curl -s http://127.0.0.1:8000/ready
```

The Compose deployment binds **only to 127.0.0.1**, uses a non-root user, drops Linux capabilities, disables privilege escalation, provides a writable data volume with a read-only root filesystem, and sets one server worker (SQLite-backed). These are security controls, not an HA SLA.

### Verify, back up and recover

```bash
fabric --db /path/to/data/memory.sqlite verify
fabric --db /path/to/data/memory.sqlite backup /secure/offhost/snap-2026-10-09.sqlite

# In an isolated recovery environment, stop live services first:
fabric restore-to-new /secure/offhost/snap-2026-10-09.sqlite /recovered/new-memory.sqlite
fabric --db /recovered/new-memory.sqlite verify
```

`restore-to-new` **never overwrites** an existing DB or WAL files. Restore in an isolated environment and switch deployment to the new file only after a documented maintenance window. Test restore regularly; snapshots should be encrypted and access controlled. A copy of the DB may retain information logically forgotten after the backup date. See [operations runbook](docs/OPERATIONS.md).

### Key API routes

| Endpoint | Description |
|---|---|
| `GET /health`, `GET /ready` | Liveness and database readiness |
| `POST /v1/memories` | Write versioned, attributed memory; optional idempotency key |
| `GET /v1/memories`, `GET /v1/memories/{id}` | Policy-filtered reads |
| `PATCH /v1/memories/{id}` | Optimistic revision |
| `GET /v1/memories/{id}/history` | Owner-only revision trail |
| `POST /v1/memories/{id}/forget` | Governed forgetting |
| `POST /v1/search`, `POST /v1/context` | Ranked, scoped, budgeted recall |
| `POST /v1/grants`, `POST /v1/grants/{id}/revoke` | Controlled sharing |
| `POST /v1/graph/edges`, `GET /v1/graph/{id}/neighbors` | ACL-filtered relationships |
| `PUT /v1/profiles`, `GET /v1/profiles/{name}` | Typed agent profiles |
| `GET /v1/audit`, `GET /v1/audit/verify` | Admin-only audit metadata and verification |
| `GET /v1/outbox`, `POST /v1/maintenance/sweep` | Admin operations |
| `GET /metrics` | Authenticated, aggregate in-process request counts |

Pydantic schemas and interactive OpenAPI documentation are available at `/docs` in the local API. `/viewer` is local-development-only; it is disabled in production mode. Sensitive responses set `Cache-Control: no-store` and include a sanitized `X-Request-ID`. Client body size is checked when `Content-Length` is set; configure an ingress-level hard body limit to cover streaming/chunked requests.

---

## How it differs from AgentMemory

[AgentMemory by Rohit Ghumare](https://github.com/rohitg00/agentmemory) is an established developer-focused memory product with native coding-agent plugins, automatic hooks, a polished installer and published benchmarks. **Context Fabric aims at a different layer**: explicit multi-tenant policy, provenance, legal-hold and deletion semantics, reviewed procedures and recovery operations.

| Dimension | Context Fabric v3 RC (verified/limited) | AgentMemory (publicly documented focus) |
|---|---|---|
| Primary use case | Governed enterprise context control plane | Cross-session memory for developer agents |
| ACL before retrieval | Explicit tenant, agent, purpose, scope, classification and grant rules | Different memory-sharing and security approach |
| Governance | Version history, hold, TTL, forget, HMAC audit option | Memory lifecycle, confidence and graph capabilities |
| Turnkey agent UX | MCP config examples; some adapters unverified | Stronger native adapters and automatic capture |
| Embeddings | Hash fallback, optional local SentenceTransformers | Hybrid semantic and lexical options |
| Benchmarks | Tiny synthetic fixture and reproducible evaluator | Much broader published evaluation suite |
| Persistence | SQLite single-node, operator-managed backups | Local-first engine with its own service/runtime |
| Enterprise certification | Not independently audited | Must independently verify for chosen deployment |
| GitHub ecosystem | Emerging project | Established contributor community |

**Where Context Fabric is differentiated:** stricter memory authorization and provenance/lifecycle controls built into the current code. **Where AgentMemory is ahead:** user onboarding, native agent ecosystem, published retrieval evidence and community maturity. To support a real “better than AgentMemory” claim, run identical public benchmarks, third-party security tests, deployment load tests and user adoption studies. No invented results are published here.

---

## Verified quality and release gates

- **47 automated tests** passing locally in the v3 build (storage, access control, backup/restore, OIDC claim/signature validation with offline JWKS mocking, API boundaries, hook redaction, audit tampering, retrieval evaluation).
- The included **8-query** mini evaluation fixture returned `Recall@3=1.0` and `MRR@3=1.0` on the local smoke run, **not** a production benchmark.
- Python packaging, built wheel, CLI and distributable ZIP are included in the release workflow.
- CI configuration covers Python 3.11–3.13, tests, packaging, evaluation and dependency auditing. The existence of a CI workflow is **not** proof that GitHub Actions has run successfully on your fork.

### Before a production rollout

- [ ] Run end-to-end MCP and Google ADK tests in the deployed agent environments.
- [ ] Test OIDC with the actual enterprise IdP; exercise JWKS rotation, token revocation and outage behavior.
- [ ] Put the API behind TLS ingress and external rate-limiting; set network policy, timeouts and hard request-size caps.
- [ ] Encrypt storage/backups and implement retention/key rotation and recovery exercises.
- [ ] Benchmark private organizational data and LongMemEval/LoCoMo under identical hardware/configuration.
- [ ] Perform independent application penetration tests, security review and dependency/SBOM scanning.
- [ ] Implement an HA-capable authoritative backend before requiring multi-node SLAs.
- [ ] Register operators, incident response, alerting and on-call ownership.

Details: [Implementation audit](docs/IMPLEMENTATION_AUDIT.md) · [Operations](docs/OPERATIONS.md) · [Security](docs/SECURITY.md) · [Benchmark methodology](docs/BENCHMARKS.md).

---

## Project map

```text
src/context_fabric/
  core.py             Memory, policy, retrieval, revision, graph, lifecycle
  security.py         Hashed keys, OIDC/JWKS, fail-closed config
  api.py              Authenticated REST API + local viewer + diagnostics
  cli.py              CLI, integrity, backup, recovery, key hashing
  mcp_server.py       Stdio tools and governed memory access
  hooks.py            Opt-in bounded, filtered session-event ingestion
  embeddings.py       Deterministic hash or opt-in SentenceTransformers
  backup.py           Offline restore to a new database file
  evaluate.py         Reproducible Recall@K and MRR evaluation
  fixtures/           Bundled synthetic evaluation fixture
benchmarks/fixtures/  Editable evaluation corpus
integrations/        Agent configs and Google ADK FunctionTool adapter
tests/               47 automated regression tests
.github/workflows/    CI and dependency audit
legacy/              Preserved original source, docs and uploaded archive
```

Your **original attached repository source and README are preserved** under `legacy/` and `docs/ORIGINAL_README.md`—not silently replaced. This release uses the current `src/context_fabric/` runtime, with a new v3 security/operations layer.

## Contributing, attribution and project status

Contributions and bug reports are welcome; include a minimal reproduction, proposed security impact, relevant access-control tests and a benchmark if retrieval behavior changes. Start with [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md).

**Maintainer:** Suhas Aggarwal · [github.com/suhasagg](https://github.com/suhasagg) · Repository: [google-agent-memory-context-fabric](https://github.com/suhasagg/google-agent-memory-context-fabric).

**License status:** the uploaded original repository archive did not contain a project-level LICENSE file. No new licensing terms have been invented on your behalf. Choose and add a license (for example Apache-2.0 or MIT, after reviewing third-party dependencies) before presenting this as openly reusable source code.

**Release date:** 2026-10-09 · **Release stage:** `v3.0.0-rc1` · **Status:** hardening candidate, not compliance-certified.

## Google Ads engineering — repository-specific visual design gallery

Advertising memory and evidence governance. Existing persistent governed context infrastructure with hybrid retrieval, memory access grants, REST/MCP and ADK adapter; Ads integration is proposed. These ten diagrams describe independent conceptual proposals, not live Google integration, production deployment, measured results or affiliation.

### Adaptation strategy for the current repository

Reuse the existing governed persistent memory runtime, hybrid retrieval, provenance, grant/revocation policies, REST/MCP and ADK adapter. Add a separate Ads/GA4 snapshot ingestion workload with narrowly scoped account mapping; do not treat the release candidate as a deployed distributed memory service.

Google integration references: [Google Ads reporting](https://developers.google.com/google-ads/api/docs/reporting/uireports) · [GA4 Data API](https://developers.google.com/analytics/devguides/reporting/data/v1) · [Merchant API](https://developers.google.com/merchant/api/guides/products/overview). These are proposed adapter contracts; live data access and field compatibility must be validated separately.

### 01. Advertising memory topology

![google-agent-memory-context-fabric-v2: Advertising memory topology](docs/graphics/google-ads/01-system-architecture.svg)

**Concept and architecture.** Scope memory to a tenant/account; grants must authorize workload and purpose.

**How to read it.** Nodes are domain entities and links are proposed associations or dependencies. Components: Account context; Campaign decision; Evidence record; Agent workload; Access grant; Memory revision.

**Step-by-step workflow:** Create scoped memory records for account context, past campaign decisions and source evidence. Link records to revisions and grants; query only through an authenticated agent workload.

**How to adapt the current repository:** Reuse the current record/provenance and relationship model; define a proposed advertising memory schema containing account resource name, reporting interval, currency and source digest.

**Outputs, failure handling and validation:** Reject cross-account links and unscoped records; return record IDs and provenance rather than raw credentials or personal data.

### 02. Purpose-bound recall

![google-agent-memory-context-fabric-v2: Purpose-bound recall](docs/graphics/google-ads/02-knowledge-graph.svg)

**Concept and architecture.** Authorization precedes retrieval; remembered facts are not permission tokens.

**How to read it.** Read from left to right; preserve evidence and state across stages. Components: Agent identity; Purpose validation; Scope filter; Hybrid retrieval; Evidence-backed context.

**Step-by-step workflow:** Authenticate workload, resolve tenant and purpose, evaluate grants and record validity before retrieval. Rank allowed records and return only cited context to the calling agent.

**How to adapt the current repository:** Reuse existing authorization and hybrid retrieval pipeline; add a purpose allowlist for advertising analysis and a separate account mapping.

**Outputs, failure handling and validation:** Test same-name accounts, expired grant and revoked workload; ensure unauthorized records never enter model context.

### 03. Memory validity timeline

![google-agent-memory-context-fabric-v2: Memory validity timeline](docs/graphics/google-ads/03-agent-workflow.svg)

**Concept and architecture.** Event validity, source revision and access expiry are distinct temporal constraints.

**How to read it.** Read from left to right; preserve evidence and state across stages. Components: Fact observed; Revision stored; Valid from; Grant revoked; Record expires.

**Step-by-step workflow:** Distinguish fact observation time, effective interval, stored revision, access-grant expiry and record retention. At recall time evaluate each independently.

**How to adapt the current repository:** Reuse existing temporal validity and revision mechanisms. Populate Ads report date and data retrieval time separately because historical metrics can be revised.

**Outputs, failure handling and validation:** Test future-dated records, expired facts and late report correction; return latest valid authorized revision or abstain.

### 04. Grant isolation

![google-agent-memory-context-fabric-v2: Grant isolation](docs/graphics/google-ads/04-data-pipeline.svg)

**Concept and architecture.** Revocation denies access; the revoked-agent link represents a control relationship, not permission.

**How to read it.** Nodes are domain entities and links are proposed associations or dependencies. Components: Advertiser tenant; Authorized agent; Grant record; Evidence record; Revoked agent.

**Step-by-step workflow:** Resolve agent identity and its grants, verify tenant/account scope, check expiry and revocation, then allow only authorized evidence traversal.

**How to adapt the current repository:** Reuse existing grant and revocation controls; introduce advertising-specific workload roles and explicit grant purpose without granting blanket account access.

**Outputs, failure handling and validation:** Test grant leakage across accounts, revocation during recall and stale cached permissions; deny on uncertainty.

### 05. Correction and deletion

![google-agent-memory-context-fabric-v2: Correction and deletion](docs/graphics/google-ads/05-governance.svg)

**Concept and architecture.** Review erasure across revisions and links; deployment-specific stores need verified deletion paths.

**How to read it.** Branches are separate inputs or analyses that must be reconciled downstream. Components: Correction request; Record revisions; Graph links; Derived retrieval index; Verified deletion outcome.

**Step-by-step workflow:** When a fact is corrected or erased, identify revisions, graph relationships and retrieval index entries, then update/delete according to the retention contract and verify results.

**How to adapt the current repository:** Reuse current correction/deletion and local integrity features. Any future distributed cache or graph backend requires its own deletion verification and backup lifecycle.

**Outputs, failure handling and validation:** Test stale index entries and orphan links; document whether backup erasure is supported rather than promising complete external deletion.

### 06. Google decision memory mapping

![google-agent-memory-context-fabric-v2: Google decision memory mapping](docs/graphics/google-ads/06-evaluation.svg)

**Concept and architecture.** Proposed connectors populate evidence-backed facts without storing raw user identifiers.

**How to read it.** The upper row contains sources; the lower row represents mapping and analysis. Components: Ads aggregate snapshot; GA4 aggregate report; Reviewer decision; Normalized provenance; Scoped memory record; Agent context.

**Step-by-step workflow:** Collect permitted Ads aggregate snapshots, GA4 reports and reviewed campaign decisions; normalize metrics and dates, assign provenance, and write scoped memory records.

**How to adapt the current repository:** Add a dedicated ingestion adapter using REST or the existing memory write contract; preserve source IDs and purpose, avoid raw identifiers and credentials in memory.

**Outputs, failure handling and validation:** Mock report revisions, duplicate ingestion and denied scope; verify idempotent correction and audit history.

### 07. MCP and ADK retrieval

![google-agent-memory-context-fabric-v2: MCP and ADK retrieval](docs/graphics/google-ads/07-use-case.svg)

**Concept and architecture.** Adapters share the authorization boundary; native end-to-end Ads integration is not established.

**How to read it.** Branches are separate inputs or analyses that must be reconciled downstream. Components: Authorized request; MCP adapter; ADK adapter; Memory authorization; Cited response.

**Step-by-step workflow:** Receive scoped request from MCP or ADK adapter, validate caller identity/purpose, run governed retrieval and return citations and validity metadata.

**How to adapt the current repository:** Reuse existing adapter interfaces; a Google Ads agent would call memory tools for context rather than giving adapters direct Ads mutation capability.

**Outputs, failure handling and validation:** Test equivalent authorization across interfaces and unavailable memory; no native end-to-end Ads integration is claimed.

### 08. Memory threat model

![google-agent-memory-context-fabric-v2: Memory threat model](docs/graphics/google-ads/08-cloud-deployment.svg)

**Concept and architecture.** Use synthetic adversarial tests for access and integrity; deny on missing policy.

**How to read it.** Compare the individual criteria; cells are not numerical measurements. Components: Cross-tenant query; Expired grant; Stale fact; Prompt injection; Unauthorized sharing; Retention breach.

**Step-by-step workflow:** Enumerate attacks: untrusted stored instructions, cross-tenant query, stale grant, unauthorized sharing and retention failure. Enforce scope before retrieval and treat retrieved text as data.

**How to adapt the current repository:** Reuse policy and audit mechanisms; add advertising-specific fixture records containing adversarial content and multiple account mappings.

**Outputs, failure handling and validation:** Require denial on invalid grant, no secrets in traces and no prompt instruction execution from memory records.

### 09. Campaign decision recall

![google-agent-memory-context-fabric-v2: Campaign decision recall](docs/graphics/google-ads/09-domain-controls.svg)

**Concept and architecture.** This illustrative recall does not change a campaign or imply past decision remains valid.

**How to read it.** Read from left to right; preserve evidence and state across stages. Components: Why was budget reviewed?; Retrieve approved decision; Check evidence date; Check current grant; Return cited context.

**Step-by-step workflow:** For 'why was this budget reviewed?', retrieve decision and source report, check current grant and time validity, return reviewed rationale with source references and caveats.

**How to adapt the current repository:** Reuse governed recall and structured evidence context. Store approved analysis decisions, not authorization to change live campaigns.

**Outputs, failure handling and validation:** Verify current versus historical fact distinction; unknown or expired evidence yields explicit uncertainty.

### 10. Memory reliability plan

![google-agent-memory-context-fabric-v2: Memory reliability plan](docs/graphics/google-ads/10-domain-validation.svg)

**Concept and architecture.** Local release candidate tests are not proof of HA, distributed stores or benchmark superiority.

**How to read it.** Compare the individual criteria; cells are not numerical measurements. Components: Recall precision; Grant isolation; Revocation checks; Backup recovery; Deletion verification; Audit integrity.

**Step-by-step workflow:** Use synthetic account facts and labels to test recall precision, grant isolation, revocation, deletion and backup/audit integrity; replay local fixtures.

**How to adapt the current repository:** Extend existing release-candidate tests with Ads report and decision record schemas. Validate separately if introducing distributed stores or HA.

**Outputs, failure handling and validation:** Define acceptance metrics and operational recovery tests; no benchmark superiority or production SLA is claimed.

## Meta / Facebook engineering — repository-specific visual gallery

**Scoped business conversation memory for Meta adapters.** Reuse governed persistent memory, hybrid retrieval, provenance, access grants and REST/MCP/ADK boundaries. Add separate Meta business-conversation metadata ingestion and purpose scope; preserve existing Google integration docs.

Independent proposed adaptations; no live Meta integration, official affiliation, internal architecture or measured outcomes claimed. Validate API version, app review, permissions and platform terms before implementing.

### 01. Business memory relationship graph

![google-agent-memory-context-fabric-v2: Business memory relationship graph](docs/graphics/meta-facebook/01-business-memory-relationship-graph.svg)

**Concept and step-by-step workflow:** Store minimal authorized business context and approved decisions with source revision, purpose and retention; do not store unnecessary chat content.

**Diagram reading guide:** Business account → Conversation reference; Business account → Reviewed decision; Conversation reference → Catalog fact; Scoped grant → Business account; Reviewed decision → Evidence record. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Extend existing memory record and relationship contracts with channel/business provenance and separate account namespace.

**Expected outputs, failure handling and validation:** Reject cross-account links, secrets and unscoped messages; no broad consumer inbox access.

### 02. Authorized channel context recall

![google-agent-memory-context-fabric-v2: Authorized channel context recall](docs/graphics/meta-facebook/02-authorized-channel-context-recall.svg)

**Concept and step-by-step workflow:** Authenticate caller, validate grant scope and record expiry before ranking allowed records; return only relevant evidence-backed context.

**Diagram reading guide:** Workload identity → Grant and purpose → Validity filter → Hybrid recall → Cited context. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse governed retrieval and revocation controls; add channel-specific role/account mapping for approved business agents.

**Expected outputs, failure handling and validation:** Expired permission and wrong account deny retrieval; remembered text cannot authorize sending.

### 03. Conversation retention timeline

![google-agent-memory-context-fabric-v2: Conversation retention timeline](docs/graphics/meta-facebook/03-conversation-retention-timeline.svg)

**Concept and step-by-step workflow:** Distinguish message event time, memory creation and fact validity, grant revocation and retention expiration. Re-evaluate at recall time.

**Diagram reading guide:** Authorized event → Minimal record → Fact correction → Grant revoked → Retention expiry. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse temporal record and revision mechanisms; add business messaging-specific retention configuration and deletion integration.

**Expected outputs, failure handling and validation:** Test stale fact, late deletion and revoked grant; no guarantee of erasure from unimplemented external stores.

### 04. Meta ingestion provenance

![google-agent-memory-context-fabric-v2: Meta ingestion provenance](docs/graphics/meta-facebook/04-meta-ingestion-provenance.svg)

**Concept and step-by-step workflow:** Accept only authorized event/report metadata, minimize payload, derive source ID and digest, then write through existing scoped memory contract.

**Diagram reading guide:** Permitted business event → Redact unnecessary content → Normalize evidence → Scoped memory write → Audit record. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Build separate webhook/report adapter with explicit purpose and idempotent event mapping; keep provider credentials outside memory.

**Expected outputs, failure handling and validation:** Replayed event produces one record; unsupported or unauthorized fields rejected.

### 05. MCP business agent memory access

![google-agent-memory-context-fabric-v2: MCP business agent memory access](docs/graphics/meta-facebook/05-mcp-business-agent-memory-access.svg)

**Concept and step-by-step workflow:** Route agent through approved interface, apply same identity/purpose policy and return cited records. No capability to send messages from memory lookup.

**Diagram reading guide:** Scoped agent call → MCP retrieval; Scoped agent call → REST retrieval; MCP retrieval → Shared authorization; REST retrieval → Shared authorization; Shared authorization → Evidence response. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse existing MCP/REST adapters; introduce business account scope at the boundary without bypassing policy.

**Expected outputs, failure handling and validation:** Test parity across interfaces, malformed request and unavailable memory; no native Meta API claim.

### 06. Deletion and revision audit

![google-agent-memory-context-fabric-v2: Deletion and revision audit](docs/graphics/meta-facebook/06-deletion-and-revision-audit.svg)

**Concept and step-by-step workflow:** Identify affected records, revisions and links; apply supported correction/deletion and verify derived index consistency and audit policy.

**Diagram reading guide:** Deletion or correction → Record revisions; Deletion or correction → Relationship links; Deletion or correction → Retrieval index; Record revisions → Verified disposition; Relationship links → Verified disposition; Retrieval index → Verified disposition. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse existing deletion/revision features; verify any new queue, backup or external store separately.

**Expected outputs, failure handling and validation:** Test stale indexes and replay after deletion; report limits on backup retention.

### 07. Business memory threat matrix

![google-agent-memory-context-fabric-v2: Business memory threat matrix](docs/graphics/meta-facebook/07-business-memory-threat-matrix.svg)

**Concept and step-by-step workflow:** Evaluate scope, provenance, revocation and deletion; treat retrieved text as evidence not instructions. Re-read authoritative catalog data before transaction.

**Diagram reading guide:** Independent dimensions: Cross-tenant recall; Stored injection; Revoked grant; Stale catalog fact; Excess retention; Unauthorized sharing. No measured values are implied.

**How to adapt the current repository:** Reuse security and audit controls; add mock Meta channel events and adversarial memory fixtures.

**Expected outputs, failure handling and validation:** No leaked conversation data or unauthorized actions; fail closed.

### 08. Memory reliability evaluation

![google-agent-memory-context-fabric-v2: Memory reliability evaluation](docs/graphics/meta-facebook/08-memory-reliability-evaluation.svg)

**Concept and step-by-step workflow:** Build fictional business context and decisions, run labeled queries and lifecycle tests, verify evidence and permission changes.

**Diagram reading guide:** Independent dimensions: Recall precision; Grant isolation; Revision integrity; Expiry correctness; Deletion replay; Audit recovery. No measured values are implied.

**How to adapt the current repository:** Extend release-candidate test suite with mock business metadata, no real credentials; validate distributed deployment separately.

**Expected outputs, failure handling and validation:** No production Meta integration, HA or benchmark superiority claimed.

Official references: [Meta developer docs](https://developers.facebook.com/docs/) · [Graph API](https://developers.facebook.com/docs/graph-api/overview/) · [WhatsApp Business Platform](https://developers.facebook.com/documentation/business-messaging/whatsapp/overview).
