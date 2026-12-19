# Ala Bahri — Senior/Staff Backend, Distributed Systems & Agentic AI Engineer

I design and ship high-reliability backend infrastructure and production-safe AI agent systems—combining distributed systems primitives (Raft consensus, fencing tokens, atomic Lua rate limiters, transactional outboxes, tail-based trace sampling, PostgreSQL `FORCE ROW LEVEL SECURITY`) with deterministic evaluation, security gates, and observability around LLM workflows and Model Context Protocol (MCP) tooling.

- **Open-Source Contributor:** [`nodejs/undici#6408`](https://github.com/nodejs/undici/pull/6408) — `fix(websocket): stop delivering frames after failWebsocketConnection` (DCO-signed, `121/121` websocket tests passing).
- **Live Full-Stack Product:** [dipkop-wfc-platform.vercel.app](https://dipkop-wfc-platform.vercel.app/)

---

### Distributed Systems & Backend Infrastructure

| Project | Stack | Verified Highlights |
|---|---|---|
| [**distributed-rate-limiter-gateway**](https://github.com/alabahri/distributed-rate-limiter-gateway) | `Go 1.23` · `Zero External Deps` · `Redis 7 Lua` · `RESP2` | Clock-skew-immune GCRA / Token Bucket / Sliding Window gateway (`EVALSHA` + `NOSCRIPT` auto-reload, `redis:7-alpine` CI) with circuit-broken 64-shard fallback: **`104.4 ns/op` (`0 allocs/op`) GCRA**, **`109.5 ns/op` Token Bucket**, **`8.5 MB`** static binary. |
| [**raft-kv-lease-coordinator**](https://github.com/alabahri/raft-kv-lease-coordinator) | `Go 1.23` · `Zero External Deps` · `CRC32 WAL` · `SSE` | Raft quorum consensus core, torn-tail/bit-flip recoverable binary WAL (**`1,154 ns/op`**), split-brain network-partition chaos tests, and monotonic **fencing tokens** blocking zombie writes (**`162.8 ns/op` lease, `74.83 ns/op` fenced put, `0 allocs/op`**). |
| [**durable-webhook-orchestrator**](https://github.com/alabahri/durable-webhook-orchestrator) | `Go 1.23` · `pgx/v5` · `PostgreSQL 16 SKIP LOCKED` · `HMAC` | Transactional outbox (`FOR UPDATE SKIP LOCKED` CI-verified on `postgres:16-alpine`) & bounded worker pool (**`1,851 ns/op` outbox claim, `62.10 ns/op` 0-alloc token bucket**), `net/netip` SSRF guard, crash recovery (`40/40`), DLQ replay, and `/metrics`. |
| [**streaming-telemetry-collector**](https://github.com/alabahri/streaming-telemetry-collector) | `Go 1.23` · `OTLP` · `pgx/v5 CopyFrom` · `PG16 RLS` | OTLP/HTTP collector with bounded generic ring buffer (**`28.77 ns/op`, `0 allocs/op`**), atomic **tail-based trace sampler** (`296.5 ns/op`, 100% error/slow retention), metric cardinality guard (`__overflow__`), and `pgx.CopyFrom` + `FORCE RLS`. |
| [**cdc-outbox-event-mesh**](https://github.com/alabahri/cdc-outbox-event-mesh) | `TypeScript` · `Node 24` · `SQLite WAL` · `PG16 RLS` | Schema-validated CDC outbox mesh (`BACKWARD`/`FORWARD`/`FULL` checks), FNV-1a partition-ordered consumer groups, exactly-once inbox dedup, DLQ replay CLI/API (**`16,750 pub/sec`, `7,226 e2e/sec`**), and `postgres:16-alpine` CI RLS test. |
| [**usage-billing-metering-engine**](https://github.com/alabahri/usage-billing-metering-engine) | `TypeScript` · `Node 24` · `Double-Entry WAL` · `BigInt` | Fintech usage metering ledger (**`602.3 tx/sec`**) with integer micro-USD tier math, zero-sum double-entry journals, 20-way overdraft serialization, immutable reversals, and HMAC webhook verification. |

---

### Agentic AI Infrastructure & Production Evaluation

| Project | Stack | Verified Highlights |
|---|---|---|
| [**production-mcp-ops-server**](https://github.com/alabahri/production-mcp-ops-server) | `TypeScript` · `Node 24` · `MCP SDK` · `SQLite WAL` | Enterprise MCP gateway (**`617.8 ops/sec`**) with RBAC, two-phase HITL approvals bound to canonical arg hashes, read-only SQL/SSRF guards, PII redaction, Prometheus metrics, and HMAC hash-chained audit ledger. |
| [**llm-gateway-semantic-router**](https://github.com/alabahri/llm-gateway-semantic-router) | `Python 3.12` · `FastAPI` · `SSE` · `SQLite WAL` | OpenAI-compatible multi-provider proxy & semantic router (**`8,923.6 req/sec`, `0.093ms p50`, `79.5%` input cost savings vs always-frontier**), EWMA 3-state circuit breakers, SHA-256 canary splits, Luhn PII redaction, and micro-USD tenant budgets. |
| [**agentic-rag-eval-platform**](https://github.com/alabahri/agentic-rag-eval-platform) | `Python 3.12` · `FastAPI` · `pgvector HNSW + RLS` · `BM25` | Grounded hybrid RAG platform (**`53.8 q/sec`, `18.37ms p50`**) combining Okapi BM25 + 256d dense RRF, CI-verified `pgvector` HNSW + `FORCE ROW LEVEL SECURITY`, refusal guards, and 12-case eval gate (**`1.0000` Recall@5 / Precision / Faithfulness**). |
| [**agent-guardrails-eval-harness**](https://github.com/alabahri/agent-guardrails-eval-harness) | `Python 3.12` · `FastAPI` · `CLI` · `SARIF 2.1.0` | Automated 3-layer agent security red-team harness (**`54` cases: `42` adversarial + `12` benign; `TPR=1.0000`, `FPR=0.0000`, `F1=1.0000`**; **`77,478 checks/sec`, `0.031ms p50`** bundle) with Base64/Unicode decoding, SSRF checks, and GitHub SARIF 2.1.0 + JUnit CI gates. |
| [**multi-agent-workflow-runtime**](https://github.com/alabahri/multi-agent-workflow-runtime) | `TypeScript` · `Node 24` · `SQLite WAL` · `W3C Traces` | Durable DAG multi-agent runtime (**`37.9 runs/sec`, `189.4 steps/sec`**) with Kahn cycle detection, crash-safe step checkpointing (`resumeRun`), USD/token kill switches, 3-state circuit breakers, and DLQ routing. |

---

### Live Full-Stack Product & Production RevOps Automation

| Project | Stack | Highlights |
|---|---|---|
| [**dipkop-wfc-platform**](https://github.com/alabahri/dipkop-wfc-platform) ([Live Demo](https://dipkop-wfc-platform.vercel.app/)) | `Next.js 15` · `TypeScript` · `Supabase / PG` · `SSE` | Real-time architectural floor-plan availability system + zero-signup voucher-gated multi-model AI portal with backend spend caps, rate throttling, and automated session privacy purge. |
| [**n8n-ai-hiring-signal-outbound**](https://github.com/alabahri/n8n-ai-hiring-signal-outbound) | `n8n` · `Claude Sonnet` · `HubSpot` · `Lemlist` | 69-node hiring-signal outbound engine with prompt-injection isolation, deterministic 9-step sequence validation, collision guardrails, and 17 error-handled branches. |
| [**n8n-crm-lead-distribution-sla-engine**](https://github.com/alabahri/n8n-crm-lead-distribution-sla-engine) | `n8n` · `HubSpot API` · `Data Tables` · `Lemlist` | 5-workflow RevOps control plane enforcing stateless round-robin rotation, `>=5` backlog throttling, paginated `>200` deal briefs, and Day-8 / Day-15 SLA clawback. |
| [**n8n-slack-commission-approval-engine**](https://github.com/alabahri/n8n-slack-commission-approval-engine) | `n8n` · `Slack Webhooks` · `HubSpot CRM` | Interactive Slack approval engine running 6-month duplicate payout audits, signed webhook links, and CRM property-history idempotency locks. |
| [**n8n-async-phone-enrichment-spend-guard**](https://github.com/alabahri/n8n-async-phone-enrichment-spend-guard) | `n8n` · `Async APIs` · `HubSpot` · `Slack` | 23-node async waterfall enrichment pipeline with `20s -> 40s -> 60s` backoff polling, mobile-first ranking, and hard monthly spend ceilings. |
| [**n8n-inbound-budget-estimator-hubspot**](https://github.com/alabahri/n8n-inbound-budget-estimator-hubspot) | `n8n` · `HubSpot CRM` · `Slack` | Automated inbound qualification & budget estimation workflow with deterministic validation and CRM sync. |

---

### Engineering Standards

- **Zero Unverified Claims:** Every flagship ships with automated CI (`ci.yml`), reproducible benchmarks, multi-stage Dockerfiles, Architecture Decision Records (`docs/ADR-001-*.md`), and real `postgres:16-alpine` / `redis:7-alpine` service integration tests where databases or caches are involved.
- **Safety & Isolation First:** Strict `FORCE ROW LEVEL SECURITY` in PostgreSQL, monotonic fencing tokens against split-brain writers, deterministic SQL/SSRF/PII guardrails around LLMs, and SARIF 2.1.0 security gates.
- **Observable by Default:** Prometheus `/metrics`, W3C `traceparent` propagation, and structured JSON logs across every service.

---

### Core Technical Stack

![Go](https://img.shields.io/badge/Go_1.23-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript_5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js_24-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_7-DC382D?style=flat-square&logo=redis&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-111827?style=flat-square)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

---

**Available for Senior / Staff Backend, Distributed Systems, and Agentic AI Infrastructure roles.**
