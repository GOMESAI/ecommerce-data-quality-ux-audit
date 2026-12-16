# Dashboard Evolution, Bug Log & Portability Validation (Sections 6 and 7)

> **[🇧🇷 Português (PT-BR)](./testing-and-validation.md) | [🇺🇸 English (EN)](./testing-and-validation.en.md)**  
> **Narrative Reference:** Full first-person chronicle in Parts VI and VII of [`journey-journal.en.md`](./journey-journal.en.md).

---

## 1. Reconstructed Executive Dashboard Evolution

| Stage | Deliverable | Architecture & Issues Encountered | Decision / Applied Evolution |
| :--- | :--- | :--- | :--- |
| **v1.0** | Three segregated HTML panels (`06_PAINEIS...`) | Heavy executive panel (`605 KB` with raw images) reset local simple HTTP connections (`ERR_CONNECTION_RESET`). | Web image optimization (`720 px`, Lanczos Q72 → `14–44 KB`) and UTF-8 HTTP/1.1 validation server. |
| **v2.0** | Central Panel + `Workspace Shell` (`Emerald & Graphite`) | Initial pricing/private-route leaks in Executive toggle; mobile drawer started open; missing back-home button; partial `Ctrl+K` search. | Resolved `11` real defects live in Chromium: strict view isolation, return button, mobile auto-collapse, expanded search. |
| **Multi-File Package / ZIP** | `10_PACOTE_EXECUTIVO...` (`20` files + `868,018` B ZIP) | Preliminary portable HTML (`384,440` B) still held `7` relative `./documentos/` links that broke if copied standalone; hardcoded KPIs/SVGs; stale docs. | Full audit mandated consolidation into a single self-contained HTML5 file. |
| **Client Definitive (Private)** | `PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html` (`443,042` B) | Needed zero helper folders (`assets/`, `documentos/`), unambiguous weights (`1080 KGM`), and dual raw/derived SHA-256 tracking. | Single HTML5 with inline CSS/JS, `7` Base64 JPGs, embedded PDF/DOCX Term binaries via Blob, runtime KPIs/SVGs, `12` sections. |
| **Public Portfolio Edition** | `ecommerce-data-quality-ux-audit/index.html` (`129,244` B+) | LGPD privacy and indirect re-identification mitigation required removing brand, SaaS platform/theme names, raw photos, contracts, and pricing. | Built `7` synthetic vector SVG diagrams, generic `.txt` governance template, `35`-action table, `PT/EN` toggle, and bilingual `docs/`. |

---

## 2. Technical Bug & Fix Log (Section 6.3)

| Bug | Root Cause Identified | Fix Implemented | Verification Test | Result |
| :--- | :--- | :--- | :--- | :--- |
| **`ERR_CONNECTION_RESET` load truncation** | `605 KB` HTML carrying unoptimized images timed out over simple Python HTTP server. | Optimized assets (`720 px` Q72) in client bundle and single-file refactor without `fetch()`. | Isolated load in Chromium (`1280×800`). | **Confirmed & Fixed (`200 OK`, `1` HTTP req)** |
| **Pricing leak in Executive lens (early v2)** | Toggle rules failed to hide all commercial elements. | Physical separation of Executive vs. Commercial bundles and full pricing removal from client/portfolio bundles. | Automated leak scan + visual review. | **Confirmed & Fixed (`0` exposed prices)** |
| **Broken `./documentos/` links in preliminary portable HTML** | Anchors referenced external folder missing when copying `.html` alone. | Embedded exact Term PDF/DOCX binaries via Base64 Blob download (client) and sanitized `.txt` template (portfolio). | Single-file isolated folder test + download click verification. | **Confirmed & Fixed** |
| **SVG diagrams `E03`–`E08` broken on 1st portfolio QA** | Unescaped `&` in XML titles/subtitles broke `image/svg+xml` parsing. | Added `xml.sax.saxutils.escape` in builder + `ElementTree.fromstring()` assertions in builder and scanner. | XML validator + live Chromium gallery check. | **Confirmed & Fixed (`7/7` SVGs `445.71 × 259.99 px`)** |
| **Mobile header horizontal overflow (`390×844`)** | `.ws-brand-title { white-space: nowrap; }` pushed title right edge to `434.49 px > 375.2 px`. | Applied `white-space: normal; flex: 1; min-width: 0;` inside `@media (max-width: 768px)`. | *boundingBox* measurement in mobile Chromium (`390×844`). | **Confirmed & Fixed (`<= 375.2 px`, `0` overflow)** |
| **Intermittent connection resets in QA helper server (`8768`)** | Single-threaded `socketserver.TCPServer` blocked concurrent browser requests. | Switched QA test server to `http.server.ThreadingHTTPServer`. | Repeated Desktop & Mobile Chromium reloads. | **Confirmed & Fixed** *(note: webview sandbox 10s `load` timeout mitigated via `waitUntil: 'commit'` + `waitFor`)* |

