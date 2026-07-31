# Coverage Notes — AI-200 Question Bank

Snapshot of what the `questions/` set currently covers and, more importantly, **what
it does not**. This is the roadmap for a future top-up pass. Gaps below were derived
by cross-referencing every subtopic in `skills.md` against the tags actually written
across the 94 files / 128 questions.

**Current totals:** 128 questions · 111 MultipleChoice · 17 OrderingTask
· difficulty 20 easy / 58 medium / 16 hard
· by domain (files): D1 = 21, D2 = 32, D3 = 19, D4 = 15, cross-cutting = 7.

Domain 2 is the deepest, matching its 25–30% exam weight. Domain 4 is the thinnest
relative to its 20–25% weight and is the best target for the next pass.

---

## Legend
- **Untouched** — no dedicated question found for this `skills.md` subtopic.
- **Thin** — represented, but by only 1–2 questions (tag count in parentheses).

---

## Domain 1 — Containerized Solutions

**Untouched**
- AKS **namespaces** for isolation, and **resource limits vs requests** as an explicit topic (OOMKilled is covered, the quota mechanics are not).
- AKS **end-to-end connectivity troubleshooting** (Service → Pod → Container path).
- Container Apps **custom domains** and fine-grained **traffic-weight / A-B split** mechanics (revisions exist as a question; percentage-split configuration does not).
- Container Apps **cron/scheduled KEDA scaler** (only queue-depth / HTTP scalers touched).

**Thin**
- **Dapr** (`dapr`, 1) — only building-blocks recall; no service-invocation or pub/sub scenario.
- **KEDA** (`keda`, 2) — scale-to-zero covered; broader scaler catalogue is light.
- **App Service** (4 questions total) — deployment slots + KV refs covered; slot swap warm-up / staging-config stickiness untouched.

---

## Domain 2 — AI Data Management *(strongest area)*

**Untouched**
- Cosmos SDK object model naming (`CosmosClient` → `DatabaseProxy` → `ContainerProxy`) as an explicit question.
- pgvector **IVFFlat `lists` tuning** and the **`ANALYZE` requirement** after index build (IVFFlat vs HNSW choice is covered; the tuning knobs are not).
- Redis **sorted sets / lists-as-queues** data-structure use cases (hashes are covered).

**Thin**
- **Request Units** (`request-units`, 2) — could carry more RU-estimation / indexing-cost scenarios given exam weight.

*Otherwise well covered:* partition keys, consistency levels, vector search / `VectorDistance()`, change feed, pgvector distance operators, HNSW/IVFFlat, hybrid `ts_rank`, Redis eviction + semantic caching, and the three-way vector-store decision.

---

## Domain 3 — Connect & Consume

**Untouched**
- Service Bus **message TTL** and **duplicate detection**.
- Event Grid **advanced JSON-path filters** (basic type/subject filters are covered).
- Functions **input/output binding** to Blob/Queue as a dedicated question (Cosmos change-feed binding is covered; the general binding pattern is light).

**Thin**
- **Sessions** (`sessions`, 1) — ordered-processing scenario appears once.
- **Dead-letter queue** (`dead-letter-queue`, 2) — could use a deeper poison-message triage scenario.
- **Hosting plans** (`hosting-plans`, 2) — Consumption/Flex/Premium/Dedicated cold-start tradeoff is only lightly exercised.

---

## Domain 4 — Secure, Monitor, Troubleshoot *(thinnest vs. weight — prioritize)*

**Untouched**
- App Configuration **snapshots** (point-in-time / rollback) and **label filters** as dedicated questions (mentioned inside one file only).
- Key Vault **certificates** and **keys** (cryptographic) — the set skews heavily to *secrets*.
- OpenTelemetry **metrics vs logs pillars** in isolation (traces/spans dominate).
- KQL **`AzureDiagnostics`** and **`ContainerAppConsoleLogs_CL`** table-specific queries; **`bin()` time-bucketing** as its own item.

**Thin**
- **Secret rotation** (`secret-rotation`, 1) — single question for a high-value exam topic; add the create-new → update-services → disable-old flow variations.
- **Feature flags** (`feature-flags`, 1) — one `FeatureManager` question only.
- **Distributed tracing** (`distributed-tracing`, 4) — adequate but could add an end-to-end AI-pipeline span scenario.

---

## Cross-cutting

**Thin**
- **Secure-by-default** (`x-secure`, 1 file) — managed-identity + RBAC-across-services pattern deserves more coverage (only one file), especially per-service role names (AcrPull, Cosmos DB Data Contributor, Service Bus Data Sender/Receiver).

**Untouched**
- A blended **cost-optimization** scenario spanning domains (RU tuning + hosting plan + cache hit-rate together).
- **Azure OpenAI** model selection / deployment as a first-class topic (used only as supporting context in RAG questions).

---

## Suggested next-pass priorities (highest value first)
1. **Domain 4 depth** — Key Vault keys/certs, App Config snapshots/labels, secret-rotation variants, KQL table-specific queries.
2. **Cross-cutting secure-by-default** — per-service RBAC role names.
3. **Domain 1** — AKS namespaces / connectivity troubleshooting, Dapr, Container Apps traffic weights.
4. **Domain 2 tuning knobs** — IVFFlat `lists`/`ANALYZE`, more RU-estimation.
5. **Domain 3** — message TTL, advanced Event Grid filters, richer hosting-plan tradeoffs.
