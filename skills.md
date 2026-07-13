# AI-200 Skills Reference

Microsoft AI-200: Developing AI Cloud Solutions on Azure  
Official study guide: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-200

---

## Domain 1 — Develop Containerized Solutions on Azure (20–25%)

### 1.1 Implement Container Application Hosting

**Azure Container Registry (ACR)**
- Build, store, version, and manage container images
- ACR Tasks: automated image builds triggered by code commits or base image updates
- Image tagging strategies (semantic versioning, `:latest` pitfalls)
- Geo-replication for multi-region deployments
- Access via managed identity (avoid admin credentials in production)

**Azure App Service (containerized)**
- Deploy a container image from ACR to App Service
- Configure App Service to supply environment variables and secrets (via App Settings / Key Vault references)
- Continuous deployment: webhook from ACR triggers App Service to pull new image
- Deployment slots for blue/green and canary releases

### 1.2 Implement Container-Orchestrated Solutions

**Azure Container Apps**
- Environment: the shared boundary for related apps (shared networking, logging)
- Revisions: immutable snapshots; traffic splitting between revisions for A/B
- KEDA (Kubernetes Event-Driven Autoscaling): scale-to-zero based on event sources (Service Bus queue depth, HTTP traffic, cron, etc.)
- Ingress: internal-only vs external, custom domains, traffic weights
- Dapr integration for service invocation and pub/sub

**Azure Kubernetes Service (AKS)**
- Deploying applications using manifest files (Deployment, Service, Ingress YAML)
- Namespaces for isolation; resource limits and requests
- Node pools: system vs user, spot node pools for cost optimization
- Monitoring: Container Insights, `kubectl logs`, `kubectl describe`, `kubectl exec`
- Troubleshooting: CrashLoopBackOff, ImagePullBackOff, pod OOMKilled
- End-to-end connectivity: check Service → Pod → Container networking

**AKS vs Container Apps decision guide**

| Need | Use |
|------|-----|
| Full Kubernetes control, custom operators | AKS |
| Event-driven scale-to-zero, simpler ops | Container Apps |
| Managed infrastructure, PaaS experience | Container Apps |
| Multi-tenant isolation, complex networking | AKS |

---

## Domain 2 — Develop AI Solutions Using Azure Data Management Services (25–30%)

> This is the heaviest domain. Prioritize it.

### 2.1 Azure Cosmos DB for NoSQL

**Connecting and querying**
- SDK: `CosmosClient`, `DatabaseProxy`, `ContainerProxy`
- Query syntax: SQL-like (`SELECT c.id, c.embedding FROM c WHERE c.category = 'docs'`)
- Partition key choice: high cardinality, even distribution, co-locate related items

**Performance optimization**
- **Request Units (RUs):** every operation costs RUs; read is cheap, write/query more expensive
- **Indexing policies:** default indexes all paths; exclude paths to reduce RU cost
- **Consistency levels (weakest → strongest):** Eventual → Consistent Prefix → Session → Bounded Staleness → Strong; Session is default and usually right for AI apps

**Vector search for semantic retrieval**
- Store embedding vectors as float arrays on documents
- Enable vector indexing policy on the container
- `VectorDistance()` function for cosine/dot-product/Euclidean similarity
- Use for RAG: retrieve top-k similar documents by embedding, pass as context to LLM

**Change feed processor**
- Streams new/updated documents in near-real-time
- Use cases: trigger downstream enrichment, sync to search index, kick off AI pipeline
- Lease container: tracks processing position per worker
- Scale by adding workers — each takes a partition range

### 2.2 Azure Database for PostgreSQL

**Connecting and querying**
- SDK: `psycopg2` (sync) or `asyncpg` (async) for Python
- Connection string components: host, database, user, password, SSL mode (`require`)
- Connection pooling: PgBouncer or connection pool in Azure portal to reduce latency

**Schema design for AI workloads**
- Choose `vector(N)` column type (pgvector extension) for storing embeddings — N = model's output dimension (e.g., 1536 for `text-embedding-3-small`)
- Add metadata columns (source, category, timestamp) alongside the vector for filter-first retrieval

**pgvector indexing**
- `IVFFlat` index: approximate nearest neighbor, fast but requires `ANALYZE` and tuning `lists` parameter
- `HNSW` index (pgvector ≥0.5): better recall, works well at scale
- Index creation: `CREATE INDEX ON documents USING hnsw (embedding vector_cosine_ops)`

**RAG pattern with metadata filtering**
- Filter first, then rank by similarity: `WHERE category = 'policy' ORDER BY embedding <=> $1 LIMIT 5`
- `<=>` = cosine distance, `<#>` = negative inner product, `<->` = L2 distance
- Combine semantic + lexical with `ts_rank` for hybrid retrieval

**Resource configuration**
- Compute: choose SKU with enough vCores for concurrent vector workloads
- Memory: vector operations are memory-intensive; ensure enough RAM for index hot path
- Storage: plan for large embedding tables (1536 floats × 4 bytes = ~6 KB per row)

### 2.3 Azure Managed Redis