---

## 3. Mandatory Technical Distinction: HTML5 Panel vs. ZIP Container (Section 7.1)

| Criterion | **A. Primary Panel File (`.html`)** | **B. Transport Archive (`.zip`)** |
| :--- | :--- | :--- |
| **Technical Nature** | Self-contained HTML5 + CSS3 + JS document executed directly by any modern browser (`PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html` / `index.html`). | Compressed file container used historically to transfer `20` bundled files (`PACOTE_EXECUTIVO_GESTORA_PRONTO_PARA_ENVIAR.zip` kept in immutable backup). |
| **Directly executable?** | **Yes (via browser):** double-clicking opens navigation, charts, lightbox, and Blob downloads without servers. | **No:** must be extracted prior to opening the contained HTML cleanly. |
| **Current Status** | Promoted as **sole official client deliverable** (`10_`) and public portfolio entry (`index.html`). | Retained strictly inside historical backup; superseded for distribution. |

---

## 4. Portability & Device Test Matrix (Section 7.2)

| Scenario / Device | Browser / Environment | Procedure | Observed Outcome | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Desktop Sandbox (`1280×800`) — Client Edition** | Chromium (sandbox) isolated `1`-file serve | 12 views, dynamic KPIs, `7/7` Base64 JPGs, lightbox, filters/CSV, PDF/DOCX Blob downloads | `200 OK`, `1/1` HTTP req, `0` JS errors | **PASSED** |
| **Tablet Sandbox (`768×1024`) — Client Edition** | Chromium (sandbox) | Viewport width parity & sidebar collapse check | `768 <= 768 px`, `0` JS errors | **PASSED** |
| **Mobile Sandbox (`390×844`) — Client & Portfolio** | Chromium (sandbox) | Drawer `☰ Menu` open/close, horizontal overflow audit | `0` overflow, `0` JS errors | **PASSED** |
| **Local PC Check by Author** | Chrome / Edge (Windows, isolated folder copy) | Copied standalone HTML to isolated test folder on Gabriel's PC prior to official promotion | Verified & approved for promotion by author | **DOCUMENTED / AUTHOR-CONFIRMED** |
| **CLI JS Syntax Check `node --check`** | Windows CLI | Attempted CLI invocation | `node.exe` not installed on PATH (JS validated at runtime in Chromium) | **BLOCKED BY ENVIRONMENT LIMITATION** |
| **Programmatic Print Emulation / Physical Print** | Chromium sandbox | `page.emulateMedia('print')` API | API restricted inside sandbox (`@media print` rules verified in CSS) | **BLOCKED BY ENVIRONMENT LIMITATION** |
| **Microsoft Edge / Physical Safari / Offline `file://` on Target Client PC** | External environments | Direct run outside sandbox | Sandbox has no physical access to external PCs/Edge/Safari | **PENDING (Subject to final external run)** |
