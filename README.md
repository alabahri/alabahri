# Ala Bahri — Backend & Agentic AI Engineer

I architect high-reliability backend systems and production-safe AI agent infrastructure—combining distributed system primitives (idempotency, rate limits, transactional guardrails, observability) with deterministic verification around LLM workflows and Model Context Protocol (MCP) tooling.

---

### Featured Production Systems

| Project | Architecture & Stack | Production Engineering Highlights |
|---|---|---|
| [**production-mcp-ops-server**](https://github.com/alabahri/production-mcp-ops-server) | `TypeScript` · `Node 24` · `MCP SDK` · `SQLite WAL` · `Vitest` · `Docker` | Enterprise MCP gateway (`617.8 ops/sec`) featuring RBAC, two-phase HITL approvals bound to canonical arg hashes, SQL/SSRF guards, PII redaction, Prometheus metrics, and an HMAC hash-chained audit ledger. |
| [**agentic-rag-eval-platform**](https://github.com/alabahri/agentic-rag-eval-platform) | `Python 3.12` · `FastAPI` · `pgvector HNSW + RLS` · `BM25 + RRF` · `Docker` | Grounded hybrid RAG & CI-verified `pgvector` HNSW + `FORCE ROW LEVEL SECURITY` platform (`53.8 queries/sec`, `18.37ms p50`) combining Okapi BM25 + 256d dense RRF, tenant-isolated semantic caching, `insufficient_evidence` refusal guards, and a 12-case eval gate (`1.0000` Recall@5, Precision, Faithfulness). |
| [**durable-webhook-orchestrator**](https://github.com/alabahri/durable-webhook-orchestrator) | `Go 1.23` · `pgx/v5` · `PostgreSQL SKIP LOCKED` · `HMAC-SHA256` · `Docker` | Outbox (`FOR UPDATE SKIP LOCKED` verified in `postgres:16` CI) & bounded webhook worker pool (`1,851 ns/op` outbox claim, `62.10 ns/op` 0-alloc per-host token bucket) with crash recovery, 200-req E2E load tests, `net/netip` SSRF blocking, DLQ replay, and `/metrics`. |
| [**multi-agent-workflow-runtime**](https://github.com/alabahri/multi-agent-workflow-runtime) | `TypeScript` · `Node 24` · `SQLite WAL` · `W3C Traces` · `Vitest` | Durable DAG multi-agent runtime (`37.9 runs/sec`, `189.4 steps/sec`) with Kahn cycle checks, crash-safe step checkpointing (`resumeRun`), USD/token kill switches, 3-state circuit breakers, and DLQ routing. |
| [**usage-billing-metering-engine**](https://github.com/alabahri/usage-billing-metering-engine) | `TypeScript` · `Node 24` · `Double-Entry WAL` · `BigInt` · `Vitest` | Fintech usage metering ledger (`602.3 tx/sec`) with integer micro-USD tier math, zero-sum double-entry journals, 20-way overdraft serialization, immutable reversals, and HMAC webhook verification. |
| [**dipkop-wfc-platform**](https://github.com/alabahri/dipkop-wfc-platform) ([Live Demo](https://dipkop-wfc-platform.vercel.app/)) | `Next.js 15` · `TypeScript` · `PostgreSQL / Supabase` · `SSE` · `Docker` | Unified real-time architectural floor-plan availability system + zero-signup voucher-gated multi-model AI portal with backend spend caps, rate throttling, and automated session privacy purge. |
| [**n8n-ai-hiring-signal-outbound**](https://github.com/alabahri/n8n-ai-hiring-signal-outbound) | `n8n` · `Claude Sonnet` · `HubSpot CRM` · `Lemlist` | 69-node hiring-signal outbound engine with prompt-injection isolation, deterministic 9-step sequence JSON validation, active-client collision guardrails, and 17 error-handled branches. |
| [**n8n-crm-lead-distribution-sla-engine**](https://github.com/alabahri/n8n-crm-lead-distribution-sla-engine) | `n8n` · `HubSpot API` · `n8n Data Tables` · `Lemlist` | 5-workflow RevOps control plane enforcing stateless round-robin lead rotation, `>=5` backlog throttling, paginated `>200` deal briefs, and Day-8 / Day-15 SLA clawback & recycling. |
| [**n8n-slack-commission-approval-engine**](https://github.com/alabahri/n8n-slack-commission-approval-engine) | `n8n` · `Slack Webhooks` · `HubSpot CRM` | Two-way interactive Slack approval engine running 6-month duplicate payout audits, signed webhook links, and CRM property-history idempotency locks. |
| [**n8n-async-phone-enrichment-spend-guard**](https://github.com/alabahri/n8n-async-phone-enrichment-spend-guard) | `n8n` · `Async APIs` · `HubSpot` · `Slack` | 23-node async waterfall enrichment pipeline with `20s -> 40s -> 60s` exponential backoff polling, mobile-first ranking, and hard monthly spend ceilings. |

---

### Engineering Standards

- **Deterministic Guardrails Around AI:** Unverified LLM actions never mutate production state directly—enforcing strict Zod schemas, read-only SQL parsers, SSRF blockers, and two-phase human-in-the-loop approvals.
- **Idempotency & Fault Isolation:** Critical mutations bind execution to canonical request hashes (`idempotencyKey`), explicit retry/backoff queues, and non-destructive CRM merge strategies.
- **Observable by Default:** Every service ships with structured JSON logging, Prometheus-compatible metrics (`/metrics`), or execution-API health digests.
- **Verified Before Shipping:** Repositories include automated unit/integration test suites, reproducible throughput benchmarks, `Dockerfile` configurations, and GitHub Actions CI.

---

### Core Technical Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js_24-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go_1.23-00ADD8?style=flat-square&logo=go&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-111827?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

---

**Available for Senior Backend, Full-Stack AI, and Agentic Automation engineering roles.**
