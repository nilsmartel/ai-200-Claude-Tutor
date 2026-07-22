# AI-200 Study Progress

Last updated: 2026-07-20

---

## Confidence Legend

- `[ ]` Not started
- `[~]` Introduced — need more practice
- `[x]` Confident — could explain it to someone else

---

## Domain 1 — Containerized Solutions (20–25%)

### 1.1 Container Hosting
- [x] Azure Container Registry (ACR) — build, tag, geo-replicate
- [~] App Service (containerized) — deploy from ACR, deployment slots
- [x] ACR Tasks — automated image builds

### 1.2 Container Orchestration
- [~] Azure Container Apps — revisions, KEDA, ingress, Dapr — Dapr sidecar building-blocks now [x], ingress still untested
- [x] Azure Kubernetes Service (AKS) — manifests, node pools, troubleshooting
- [x] AKS vs Container Apps — when to use which

---

## Domain 2 — AI Data Management (25–30%) ★ Priority

### 2.1 Azure Cosmos DB NoSQL
- [~] SDK basics — CosmosClient, queries, partition keys
- [~] Request Units (RUs) — cost model, indexing policies
- [~] Consistency levels — Eventual through Strong; when to use each
- [~] Vector search — VectorDistance(), indexing policy, RAG retrieval
- [x] Change feed — processor pattern, lease container, scaling

### 2.2 PostgreSQL + pgvector
- [~] Connecting — psycopg2/asyncpg, connection pooling
- [~] Schema design — vector(N) column, metadata columns
- [x] Indexing — IVFFlat vs HNSW, when to use each
- [x] RAG with metadata filtering — filter-first query pattern
- [x] Distance operators — `<=>`, `<#>`, `<->`

