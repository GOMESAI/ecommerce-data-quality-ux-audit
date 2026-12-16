# TECHNICAL DECISION RECORD — ARCHITECTURE & DEVELOPMENT DECISIONS

> **[🇧🇷 Português (PT-BR)](./technical-decisions.md) | [🇺🇸 English (EN)](./technical-decisions.en.md)**  
> **Methodological Note:** Records `TDR-01` through `TDR-10` reflect a retrospective technical synthesis faithfully mapped to the private chronological logs and verified project artifacts (complemented by [`journey-journal.en.md`](./journey-journal.en.md)).

---

### TDR-01 — Physical Separation Between Public Audit (Phase 1) and Internal Audit (Phase 2)
- **Date:** December/2026
- **Context:** Auditing two live storefronts without prior admin credentials or client data exposure.
- **Problem:** Legal (LGPD) and operational risk in requesting credentials prematurely or altering production settings.
- **Alternatives considered:** Requesting full admin passwords upfront vs. restricting Phase 1 to public read-only observability.
- **Chosen solution:** Strict Phase 1 external audit + documented Authorization Term selecting Option 2-A (read-only internal) or 2-B (approved fixes under backups).
- **Rationale:** Protects both client and engineer while basing scope on proven feasibility.
- **Decision owner:** Gabriel Gomes da Silva.
- **LLM participation:** Structured the `8` external workstreams and drafted the 2-A / 2-B least-privilege access templates.
- **Positive outcomes:** Zero PII leaks and zero unintended production side effects.
- **Limitations:** Internal telemetry settings (such as unobservable GA4 containers) remain pending until Phase 2-A.
- **Evidence:** Checkpoint rules and sanitized governance model in Section 11 of [`index.html`](../index.html).
- **Validation tests:** Continuous audit confirming `0` production mutations across all stages.

---

### TDR-02 — Anti-Hallucination Double-Pass Rule and 3-Tier Feasibility Filtering
- **Date:** December/2026
- **Context:** Initial drafts included isolated false positives and items blocked inside closed platform checkouts.
- **Problem:** Risk of promising impossible SaaS core modifications or reporting transient browser artifacts as defects.
- **Alternatives considered:** Delivering all `48` raw observations unfiltered vs. classifying actionability and re-checking every item.
- **Chosen solution:** Independent second-pass verification + 3-tier classification exposing only the `35` actionable improvements to management.
- **Rationale:** Ensures scientific accuracy and honest commercial expectations.
- **Decision owner:** Gabriel Gomes da Silva (rigor directive) & executing agent.
- **LLM participation:** Ran second-pass inspections and built errata registers.
- **Positive outcomes:** Eliminated sitemap/lazy-load false positives and achieved exact `1:1` scope alignment (`48 = 35 + 13`).
- **Limitations:** Adds verification cycle time prior to document freezes.
- **Evidence:** Cross-document reconciliation in [`case-study.en.md`](./case-study.en.md).
- **Validation tests:** Automated parity checks across dataset, tables, and builders.

---

### TDR-03 — Single JSON Source of Truth (`master dataset` → Dashboards)
- **Date:** December/2026
- **Context:** Early independent documents drifted (`47` vs `48` items, `18` vs `16` headers).
- **Problem:** Manual duplication caused indicator mismatches across CSVs, PDFs, and HTML views.
- **Alternatives considered:** Maintaining each HTML manually vs. generating all panels from one JSON source.
- **Chosen solution:** Build-time generation from one master dataset plus runtime JS computation (`computeStats`).
- **Rationale:** Guarantees mathematical parity across KPI cards, SVG charts, and filterable tables.
- **Decision owner:** Architecture recommendation approved by Gabriel.
- **LLM participation:** Authored Python generation scripts and dynamic JS aggregators.
- **Positive outcomes:** Guaranteed `35 = 20 + 15`, `2/7/19/7`, `28 + 7` consistency.
- **Limitations:** Requires running the generator after source dataset updates.
- **Evidence:** `computeStats()` and Section 8 matrix inside [`index.html`](../index.html).
- **Validation tests:** Verified dynamic filter updates in Chromium across `ALL`, `Store A`, and `Store B`.

---