**Core operations**
- Caching: `SET key value EX 300` (TTL in seconds), `GET key`
- Eviction policies: `allkeys-lru`, `volatile-lru`, `noeviction` — choose based on memory pressure tolerance
- Cache invalidation: explicit delete on write (`DEL key`), TTL expiry, or pub/sub notification
- Data structures: strings, hashes (structured objects), lists (queues), sets, sorted sets

**Vector indexing in Redis**
- Redis Stack / Azure Managed Redis supports `FT.CREATE` with VECTOR field
- Algorithms: FLAT (brute-force, small datasets) or HNSW (approximate, large datasets)
- Use for: low-latency semantic cache (avoid re-calling LLM for identical/similar queries), fast nearest-neighbor retrieval

**When to use Redis vs Cosmos DB vs PostgreSQL for vectors**

| Scenario | Best choice |
|----------|-------------|
| Ultra-low latency (<5ms), small-medium dataset | Redis |
| Multi-modal data + vectors + change feed | Cosmos DB |
| Complex SQL + metadata filters + vector search | PostgreSQL + pgvector |
| Semantic caching of LLM responses | Redis |

---

## Domain 3 — Connect to and Consume Azure Services (20–25%)

### 3.1 Azure Service Bus

**Queues vs Topics/Subscriptions**
- Queue: point-to-point (one sender → one receiver); guaranteed once-delivery
- Topic: pub/sub (one sender → many subscriptions); each subscription gets a copy
- Subscriptions can have SQL-like **filters** to receive only matching messages

**Key concepts**
- **Dead-letter queue (DLQ):** automatically receives messages that exceed max delivery count or fail processing; check DLQ for poisoned messages
- **Message lock:** receiver locks message during processing; must `CompleteAsync()` or lock expires and message reappears
- **Sessions:** ordered processing of related messages by session ID (e.g., order events for a single customer)
- **Prefetch:** batch-fetch messages for throughput; balance with lock timeout

**SDK pattern (Python)**
```python
from azure.servicebus import ServiceBusClient, ServiceBusMessage

with ServiceBusClient.from_connection_string(conn_str) as client:
    with client.get_queue_sender(queue_name) as sender:
        sender.send_messages(ServiceBusMessage("payload"))

    with client.get_queue_receiver(queue_name, max_wait_time=5) as receiver:
        for msg in receiver:
            process(msg)
            receiver.complete_message(msg)
```

### 3.2 Azure Event Grid

**Core model**
- **Event source** → **Event Grid topic** → **Event subscription** → **handler**
- Built-in system topics for Azure services (Blob Storage, ACR, Resource groups)
- Custom topics for your own events

**Key features**
- **Filters:** filter by event type, subject prefix/suffix, or advanced JSON path filters
- **Custom events:** define your own schema; POST to topic endpoint
- **Retry policy:** exponential backoff with configurable max delivery count
- **Dead-letter destination:** Storage Blob for undeliverable events
- **Push delivery** to: Azure Functions, Logic Apps, Event Hubs, Service Bus, Webhooks

**Event Grid vs Service Bus**

| Use when | Service |
|----------|---------|
| React to Azure resource events | Event Grid |
| Guaranteed ordered delivery, sessions | Service Bus |
| Fan-out to many handlers | Event Grid |
| Complex message routing with filters | Service Bus topics |

### 3.3 Azure Functions

**Triggers and bindings**
- **Triggers** (what starts the function): HTTP, Timer, Service Bus, Event Grid, Blob Storage, Cosmos DB change feed, Queue Storage
- **Input bindings:** read data from external source without SDK boilerplate
- **Output bindings:** write to external target (queue, blob, Cosmos DB) without SDK boilerplate

**Hosting plans**

| Plan | Cold start | Scale | Cost |
|------|-----------|-------|------|
| Consumption | Yes | Auto | Pay-per-use |
| Flex Consumption | Minimal | Auto | Pay-per-use |
| Premium | No | Auto | Higher |
| Dedicated (App Service) | No | Manual | Fixed |

**Function app configuration**
- `local.settings.json` for local dev; App Settings in Azure for production
- Always use Key Vault references for secrets in App Settings
- Use managed identity to pull secrets — avoid connection strings in config

**Serverless API pattern**
```python
import azure.functions as func

app = func.FunctionApp()

@app.route(route="items/{id}", methods=["GET"])
def get_item(req: func.HttpRequest) -> func.HttpResponse:
    item_id = req.route_params.get("id")
    # ... retrieve from Cosmos DB ...
    return func.HttpResponse(json.dumps(result), mimetype="application/json")
```

---

## Domain 4 — Secure, Monitor, and Troubleshoot Azure Solutions (20–25%)

### 4.1 Azure Key Vault

**Core concepts**
- Stores: **secrets** (API keys, passwords), **keys** (cryptographic), **certificates**
- Access control: RBAC roles (Key Vault Secrets Officer, Secrets User) — prefer over access policies

**Retrieving secrets in code**
```python
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

credential = DefaultAzureCredential()
client = SecretClient(vault_url="https://myvault.vault.azure.net/", credential=credential)
secret = client.get_secret("my-api-key")
```

