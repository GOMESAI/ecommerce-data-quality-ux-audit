# Project Journey Journal | Jornal da Jornada do Projeto

> **[🇧🇷 Português (PT-BR)](./journey-journal.md) | [🇺🇸 English (EN)](./journey-journal.en.md)**  
> **Author & Intellectual Lead:** Gabriel Gomes da Silva (Data Engineering & Digital Auditing)  
> **Document Nature:** First-person authorial narrative complementing the technical documentation (`docs/case-study.en.md`, `docs/human-llm-collaboration.en.md`, `docs/technical-decisions.en.md`, and `docs/testing-and-validation.en.md`). The original private project diaries remain preserved unchanged in an immutable archive outside this public package.

---

## Evidence Classification Protocol (Section 6)

To preserve methodological rigor and avoid conflating personal recollections, contemporaneous logs, and automated verification, every section of this journal maps to five explicit evidence classes:
1. **`Contemporaneous record`** — logged during the original working session in the private project diaries.
2. **`Author's retrospective account`** — reconstructed by Gabriel Gomes da Silva regarding project origin and overall duration.
3. **`Verifiable technical evidence`** — directly backed by source code, HTML/CSS/SVG files, JSON structures, scanner outputs, or browser QA results.
4. **`Methodological interpretation`** — subsequent architectural synthesis aligned with observed facts.
5. **`Unproven information`** — explicitly flagged wherever an item lacks independent measurement or conclusive proof.

---

## PART I — Origin of the Initiative

### How It All Started: Observation, Initiative, and Opportunity Identification
> *Classification: **`Author's retrospective account`**, recorded on **14/12/2026**. The spontaneous initiative described below preceded any commercial alignment or formal engagement.*

> "My involvement in this project began before the creation of any dashboard, report, or analytical framework.
>
> While browsing social media, I came across posts related to the launch of a new website for a fashion retail operation. In one of those posts, the manager herself mentioned the need to incorporate specific metrics related to clothing items.
>
> Based on that observation, I decided to visit the website spontaneously, seeking to understand its structure, how it operated, and the experience offered to users.
>
> During that initial exploration, I identified bugs, inconsistencies, and improvement opportunities that could compromise browsing experience and the quality of presented information.
>
> I realized there was an opportunity to build something broader than a simple list of suggestions.
>
> I chose to deepen the analysis and transform my observations into structured work covering auditing, data quality, digital experience, and the development of an executive monitoring solution.
>
> To accomplish this, I initiated a prompt-engineering and collaboration workflow with a large language model, defining guidelines, criteria, tasks, verifications, and successive review cycles.
>
> Development was carried out intensively, and approximately 25 hours after starting the structured work, the core solution was complete."

**Methodological Fidelity Notes:**
- No publication dates/timestamps were invented for social media posts, nor were private messages or screenshots fabricated;
- The **approximately 25-hour** duration is explicitly recorded as the **author's reported retrospective estimate**, not an automated time-tracking measurement;
- Initial exploration occurred strictly as a spontaneous read-only inspection of the public website, distinct from any subsequent contact with store management.

---

## PART II — Beginning of Prompt Engineering
> *Primary classification: **`Contemporaneous record`** + **`Methodological interpretation`**.*

Once I decided to turn that initial exploration into a structured engineering engagement, I realized early on that asking an AI model to "review this site" would only yield generic surface tips. I therefore built an intentional prompt-engineering framework driven by roles and approval checkpoints:

1. **Strict Phase Separation:** From the start, I established that **Phase 1** would operate exclusively on public URLs in read-only mode—forbidding credential requests or real checkout orders—while reserving any internal **Phase 2** audit for formal documented authorization under least privilege.
2. **Data Engineering Framing:** I explicitly instructed a re-evaluation from a *Senior Data Engineer* perspective, shifting focus from isolated cosmetic tweaks to observable HTTP telemetry, structured metadata quality (`JSON-LD`), catalog integrity, and end-to-end funnel consistency.
3. **Actionability Filter:** I enforced a strict rule to protect credibility: the executive deliverables should only present issues that I and the tooling could realistically solve (via admin settings or theme customization), isolating closed SaaS core constraints into private technical engineering records.
4. **Autonomous Diary & Live Verification:** I mandated maintaining an independent local logbook from the beginning alongside live browser verification of both failures and positive baselines across both stores (**Store A — Casual Fashion** and **Store B — Eveningwear**).

