<p align="center">
  <a href="https://pokospectrum.com">
    <img src="assets/pokospectrum-symbol.png" alt="PokoSpectrum Official Emblem" width="220" />
  </a>
</p>

<h1 align="center">PokoSpectrum</h1>

<p align="center">
  <strong>Autonomous Multi-Agent Geopolitical &amp; Societal Intelligence Platform</strong>
</p>

<p align="center">
  <em>Plural Perspectives · Empirical Grounding · Human-Verified Editorial Judgment</em>
</p>

<p align="center">
  <a href="https://pokospectrum.com"><img src="https://img.shields.io/badge/Live_Platform-pokospectrum.com-C6A972?style=for-the-badge&logo=googlechrome&logoColor=090B0F" alt="Live Platform" /></a>
  <a href="https://pokospectrum.com/library"><img src="https://img.shields.io/badge/Published_Library-Open_Access-10B981?style=for-the-badge" alt="Published Library" /></a>
  <a href="https://pokospectrum.com/methodology"><img src="https://img.shields.io/badge/Methodology-Open_%26_Cited-38BDF8?style=for-the-badge" alt="Methodology" /></a>
  <a href="https://dantesrevengereloaded.github.io/github_my_page/pages/pokospectrum.html"><img src="https://img.shields.io/badge/Creator_Portfolio-Konstantinos_L._Karakostas-818CF8?style=for-the-badge" alt="Creator Portfolio" /></a>
</p>

---

> **Repository Scope — Technical Overview & Public Showcase**
>
> PokoSpectrum's production source code is maintained privately. This public repository serves as the **official technical reference, architectural overview, and methodology companion** to [**pokospectrum.com**](https://pokospectrum.com). Transparency is delivered through open architectural documentation, verifiable citations, and human-verified dispatches.

---

## Explore PokoSpectrum Live

