# AI-200 Study Progress

Last updated: 2026-07-13

---

## Confidence Legend

- `[ ]` Not started
- `[~]` Introduced — need more practice
- `[x]` Confident — could explain it to someone else

---

## Domain 1 — Containerized Solutions (20–25%)

### 1.1 Container Hosting
- [ ] Azure Container Registry (ACR) — build, tag, geo-replicate
- [ ] App Service (containerized) — deploy from ACR, deployment slots
- [ ] ACR Tasks — automated image builds

### 1.2 Container Orchestration
- [ ] Azure Container Apps — revisions, KEDA, ingress, Dapr
- [ ] Azure Kubernetes Service (AKS) — manifests, node pools, troubleshooting
- [ ] AKS vs Container Apps — when to use which

---

## Domain 2 — AI Data Management (25–30%) ★ Priority

### 2.1 Azure Cosmos DB NoSQL
- [ ] SDK basics — CosmosClient, queries, partition keys
- [ ] Request Units (RUs) — cost model, indexing policies
- [ ] Consistency levels — Eventual through Strong; when to use each
- [ ] Vector search — VectorDistance(), indexing policy, RAG retrieval
- [ ] Change feed — processor pattern, lease container, scaling

### 2.2 PostgreSQL + pgvector
- [ ] Connecting — psycopg2/asyncpg, connection pooling
- [ ] Schema design — vector(N) column, metadata columns
- [ ] Indexing — IVFFlat vs HNSW, when to use each
- [ ] RAG with metadata filtering — filter-first query pattern
- [ ] Distance operators — `<=>`, `<#>`, `<->`

### 2.3 Azure Managed Redis
- [ ] Core ops — SET/GET, TTL, eviction policies
- [ ] Data structures — strings, hashes, lists, sorted sets
- [ ] Vector indexing — FLAT vs HNSW, FT.CREATE
- [x] Semantic caching — when/why to cache LLM responses
- [~] Redis vs Cosmos vs PostgreSQL — decision table

---

## Domain 3 — Connect & Consume Azure Services (20–25%)

### 3.1 Azure Service Bus
- [~] Queues vs Topics/Subscriptions
- [~] Dead-letter queue, message lock, sessions, prefetch
- [ ] SDK pattern (Python)

### 3.2 Azure Event Grid
- [~] Event source → topic → subscription → handler model
- [ ] Filters, retry policy, dead-letter destination
- [~] Event Grid vs Service Bus — when to use which

### 3.3 Azure Functions
- [x] Triggers and bindings — HTTP, Timer, Service Bus, Cosmos DB, Blob
- [x] Hosting plans — Consumption vs Flex vs Premium vs Dedicated
- [x] Configuration — local.settings.json, App Settings, Key Vault refs

---

## Domain 4 — Secure, Monitor, Troubleshoot (20–25%)

### 4.1 Azure Key Vault
- [x] Secrets, keys, certificates — what goes where
- [x] RBAC roles — Secrets Officer vs Secrets User
- [x] Secret rotation pattern with Event Grid
- [x] Key Vault references in App Service / Functions

### 4.2 Azure App Configuration
- [x] Feature flags — FeatureManager SDK
- [x] Labels — environment segmentation
- [x] Key Vault references from App Config
- [x] Snapshots

### 4.3 OpenTelemetry
- [x] Traces, metrics, logs — the three pillars
- [x] Instrumenting AI workloads — LLM calls, vector search, cache hits
- [x] Exporting to Azure Monitor / Application Insights

### 4.4 KQL
- [x] Core syntax — filter, summarize, join, project
- [x] Key tables — requests, traces, exceptions, customMetrics
- [x] Writing AI-specific queries (token usage, latency)

---

## Key Patterns

- [x] RAG (Retrieval-Augmented Generation) — end-to-end flow
- [x] Event-Driven AI Pipeline — Function → change feed → embedding → store → notify
- [x] Secure-by-Default — managed identity, RBAC, Key Vault refs

---

## Session Log

| Date | Topics Covered | Notes |
|------|---------------|-------|
| 2026-07-07 | RAG end-to-end flow, embeddings as semantic vectors, similarity search, vector DB structure (text + vector + metadata), semantic caching, Event Grid vs Service Bus, event-driven AI pipeline (Blob → Event Grid → ASB → Function → Cosmos DB) | AWS/GCP exp, comfortable with AI terminology. Event Grid clicked. Next: Azure Functions triggers & bindings. |
| 2026-07-08 | Azure Functions triggers & bindings (all major trigger types, input/output bindings, when to use SDK instead), hosting plans (Consumption vs Premium vs Dedicated, cold start tradeoff), Cosmos DB change feed trigger in AI pipelines | Good intuition on cold starts and plan selection. Connected change feed → trigger → embedding pipeline independently. Next: Functions configuration (local.settings.json, Key Vault refs). |
| 2026-07-13 | Functions configuration (local.settings.json vs App Settings vs Key Vault refs), managed identity concept, Key Vault Secrets User RBAC role, troubleshooting unresolved Key Vault references, Cosmos DB direct auth via `DefaultAzureCredential()`, control-plane (IAM/Contributor) vs Cosmos DB data-plane RBAC distinction, Key Vault secrets vs keys vs certificates, secret rotation pattern (Event Grid `SecretNearExpiry` → rotation Function → new secret version → cutover), Secrets Officer vs Secrets User, App Configuration (centralization, labels, bootstrapping problem, Key Vault reference chaining, feature flags + filters, poll/sentinel-key refresh design), Snapshots, OpenTelemetry (traces/metrics/logs three pillars, span instrumentation for RAG pipelines, percentile vs average latency, App Insights export, App Insights connection string sensitivity + AAD ingestion auth), full debugging roleplay (p95 spike → trace span isolation → completion_tokens root cause → `max_tokens` mitigation), KQL (SQL/bash-pipeline mapping, `where`/`project`/`summarize`/`bin`/`ago`, `join` syntax + left/right column-collision gotcha) | **Domain 4 fully closed out** — Key Vault, App Configuration, OpenTelemetry, and KQL all marked confident in one extended sitting. Leaned hard on transferable background (SQL → KQL, general feature-flag experience) to move fast once a baseline existed; needed direct explanation only for pure-syntax/vocab items (KQL `join` syntax, "managed identity" term) rather than concepts. Reasoning highlights: derived percentile-vs-average distinction unprompted, and solved the full RAG-latency debugging chain (metrics → traces → span attributes → root cause → fix) independently. Confirmed 5→6→7/10 pacing progression felt right throughout. Next: Domain 1 (Containerized Solutions) is fully untouched — ACR, Container Apps/KEDA, AKS — or return to Domain 2 gaps (Cosmos DB SDK/RUs/consistency levels, pgvector indexing, Redis vector indexing), which is still the heaviest-weighted domain and mostly open. |

---

## To Revisit

_Topics that came up but need more practice — added during sessions._

- Key Vault network firewall rules blocking a correctly-permissioned managed identity — mentioned as a bonus edge case (2026-07-10), not tested.
- Cosmos DB data-plane RBAC syntax (`az cosmosdb sql role assignment create`) — concept solid, exact CLI/role GUIDs not tested (2026-07-10).

