# Privacy, Indexing, Anonymization & Authorization Policy (Sections 9.1, 9.2, and 9.5)

> **[🇧🇷 Português (PT-BR)](./DATA_SANITIZATION_POLICY.md) | [🇺🇸 English (EN)](./DATA_SANITIZATION_POLICY.en.md)**  
> **Lead:** Gabriel Gomes da Silva (Data Engineering)  
> **Legal Reference:** Brazilian General Data Protection Law (LGPD — Law No. 13.709/2018)

---

## 1. Physical Segregation Between Private and Public Trees (Section 9.4)
- **Private Structure (NEVER pushed to Git):** immutable original diaries, retrospective technical annex, raw `.jpg` captures, commercial/contractual documents, internal reports, `SHA-256` backups, local verification scripts, and governance checklists.
- **Public Structure (`ecommerce-data-quality-ux-audit/`):** bilingual `README` (`PT/EN`), sanitized HTML5 dashboard (`index.html`), case study, methodology, technology inventory, Human-LLM collaboration, technical decisions, testing & validation, sanitization policy, synthetic `.svg` diagrams, and sanitized Journey Journal.

---

## 2. Indexing Policy vs. Access Control (Audit Fix 9.1)

To eliminate common static-hosting misconceptions, this project strictly separates five distinct technical concepts:

| Concept | Accurate Technical Definition | Practical Limitation |
| :--- | :--- | :--- |
| **1. Crawling** | Discovery and fetching of URLs by automated bots (guided by `robots.txt`). | Strictly advisory; non-compliant crawlers can ignore it. |
| **2. Indexing** | Inclusion of a URL in search-engine results (controlled via `<meta name="robots" content="noindex">`). | If `robots.txt` blocks crawling (`Disallow: /`), search bots may **fail to read** `noindex` while still indexing URLs linked externally. |
| **3. Privacy** | Absence of identifiable personal or confidential business data inside delivered assets. | Must be enforced at the source via sanitization—never delegated to search-bot tags. |
| **4. Authentication** | Verifiable identity check (login/token/SSO) prior to returning useful HTTP payloads. | Absent in public free GitHub Pages static hosting. |
| **5. Public URL Access** | Anyone holding the `https://` URL can fetch the HTML and inspect all client-side assets. | **Repository rule:** everything inside `ecommerce-data-quality-ux-audit/` is safe even under open URL access. |

**Recommended Configuration:**
- **While awaiting authorization:** keep [`robots.txt`](../robots.txt) as `Disallow: /`, `<meta name="robots" content="noindex, nofollow">` in [`index.html`](../index.html), and **zero remote deployment** (`.git` absent). **Caveat:** `robots.txt` **does not guarantee de-indexing**.
- **After portfolio authorization:** switch [`robots.txt`](../robots.txt) to `Allow: /` and remove `noindex` from `index.html` if search discoverability by recruiters is desired—or, for direct *link-only* sharing, allow crawling in `robots.txt` while keeping `<meta name="robots" content="noindex, nofollow">` so search engines read the `noindex` directive. If password/SSO enforcement is required, use Zero Trust / Access authentication instead of public GitHub Pages.

---

## 3. Indirect Re-Identification Audit (Audit Fix 9.2)
Removing the company name alone does not prove anonymization if combinations of operational traits allow insiders to recognize the storefront:

| Risk Vector | Risk Assessment | Applied Mitigation (Preserving Real Metrics) |
| :--- | :--- | :--- |
| **Brand, Domains & City** | Direct identification | `Store A (Casual Fashion)`, `Store B (Eveningwear)`, `*.exemplo.com.br`, `Regional Headquarters City`. |
| **Specific SaaS Stack + Theme** | Combination enables reverse store lookups | Generalized to `SaaS E-commerce Platform (standard legacy theme)`. |
| **Product Names & Showcase Copy** | Unique SKUs or category slogans | Replaced with `SKU-B01`..`SKU-B05` and `promotional category blocks`, retaining `1080 KGM`, `1500 KGM`, `0.62 KGM`, and `38.9%` (`7/18`). |
| **Commercial Pricing & Installments** | Unique commercial terms or rules | Internal commercial prices completely removed; installment wording generalized without exclusive store rules. |
| **Exact Dates / Timestamps & Emails** | Cross-referencing operational logs | Test e-mail timestamps removed; `14/12/2026` kept solely as author retrospective log date (Section 3) and `December/2026` in dashboards. |
| **Visual Evidence** | Screenshots expose storefront branding/models | Replaced entirely by `7` clearly labeled synthetic `.svg` vector diagrams. |

---

## 4. Separation Across Six Independent Authorizations (Audit Fix 9.5)
No single authorization implies the others:

| Authorization Scope | Current State | Notes |
| :--- | :---: | :--- |
| **1. Phase 1 public read-only audit execution** | Completed read-only | Zero production edits |
| **2. Phase 2 internal administrative access** | **Pending** | Governed by separate private Term (`2-A`/`2-B`) |
| **3. Use of anonymized derived metrics/data** | **Pending formal sign-off** | Basis of this sanitized bundle |
| **4. Case-study public disclosure** | **Pending** | Not implied by delivering client report |
| **5. Publication to GitHub / GitHub Pages** | **Pending (Blocked)** | `.git` absent |
| **6. Use in professional recruiter portfolio** | **Pending** | Requires explicit client approval + author confirmation |

---

## 5. Dual Pre-Publication Audit
Every public asset must pass both automated scanning (`verificar_vazamento_github.py` requiring `EXIT CODE 0`, checking HTML comments, relative links, and SVG XML) **and mandatory human manual review**.