### TDR-04 — Zero-Dependency Self-Contained HTML5 Architecture for Offline `file://` Portability
- **Date:** December/2026
- **Context:** The client manager needs double-click access on another PC without Node, Python, servers, or internet.
- **Problem:** Local `fetch()` calls hit CORS blocks under `file://`, while multi-folder bundles break when users copy only the HTML file.
- **Alternatives considered:** Bundling a local server vs. `20`-file ZIP folder vs. **one standalone HTML5 file embedding CSS, JS, data, images, and term binaries**.
- **Chosen solution:** Single-file consolidation (`PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html`, `443,042` B) eliminating `fetch()`, CDNs, and helper folders.
- **Rationale:** Effortless double-click desktop portability.
- **Decision owner:** Gabriel Gomes da Silva.
- **LLM participation:** Implemented Base64 media/document embedding and offline Blob downloads.
- **Positive outcomes:** Standalone execution (`1` file, `1` HTTP request, `0` external dependencies).
- **Limitations:** Mobile browsers restrict local `file://` Blob/script flows, requiring HTTPS hosting for one-tap smartphone access.
- **Evidence:** Section 3 & 4 of [`testing-and-validation.en.md`](./testing-and-validation.en.md).
- **Validation tests:** Single-file directory isolation test and live Chromium QA.

---

### TDR-05 — Web Image Optimization (`720 px`, Lanczos Q72) and Dual `SHA-256` Custody Tracking
- **Date:** December/2026
- **Context:** Unoptimized captures caused `ERR_CONNECTION_RESET` locally, and compressed web images showed different hashes from raw PDF captures.
- **Problem:** Presenting a compressed asset's hash as the original capture hash breaks forensic integrity.
- **Alternatives considered:** Shipping heavy raw captures vs. compressing silently vs. dual cryptographic custody tracking.
- **Chosen solution:** Standardized `720 px` JPEG Q72 derivatives paired with an `8`-column traceability table contrasting `Original SHA-256` vs. `Embedded SHA-256` (while omitting both from public portfolio builds).
- **Rationale:** Smooth browser loading with complete cryptographic honesty.
- **Decision owner:** Gabriel Gomes da Silva + Integrity Audit.
- **LLM participation:** Built *Pillow* Lanczos optimizer and automated Base64 SHA-256 assertions.
- **Positive outcomes:** Fast load times and auditable custody chain.
- **Limitations:** Original captures must remain preserved inside immutable local backups.
- **Evidence:** [`evidence-index.en.md`](../evidence/evidence-index.en.md) and private validation scripts.
- **Validation tests:** Decoded all `7` Base64 images in the client bundle and confirmed `100%` SHA-256 match against backups.

---

### TDR-06 — Unambiguous Weight Notation (`1080 KGM` & `1500 KGM` vs. `0.62 KGM`)
- **Date:** December/2026
- **Context:** Public `JSON-LD` exposed `1080 KGM` and `1500 KGM`, where dot/comma conventions in Portuguese could cause misreading.
- **Problem:** Risk of misinterpreting `1,080 kg` as `1.08 kg` or guessing package weight without physical measurement.
- **Alternatives considered:** Silently converting to presumed grams vs. showing exact `KGM` schema strings alongside control `0.62 KGM` and pending scale confirmation.
- **Chosen solution:** Explicit notation (`1080 KGM = 1,080 kg`, `1500 KGM = 1,500 kg` vs. `0.62 KGM = 0.62 kg`) flagging physical scale weighing in Phase 2.
- **Rationale:** Preserves raw observational truth without unverified assumptions.
- **Decision owner:** Technical Audit + Gabriel's review.
- **LLM participation:** Extracted `JSON-LD` values and updated executive copy + Diagram `E01`.
- **Positive outcomes:** Eliminates numeric ambiguity for management and developers.
- **Limitations:** Exact true shipping weight (garment + packaging) awaits Phase 2 weighing.
- **Evidence:** Section 5 callout in [`index.html`](../index.html) and [`E01_schema_weight_anomaly.svg`](../evidence/synthetic-diagrams/E01_schema_weight_anomaly.svg).
- **Validation tests:** Textual inspection and diagram rendering check.

---

