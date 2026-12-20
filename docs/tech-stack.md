# PokoSpectrum — Technology Stack Reference

> Complete technological reference for **[pokospectrum.com](https://pokospectrum.com/)**.

---

## 1. Backend & AI Orchestration

| Technology | Role | Engineering Rationale |
| :--- | :--- | :--- |
| **Python + Poetry** | Monorepo runtime & dependency management | Unified dependency locking across ingestion, multi-agent reasoning, shared schemas, and public API services. |
| **FastAPI + Pydantic** | Internal & public REST APIs | High-performance async I/O, strict typed request/response contracts, and automatic OpenAPI documentation. |
| **DeBERTa-v3 (Transformers)** | Dedicated NLI & zero-shot classification microservice | High-accuracy natural language inference for geopolitical relevance filtering and claim verification at predictable cost. |
| **Multi-Provider LLM Layer** | Configurable agent reasoning engine | Provider-agnostic adapter architecture enabling model selection per persona, stage, and verification role. |
| **APScheduler** | Lightweight job dispatcher | Clean declarative scheduling for recurring news ingestion and maintenance without heavy external schedulers. |
| **Celery + Redis** | Distributed async worker queue | Decouples long-running scraping, embedding, and multi-agent debate jobs from interactive API traffic. |

---

## 2. Hybrid Data & Search Layer

| Technology | Role | Engineering Rationale |
| :--- | :--- | :--- |
| **PostgreSQL** | Primary relational & empirical store | Strong ACID guarantees, parameterized SQL views for empirical queries, and strict role-based read-only isolation (`poko_public` → `public_site`). |
| **ChromaDB** | Semantic vector store (768-d embeddings) | Fast similarity search and incremental cross-outlet story clustering across multilingual news reporting. |
| **ISO-3 Geographic Normalization** | Cross-dataset join standard | Ensures macroeconomic, conflict, governance, and news records align cleanly across 190+ countries and territories. |

---

## 3. Frontend & Public Editorial Portal

| Technology | Role | Engineering Rationale |
| :--- | :--- | :--- |
| **React 19 + TypeScript** | Public portal (`apps/public`) & internal Control Center | Strong type safety, modern concurrent rendering, and maintainable component architecture. |
| **Vite** | Frontend build & dev toolchain | Sub-second HMR during development and optimized static asset bundling for production. |
| **Tailwind CSS v4** | Editorial design system | Fine-grained typographic and responsive layout control tailored to an academic journal aesthetic. |
| **TanStack Query** | Server-state caching & synchronization | Resilient data fetching, caching, and stale-while-revalidate behavior against the read-only public API. |
| **oxlint + Custom Boundary Linter** | Static analysis & isolation enforcement | Guarantees fast linting and prevents internal/admin imports from ever crossing into the public web build. |

---

## 4. Infrastructure & Operations

| Technology | Role | Engineering Rationale |
| :--- | :--- | :--- |
| **Docker & Docker Compose** | Multi-service container orchestration | Reproducible local and production environments across PostgreSQL, Redis, ChromaDB, APIs, workers, and frontends. |
| **Caddy / Nginx** | Reverse proxy, TLS & static serving | Automatic HTTPS, clean SPA routing, and secure traffic segmentation. |
| **Systemd Timers & Automated Backups** | Production reliability | Scheduled PostgreSQL backups, disk health monitoring, and alert hooks. |

---

## Related Links

- **[README Overview](../README.md)**
- **[System Architecture & Isolation Model](architecture.md)**
- **[Analytical Methodology](methodology.md)**
- **[Live Platform — pokospectrum.com](https://pokospectrum.com/)**
