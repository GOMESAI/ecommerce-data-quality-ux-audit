# E-COMMERCE DATA QUALITY, TELEMETRY & UX AUDIT — HUMAN-LLM COLLABORATIVE ENGINEERING CASE STUDY

> **[🇧🇷 Português (PT-BR)](./case-study.md) | [🇺🇸 English (EN)](./case-study.en.md)**  
> **Authorship & Technical Lead:** Gabriel Gomes da Silva (Data Engineering & Digital Auditing)  
> **Supervision & Tooling:** Executed by the author with AI agent/LLM support under human validation and double-pass verification  
> **Project Cycle:** December/2026 *(sanitized portfolio edition — LGPD; full authorial narrative in [`journey-journal.en.md`](./journey-journal.en.md))*

---

## 1. Executive Summary
This case study documents the end-to-end technical audit, data quality engineering, and offline dashboard consolidation executed across two Brazilian fashion e-commerce storefronts (**Store A — Casual Fashion** and **Store B — Eveningwear**, anonymized) operating on a standard SaaS architecture, paired with the engineering of a self-contained single-file executive HTML5 dashboard (`443,042` bytes in the private client edition; rebuilt cleanly in [`index.html`](../index.html)).

Starting from `48` raw technical findings across `8` inspection workstreams, a strict `3`-tier actionability filter isolated **`35` actionable improvements** (`20` in Store A and `15` in Store B), with `28` (`80.0%`) feasible via admin panel/CSS and `7` (`20.0%`) conditional on theme source code access under the active plan. The initiative began spontaneously from a social-media observation and completed its core solution over an intensive cycle of approximately `25 hours` *(author's retrospective account logged on `14/12/2026`, detailed in [`journey-journal.en.md`](./journey-journal.en.md))*. Throughout execution, human oversight actively refuted false positives, caught rendering bugs, and enforced strict client privacy.

---

## 2. Context and Objective
Retail storefronts built on SaaS platforms often suffer silent conversion leaks: unit errors in shipping weight schemas, broken MarTech tracking hits, WCAG contrast failures, and mobile layout collisions. Delivering technical diagnostics to a non-technical manager requires separating:
1. **Strictly private engineering records** (risks, scripts, commercial rates);
2. **Clear business decisions** for the client manager;
3. **Access governance** prior to touching production environments.

The objective was to audit solely from the public storefront surface (Phase 1, read-only mode), assess real platform feasibility before proposing scope, and deliver a portable executive artifact requiring zero technical setup on the client's machine.

---

## 3. Audit Scope
- **Targets (anonymized):** Store A (`loja-a.exemplo.com.br`) and Store B (`loja-b.exemplo.com.br`).
- **Operating mode:** Non-destructive Phase 1 external audit (`0` real orders submitted, `0` production edits, test cart items cleared after each walkthrough) alongside governance templates prepared for an eventual internal Phase 2 subject to formal written approval.
- **Explicit exclusions:** Closed SaaS core components (proprietary checkout under PCI-DSS compliance), paid third-party apps, and real customer records.

---

## 4. Methodology
Detailed in [`methodology.en.md`](./methodology.en.md), the methodology rests on four pillars:
1. **Non-Destructive Rule Zero:** strictly observational inspection; zero interaction with anti-bot challenges or creation of real orders.
2. **8-Workstream Data Engineering Pipeline:** Stack, HTTP Telemetry (`networkRequests`), Catalog Data Quality (`JSON-LD` + Sitemap), Technical SEO, Performance & Assets, Desktop E2E Conversion Journey, Mobile UX (`390×844`), and Legal/LGPD Surface.
3. **Anti-Hallucination Double-Pass Rule:** no finding enters final deliverables without independent re-verification; unconfirmed observations move to errata logs.
4. **3-Tier Actionability Filter:** isolating Admin/CSS actions (**Tier 1**, `28` items), Theme code actions (**Tier 2**, `7` items), and Closed Core/Third-Party constraints (**Tier 3**, `13` items excluded from implementation promises).

---

## 5. Evaluation Criteria
- **Severity Ranking:** Critical (`P0`: blocks shipping/checkout or hides essential navigation), High (`P1`: degrades telemetry or storefront trust), Medium (`P2`: UX/contrast/mobile friction), and Low (`P3`: visual polish and standardization).
- **Epistemic Precision:** explicit distinction between **HTTP-confirmed**, **DOM-observed**, and **not externally detected** (never assuming internal absence before Phase 2 code review).
- **UI Acceptance:** `0` JS console errors, `0` horizontal overflow across `1280×800`, `768×1024`, and `390×844`, touch targets `>= 44 px`, and legible contrast.

---

## 6. Technologies Used
Built on pure web standards (**HTML5**, **CSS3**, **Vanilla ES6+ JavaScript**, **inline/external SVG**, **Blob API**, `@media print`), **Python 3.12** automation for builds, document generation (`OpenXML` / `PDF 1.4`), media optimization (*Pillow* Lanczos), and **SHA-256** integrity checks, plus instrumented **Chromium** QA and human-supervised LLM orchestration. Full `5`-tier inventory is documented in [`technology-inventory.en.md`](./technology-inventory.en.md).

---

## 7. Working Process with LLMs
I led the project through a `10`-step human-supervised engineering workflow ([`human-llm-collaboration.en.md`](./human-llm-collaboration.en.md)). Real episodes proved decisive human oversight:
- Correcting a factual agent gap on transactional e-mails (`2` sequential registration e-mails arrived while sandbox webmail blocked direct inbox access);
- Refuting first-pass false positives via independent re-checks (`465` valid sitemap URLs and `7/7` active product photos after lazy-load completion);
- Identifying and resolving `ERR_CONNECTION_RESET` on large local HTML payloads, pricing boundary leaks across views, broken XML (`&` unescaped in SVGs), and mobile header horizontal overflow.

---

## 8. Authorial Contribution & Ownership
Defining the phased read-only vs. least-privilege architecture, Data Engineering framing, live assisted account/Pix walkthroughs, rejecting closed-core customizations, critically reviewing every AI output, and gating each checkpoint were executed directly by me (**Gabriel Gomes da Silva**), employing LLMs as engineering accelerators under human QA.

---

## 9. Dashboard Development Evolution
The interactive interface matured across documented cycles ([`testing-and-validation.en.md`](./testing-and-validation.en.md)):
- **Cycles 1–2:** Three segregated HTML panels (Technical, Executive, Commercial) + unified `Workspace Shell`.
- **Cycles 3–4:** Single JSON source of truth (`48/35/28+7/13`), `20`-file offline bundle, preliminary portable HTML (`384 KB`, still holding `7` relative `./documentos/` links), and distribution ZIP (`868,018` B).
- **Cycle 5 (Definitive):** Consolidated into **one self-contained HTML5 file** (`443,042` B) embedding data, `7` Base64 images, Blob-downloadable term binaries, runtime KPIs/SVG charts, and this **bilingual sanitized portfolio edition** ([`index.html`](../index.html)).

---

## 10. Fixes and Improvements
Across both the `35` mapped storefront improvements and software defects resolved during development:
- **Logistics Schema Data Quality:** caught `1080 KGM` (`1,080 kg`) and `1500 KGM` (`1,500 kg`) exceeding postal `30 kg` limits (vs. `0.62 KGM` control SKU), with disambiguated units and pending physical scale weighing in Phase 2.
- **Telemetry & Showcase Availability:** `HTTP 404` Meta events (Store B), `HTTP 401` social widget errors, and `38.9%` (`7/18`) out-of-stock ratio on featured items.
- **Dashboard Engineering Fixes:** eliminated `7` breakable relative links, replaced hardcoded metrics with dynamic runtime JS calculations, fixed SVG XML escaping, and resolved `390×844` header overflow.

---

## 11. Offline Single-File Delivery Architecture
To let a non-technical manager open the diagnostic on another PC without Node, Python, or a local HTTP server, all runtime code was consolidated into classic standalone HTML5 (zero `fetch()`, zero `file://` CORS blocks, zero CDNs). The documentation explicitly distinguishes the **browser-executed HTML5 panel** from the **non-executable ZIP transport archive**, as well as mobile `file://` sandbox restrictions requiring HTTPS hosting for one-tap smartphone access ([`technical-decisions.en.md`](./technical-decisions.en.md)).

---

## 12. Tests and Results
- **Static & Anti-Leak Scanner (`verificar_vazamento_github.py`):** `EXIT CODE 0`, `0` leaks, full validation of relative/internal links and SVG XML integrity.
- **Live Chromium QA:** `HTTP 200 OK`, single HTTP document request, `0` JS console errors, `12/12` views, dynamic KPIs, filters/empty-state/CSV export, `Ctrl+K` search, bilingual `PT/EN` toggle, Blob template download, `7/7` SVG lightbox, and `0` mobile overflow (`390×844`).
- **Environment limitations:** CLI `node --check`, `page.emulateMedia('print')`, and native physical Microsoft Edge/Safari checks remain unavailable in the automated sandbox and are logged honestly in [`testing-and-validation.en.md`](./testing-and-validation.en.md) and [`../tests/public-validation-checklist.en.md`](../tests/public-validation-checklist.en.md).

---

## 13. Technical Decisions
Ten architecture decisions (`TDR-01` to `TDR-10`) are documented in [`technical-decisions.en.md`](./technical-decisions.en.md), spanning Phase 1/2 separation, single JSON source, `file://` CORS elimination, native `.docx`/`.pdf` builders, view segregation, single-HTML consolidation, `KGM` disambiguation, dual SHA-256 tracking, indirect re-identification mitigation, and double publication lock.

---

## 14. Governance and Data Protection
Maintained strict separation across `4` independent zones (private original archive, client offline package, private engineering docs, and sanitized public portfolio). This public package omits brands, domains, specific SaaS platform/theme names, real SKU names, locations, original photos, contracts, commercial pricing, and private hashes. Crucially, [`DATA_SANITIZATION_POLICY.en.md`](./DATA_SANITIZATION_POLICY.en.md) clarifies that `robots.txt` and `<meta name="robots">` govern crawling/indexing only—**they do not guarantee de-indexing, privacy, or authentication**, and all publishing remains locked pending explicit client authorization.

---

## 15. Limitations
- Scope covered public read-only inspection and non-destructive simulations; internal hypotheses (theme source, GA4 container, physical package weight) await Phase 2 written approval.
- Zero production storefront edits were performed (`0` unapproved site changes).
- External Edge, Safari, physical `Ctrl+P`, and post-deploy mobile HTTPS URL checks remain pending outside the sandbox.

---

## 16. Demonstrated Competencies
- **Data Engineering & Metadata Quality:** `JSON-LD` extraction, unit anomaly detection (`1080 KGM` vs. `0.62 KGM`), single-source reconciliation (`48 → 35`).
- **Web Telemetry & Digital Auditing:** HTTP inspection (`401`/`404`), `SHA-256` custody chains, end-to-end funnel auditing.
- **Frontend Software & Offline Packaging:** Zero-dependency HTML5/CSS3/JS, dynamic SVGs, zero-overflow responsive design, Blob APIs, Python automation & validation scripts.
- **LGPD Governance & Human-LLM Engineering:** Double-pass anti-hallucination supervision, least-privilege access design, anti-reidentification sanitization.

---

## 17. Professional Conclusion
This engagement showcases an end-to-end data-driven diagnostic and offline digital product delivery—progressing from spontaneous observation and read-only evidence collection through rigorous Human–LLM review cycles to a verified standalone HTML5 artifact and this bilingual sanitized case study. Every result stays grounded in verifiable evidence, transparent limitations, and strict protection of the client's operational privacy.