---

## PART III — Investigation and Methodology
> *Primary classification: **`Contemporaneous record`** + **`Verifiable technical evidence`**.*

The investigation followed **8 complementary workstreams** (detailed in [`methodology.en.md`](./methodology.en.md)):
1. **Stack & Infrastructure:** Identification of the shared SaaS architecture and legacy theme across both storefronts.
2. **Network & MarTech Telemetry:** Direct inspection of observable HTTP traffic (`networkRequests()`), revealing `HTTP 404` event dispatch errors in Store B, `HTTP 401` errors on social widgets in both stores, and no externally detected Google Analytics 4 hits. *(Strictly maintaining epistemic precision: "not externally detected" rather than claiming internal absence prior to Phase 2 code inspection.)*
3. **Catalog Data Quality (`JSON-LD` + Sitemap):** Auditing structured product metadata uncovered the project's most critical defect—two Store B SKUs (`SKU-B01` and `SKU-B02`) were registered literally at **`1080 KGM`** (`1,080 kg`) and **`1500 KGM`** (`1,500 kg`), whereas control item `SKU-B04` recorded **`0.62 KGM`** (`0.62 kg`). Because national postal carrier limits cap at `30 kg`, PAC and SEDEX shipping options disappeared completely during shipping simulation. I also documented a **`38.9%` out-of-stock rate (`7` of `18` featured products)** on Store B's primary showcase.
4. **Technical SEO & URLs:** Internal navigation mixing `www` and apex links, key pages lacking semantic `<h1>` headings, and duplicated meta descriptions.
5. **Performance & Assets:** Monitoring lazy-loaded image rendering behavior and optimizing visual capture payloads.
6. **End-to-End Conversion Journey:** Traversing Home → Search → Filters → Product Page → Shipping Simulation → Cart → Pre-Checkout without submitting real orders, plus an assisted account-registration flow I ran alongside Store A.
7. **Mobile UX (`390×844`):** Smartphone inspection caught fixed cookie banners overlapping Pix pricing, interactive buttons below `44 px` touch targets, and desktop horizontal overflow clipping the SSL security seal in Store A.
8. **Legal & Privacy Surface:** Reviewing corporate registration fields, Terms of Use links, conflicting WhatsApp numbers on the same page, and transactional e-mail templates.

Under my supervision, every significant observation underwent an **independent second-pass anti-hallucination review** and a `3`-tier feasibility filter: from **`48` raw technical findings**, we consolidated **`35` actionable improvements** (`20` in Store A and `15` in Store B; `2` Critical, `7` High, `19` Medium, `7` Low), split into **`28` (`80.0%`) Base Scope** items and **`7` (`20.0%`) Conditional** theme/plan items, while excluding **`13`** closed-core or third-party items from implementation promises.

---

## PART IV — Solution Development
> *Primary classification: **`Contemporaneous record`** + **`Verifiable technical evidence`**.*

I organized the deliverables modularly so private engineering details, non-technical executive decisions, and commercial terms would never leak across boundaries:
- **Strict 3-Panel Architecture:** Separated the **Private Technical Panel** (`48` items, risk registers, and editability matrix), the **Executive Panel** (written in clear business language covering only the `35` actionable items, with zero internal jargon or private pricing), and the **Commercial Panel** (phased offer, effort ranges, and corrective maintenance rules).
- **Central Interactive Workspace (`Workspace Shell`):** To manage everything locally, I requested a clean data-workspace layout featuring a sticky topbar, collapsible sidebar, *Technical* vs. *Executive* view toggles, `Ctrl+K` global search, Light/Dark modes, and an integrated UTF-8 document viewer.
- **Phase 2 Access Governance:** Structured a formal Authorization Term differentiating **Option 2-A** (read-only internal code/config audit) from **Option 2-B** (internal audit followed by approved fixes under mandatory backups), requiring verifiable electronic signatures and nominal collaborator invites without sharing master passwords.
- **Self-Contained Offline Executive Panel:** Consolidated into a single standalone HTML5 application across **`12` logical sections**, with runtime-computed KPIs (`computeStats`), `2` dynamic SVG charts, a `7`-evidence lightbox (`←`/`→`/`Esc`), searchable/filterable `35`-action table with filter reset and CSV export, embedded document downloads, and structured PDF print styling.

