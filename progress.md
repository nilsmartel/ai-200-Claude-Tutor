# AI-200 Study Progress

Last updated: 2026-07-31

---

## Confidence Legend

- `[ ]` Not started
- `[~]` Introduced — need more practice
- `[x]` Confident — could explain it to someone else

---

## Domain 1 — Containerized Solutions (20–25%)

### 1.1 Container Hosting
- [x] Azure Container Registry (ACR) — build, tag, geo-replicate
- [x] App Service (containerized) — deploy from ACR, deployment slots
- [x] ACR Tasks — automated image builds

### 1.2 Container Orchestration
- [x] Azure Container Apps — revisions, KEDA, ingress, Dapr
- [x] Azure Kubernetes Service (AKS) — manifests, node pools, troubleshooting
- [x] AKS vs Container Apps — when to use which

---

## Domain 2 — AI Data Management (25–30%) ★ Priority

### 2.1 Azure Cosmos DB NoSQL
- [x] SDK basics — CosmosClient, queries, partition keys (3 criteria: cardinality/even-distribution/query-alignment; hot partition + 20GB-per-logical-partition limit; synthetic & hierarchical keys for multi-tenant whales)
- [x] Request Units (RUs) — cost model, indexing policies, RU calc, 429/retry, manual vs autoscale vs scheduled scaling
- [x] Consistency levels — full 5-level spectrum (Strong / Bounded Staleness / Session / Consistent Prefix / Eventual), scenario mapping, Strong incompatible w/ multi-region writes, Session=default/RU-sweet-spot
- [x] Vector search — VectorDistance() (SELECT+ORDER BY, twice; no alias reuse), FROM c iterator, TOP N, pre-filter WHERE, metric in index policy not query
- [x] Change feed — processor pattern, lease container, scaling

### 2.2 PostgreSQL + pgvector
- [x] Connecting — connection = forked backend process + hard max_connections; serverless scale-out exhaustion; in-process pool can't coordinate across instances; built-in PgBouncer (port 6432, pgbouncer.enabled), transaction mode for serverless + its session-state caveat
- [~] Schema design — vector(N) column, metadata columns
- [x] Indexing — IVFFlat vs HNSW, when to use each
- [x] RAG with metadata filtering — filter-first query pattern
- [x] Distance operators — `<=>`, `<#>`, `<->`

### 2.3 Azure Managed Redis
- [x] Core ops — SET/GET, TTL, eviction policies (maxmemory-policy: allkeys/volatile × lru/lfu/random/ttl + noeviction; volatile-no-TTL≈noeviction gotcha; LFU protects hot set; volatile-* to shield no-expiry durable keys)
- [x] Data structures — strings, hashes, lists, sorted sets
- [~] Vector indexing — FLAT vs HNSW, FT.CREATE
- [x] Semantic caching — when/why to cache LLM responses
- [x] Redis vs Cosmos vs PostgreSQL — decision table

---

## Domain 3 — Connect & Consume Azure Services (20–25%)

### 3.1 Azure Service Bus
- [x] Queues vs Topics/Subscriptions
- [x] Dead-letter queue, message lock, sessions, prefetch
- [x] SDK pattern (Python)