### 2.3 Azure Managed Redis
- [~] Core ops — SET/GET, TTL, eviction policies
- [x] Data structures — strings, hashes, lists, sorted sets
- [~] Vector indexing — FLAT vs HNSW, FT.CREATE
- [x] Semantic caching — when/why to cache LLM responses
- [x] Redis vs Cosmos vs PostgreSQL — decision table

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
| 2026-07-22 | Dapr sidecar model retrieval: HTTP (localhost:3500) + gRPC (localhost:50001) transport, sidecar-as-second-container in the same Container Apps replica, building-block APIs (state, pub/sub, service invocation) as a fixed generic interface with the concrete backend swapped via component YAML, app-id-based service invocation vs hardcoded URLs. | Quick standalone follow-up session closing the 07-21 Dapr gap. User correctly retrieved the core insight unprompted (component YAML is the *only* thing that changes between local-Redis-dev and Cosmos-backed-prod, app code never touches the Cosmos/Redis SDK) — genuine new-context retrieval, not just recall. Dapr building blocks now [x]. Remaining Domain 1 gaps: Container Apps ingress (internal/external), App Service deployment slots retrieval. |
| 2026-07-07 | RAG end-to-end flow, embeddings as semantic vectors, similarity search, vector DB structure (text + vector + metadata), semantic caching, Event Grid vs Service Bus, event-driven AI pipeline (Blob → Event Grid → ASB → Function → Cosmos DB) | AWS/GCP exp, comfortable with AI terminology. Event Grid clicked. Next: Azure Functions triggers & bindings. |
| 2026-07-08 | Azure Functions triggers & bindings (all major trigger types, input/output bindings, when to use SDK instead), hosting plans (Consumption vs Premium vs Dedicated, cold start tradeoff), Cosmos DB change feed trigger in AI pipelines | Good intuition on cold starts and plan selection. Connected change feed → trigger → embedding pipeline independently. Next: Functions configuration (local.settings.json, Key Vault refs). |
| 2026-07-13 | Functions configuration (local.settings.json vs App Settings vs Key Vault refs), managed identity concept, Key Vault Secrets User RBAC role, troubleshooting unresolved Key Vault references, Cosmos DB direct auth via `DefaultAzureCredential()`, control-plane (IAM/Contributor) vs Cosmos DB data-plane RBAC distinction, Key Vault secrets vs keys vs certificates, secret rotation pattern (Event Grid `SecretNearExpiry` → rotation Function → new secret version → cutover), Secrets Officer vs Secrets User, App Configuration (centralization, labels, bootstrapping problem, Key Vault reference chaining, feature flags + filters, poll/sentinel-key refresh design), Snapshots, OpenTelemetry (traces/metrics/logs three pillars, span instrumentation for RAG pipelines, percentile vs average latency, App Insights export, App Insights connection string sensitivity + AAD ingestion auth), full debugging roleplay (p95 spike → trace span isolation → completion_tokens root cause → `max_tokens` mitigation), KQL (SQL/bash-pipeline mapping, `where`/`project`/`summarize`/`bin`/`ago`, `join` syntax + left/right column-collision gotcha) | **Domain 4 fully closed out** — Key Vault, App Configuration, OpenTelemetry, and KQL all marked confident in one extended sitting. Leaned hard on transferable background (SQL → KQL, general feature-flag experience) to move fast once a baseline existed; needed direct explanation only for pure-syntax/vocab items (KQL `join` syntax, "managed identity" term) rather than concepts. Reasoning highlights: derived percentile-vs-average distinction unprompted, and solved the full RAG-latency debugging chain (metrics → traces → span attributes → root cause → fix) independently. Confirmed 5→6→7/10 pacing progression felt right throughout. Next: Domain 1 (Containerized Solutions) is fully untouched — ACR, Container Apps/KEDA, AKS — or return to Domain 2 gaps (Cosmos DB SDK/RUs/consistency levels, pgvector indexing, Redis vector indexing), which is still the heaviest-weighted domain and mostly open. |
| 2026-07-21 | Domain 1 kickoff: Redis syntax retrieval drill (TTL/EXPIRE/SET EX correctly self-corrected; FT.CREATE constructed with guided hints on PREFIX count + VECTOR arg-count token; FT.SEARCH skipped by user request — Redis syntax deemed "crazy bad", concepts already solid). Then full Domain 1: KEDA vs HPA (derived HPA's CPU/memory-only + can't-scale-to-zero limits independently), Container Apps architecture (fully Microsoft-managed K8s, not built on user's own AKS — direct explanation), revisions/weighted traffic-splitting vs raw-K8s replica-ratio canary (identified traffic-drift-during-autoscale failure mode independently), ACR tagging (`:latest` mutability problem, git-SHA tagging) and ACR Tasks (independently explained the layered-base-image CVE propagation scenario), AKS system vs user node pools (reasoned out the CoreDNS-eviction/cluster-wide-cascade risk from taints/tolerations background), spot node pools (correct fit + anti-pattern), Dapr building blocks and App Service deployment slots (taught, not yet retrieved), closing 3-workload decision scenario (Container Apps for scale-to-zero public API, AKS for custom-operator vector service, and strong independent TCO reasoning for Container Apps Jobs over AKS+spot on the batch job). | **Domain 1 now largely closed in a single session** — user is CKAD-certified with years of Docker/K8s experience, so all general container/K8s fundamentals were explicitly skipped per [[user_background]]; session focused purely on the Azure-specific abstraction layer (ACR, Container Apps-on-managed-K8s, AKS node-pool specifics) and moved noticeably faster than Domains 2/4. Reasoning highlights: derived the HPA scale-to-zero limitation from first principles, connected node-pool taints to CKAD taint/toleration knowledge unprompted, and produced the strongest independent architectural reasoning of any session so far on the closing TCO scenario. Two small gaps remain (Dapr, App Service deployment slots — both taught but not retrieved) plus Container Apps ingress (internal/external) never directly tested. Next: quick retrieval pass on Dapr/App Service slots, then Domain 3 (Service Bus SDK pattern, Event Grid filters/retry policy — the domain's only remaining [~] items) or Redis eviction policies (`maxmemory-policy`, last Domain 2 gap). |
| 2026-07-20 | Azure Managed Redis: refined "key-value store" baseline (values are typed data structures, not blobs; RediSearch module adds secondary index + vector search — the reason Redis is on an AI cert). Hash type (flat field→value map = one table row, NOT nested JSON; RedisJSON module exists for true nesting). Sorted set (string members + float64 scores, permanent score-ordering, lex tiebreak, ZADD/ZREVRANGE/ZRANGEBYSCORE). Matched structures to jobs (string+TTL / hash / sorted set) correctly. Why a sorted set can't serve as a vector index (score is static; similarity is query-relational). Vector search via FT.CREATE (ON HASH PREFIX, VECTOR schema, TYPE/DIM/DISTANCE_METRIC) + FT.SEARCH KNN with pre-filter (`@tag=>[KNN]`) — same pre-filter pattern as Cosmos/pgvector. FLAT vs HNSW tradeoff (exact brute-force vs approximate graph) + why FLAT is a reasonable Redis default (in-RAM scan, small hot memory-bounded dataset). Semantic caching reframed AS vector search with a distance threshold (FLAT-indexed small cache). Redis vs Cosmos vs pgvector decision table via 3-scenario exercise. | **Domain 2 (heaviest, 25–30%) now essentially closed.** Reasoning highlights: independently identified that sorted-set scores are static while similarity is query-dependent (the exact reason ZSET ≠ vector index); connected Redis HNSW back to pgvector HNSW unprompted; reasoned out why FLAT brute-force is cheap in Redis (RAM + memory-bounded working set); nailed all three decision-table scenarios with correct load-bearing justifications (already-on-Postgres single-system argument for A, ephemeral-cache-as-a-feature for B, global multi-region writes for C). Self-corrected the "Cosmos can't filter metadata" overreach when pushed. Minor open: eviction policies (maxmemory-policy) not covered; FT.CREATE/FT.SEARCH exact syntax introduced but not retrieved — hence Core ops and Vector indexing left at [~]. Next: Domain 1 (Containers) is the last fully-untouched domain — ACR, Container Apps/KEDA, AKS. |
| 2026-07-16 | Cosmos DB: partition key clarification (comparable within a partition ≠ requirement for comparisons), RU cost model (point-read ≈1 RU/KB, write ≈5 RU/KB, driven by indexing overhead not a flat multiplier), consistency levels (Strong → Eventual spectrum, session-token scoping, quorum-read cost rationale), indexing policy (automatic/consistent indexing default, exclude paths to cut write RU cost), why vector fields are excluded from the normal index and given a dedicated vector index, pre-filtering vs post-filtering for metadata + vector queries, change feed (ordered per-partition-range log, deletes excluded by default → soft-delete pattern) and lease container mechanics (decentralized lease claiming, load-balancing/lease-stealing across instances, TTL-based lease expiry vs graceful release, continuous/unbounded nature of the work). pgvector: `CREATE TABLE` syntax with `vector(N)` column (corrected column-name/type order, TEXT vs CHAR/VARCHAR), IVFFlat (k-means clustering, `probes`, needs representative data to train well) vs HNSW (multi-layer graph, incremental build, better fit for steadily-growing tables), distance operators `<->`/`<#>`/`<=>` and the inner-product sign gotcha, full RAG query with `WHERE` + `ORDER BY ... LIMIT` (fixed `AND ORDER BY` clause-ordering mistake and single- vs double-quote string literal mistake), and why an unindexed metadata filter column bottlenecks the query even with a well-tuned vector index. | **All of Cosmos DB's 2.1 items and all of pgvector's 2.2 items now closed or nearly so** — big dent in Domain 2, the heaviest-weighted section. Only real gaps left: Cosmos RU/vector-search need one more scenario pass each before marking confident, and pgvector "Connecting" (psycopg2/asyncpg pooling specifics) was never directly tested. Reasoning highlights: derived pre-filtering vs post-filtering tradeoff independently, correctly reasoned through IVFFlat vs HNSW selection for a streaming-insert scenario, and explained the lease-vs-mutex fault-tolerance distinction in his own words unprompted. Syntax slips (SQL column order, quote types, clause ordering) were the main friction points — conceptual reasoning was consistently solid. Next: Azure Managed Redis (last open piece of Domain 2 — vector indexing FLAT vs HNSW, FT.CREATE, and the Redis vs Cosmos vs PostgreSQL decision table) to fully close out Domain 2. |