---

## PART V — Human–LLM Collaboration
> *Primary classification: **`Contemporaneous record`** + **`Verifiable technical evidence`**.*

Working with AI agents never meant accepting outputs uncritically. Documented episodes in the original records demonstrate how human oversight preserved accuracy *(without inventing fictional chat transcripts)*:

1. **Factual Correction on Transactional E-mails (`Contemporaneous record`):** Webmail was origin-blocked inside the sandbox, leading the agent to report only a single e-mail with no activation link. I created the test account live, checked the real inbox, and corrected the finding: **two sequential e-mails** arrived from a generic platform sender lacking brand logo or official support links—yielding `5` concrete transactional improvements.
2. **Refuting First-Pass False Positives (`Contemporaneous record`):** Initial agent checks flagged an empty sitemap and missing images on New Arrivals. Demanding strict double-pass verification uncovered that XML `innerText` reads empty despite valid XML nodes and early screenshots caught *lazy-loading* mid-flight. Re-verification confirmed `465` valid sitemap URLs and `7/7` active product photos—establishing our **Double-Pass Rule**.
3. **Scope Rejection After Live Pix Testing (`Contemporaneous record`):** During my live Pix checkout walkthrough, I observed that the post-order status screen offers no customer action to cancel or append items to an active payment. Rather than promising custom checkout buttons, we classified it as closed platform core (`OUT OF SCOPE`) with operational mitigation via official WhatsApp and confirmation e-mails.
4. **Enforcing Executive Boundary & Zero Price Leaks (`Contemporaneous record`):** Reviewing intermediate workspace builds live, I caught pricing metrics still exposed where the client manager should not see them. I mandated complete separation, yielding zero pricing or private notes in both the Executive package and the public portfolio.
5. **Catching XML & Mobile Overflow Bugs via Live QA (`Verifiable technical evidence`):** Even on the final portfolio bundle, insisting on live Chromium inspection rather than static assumptions caught `6` broken SVG diagrams caused by unescaped `&` characters and a mobile header wrap failure before any handoff.

---

## PART VI — Engineering, Bugs, and Fixes
> *Primary classification: **`Verifiable technical evidence`** + **`Contemporaneous record`**.*

### Bug 01 — Local Payload Load Failure (`net::ERR_CONNECTION_RESET`) on Large HTML
1. **Problem identified:** HTML bundles carrying unoptimized embedded images (`> 60 KB` up to `605 KB`) failed with connection resets over basic Python HTTP serving.
2. **How it was noticed:** Live remote browser preview returned network connection reset errors while loading an earlier executive HTML build.
3. **Impact:** Prevented reliable interactive QA during local development.
4. **My decision or guidance:** Directed root-cause investigation and adoption of a clean, fast workspace loading architecture inspired by my Healthcare Data Science reference dashboard.
5. **Implemented solution:** Standardized web evidence sizing (`720 px` max width, Lanczos filter, JPEG Q72 → `14–44 KB` assets) and deployed a threaded HTTP/1.1 UTF-8 test server.
6. **Execution owner:** Agent implemented image pipeline and server configuration under my live review.
7. **Verification method:** Fresh Chromium load monitoring network panel and JS console.
8. **Outcome:** Clean `200 OK` loads and `0` failed image requests.
9. **Corresponding evidence:** Contemporaneous entries 20–21 and `docs/testing-and-validation.en.md`.

### Bug 02 — Raw HTML Display, Missing Back Navigation, and Pricing Leaks Across Views
1. **Problem identified:** Initial rendering opened raw source HTML, lacked a return-to-home button, started with the mobile drawer open, and leaked pricing/internal files inside the Executive lens.
2. **How it was noticed:** Observed directly while opening the panel locally and validated through remote browser inspection.
3. **Impact:** Exposed commercial internals and degraded desktop/mobile usability.
4. **My decision or guidance:** Ordered immediate rendering repair, a persistent back-to-menu control, strict removal of pricing from the client-facing view, and a refined professional color palette.
5. **Implemented solution:** Strict lens filtering, later physical separation into a standalone Executive file, addition of `#backHomeBtn`, automatic sidebar collapse at `<= 768 px`, and expanded `Ctrl+K` search across routes, matrix, and docs.
6. **Execution owner:** Coded by the agent and tested against my acceptance feedback.
7. **Verification method:** Live Desktop (`1280×800`) and Mobile (`390×844`) walkthroughs in Chromium.
8. **Outcome:** `0` pricing leaks in executive views and error-free navigation.
9. **Corresponding evidence:** Entries 21–22 and private validation logs.