### 3.2 Azure Event Grid
- [x] Event source → topic → subscription → handler model — taught directly (zero baseline), not yet independently retrieved
- [x] Filters, retry policy, dead-letter destination
- [x] Event Grid vs Service Bus — when to use which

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
| 2026-07-31 | **Domain 2 final cleanup — all four identified loose threads CLOSED.** (1) **Cosmos RU numbers exercise**: computed a real workload (point-read 1 RU/KB, write 5 RU/KB, query cost) to 750/1000 RU/s; 429 Too Many Requests + `x-ms-retry-after-ms` header + SDK auto-retry (default 9 attempts, respects server delay, then throws) as the under-provisioning signal; manual (flat, billed-in-full, steady load) vs autoscale (10%-of-max floor→can't-scale-to-zero, 1.5× premium, spiky/unknown load, sized max covers 20× spike) vs scheduled programmatic throughput bump (predictable-timing batch) — chose by workload *shape*; retry-storm/thundering-herd reasoning on sustained 20× overload derived independently. (2) **`VectorDistance()` syntax** (zero baseline → taught): `SELECT TOP N c.id, c.text, VectorDistance(c.embedding,@q) AS score FROM c WHERE c.category='docs' ORDER BY VectorDistance(...)` — FROM c iterator (never name container), TOP not LIMIT, ORDER BY not SORT BY, expression written **twice** (Cosmos won't reuse SELECT alias in ORDER BY), metric lives in vector index policy not query; pre-filter WHERE = same pattern as pgvector/Redis. (3) **pgvector connecting**: connection = forked backend process + hard `max_connections` (low on Burstable) vs Functions elastic horizontal scale-out → exhaustion (`too many clients already`); in-process `psycopg2.pool` can't coordinate across instances (200 instances × pool = worse); fix = built-in **PgBouncer** (port 6432, `pgbouncer.enabled`), **transaction mode** for serverless + its session-state caveat (SET/prepared-stmts/advisory-locks break; session mode doesn't). (4) **Redis eviction**: full `maxmemory-policy` catalog, allkeys vs volatile, LRU vs LFU (LFU protects hot set from scan), volatile-*-with-no-TTL≈noeviction trap, volatile-lfu to shield no-expiry durable keys on a shared instance. | **All 4 loose threads from the 07-30 "next" list closed.** Reasoning highlights: independently derived the retry-storm failure mode under sustained overload and correctly chose autoscale/scheduled-scaling by workload shape; nailed the Cosmos SQL query *structure* on first attempt despite claiming zero baseline (SQL instinct transferred cleanly); reasoned the in-process-pool-can't-coordinate-across-instances insight and both Redis decision scenarios (allkeys-lfu pure cache, volatile-lfu shared instance) unprompted and fast. Corrected: write-RU and query-count arithmetic slips (fixed on redo); the "autoscale caps at 10×" misconception (10× is floor-to-ceiling ratio, not an absolute cap — you size the max); zero prior pooling/connection-cost model (taught). Then **same session: Cosmos retrieval pass — both remaining `[~]` items promoted to `[x]`.** Partition keys: nailed query-alignment criterion immediately, was blank on failure modes → taught hot-partition + **20GB-per-logical-partition hard limit**, synthetic/composite + hierarchical partition keys for multi-tenant-with-whales; then correctly diagnosed a 4-value `category` key (low cardinality + skew + ~80GB storage ceiling) unprompted. Consistency: **scenario mapping 3/3 correct** (Session for chat state, Strong for ledger, Eventual for counter) but couldn't name the full spectrum → taught all 5 (Strong / Bounded Staleness / Session / Consistent Prefix / Eventual), Strong-incompatible-with-multi-region-writes, Session=default; retrieval-sealed Consistent Prefix (order-without-freshness, why-not-Eventual) correctly. **Board is now effectively 100% `[x]` except Redis FT.CREATE/FT.SEARCH syntax (user-deprioritized, concepts solid). Next: full interleaved mock-exam pass across all 4 domains under time pressure — the exam-hardening phase, a different skill from learning the material.** |
| 2026-07-30 | **Domain 3 fully closed.** Event Grid filters (basic `subjectBeginsWith`/`subjectEndsWith` are literal strings NOT globs → corrected the `*` wildcard misconception; AND'd both to match `incoming/` + `.pdf`; advanced filters reach into nested `data.*` like `contentType`, more robust than user-controlled filename), retry policy (exponential backoff to hourly-cap, `maxDeliveryAttempts` default 30 + `eventTimeToLive` default 24h as two independent kill switches), dead-letter destination (Storage **blob** container not a queue, ~5-min lag after give-up, needs write RBAC or silently fails → data loss), Event-Grid-is-push-so-events-drop-at-TTL vs Service-Bus-pull-buffer-for-a-2AM-batch-Function retrieval. Managed identity / RBAC recap (system- vs user-assigned, `DefaultAzureCredential`, role assignment = identity+role+scope, Officer-vs-User least privilege, control-plane-vs-data-plane — tied dead-letter failure to a missing `Storage Blob Data Contributor` data-plane assignment). **Service Bus Python SDK**: `ServiceBusClient` via managed identity, sender/receiver `with`-block AMQP lifecycle, PEEK_LOCK vs RECEIVE_AND_DELETE (at-least-once vs at-most-once), the four settlement calls (complete/abandon/dead_letter/defer), lock-expiry-mid-90s-LLM-call → `MessageLockLostError` on complete + duplicate redelivery → idempotency, `AutoLockRenewer` (liveness-based renewal, fast crash recovery vs static-long-lock hostage problem), session receiver (`NEXT_AVAILABLE_SESSION`, whole-session lock, `set_state`/`get_state`), closing debug roleplay (RECEIVE_AND_DELETE vanishing messages + settle-throws-ValueError + no-settlement-`continue` → 10 wasteful redeliveries then auto-DLQ at MaxDeliveryCount). | **All of Domain 3 now closed — only Domain 2's small loose threads remain in the entire exam.** Reasoning highlights: independently landed the push-vs-pull rationale for choosing Service Bus over Event Grid for the nightly Function, and connected the lock-expiry/duplicate-processing/idempotency chain straight back to the 07-28 prefetch reasoning unprompted; correctly diagnosed 2 of 3 in the closing SDK debug roleplay (RECEIVE_AND_DELETE vanishing + the auto-DLQ-via-MaxDeliveryCount end state), reasoned crash-recovery liveness for AutoLockRenewer cleanly. Misconceptions corrected: Event Grid subject filters are literal not globs; Event Grid events DO have a 24h TTL and ARE dropped (not held forever); `AutoLockRenewer` renews the lock (doesn't abort long jobs); settling in RECEIVE_AND_DELETE mode throws. Vocab-level slips only (`MessageLockLostError` name, didn't know settle-throws-in-RAD) — conceptual reasoning strong and fast throughout. **Next: Domain 2 cleanup — the last work anywhere on the board: Cosmos RU numbers exercise, `VectorDistance()` query syntax written out, pgvector connection pooling, Redis eviction policies (`maxmemory-policy`). Finishing these completes the whole exam.** |
| 2026-07-28 | **Domain 1 closed out**: App Service deployment slots (staging slot + traffic-routing % as the mechanism, warm-up/auto-swap-with-health-check to avoid routing to a cold container), Container Apps ingress (external vs internal, private-IP/DNS-scoped-to-environment vs publicly resolvable, external is a superset of internal reachability). **Domain 3 — Service Bus core model**: DLQ's three triggers (explicit app code, exceeding MaxDeliveryCount via repeated lock-timeout/abandon, TTL expiration), Queues (single consumer group) vs Topics+Subscriptions (topic is publish-only, each subscription is an independently-filterable queue-like fan-out target; SQL/correlation filters), Sessions (SessionId-scoped strict ordering + exclusive per-session lock, parallel across different sessions, guarantee lost if SessionId omitted/inconsistent), Prefetch (throughput vs lock-expiration-before-processing risk, redelivery to a second worker + lock-lost exception on the original worker + duplicate-processing/idempotency risk on slow work like LLM calls), pub/sub vs push/pull as orthogonal axes (Service Bus = pub/sub + pull, Event Grid = pub/sub + push), Event Grid vs Service Bus decision framework and why the Blob→EventGrid→ServiceBus→Function pipeline uses both (event-driven trigger + load-leveling buffer). Event Grid's own event/topic/subscription model was taught directly (zero real-world baseline — user's "Event Grid experience" turned out to actually be Service Bus). | **Domain 1 fully closed.** Big Domain 3 session — went from mostly-open to only two gaps left: SDK pattern (Python) and Event Grid filters/retry/DLQ destination. Reasoning highlights: derived load-leveling/backpressure rationale independently after one nudge, self-corrected the "topics = queues, just renamed" misconception into "subscription is a queue, topic is a fan-out publisher" unprompted, and generalized pub/sub-vs-push/pull into a clean two-axis model after a single guiding question. Needed light hints only on vocabulary (deployment slot traffic-routing name, MaxDeliveryCount) — conceptual reasoning was consistently strong and fast throughout, noticeably quicker pace than earlier domains. Next: Event Grid filters/retry policy/DLQ destination, then Service Bus SDK pattern (Python) to fully close Domain 3 — after that only Domain 2's small loose threads (Cosmos RU numbers exercise, VectorDistance() syntax, pgvector connection pooling) remain anywhere in the whole exam. |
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
- Cosmos DB RU cost model — **closed 2026-07-31**: concrete numbers exercise (750/1000 RU/s), 429 + retry, manual/autoscale/scheduled scaling by workload shape.
- Cosmos DB vector search — **closed 2026-07-31**: full `VectorDistance()` query written out (SELECT+ORDER BY twice, FROM c, TOP N, pre-filter, metric-in-index-policy).
- pgvector "Connecting" — **closed 2026-07-31**: connection-cost model, serverless exhaustion, in-process pool limitation, built-in PgBouncer transaction mode + session-state caveat.
- Redis eviction policies (`maxmemory-policy`) — **closed 2026-07-31**: full catalog, allkeys/volatile × lru/lfu/random/ttl, volatile-no-TTL trap, volatile-lfu to protect durable keys.
- Redis `FT.SEARCH` KNN query syntax — skipped by user request (2026-07-21, "Redis syntax is crazy bad"); low priority to force, concepts are solid.
- KEDA scaling sources/scalers (queue depth, cron, HTTP, custom) — user explicitly requested a refresher on the range of event sources KEDA supports (2026-07-21); architecture ("what KEDA is / why it exists") clicked solidly, this is just the catalog of scalers.
- Dapr building blocks — **closed 2026-07-22**: retrieved correctly (component YAML swap = only thing that changes between local-Redis and Cosmos-backed environments, app code stays on the generic Dapr API).
- App Service deployment slots — **closed 2026-07-28**: retrieved correctly (staging slot + traffic-routing %, warm-up/auto-swap health check reasoning). ACR webhook continuous deployment specifically still untested.
- Container Apps ingress — **closed 2026-07-28**: retrieved correctly (external vs internal, private-IP/DNS scope). Custom domains specifically still untested.
- Event Grid filters, retry policy, dead-letter destination — **closed 2026-07-30**: literal-not-glob subject filters, advanced filters on `data.*`, retry backoff + two kill switches, blob DLQ destination + RBAC gotcha, push-drops-at-TTL retrieval. Advanced-filter *operator catalog* (StringIn/NumberGreaterThan/etc.) shown by example only, not drilled.
- Service Bus SDK pattern (Python) — **closed 2026-07-30**: full settlement model, both receive modes, lock lifecycle + `AutoLockRenewer`, session receiver, closing debug roleplay. Solid.

