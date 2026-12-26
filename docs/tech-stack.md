# PokoSpectrum — Technology Stack Overview

> High-level engineering stack overview for **[pokospectrum.com](https://pokospectrum.com/)**.  
> Internal service topologies, model configurations, and proprietary pipelines remain private.

---

## 1. Backend & AI Engineering

| Technology | Role | Engineering Rationale |
| :--- | :--- | :--- |
| **Python** | Primary backend & analytical runtime | Mature data engineering, NLP, and AI orchestration ecosystem with strong modularity across services. |
| **FastAPI + Pydantic** | Typed REST APIs & schema validation | High-performance async I/O, strict typed request/response contracts, and clean separation between internal and public interfaces. |
| **Multi-Provider LLM & Transformer Verification Layer** | Modular reasoning & claim verification | Provider-agnostic architecture allowing independent selection of reasoning and verification models without vendor lock-in. |
| **Asynchronous Task Orchestration** | Non-blocking background execution | Decouples heavy ingestion, clustering, and multi-agent deliberation workloads from interactive public traffic. |

---

## 2. Hybrid Data & Search Layer

| Technology | Role | Engineering Rationale |
| :--- | :--- | :--- |
| **PostgreSQL** | Primary relational & empirical store | Strong ACID guarantees, full-text dispatch search, and strict least-privilege read-only isolation for public delivery. |
| **Semantic Vector Indexing** | Cross-outlet story clustering & retrieval | High-precision semantic grouping across multilingual international news wires. |
| **ISO-3 Geographic Normalization** | Cross-dataset join standard | Ensures macroeconomic, conflict, governance, and news records align cleanly across 190+ countries and territories. |

---

## 3. Public Editorial Portal

| Technology | Role | Engineering Rationale |
| :--- | :--- | :--- |
| **React 19 + TypeScript** | Public web application | Strong type safety, modern rendering performance, and maintainable component architecture. |
| **Vite** | Frontend build & dev toolchain | Fast development feedback loops and lean production static asset bundles. |
| **Tailwind CSS v4** | Editorial design system | Fine-grained typographic and responsive layout control tailored to an academic journal aesthetic. |
| **TanStack Query** | Server-state caching & synchronization | Resilient data fetching and caching against the isolated read-only public delivery tier. |
| **Automated Boundary Linting** | Build-time isolation enforcement | Guarantees internal or administrative modules can never cross into the public web build. |

---

## 4. Infrastructure & Reliability

| Technology | Role | Engineering Rationale |
| :--- | :--- | :--- |
| **Docker & Docker Compose** | Containerized deployment | Reproducible local and production environments with clean service isolation. |
| **Reverse Proxy & Automatic TLS** | Edge routing & security | Managed HTTPS termination, SPA routing, and clean traffic segmentation. |
| **Automated Backups & Monitoring** | Operational resilience | Scheduled database backups, disk-health checks, and reliability safeguards. |

---

## Related Links

- **[README Overview](../README.md)**
- **[System Architecture & Isolation Principles](architecture.md)**
- **[Analytical Methodology](methodology.md)**
- **[Live Platform — pokospectrum.com](https://pokospectrum.com/)**
