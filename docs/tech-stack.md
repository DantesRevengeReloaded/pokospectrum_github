# Technical Stack

- **Public Web Delivery:** React 19 + Vite build-time SSG prerendering + FastAPI dynamic SSR for `/analysis/*`
- **Backend & Verification:** Python 3.11+, FastAPI, PostgreSQL 15 (`clean_room_commercial` schema & atomic transactional credit ledger), DeBERTa-v3 NLI microservice
- **Edge & Security:** Caddy TLS/HSTS edge proxy, W3C TDMRep (`/.well-known/tdmrep.json` + HTTP `tdm-reservation: 1`), isolated Docker networks
- **Contact:** `contact@pokospectrum.com`