### Bug 03 — Broken `./documentos/` Links, Hardcoded Metrics, and Ambiguous Weights/Hashes
1. **Problem identified:** An audit of the preliminary portable HTML (`384,440` B) revealed `7` relative `./documentos/` links that broke when the HTML file was copied alone, hardcoded KPI numbers and SVGs, outdated guide references (`TESTAR_NO_CELULAR_WIFI.cmd` missing), ambiguous weight notation (`1.080 kg`), and unannotated hash differences between raw captures and compressed images.
2. **How it was noticed:** Comprehensive line-by-line pre-release audit before final sign-off.
3. **Impact:** Copying the file alone broke authorization document links and weakened cryptographic traceability.
4. **My decision or guidance:** Required consolidating everything into **one strictly self-contained HTML file** and testing it in an isolated single-file folder on my PC before final promotion.
5. **Implemented solution:** Embedded exact `.pdf`/`.docx` Authorization Term binaries as Base64 Blob downloads, replaced fixed KPIs/SVGs with runtime calculations, added an `8`-column SHA-256 traceability table, and disambiguated `1080 KGM` (`1,080 kg`) / `1500 KGM` (`1,500 kg`) against `0.62 KGM`.
6. **Execution owner:** Rebuilt and tested by the agent, then verified locally on my machine before approval.
7. **Verification method:** `etapa2_testes_estaticos.py`, single-file isolated folder test (`TESTE_CANDIDATO_PAINEL_UNICO`), and Chromium Desktop/Tablet/Mobile checks.
8. **Outcome:** `PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html` (`443,042` B) passed with `1` HTTP request and `0` console errors and was promoted to official distribution.
9. **Corresponding evidence:** Private homologation report and [`testing-and-validation.en.md`](./testing-and-validation.en.md).

### Bug 04 — SVG XML Failures (`E03`–`E08`) and Mobile Header Horizontal Overflow (`390×844`)
1. **Problem identified:** On the first build of the sanitized portfolio edition, only `E01` rendered while `E03`–`E08` showed broken image icons due to unescaped `&` characters in XML; additionally, `.ws-brand-title` (`white-space: nowrap`) extended to `434.49 px` inside a `375.2 px` mobile frame.
2. **How it was noticed:** Caught live during headless Chromium QA on `127.0.0.1:8768`.
3. **Impact:** `6` of `7` technical diagrams failed to display and smartphones exhibited horizontal scrolling.
4. **My decision or guidance:** Never hide layout overflows globally (`overflow-x: hidden`); fix root CSS constraints and enforce automated XML verification.
5. **Implemented solution:** Added `xml.sax.saxutils.escape` + `xml.etree.ElementTree.fromstring()` assertions in both build and leak-scanner scripts, enabled `white-space: normal` + `flex: 1; min-width: 0;` in mobile media queries, and upgraded the local QA server to `ThreadingHTTPServer`.
6. **Execution owner:** Patched and re-verified live by the agent.
7. **Verification method:** Python XML/leak scanner + live Chromium re-test (`1280×800` and `390×844`).
8. **Outcome:** `7/7` SVG diagrams rendered (`445.71 × 259.99 px` gallery, `720 × 420 px` lightbox) and `maxRight = 363.20 px <= 375.20 px` (`0` mobile overflow).
9. **Corresponding evidence:** [`evidence-index.en.md`](../evidence/evidence-index.en.md) and [`tests/public-validation-checklist.en.md`](../tests/public-validation-checklist.en.md).

---

## PART VII — Consolidation and Homologation
> *Primary classification: **`Verifiable technical evidence`** + **`Contemporaneous record`**.*