**Secret rotation**
- Set expiry dates on secrets; use Event Grid to trigger rotation function when near expiry
- Rotation pattern: create new secret version → update dependent services → disable old version
- App Configuration + Key Vault reference: config points to Key Vault; update Key Vault without redeploying app

**Key Vault references in App Service / Functions**
- Syntax: `@Microsoft.KeyVault(SecretUri=https://myvault.vault.azure.net/secrets/my-secret/)`
- App must have managed identity with `Key Vault Secrets User` role

### 4.2 Azure App Configuration

- Central store for non-secret configuration (feature flags, connection strings, environment settings)
- **Feature flags:** toggle features without redeployment; use `FeatureManager` SDK
- **Configuration references:** App Configuration values can point to Key Vault secrets
- **Labels:** segment config by environment (dev, staging, prod) using label filters
- **Snapshots:** point-in-time config state for auditing and rollback

### 4.3 OpenTelemetry (Distributed Tracing)

**Three pillars**
- **Traces:** end-to-end request flows across services (spans with parent-child relationships)
- **Metrics:** numeric measurements over time (request count, latency histogram, error rate)
- **Logs:** structured event records

**SDK setup (Python)**
```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

provider = TracerProvider()
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer(__name__)

with tracer.start_as_current_span("process-embedding") as span:
    span.set_attribute("model", "text-embedding-3-small")
    span.set_attribute("token_count", 512)
    result = generate_embedding(text)
```

**In Azure:** export to Azure Monitor via `azure-monitor-opentelemetry` package; traces appear in Application Insights

**What to trace in AI solutions**
- LLM call duration and token counts
- Vector search latency
- Cache hit/miss rate
- End-to-end pipeline duration

### 4.4 KQL (Kusto Query Language)

KQL is used in Azure Monitor, Log Analytics, and Application Insights.

**Core syntax**
```kql
// Filter and summarize
requests
| where timestamp > ago(1h)
| where success == false
| summarize count() by bin(timestamp, 5m), resultCode
| order by timestamp desc

// Join traces with exceptions
traces
| join kind=inner exceptions on operation_Id
| project timestamp, message, outerMessage

// AI-specific: token usage over time
customMetrics
| where name == "token_usage"
| summarize avg(value), max(value) by bin(timestamp, 15m)

// Container app logs
ContainerAppConsoleLogs_CL
| where ContainerName_s == "my-app"
| where Log_s contains "ERROR"
| project TimeGenerated, Log_s
```

**Key tables to know**
- `requests` — HTTP request telemetry
- `traces` — custom log traces
- `exceptions` — exception telemetry
- `customMetrics` — custom numeric metrics
- `ContainerAppConsoleLogs_CL` — Container Apps stdout/stderr
- `AzureDiagnostics` — resource-level diagnostics

---

## Quick Service Decision Map

```
Need to store and search embeddings?
  → Low latency, simple use case → Redis (vector index)
  → Rich queries + SQL + metadata → PostgreSQL + pgvector
  → Document model + change feed → Cosmos DB NoSQL

Need to pass work between services?
  → Decoupled async, guaranteed delivery → Service Bus queue
  → Publish to many consumers → Service Bus topic OR Event Grid
  → React to Azure resource changes → Event Grid

Need serverless compute?
  → Short-lived, event-driven → Azure Functions
  → Long-running, needs HTTP + scale-to-zero → Container Apps
  → Kubernetes control needed → AKS

Need to secure config/secrets?
  → Secrets → Key Vault
  → Feature flags + environment config → App Configuration
  → Both, referenced from app → App Config → Key Vault reference
```

---

## Key Patterns to Master

### RAG (Retrieval-Augmented Generation)
1. User query arrives
2. Generate embedding of query (Azure OpenAI embedding model)
3. Vector similarity search against document store (Cosmos DB / pgvector / Redis)
4. Retrieve top-k chunks with metadata
5. Assemble prompt: `system + retrieved context + user query`
6. Call LLM (Azure OpenAI chat completion)
7. Return response

### Event-Driven AI Pipeline
```
[Trigger: blob upload / HTTP / timer]
    → Azure Function (orchestrator)
        → Cosmos DB change feed (detect new items)
        → Embedding generation (Azure OpenAI)
        → Store vector (Cosmos DB / pgvector)
        → Notify downstream (Event Grid / Service Bus)
```

### Secure-by-Default Pattern
- App runs with **managed identity** (no passwords in code)
- Managed identity has RBAC roles on: Key Vault, Cosmos DB, Service Bus, ACR
- App Configuration stores non-secret config; Key Vault stores secrets
- Key Vault references in App Settings bridge the two

---

## Study Resources

| Resource | Link |
|----------|------|
| Official study guide | https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-200 |
| Microsoft Learn paths | https://learn.microsoft.com/en-us/credentials/certifications/exams/ai-200 |
| Azure docs | https://learn.microsoft.com/en-us/azure/ |
| Exam sandbox | https://aka.ms/examdemo |
| Azure community Q&A | https://learn.microsoft.com/en-us/answers/products/ |
| Free practice assessment | Available on Microsoft Learn certification page |
