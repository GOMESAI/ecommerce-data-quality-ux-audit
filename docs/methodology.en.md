# Data Engineering & Digital Audit Methodology (8 Workstreams)

> **[🇧🇷 Português (PT-BR)](./methodology.md) | [🇺🇸 English (EN)](./methodology.en.md)**  
> **Author:** Gabriel Gomes da Silva | **See also:** [`case-study.en.md`](./case-study.en.md) and [`journey-journal.en.md`](./journey-journal.en.md)

---

## 1. Operating Principle: Phase 1 (Public) vs. Phase 2 (Internal Least-Privilege)
- **Phase 1 (Read-Only External Observability):** executed without admin credentials via browser inspection and public reading of HTML markup, structured metadata (`JSON-LD`), `robots.txt`, XML sitemaps, and observable HTTP requests.
- **Phase 2 (Conditional Internal Audit):** strictly reserved for execution after a signed Authorization Term selecting **Option 2-A** (read-only internal review) or **Option 2-B** (staging/backup execution upon approval).

---

## 2. Non-Destructive Rule Zero
1. Never submit real orders in production or create financial transactions.
2. Never probe unauthorized credentials or interact with anti-bot/CAPTCHA mechanisms.
3. Use generic public postal codes (e.g., `01310-100`) for shipping calculations.
4. Empty test shopping carts at the end of every session.

---

## 3. 8-Workstream Collection Pipeline

| Workstream | Technical Focus | Audited Signals & Sample Findings |
| :--- | :--- | :--- |
| **1. Stack & Infra** | SaaS Architecture | Hosting model, shared legacy theme, and observable platform boundaries. |
| **2. Network & Telemetry** | MarTech HTTP Traffic | Inspecting `networkRequests()` revealing `HTTP 404` (Meta Store B), `HTTP 401` (social feed), and no externally visible GA4 hits. |
| **3. Data Quality** | `JSON-LD` & Catalog | Auditing `weight`, `sku`, and availability: `1080 KGM` / `1500 KGM` (> `30 kg` carrier cap) vs. `0.62 KGM` control; `38.9%` (`7/18`) out-of-stock rate on featured items. |
| **4. Technical SEO** | URLs & Metadata | Mapping mixed `www` vs. apex canonical/internal links, missing semantic `<h1>` tags, and duplicate meta descriptions. |
| **5. Assets & Media** | Images & Payloads | Tracking lazy-load rendering behavior and optimizing private captures (`720 px` JPEG Q72 under `SHA-256` custody). |
| **6. E2E Journey** | Desktop Funnel | Home → Valid/Empty Search → Filters → PDP → Shipping → Cart → Pre-Checkout Pix + transactional registration e-mails. |
| **7. Mobile UX** | `390×844` Responsiveness | Catching cookie bars covering Pix pricing, touch targets `< 44 px`, and desktop horizontal overflow. |
| **8. Legal & LGPD** | Regulatory Surface | Checking corporate registration, Terms of Use, deduplicated WhatsApp channels, and cookie consent UX. |

---

## 4. Anti-Hallucination Double-Pass Rule
Every finding identified on initial inspection underwent an **independent second-pass check** before entering definitive deliverables. Claims not reproduced during cross-verification were moved to errata logs (e.g., confirming the Store A sitemap actually held `465` valid URLs and New Arrivals images loaded cleanly after lazy-loading completed).

---

## 5. Feasibility Filter (48 Findings → 35 Actions) & Epistemic Precision
- **Tier 1 — Base Scope (`28` actions / `80.0%`):** achievable via admin panel settings and advanced CSS.
- **Tier 2 — Conditional Scope (`7` actions / `20.0%`):** dependent on theme code access under the active plan.
- **Tier 3 — Out of Scope (`13` excluded items):** closed checkout core (e.g., inability to inject custom post-Pix cancel/edit buttons), paid apps, or external DNS records—retained solely in private technical docs, never promised to management.
- **Epistemic Precision:** analytics tags unseen on public HTTP requests are strictly labeled *not externally detected* rather than claiming internal absence prior to Phase 2.
