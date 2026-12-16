# HUMAN-LLM COLLABORATIVE ENGINEERING — SUPERVISION, VALIDATION & QUALITY ASSURANCE

> **[🇧🇷 Português (PT-BR)](./human-llm-collaboration.md) | [🇺🇸 English (EN)](./human-llm-collaboration.en.md)**  
> **Purpose:** Demonstrate, through verifiable project logs (see also Part V of [`journey-journal.en.md`](./journey-journal.en.md)), how I directed, challenged, corrected, and approved AI tools and agents under human engineering governance.

---

## 1. Real 10-Step Engineering Workflow

1. **Human Problem Identification:** Defining business and technical targets (auditing storefronts publicly without risk, consolidating single-file offline HTML delivery, and sanitizing a public portfolio).
2. **Goal & Constraint Setting:** Establishing Rule Zero non-destructiveness, 3-tier actionability filtering, and strict isolation across Private Technical, Executive, and Portfolio environments.
3. **Structured Prompt Authoring:** Writing phased instructions, checkpoint approvals, and Senior Data Engineering framing.
4. **Critical Output Review:** Inspecting every draft report, script, HTML/CSS/JS module, and capture produced by the model.
5. **Inconsistency & Gap Detection:** Cross-checking AI claims against live browser behavior and real inbox receipts.
6. **Targeted Correction Requests:** Issuing focused refinement directives, falsification checks, and architectural redesigns.
7. **Code & Artifact Evaluation:** Auditing file integrity, `SHA-256` hashes, relative links, and secret/PII boundaries.
8. **Live Verification Testing:** Running isolated environment tests (Chromium Desktop `1280×800`, Tablet `768×1024`, Mobile `390×844`, plus isolated local folder opening by Gabriel).
9. **Rejecting or Approving Deliverables:** Blocking incomplete builds (such as preliminary portable HTML holding broken `./documentos/` links or SVGs with invalid XML) until fully resolved.
10. **Controlled Final Consolidation:** Promoting validated builds only after verification while keeping immutable backups intact.

---

## 2. Documented Episodes Where Human Oversight Corrected the AI

| Real Episode | Initial AI Gap / Error | Gabriel's Critical Intervention | Validated Resolution |
| :--- | :--- | :--- | :--- |
| **1. Transactional E-mail Audit** | Sandbox blocked webmail access, causing the agent to report only `1` e-mail lacking an activation link. | Executed registration live side-by-side, verified the real inbox, and corrected the record: `2` sequential e-mails arrived lacking brand logo or official contact links. | Updated diagnostic architecture with `5` actionable transactional e-mail recommendations. |
| **2. First-Pass False Positives** | Initial DOM checks flagged an empty sitemap (`innerText` on XML returns empty) and missing New Arrivals photos during *lazy-loading*. | Enforced anti-hallucination rigor so unconfirmed findings never entered reports. | Independent second-pass verification refuted both claims (`465` valid sitemap URLs and `7/7` active photos), establishing the **Double-Pass Rule**. |
| **3. Post-Pix Checkout Limit** | Initial flow had not examined buyer actions after generating a Pix QR Code. | Tested live Pix flow personally and observed no customer button to cancel or append items to an active payment. | Feasibility matrix classified it as closed core (`INFEASIBLE` for custom code) with WhatsApp/e-mail mitigation—preventing false promises. |
| **4. Load Reset & Executive Lens Leaks** | Heavy unoptimized HTML tripped `ERR_CONNECTION_RESET` (`> 60 KB`), and an intermediate toggle still exposed pricing/private routes in Executive view. | Caught issues live, provided the Healthcare dashboard architecture pattern, and mandated strict view separation + zero pricing in client views. | Web image compression (`720 px` Q72), UTF-8 HTTP/1.1 test server, strict view separation, and single `443 KB` standalone bundle. |
| **5. Commercial Scope Reconciliation** | Draft mismatches (`47` vs `48` records) and ambiguity on whether conditional items sat inside Base Scope. | Ordered full cross-document reconciliation to erase duplicates and contradictions before sign-off. | Reconciled `48` raw → `35` actionable (`28` Base + `7` Conditional; `13` excluded closed-core/third-party). |
| **6. Portfolio QA Bugs** | Initial sanitized build shipped `6` SVGs (`E03`–`E08`) with unescaped `&` XML errors and mobile header wrap overflow (`434 px > 375 px`). | Insisted on real multi-viewport Chromium checks before accepting deliverables. | Added programmatic XML escaping + `ElementTree` assertions in build/scanner and mobile title wrap (`0` overflow). |

---

## 3. Responsibility Attribution Matrix (Section 5)

| Dimension | Ownership | Verifiable Evidence |
| :--- | :--- | :--- |
| **Problem identification** | **Shared (Human + AI)** | Gabriel identified storefront initiative, Pix post-order gaps, e-mail reality, and UI bugs; agents/scripts surfaced `JSON-LD` weight anomalies, HTTP `401/404`, and CSS overflows. |
| **Methodology design** | **Gabriel Gomes da Silva (with AI structuring support)** | Senior Data Engineer framing, Phase 1 vs. Phase 2 access boundaries, checkpoints, and 3-tier filtering. |
| **Technical decisions** | **Gabriel Gomes da Silva** | Single self-contained HTML architecture, environment segregation, strict publish lock, and modular contract boundaries. |
| **Code production** | **AI under human specification and review** | Python builders/scanners, HTML5/CSS3/JS code, and SVG diagrams written by agents and corrected per Gabriel's review. |
| **Critical review** | **Gabriel Gomes da Silva + Cross-Verification** | Factual corrections (e-mails, Pix limits), scope rejections, and anti-hallucination audits. |
| **Testing** | **Agent (Static + Chromium) + Gabriel (Real PC isolated check)** | `etapa2_testes_estaticos.py`, `verificar_vazamento_github.py`, browser subagents, and Gabriel's test inside `TESTE_CANDIDATO_PAINEL_UNICO\`. |
| **Final approval** | **Gabriel Gomes da Silva (and Client for external deploy)** | Human approval gated official promotion (`10_`), while client + author lock guards GitHub publication (`11_`). |
