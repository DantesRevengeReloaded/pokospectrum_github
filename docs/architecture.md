# PokoSpectrum — System Architecture & Isolation Model

> Companion technical reference for **[pokospectrum.com](https://pokospectrum.com/)**.  
> Production source code is maintained privately; this document details the architectural patterns, data boundaries, and orchestration principles powering the platform.

---

## 1. Architectural Philosophy

Geopolitical intelligence pipelines combine two very different operational profiles:
1. **Heavy, bursty analytical workloads** — scraping, translation, transformer inference (DeBERTa-v3), vector embedding, and multi-turn LLM deliberation.
2. **Fast, resilient, read-only public delivery** — serving citation-bound dispatches, search, and agent telemetry with minimal latency and strict security isolation.

PokoSpectrum separates these concerns into decoupled subsystems inside a unified Python monorepo, connected through Redis-backed task queues and strict database role boundaries.

---

## 2. Core Subsystems

### 2.1 News Collector & Semantic Ingestion (`nc-api`)
- **Multi-Source Acquisition**: Continuously ingests international news wires and syndicated RSS feeds on scheduled intervals.
- **Normalization & Translation**: Deduplicates incoming articles, normalizes timestamps and geographic entities (ISO-3), and translates non-English reporting into a unified analytical language while preserving original publisher attribution.
- **Vectorization & Story Clustering**: Generates 768-dimensional semantic embeddings stored in **ChromaDB** and incrementally clusters multi-outlet coverage of the same underlying event into coherent story threads before analysis begins.

### 2.2 DeBERTa-v3 Intelligence Microservice (`deberta_api`)
- Runs as a dedicated transformer microservice decoupled from the web and orchestration layers.
- Performs **zero-shot geopolitical relevance classification** to filter out noise prior to expensive downstream LLM reasoning.
- Executes **Natural Language Inference (NLI)** verification passes to cross-check claims against retrieved source passages.

### 2.3 Perspective AI & Multi-Agent Studio (`pai-api`)
- Orchestrates **dynamic workflow graphs** rather than static single-prompt chains.
- Combines four core stage types:
  1. **Observation**: Retrieves clustered news signals and semantic context from ChromaDB.
  2. **Empirical Retrieval**: Queries parameterized, read-only PostgreSQL empirical views (macroeconomics, conflict data, governance, societal baselines).
  3. **Dialectical Deliberation**: Runs multi-turn round-table debates among versioned, configurable analytical personas (e.g., Realist, Liberal, Constructivist, Regional/Economic specialists).
  4. **Synthesis & Audit**: Produces a structured executive dispatch, runs automated citation-binding and editorial verification loops, and queues the result for human-in-the-loop review.

### 2.4 Decoupled Task Orchestration
- **APScheduler** acts as a lightweight dispatcher that triggers recurring ingestion, clustering, and maintenance schedules.
- **Redis** brokers task queues and state transitions.
- **Celery Workers** execute all heavy scraping, transformer inference, and multi-agent debate pipelines asynchronously without blocking API or UI responsiveness.

---

## 3. Data Flow & Editorial Lifecycle

```mermaid
sequenceDiagram
    participant Feeds as Global Wires & Empirical Catalogs
    participant NC as News Collector + DeBERTa NLI
    participant Store as PostgreSQL + ChromaDB
    participant Studio as Multi-Agent Studio (Celery)
    participant HITL as Editorial Audit & Human Approval
    participant Public as poko_public_api → pokospectrum.com

    Feeds->>NC: Ingest articles & empirical indicators
    NC->>NC: Deduplicate, translate, NLI-filter & cluster
    NC->>Store: Persist normalized records & 768-d embeddings
    Studio->>Store: Retrieve story clusters & parameterized SQL indicators
    Studio->>Studio: Multi-turn persona debate & synthesis
    Studio->>HITL: Citation-binding check & NLI audit
    HITL->>Store: Approve & publish to sanitized public_site views
    Public->>Store: Read-only queries via restricted poko_public role
```

---

## 4. Public Isolation & Security Boundary

A core engineering principle of PokoSpectrum is **defense-in-depth between the internal analytical engine and the public web portal**:

1. **Database Role Isolation**: The public API connects to PostgreSQL exclusively using a restricted read-only role (`poko_public`) with permissions scoped solely to sanitized `public_site` SQL views. Administrative tables, prompt internals, and workflow controls are inaccessible to the public surface.
2. **Standalone Public API**: `poko_public_api` is deployed independently from internal control-plane APIs, exposing only read-only endpoints for dispatches, search, Top Stories, and sanitized agent telemetry.
3. **Build-Time Frontend Boundary Enforcement**: The public React 19 application (`apps/public`) runs an automated import-boundary linter during every lint and build step, guaranteeing that zero administrative components, internal API routes, or backend modules can ever be imported into the public bundle.
4. **Zero Tracking Telemetry**: The public edition operates with no invasive third-party tracking scripts.

---

## Related Links

- **[README Overview](../README.md)**
- **[Analytical Methodology](methodology.md)**
- **[Technology Stack Reference](tech-stack.md)**
- **[Live Platform — pokospectrum.com](https://pokospectrum.com/)**
