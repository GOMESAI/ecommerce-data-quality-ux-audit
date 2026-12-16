# E-commerce Data Quality, Telemetry & UX Audit — Case Study & Portfolio

> **[🇧🇷 Português (PT-BR)](./README.md) | [🇺🇸 English (EN)](./README.en.md)**  
> **Author:** Gabriel Gomes da Silva — Data Engineering & Digital Auditing  
> **Engineering Model:** Human-LLM Collaborative Engineering (Human Supervision + Governed AI Agents)  
> **Status:** Public bundle **100% sanitized (LGPD)** | **Live on GitHub Pages** (under client authorization)  
> **Live Interactive Dashboard (Bilingual `PT/EN`):** [https://gomesai.github.io/ecommerce-data-quality-ux-audit/](https://gomesai.github.io/ecommerce-data-quality-ux-audit/)  
> **GitHub Repository:** [https://github.com/GOMESAI/ecommerce-data-quality-ux-audit](https://github.com/GOMESAI/ecommerce-data-quality-ux-audit)

---

## Executive Summary for Technical Recruiters

This repository documents the technical audit, data quality engineering, and single-file dashboard consolidation performed across two Brazilian fashion e-commerce storefronts (**Store A — Casual Fashion** and **Store B — Eveningwear**, anonymized) running on a standard SaaS architecture. The project began from a spontaneous social-media observation and evolved over an intensive cycle of approximately `25 hours` *(author's retrospective estimate logged on `14/12/2026`, not an independent measurement)*.

### Reconciled Core Metrics
- **Feasibility Funnel:** `48` raw technical findings across `8` workstreams → **`35` actionable improvements** (`20` Store A + `15` Store B), filtering out `13` closed-core/third-party constraints (`0` deployed to production prior to Phase 2).
- **Severity Breakdown:** `2` Critical (`5.7%`), `7` High (`20.0%`), `19` Medium (`54.3%`), and `7` Low (`20.0%`).
- **Execution Layer:** `28` actions (`80.0%`) in Base Scope (admin panel/CSS) + `7` actions (`20.0%`) Conditional on theme source code access/plan tier.
- **Catalog Data Quality (`JSON-LD`):** Detected SKU weights entered as `1080 KGM` (`1,080 kg`) and `1500 KGM` (`1,500 kg`) exceeding national carrier `30 kg` ceilings (vs. `0.62 KGM` control SKU), hiding PAC/SEDEX shipping options.
- **Telemetry & Showcase Availability:** `networkRequests()` surfaced `HTTP 404` (Meta event dispatch), `HTTP 401` (social widget errors), and a `38.9%` (`7/18`) out-of-stock ratio on Store B's featured showcase.
- **Software Delivery:** Consolidated from a `20`-file ZIP (`868,018` B) into a single self-contained offline client HTML5 file (`443,042` B; `0` CDNs, `0` JS errors across `1280×800`, `768×1024`, and `390×844`) plus this bilingual sanitized portfolio edition ([`index.html`](./index.html)).

---

## Complete Bilingual Repository Map (Sections 8, 10, and 11)

| Português (PT-BR) | English (EN) | Purpose |
| :--- | :--- | :--- |
| [`index.html`](./index.html) | *(built-in `🌐 EN/PT` header switch)* | Self-contained interactive dashboard (12 views, dynamic KPIs, SVGs, `Ctrl+K`, CSV export, `@media print`). |
| [`docs/journey-journal.md`](./docs/journey-journal.md) | [`docs/journey-journal.en.md`](./docs/journey-journal.en.md) | **Project Journey Journal (8 Parts):** spontaneous origin, prompting, bugs, fixes, and metrics. |
| [`docs/case-study.md`](./docs/case-study.md) | [`docs/case-study.en.md`](./docs/case-study.en.md) | **Full Case Study (17 Sections)** — verifiable technical narrative. |
| [`docs/methodology.md`](./docs/methodology.md) | [`docs/methodology.en.md`](./docs/methodology.en.md) | 8-workstream Data Engineering methodology, double-pass verification, and 3-tier filtering. |
| [`docs/technology-inventory.md`](./docs/technology-inventory.md) | [`docs/technology-inventory.en.md`](./docs/technology-inventory.en.md) | Technology inventory across 5 evidence-backed classifications. |
| [`docs/human-llm-collaboration.md`](./docs/human-llm-collaboration.md) | [`docs/human-llm-collaboration.en.md`](./docs/human-llm-collaboration.en.md) | Human-LLM engineering: 10-step workflow, corrected AI errors, and attribution matrix. |
| [`docs/technical-decisions.md`](./docs/technical-decisions.md) | [`docs/technical-decisions.en.md`](./docs/technical-decisions.en.md) | **Technical Decision Record (`TDR-01` to `TDR-10`)** with rationale and validation. |
| [`docs/testing-and-validation.md`](./docs/testing-and-validation.md) | [`docs/testing-and-validation.en.md`](./docs/testing-and-validation.en.md) | Dashboard evolution, bug log, HTML vs. ZIP distinction, and portability matrix. |
| [`docs/DATA_SANITIZATION_POLICY.md`](./docs/DATA_SANITIZATION_POLICY.md) | [`docs/DATA_SANITIZATION_POLICY.en.md`](./docs/DATA_SANITIZATION_POLICY.en.md) | Privacy policy, indexing vs. access control, re-identification mitigation, and `6` authorizations. |
| [`evidence/evidence-index.md`](./evidence/evidence-index.md) | [`evidence/evidence-index.en.md`](./evidence/evidence-index.en.md) | Classification A–E and index of the `7` [synthetic SVG diagrams](./evidence/synthetic-diagrams/). |
| [`tests/public-validation-checklist.md`](./tests/public-validation-checklist.md) | [`tests/public-validation-checklist.en.md`](./tests/public-validation-checklist.en.md) | Automated & live browser validation checklist for this bilingual bundle. |

---

## Security, Indexing, and Publication Notice
Both [`robots.txt`](./robots.txt) and HTML `<meta name="robots">` only signal crawler/indexing preferences—**they do not guarantee de-indexing, privacy, or access control**. Because this repository is hosted publicly on GitHub Pages under client authorization, all published content remains fully sanitized against indirect re-identification.

© 2026 **Gabriel Gomes da Silva** — Data Engineering & Digital Auditing.  
*Case study anonymized under Brazilian LGPD (Law No. 13.709/2018). Original private diaries, raw screenshots, contracts, and commercial rates remain securely archived offline outside this repository.*