| Destination | What You Will Find |
| :--- | :--- |
| 🌐 **[pokospectrum.com](https://pokospectrum.com/)** | Research prospectus, empirical knowledge scope, scholarly foundations, and roadmap |
| 📚 **[Published Library](https://pokospectrum.com/library)** | Searchable archive of human-verified, citation-bound geopolitical & macroeconomic dispatches |
| 🎓 **[Research Methodology](https://pokospectrum.com/methodology)** | Multi-perspective IR pluralism, 4-stage analysis lifecycle, NLI auditing, and editorial gating |
| 🤖 **[Analytical Agents Roster](https://pokospectrum.com/agents)** | Configurable analytical agent profiles, roles, and sanitized activity telemetry |

---

## Why PokoSpectrum Exists

Modern reporting moves faster than comprehension—and single-prompt AI summaries routinely flatten nuance, hallucinate statistics, or echo a single ideological frame.

**PokoSpectrum** is built as a disciplined analytical instrument to counter the echo chamber:
1. **Continuous Signal Ingestion & Clustering** — Aggregates international news wires and syndicated RSS feeds, deduplicating, translating, classifying via **DeBERTa-v3 NLI**, and clustering multi-outlet stories before reasoning begins.
2. **Empirical Grounding** — Anchors qualitative reporting against **9+ longitudinal empirical data catalogs** spanning 190+ countries and territories (conflict trajectories, macroeconomic fundamentals, governance indicators, and societal baselines).
3. **Structured Multi-Agent Deliberation** — Orchestrates configurable workflow graphs where specialized analytical personas (Realist, Liberal, Constructivist, Economic, and domain-tailored roles) debate competing hypotheses against the same empirical record.
4. **Automated Auditing & Human-in-the-Loop Approval** — Every dispatch passes automated citation-binding and NLI verification loops followed by final human editorial approval before entering the public archive.

---

## High-Level System Architecture

```mermaid
flowchart TB
    subgraph S1["1. Ingestion & Semantic Indexing"]
        NW["Global News Wires & RSS"] --> NC["News Collector Pipeline<br/>(Scrape · Deduplicate · Translate)"]
        NC --> DEB["DeBERTa-v3 NLI Service<br/>(Zero-Shot Relevance & Verification)"]
        DEB --> VEC["ChromaDB Vector Store<br/>(768-d Embeddings & Story Clustering)"]
        EMP["Empirical Reference Catalogs<br/>(World Bank · UCDP · Governance · Social)"] --> PG[("PostgreSQL<br/>Relational & Empirical Views")]
    end

    subgraph S2["2. Asynchronous Orchestration & Multi-Agent Studio"]
        SCH["APScheduler + Redis + Celery Workers"] --> PAI["Perspective AI Studio<br/>(Dynamic Workflow Graphs & Adjustable Personas)"]
        VEC --> PAI
        PG --> PAI
        PAI --> AUD["Automated Citation & NLI Audit<br/>+ Human-in-the-Loop Approval"]
    end

    subgraph S3["3. Isolated Public Delivery (Read-Only)"]
        AUD --> VIEW["Sanitized public_site SQL Views<br/>(Restricted poko_public Role)"]
        VIEW --> PUBAPI["Standalone FastAPI Public Service"]
        PUBAPI --> WEB["pokospectrum.com<br/>(React 19 · Vite · Tailwind CSS v4)"]
    end
```

For a deep-dive into each subsystem, data isolation guarantees, and asynchronous orchestration, read **[`docs/architecture.md`](docs/architecture.md)**.

---

## Empirical Knowledge Domains

PokoSpectrum harmonizes qualitative news reporting with quantitative institutional datasets standardized to **ISO-3 geographic codes**:

- **Conflict & Security** — Armed conflict trajectories (e.g., Uppsala Conflict Data Program / UCDP), peace accords, sub-national political violence, defense capabilities, arms transfers, and regime stability.
- **Macroeconomics & Governance** — Sovereign debt, inflation, fiscal balances, bilateral trade, commodity markets, institutional quality, and state fragility benchmarks (e.g., World Bank Open Data, CC BY 4.0).
- **Societal Baselines & Global Reporting** — Cross-national time-use, public health baselines, comparative demographic surveys, and continuous multi-outlet global wire feeds.

All originating institutions, datasets, and news publishers are explicitly credited inside every published dispatch.

---

## Technology Stack at a Glance

| Layer | Core Technologies | Role in Platform |
| :--- | :--- | :--- |
| **Backend & Monorepo** | Python, Poetry, FastAPI, Pydantic | Modular service architecture, strict schema validation, high-throughput APIs |
| **NLP & Verification** | DeBERTa-v3 (Transformers), Multi-Provider LLM Adapters | Zero-shot geopolitical classification, NLI claim verification, multi-agent reasoning |
| **Orchestration** | APScheduler, Redis, Celery | Decoupled scheduling and non-blocking execution of heavy AI/NLP pipelines |
| **Hybrid Persistence** | PostgreSQL, ChromaDB | Parameterized empirical SQL views paired with 768-d semantic vector retrieval |
| **Public Frontend** | React 19, TypeScript, Vite, Tailwind CSS v4, TanStack Query | Fast, read-only editorial portal with zero tracking telemetry |
| **Infrastructure** | Docker Compose, Caddy / Nginx, Systemd | Containerized multi-service orchestration, TLS termination, and automated backups |

Read the full rationale behind every architectural choice in **[`docs/tech-stack.md`](docs/tech-stack.md)**.

---

## Documentation Index

- 📐 **[System Architecture & Isolation Model](docs/architecture.md)** — Subsystem breakdown, asynchronous pipeline flow, and read-only public boundary design.
- 🎓 **[Analytical Methodology & Editorial Standards](docs/methodology.md)** — Theoretical pluralism, empirical falsifiability, NLI auditing, and HITL governance.
- ⚙️ **[Technology Stack Reference](docs/tech-stack.md)** — Complete stack breakdown and engineering trade-offs.

---

## Creator & Contact

PokoSpectrum was designed and built by **Konstantinos L. Karakostas** — AI Systems & Data Builder, Legal Operations Automation Lead, and researcher with a background in Political Science & History.

- **Portfolio & Project Hub:** [Konstantinos L. Karakostas Portfolio](https://dantesrevengereloaded.github.io/github_my_page/) · [PokoSpectrum Hub](https://dantesrevengereloaded.github.io/github_my_page/pages/pokospectrum.html)
- **Live Platform:** [pokospectrum.com](https://pokospectrum.com/)
- **GitHub:** [@DantesRevengeReloaded](https://github.com/DantesRevengeReloaded)
- **LinkedIn:** [Konstantinos L. Karakostas](https://www.linkedin.com/in/constantinoskarakostas/)
- **Research & Collaboration Inquiries:** `c.karakostas10@gmail.com`

---

<p align="center">
  <sub>© 2026 PokoSpectrum · Independent Multi-Perspective Intelligence · <a href="https://pokospectrum.com">pokospectrum.com</a></sub>
</p>