The deliverable matured across five structured milestones:
1. **Independent Panels:** Initial segregation into Private Technical, Executive, and Commercial tools.
2. **Workspace Shell:** Unified interactive console for cross-referencing documentation and evidence.
3. **Multi-File Package & ZIP (`868,018` B):** Portable folder archive explicitly distinguishing the **ZIP transport container (non-executable)** from the **HTML5 browser-executed panel**.
4. **Single Self-Contained HTML (`443,042` B):** Elimination of all helper folders, full embedding of media and Authorization Term binaries, single-file copy verification on my local PC, and controlled promotion with immutable original backups preserved.
5. **Bilingual Sanitized Portfolio Preparation:** Clean `33`-file repository structure (`ecommerce-data-quality-ux-audit/`), strict `4`-zone isolation, anti-reidentification sanitization, dual QA (`verificar_vazamento_github.py` + Chromium), and strict publish lock (`.git` absent) pending client authorization and final author sign-off.

*(Validation transparency: CLI `node --check`, `page.emulateMedia('print')`, and physical runs in Microsoft Edge and Safari remain logged explicitly as **`Unproven information` / pending external environment**, never falsely reported as executed passes.)*

---

## PART VIII — Authorial Reflection
> *Classification: **`Author's retrospective account`**.*

Looking back, the greatest value of this project was not the volume of HTML or scripts produced, but the discipline of engineering method. Starting from a spontaneous social-media observation demanded rigor so technical curiosity would become genuinely actionable without touching production systems or overpromising closed SaaS changes.

Collaborating closely with LLMs clarified exactly where AI accelerates delivery and where human judgment cannot be delegated: models assemble pipelines, tables, and UI shells quickly, yet can propagate subtle assumptions, relative-path traps, or layout glitches that only real browser testing and critical review uncover. Acting as lead reviewer—mandating double-pass checks, correcting factual e-mail findings, rejecting premature builds, and enforcing strict client data protection—is what turned rapid prototypes into a verified offline solution and an auditable portfolio case study.

---

## Mandatory Reconciled Metrics (Section 7)

