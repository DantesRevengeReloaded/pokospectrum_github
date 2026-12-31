# PokoSpectrum System Architecture

PokoSpectrum separates public SSG/SSR editorial publishing, authenticated B2B subscriber tooling, and isolated internal operations across strict network, database-role, and regulatory boundaries.

```mermaid
flowchart TB
    Edge["Edge Reverse Proxy (TLS / HSTS / W3C TDMRep Headers)"]
    PublicWeb["Public SSG Web (Prerendered HTML + Zero-JS Light DOM)"]
    PublicApi["Public SSR & Hub API (Least-Privilege Read-Only Role)"]
    CleanRoom["PostgreSQL clean_room_commercial Schema (commercial_permitted = TRUE)"]
    NLI["DeBERTa-v3 NLI Verification Service"]

    Edge --> PublicWeb
    Edge --> PublicApi
    PublicApi --> CleanRoom
    CleanRoom --> NLI
```

## Security & Compliance Boundaries

- **Hybrid SSG/SSR Public Delivery:** Every public route (`/`, `/analysis/*`, `/konstantinos-karakostas`, `/methodology`, `/desk`, `/buckets`, `/data-ledger`, `/legal/*`) returns full visible light-DOM HTML with self-referencing canonicals and active JSON-LD for search engines and AI-citation crawlers.
- **Database Role Isolation:** Public services connect exclusively through a restricted read-only PostgreSQL role limited to sanitized views and blind-write stored procedures, with zero access to internal operational tables or quarantined non-commercial layers.
- **TDM & Publisher Rights Compliance:** Automated `robots.txt` and W3C TDMRep (`tdm-reservation: 1`) pre-filters govern all ingestion pipelines in compliance with EU DSM Directive Articles 4 & 15 and Greek Law 2121/1993 Articles 21B & 51B.
- **Private Operations Isolation:** Administrative operations are strictly segregated behind edge authentication (`HTTP 401` + `X-Robots-Tag: noindex, nofollow, noarchive`) with zero public links.

For licensing, verification audits, or editorial correspondence, contact `contact@pokospectrum.com`.