### TDR-07 — Replacing Global `overflow-x: clip` with Root-Cause Responsive CSS Fixes
- **Date:** December/2026
- **Context:** Legacy CSS and a long mobile header title exceeded viewport width (`375.2 px`).
- **Problem:** Global `overflow-x: hidden` masks real layout defects instead of resolving them.
- **Alternatives considered:** Hiding overflow globally vs. fixing offending containers directly.
- **Chosen solution:** Removed global `overflow-x: clip` from staging CSS and applied `white-space: normal; flex: 1; min-width: 0;` to `.ws-brand-title` under `@media (max-width: 768px)`.
- **Rationale:** Clean structural layout without side effects.
- **Decision owner:** Architecture directive executed and verified with Gabriel.
- **LLM participation:** Diagnosed exact element *boundingBox* in Chromium (`390×844`) and patched CSS.
- **Positive outcomes:** `0` elements exceeding viewport width (`maxRight = 363.2 px <= 375.2 px`).
- **Limitations:** Future wide tables must remain wrapped in `.table-wrap`.
- **Evidence:** Mobile QA results in [`testing-and-validation.en.md`](./testing-and-validation.en.md).
- **Validation tests:** Post-fix live Chromium check at `390×844`.

---

### TDR-08 — Programmatic XML Escaping & Assertions for All SVG Diagrams
- **Date:** December/2026
- **Context:** First portfolio build broke `6` SVGs (`E03`–`E08`) in Chromium due to unescaped `&` inside XML.
- **Problem:** Text strings valid in HTML break when serialized inside `image/svg+xml`.
- **Alternatives considered:** Manual text escaping vs. automated `xml.sax.saxutils.escape` + `ElementTree` parsing assertions.
- **Chosen solution:** Applied programmatic XML escaping in the builder and strict `ET.fromstring()` validation across both builder and scanner.
- **Rationale:** Prevents silent vector asset regressions.
- **Decision owner:** Corrective action driven by live QA failures.
- **LLM participation:** Added escaping helper and XML checks across scripts.
- **Positive outcomes:** `7/7` SVGs rendered cleanly (`445.71 × 259.99 px` gallery, `720 × 420 px` lightbox).
- **Limitations:** Applies to pipeline-generated SVGs; manual SVGs are still checked by scanner.
- **Evidence:** [`evidence-index.en.md`](../evidence/evidence-index.en.md) and scanner code.
- **Validation tests:** XML scanner pass + live browser confirmation.

---

### TDR-09 — 4-Zone Segregation & Indirect Re-Identification Mitigation (Section 9.1 / 9.2)
- **Date:** December/2026
- **Context:** Preparing a public recruiter portfolio derived from a private client engagement.
- **Problem:** Simply masking the company name does not prevent insiders from re-identifying a store via platform/theme pairs, SKU names, dates, or showcase slogans.
- **Alternatives considered:** Uploading the executive panel with `robots.txt` vs. generating a structurally sanitized public repository using synthetic diagrams.
- **Chosen solution:** Built `ecommerce-data-quality-ux-audit/` stripping brands, domains, specific SaaS platform/theme names, SKU names, city, showcase slogans, commercial pricing, photos, and private hashes.
- **Rationale:** Upholds LGPD privacy and client confidentiality while keeping all engineering metrics intact.
- **Decision owner:** Gabriel Gomes da Silva.
- **LLM participation:** Mapped indirect re-identification vectors and built automated regex/XML/comment checks.
- **Positive outcomes:** `0` detectable leaks while preserving full technical depth.
- **Limitations:** Common national market terms (postal shipping, GA4, Meta Pixel) remain solely as generic Brazilian e-commerce domain context.
- **Evidence:** [`DATA_SANITIZATION_POLICY.en.md`](./DATA_SANITIZATION_POLICY.en.md).
- **Validation tests:** Automated `verificar_vazamento_github.py` (`EXIT CODE 0`).

---

### TDR-10 — Dual Pre-Publication Lock (Client Authorization + Author Final Approval)
- **Date:** December/2026
- **Context:** Risk of prematurely exposing client-derived materials on public GitHub Pages.
- **Problem:** `robots.txt` only signals crawlers, does not guarantee de-indexing, and never blocks visitors holding a public URL.
- **Alternatives considered:** Creating a local `.git` draft with remote pre-linked vs. keeping `.git` nonexistent locally until dual approval.
- **Chosen solution:** Strictly forbade `git init`/`git push`, documenting a `10`-step pre-push flow gated by specific client approval + Gabriel's confirmation.
- **Rationale:** Irreversible safety guard against unauthorized disclosure.
- **Decision owner:** Gabriel Gomes da Silva.
- **LLM participation:** Documented pre-push checklist, indexing distinctions, and client request templates.
- **Positive outcomes:** Repository `100%` ready locally with zero premature exposure.
- **Limitations:** Live HTTPS URL remains pending post-authorization deployment.
- **Evidence:** Local deployment guide + `GIT_DIR_EXISTS=False` verification.
- **Validation tests:** Structural scan confirming zero `.git` folders and zero remotes configured.