---

## To Revisit

_Topics that came up but need more practice — added during sessions._

- Key Vault network firewall rules blocking a correctly-permissioned managed identity — mentioned as a bonus edge case (2026-07-10), not tested.
- Cosmos DB data-plane RBAC syntax (`az cosmosdb sql role assignment create`) — concept solid, exact CLI/role GUIDs not tested (2026-07-10).
- Cosmos DB RU cost model — got the indexing-driven write-cost story, but only did one scenario; worth another pass with a concrete numbers exercise (2026-07-16).
- Cosmos DB vector search — VectorDistance() query syntax itself was never actually written out, only discussed conceptually (2026-07-16).
- pgvector "Connecting" — psycopg2/asyncpg connection pooling specifics never directly tested this session, only general Postgres background assumed (2026-07-16).
- Redis eviction policies — `maxmemory-policy` (noeviction, allkeys-lru, volatile-ttl, etc.) and how they interact with TTL/caching; conceptually adjacent to caching but not covered (2026-07-20).
- Redis eviction policies (`maxmemory-policy`) — still not covered at all (2026-07-20, 2026-07-21).
- Redis `FT.SEARCH` KNN query syntax — skipped by user request (2026-07-21, "Redis syntax is crazy bad"); low priority to force, concepts are solid.
- KEDA scaling sources/scalers (queue depth, cron, HTTP, custom) — user explicitly requested a refresher on the range of event sources KEDA supports (2026-07-21); architecture ("what KEDA is / why it exists") clicked solidly, this is just the catalog of scalers.
- Dapr building blocks — **closed 2026-07-22**: retrieved correctly (component YAML swap = only thing that changes between local-Redis and Cosmos-backed environments, app code stays on the generic Dapr API).
- App Service (containerized) deployment slots / ACR webhook continuous deployment — taught via analogy to Container Apps revisions, never retrieved (2026-07-21).
- Container Apps ingress (internal vs external, custom domains) — mentioned in passing, never directly tested (2026-07-21).