| Indicator | Verified Record | Source & Counting Method | Classification |
| :--- | :--- | :--- | :--- |
| **Development time** | Approximately `25 hours` *(author's account; independent duration: not measured)* | Retrospective report logged `14/12/2026` | `Author's retrospective account` |
| **Raw findings identified** | `48` raw technical findings | Sum of audited records (`CB-01..20`, `CF-01..15`, `CB-X1..8`, `CF-X1..5`) | `Verifiable technical evidence` |
| **Classified improvements** | `35` actionable (`20` Store A + `15` Store B): `2` Critical, `7` High, `19` Medium, `7` Low; **`28` Base Scope + `7` Conditional** *(plus `13` excluded closed-core/third-party items)* | Programmatic count across dataset & runtime (`computeStats`) | `Verifiable technical evidence` |
| **Production fixes deployed on stores** | `0` *(Phase 2 / implementation not authorized or started)* | Phase 1 read-only operational boundary | `Contemporaneous record` |
| **Technical decisions** | `10` formalized records (`TDR-01` to `TDR-10`) | Documented in `docs/technical-decisions.en.md` | `Methodological interpretation` |
| **Development bugs identified** | `4` major composite bug groups in Part VI *(spanning `11` v2 audit fixes + `2` portfolio QA catches)* | v2 review logs, original diaries, and Chromium QA transcripts | `Contemporaneous record` + `Technical evidence` |
| **Verified bug fixes** | `4/4` Part VI groups confirmed resolved in post-fix checks | Live Chromium re-runs & Python verification scripts | `Verifiable technical evidence` |
| **Tests executed** | Static/cryptographic verification, anti-leak scanner (`EXIT 0`), live Chromium Desktop (`1280×800`), Tablet (`768×1024`), Mobile (`390×844`) + local copy check by author | Script stdout + browser QA outputs; Edge, Safari, `node --check`, `emulateMedia('print')` blocked/pending | `Verifiable technical evidence` + `Documented` |
| **Features built** | `12` interactive views, dynamic KPIs + store filter, `2` SVG charts, `Ctrl+K` search, Light/Dark themes, `7`-diagram gallery + keyboard lightbox, filters/reset/CSV, Blob downloads, `PT/EN` toggle, `@media print` | Direct code inspection and browser interaction | `Verifiable technical evidence` |
| **Consolidated files** | **Client Edition:** `1` standalone HTML (`443,042` B) replacing `20`-file ZIP (`868,018` B)<br>**Public Portfolio Edition:** `33` structured bilingual files | Direct filesystem inventory (`Get-ChildItem`) | `Verifiable technical evidence` |
| **Integrity (`SHA-256`)** | Verified on `100%` of backups, `2` immutable original diaries, and final client HTML *(private hashes omitted publicly)* | `hashlib.sha256()` / `Get-FileHash` pre & post checks | `Verifiable technical evidence` |
| **Sanitization** | `0` leaks detected (`EXIT CODE 0`) across files, HTML comments, SVG XML, and Markdown relative links + anti-reidentification review | `verificar_vazamento_github.py` + manual inspection | `Verifiable technical evidence` |
| **Pending items** | Specific client authorization for external portfolio publication; native physical Edge/Safari/`node --check`/print checks; Phase 2 internal weighing & theme code access | Validation checklist & Final Report | `Technical evidence` / `Pending` |

---

## Permanent Journal Update Procedure (Section 11)

Any future material change to the project or post-publication deploy must append a new entry to both `docs/journey-journal.md` and `docs/journey-journal.en.md` **without altering or deleting prior records**, preserving first-person narrative, bilingual parity, and all `11` fields below while synchronizing affected technical docs:

```markdown
### Update — YYYY-MM-DD | [Short Milestone Title]
- **Date:** YYYY-MM-DD
- **Stage:** [Milestone / checkpoint name]
- **Problem or need:** [Objective description in first person]
- **My decision or direction:** [Decision made by Gabriel Gomes da Silva]
- **LLM participation:** [Actions executed/proposed by AI]
- **Implemented solution:** [Technical change applied]
- **Affected files:** [Path list]
- **Tests executed:** [Scanner, browser, devices]
- **Result:** [Approved / Rejected / Blocked]
- **Evidence:** [Observed output / log]
- **Pending items:** [Remaining open items]
```

---

### Update — 2026-12-15 | Authorized GitHub Pages Deployment & Live Production QA
- **Date:** 2026-12-15
- **Stage:** Controlled public portfolio deployment and GitHub Pages activation (after client authorization).
- **Problem or need:** Publish the bilingual case study and interactive dashboard on an HTTPS URL reachable from desktop and smartphone while keeping private artifacts excluded from the repository.
- **My decision or direction:** After receiving client consent for sanitized, non-identifiable publication, approved pushing exclusively `ecommerce-data-quality-ux-audit\` to `GOMESAI/ecommerce-data-quality-ux-audit` with live post-deploy QA.
- **LLM participation:** Ran pre-init scanner (`EXIT CODE 0`), initialized `.git` solely inside the sanitized tree (`33` files), pushed `main`, enabled GitHub Pages, and verified production behavior in Chromium.
- **Implemented solution:** Published repository at `https://github.com/GOMESAI/ecommerce-data-quality-ux-audit` and live GitHub Pages site at `https://gomesai.github.io/ecommerce-data-quality-ux-audit/`.
- **Affected files:** `.git` (scoped to `ecommerce-data-quality-ux-audit\`), `README.md`, `README.en.md`, `tests/public-validation-checklist.md`, `tests/public-validation-checklist.en.md`, `docs/journey-journal.md`, and `docs/journey-journal.en.md`.
- **Tests executed:** Anti-leak scanner (`--post-init`), live Chromium walkthrough of `https://gomesai.github.io/ecommerce-data-quality-ux-audit/` across Desktop (`1280×800`) and Mobile (`390×844`) + synthetic `.svg` fetch (`E01`).
- **Result:** Passed (`200 OK`, `0` JS errors, single main document HTTP hit + `200 OK` on `.svg`, `🌐 EN↔PT` switch, `7/7` diagrams, CSV, `.txt` template download, and `0` mobile overflow in PT & EN).
- **Evidence:** Root commit `eb06e85` + documentation sync commit on `main` and Chromium QA run `9a2574e5`.
- **Pending items:** External physical runs on Safari/Edge outside sandbox; any production store changes await Phase 2 engagement.
