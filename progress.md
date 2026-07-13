# AI-200 Study Progress

Last updated: _never_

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
- [ ] Semantic caching — when/why to cache LLM responses
- [ ] Redis vs Cosmos vs PostgreSQL — decision table

---

## Domain 3 — Connect & Consume Azure Services (20–25%)

### 3.1 Azure Service Bus
- [ ] Queues vs Topics/Subscriptions
- [ ] Dead-letter queue, message lock, sessions, prefetch
- [ ] SDK pattern (Python)

### 3.2 Azure Event Grid
- [ ] Event source → topic → subscription → handler model
- [ ] Filters, retry policy, dead-letter destination
- [ ] Event Grid vs Service Bus — when to use which

### 3.3 Azure Functions
- [ ] Triggers and bindings — HTTP, Timer, Service Bus, Cosmos DB, Blob
- [ ] Hosting plans — Consumption vs Flex vs Premium vs Dedicated
- [ ] Configuration — local.settings.json, App Settings, Key Vault refs

---

## Domain 4 — Secure, Monitor, Troubleshoot (20–25%)

### 4.1 Azure Key Vault
- [ ] Secrets, keys, certificates — what goes where
- [ ] RBAC roles — Secrets Officer vs Secrets User
- [ ] Secret rotation pattern with Event Grid
- [ ] Key Vault references in App Service / Functions

### 4.2 Azure App Configuration
- [ ] Feature flags — FeatureManager SDK
- [ ] Labels — environment segmentation
- [ ] Key Vault references from App Config
- [ ] Snapshots

### 4.3 OpenTelemetry
- [ ] Traces, metrics, logs — the three pillars
- [ ] Instrumenting AI workloads — LLM calls, vector search, cache hits
- [ ] Exporting to Azure Monitor / Application Insights

### 4.4 KQL
- [ ] Core syntax — filter, summarize, join, project
- [ ] Key tables — requests, traces, exceptions, customMetrics
- [ ] Writing AI-specific queries (token usage, latency)

---

## Key Patterns

- [ ] RAG (Retrieval-Augmented Generation) — end-to-end flow
- [ ] Event-Driven AI Pipeline — Function → change feed → embedding → store → notify
- [ ] Secure-by-Default — managed identity, RBAC, Key Vault refs

---

## Session Log

| Date | Topics Covered | Notes |
|------|---------------|-------|

---

## To Revisit

_Topics that came up but need more practice — added during sessions._


