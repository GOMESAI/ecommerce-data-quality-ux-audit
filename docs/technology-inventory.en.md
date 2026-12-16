# Technology Inventory & Verified Competencies (Section 4)

> **[🇧🇷 Português (PT-BR)](./technology-inventory.md) | [🇺🇸 English (EN)](./technology-inventory.en.md)**  
> **Integrity Rule:** No technology appears below solely because it was mentioned theoretically. Every entry maps to concrete project evidence and demonstrated human participation (aligned with [`journey-journal.en.md`](./journey-journal.en.md)).

---

## Classification Categories
1. **Effectively used** — directly applied in built and verified deliverables.
2. **Used with LLM assistance** — developed/refined inside iterative Human–LLM cycles with subsequent human validation.
3. **Analyzed or researched only** — inspected during store auditing or feasibility analysis without writing code inside it.
4. **Planned, not yet implemented** — scheduled exclusively after Phase 2/implementation authorization.
5. **Requires confirmation** — inferred externally or pending internal admin access.

---

## 1. Frontend & Interfaces

| Technology | Classification | Project Evidence | Demonstrated Participation |
| :--- | :--- | :--- | :--- |
| **Semantic HTML5** | Used with LLM assistance | `PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html` (`12` views) and `index.html` | Defined single-file architecture and performed live visual/structural verification |
| **CSS3 (Grid, Flexbox, `@media print`, CSS Vars)** | Used with LLM assistance | Inline stylesheets, Light/Dark themes, print layout, mobile `390×844` wrap fix | Identified mobile header overflow and validated multi-viewport rendering |
| **Vanilla JavaScript (ES6+, DOM, Blob API)** | Used with LLM assistance | Hash routing, dynamic KPIs (`computeStats`), filters, CSV export, Blob downloads, `PT/EN` toggle | Verified zero console errors and interactive control behavior |
| **Inline & External Vector SVG** | Used with LLM assistance | `2` dynamic runtime charts + `7` diagrams in `evidence/synthetic-diagrams/` | Caught XML `&` failure in QA and required `ElementTree` assertions |
| **Basic Accessibility (`aria-*`, keyboard nav)** | Used with LLM assistance | `Ctrl+K` modal, `←`/`→`/`Esc` lightbox, `aria-label` attributes, contrast checks | Reviewed contrast readability and keyboard walkthroughs |

---

## 2. Engineering, Automation & Quality

| Technology / Practice | Classification | Project Evidence | Demonstrated Participation |
| :--- | :--- | :--- | :--- |
| **Python 3.12 (Build & Audit Scripts)** | Used with LLM assistance | Modular scripts for HTML/DOCX/PDF generation, backups, and anti-leak checks | Defined parity assertions (`48/35/28+7`) and acceptance rules |
| **Cryptographic Integrity (`SHA-256`)** | Effectively used | Immutable backup manifests and evidence custody records | Enforced end-to-end hash verification between originals and backups |
| **Image Optimization (*Pillow* Lanczos)** | Used with LLM assistance | Web standardization of private captures (`max-w 720 px`, JPEG Q72) | Requested fix to eliminate `ERR_CONNECTION_RESET` on heavy HTML loads |
| **Native Document Generation (`OpenXML` & `PDF 1.4`)** | Used with LLM assistance | Editable contract drafts & Authorization Terms kept in private workspace | Specified modular clauses and signature blocks |
| **PowerShell 5.1 (Windows Automation)** | Effectively used | `Get-FileHash` verification, inventory sweeps, and controlled folder cleanup | Executed local checks and promotion validation |
| **Git / GitHub Pages (Deploy Target)** | Planned, not yet implemented | Local deploy guides + `.gitignore` / `.nojekyll` in `ecommerce-data-quality-ux-audit/` | Enforced `.git` absence lock until formal client & author sign-off |

---

## 3. Data, Telemetry & E-commerce Auditing

| Technology / Concept | Classification | Project Evidence | Demonstrated Participation |
| :--- | :--- | :--- | :--- |
| **Structured Data (`JSON-LD` / `Schema.org`)** | Effectively used | Audited `weight` anomalies (`1080 KGM` vs. `0.62 KGM`) and catalog metadata | Framed investigation around Data Engineering quality gates |
| **HTTP Inspection & Telemetry (`networkRequests`)** | Effectively used | Detected `HTTP 404` (Meta events), `HTTP 401` (social feed), and request counts | Distinguished confirmed network traffic vs. unseen events |
| **Data Quality & Reconciliation (`JSON` / `CSV`)** | Effectively used | Reconciled `48 → 35` actions and removed duplicate/conflicting counts | Identified count mismatches across drafts and demanded single source |
| **Google Analytics 4 / Meta Pixel / CAPI** | Analyzed only *(and internal config requires confirmation)* | External GA4 not detected in Store A; `HTTP 404` logged in Store B | Prevented overclaiming internal absence prior to Phase 2 access |
| **SaaS Theme CLI / FTP** | Planned / Analyzed only | Evaluated feasibility of the `7` Conditional theme-level items | Separated base admin scope from plan-dependent theme work |

---

## 4. Artificial Intelligence & Governance

| Technology / Practice | Classification | Project Evidence | Demonstrated Participation |
| :--- | :--- | :--- | :--- |
| **Prompt Engineering & Checkpoint Orchestration** | Effectively used | Multi-stage command briefs with mandatory human gates and double-pass rules | Authored project directives, criteria, and acceptance gates |
| **LLM Agents & Instrumented Browser Subagents** | Effectively used | Remote read-only E2E audits and multi-viewport Chromium QA | Supervised workflows, executed parallel live checks, rejected defects |
| **Anti-Hallucination & LGPD Scanner Tooling** | Effectively used | Errata logs, double-pass verification, and `verificar_vazamento_github.py` | Corrected factual e-mail gaps and enforced anti-reidentification rules |
