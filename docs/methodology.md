# Verification & Editorial Methodology

PokoSpectrum enforces a three-stage verification architecture paired with a strict two-track authorship firewall:

1. **Stage 1 — Canonical Fact Lock (Clean-Room SQL):** Quantitative records are retrieved exclusively from audited commercial-safe views (`Eurostat gov_10a_exp`, `ELSTAT`, `UCDP v26.1`, `World Bank Core` excluding restricted military-expenditure overrides, `OECD`, `UNCTADstat`, `ENTSO-E`, `ECB`, `Copernicus/ERA5`, `GDELT`, and Tier 1 official legislative acts under Greek Law 2121/1993 Art. 2(5)).
2. **Stage 2 — Bifurcated Authorship Track:**
   - **Function A (Public Editorial Showcase):** 100% hand-authored human prose by Konstantinos L. Karakostas with timestamped revision histories.
   - **Functions B & C (Private B2B Editorial Clay):** Closed-world deterministic style adaptation standardized on Claude Sonnet 5.6 preserving upstream SynthID-Text statistical watermarks (EU AI Act Article 50(2)).
3. **Stage 3 — DeBERTa-v3 NLI Regression & Human QA:** Every claim is regression-checked against Stage 1 canonical tables via Natural Language Inference prior to release or subscriber handoff.

Full disclosures: [pokospectrum.com/methodology](https://pokospectrum.com/methodology) · [pokospectrum.com/data-ledger](https://pokospectrum.com/data-ledger) · [pokospectrum.com/legal/ai-disclosure](https://pokospectrum.com/legal/ai-disclosure)
