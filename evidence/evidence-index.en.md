# Evidence Index & Classification (Audit Fix 9.3 — Categories A–E)

> **[🇧🇷 Português (PT-BR)](./evidence-index.md) | [🇺🇸 English (EN)](./evidence-index.en.md)**  
> **Transparency Rule (Section 9.3):** No synthetic diagram in this repository shall ever be presented as an original store screenshot. Each evidentiary category is classified below with origin, purpose, limitations, and custody location.

---

## Project-Wide Evidence Taxonomy

### A. Private Original Evidence (Excluded from This Repository)
- **Origin:** `7` real `.jpg` storefront captures taken during Phase 1 (PII-masked) + `2` original private Markdown project diaries + `.pdf`/`.docx` Authorization Term and executive diagnosis files delivered to store management.
- **Purpose:** Primary private proof of observed defects and cryptographic chain of custody for the client.
- **Limitations:** Expose real branding, product photography, storefront layout, and operational specifics.
- **Custody location:** Private local workstation directories (`99_PRIVADO_DIARIO_DO_PROJETO\DIARIO_ORIGINAL_IMUTAVEL/`, `BACKUP_ORIGINAL_IMUTAVEL_PACOTE_EXECUTIVO/`, and `10_PACOTE_EXECUTIVO_GESTORA_OFFLINE\PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html`) under `SHA-256` verification. **Strictly forbidden in public repositories.**

### B. Synthetic Evidence (Published in [`synthetic-diagrams/`](./synthetic-diagrams/))
- **Origin:** `7` vector `.svg` diagrams built programmatically from scratch in Python (`720×420 px`) and validated through `xml.etree.ElementTree`.
- **Purpose:** Technically illustrate `JSON-LD` schemas, HTTP error codes, `390×844` mobile layout collisions, and WCAG contrast issues for recruiters without exposing client identity or raw imagery.
- **Limitations:** Schematic technical representations constructed for anonymization; not raw storefront screenshots.

| ID | Store (Anonymized) | Severity | Synthetic Diagram File | Technical Finding Illustrated |
| :---: | :--- | :---: | :--- | :--- |
| **E01** | Store B (Eveningwear) | **Critical (P0)** | [`E01_schema_weight_anomaly.svg`](./synthetic-diagrams/E01_schema_weight_anomaly.svg) | `SKU-B01` (`1080 KGM` = `1,080 kg`) and `SKU-B02` (`1500 KGM` = `1,500 kg`) exceed postal `30 kg` ceilings (vs. `SKU-B04` `0.62 KGM` control). |
| **E03** | Store A (Casual Fashion) | **High (P1)** | [`E03_transactional_email_audit.svg`](./synthetic-diagrams/E03_transactional_email_audit.svg) | `2` registration transactional e-mails lacking store logo, return-to-store CTAs, and custom domain sender. |
| **E04** | Store B (Eveningwear) | **Medium (P2)** | [`E04_mobile_390_collision.svg`](./synthetic-diagrams/E04_mobile_390_collision.svg) | Mobile `390×844` viewport with fixed cookie bar obscuring Pix pricing and touch targets `< 44 px`. |
| **E05** | Store A (Casual Fashion) | **Medium (P2)** | [`E05_desktop_overflow_search.svg`](./synthetic-diagrams/E05_desktop_overflow_search.svg) | Search magnifier overlapping input placeholder and desktop horizontal overflow clipping footer SSL seal. |
| **E06** | Store A (Casual Fashion) | **Medium (P2)** | [`E06_wcag_contrast_banner.svg`](./synthetic-diagrams/E06_wcag_contrast_banner.svg) | Promotional banner rendering white typography over light background (`~1.3:1` vs. WCAG AA `4.5:1`). |
| **E07** | Both Stores (A & B) | **Medium / High** | [`E07_out_of_stock_rupture.svg`](./synthetic-diagrams/E07_out_of_stock_rupture.svg) | Low-contrast `ESGOTADO` (Sold Out) state and `38.9%` (`7/18`) out-of-stock ratio on Store B featured showcase. |
| **E08** | Store A (Casual Fashion) | **Baseline Strength** | [`E08_mobile_pdp_baseline.svg`](./synthetic-diagrams/E08_mobile_pdp_baseline.svg) | Positive reference baseline: clean mobile PDP, size guide, and `4` delivery methods when SKU weights use `kg`. |

### C. Derived Metrics and Quantitative Results
- **Origin:** Single JSON source reconciliation and runtime calculations inside `index.html` (`48` raw findings → `35` actionable improvements = `28` Base + `7` Conditional; `20` Store A + `15` Store B; `2/7/19/7` severities; `38.9%` out-of-stock rate).
- **Purpose:** Quantify feasible scope, priorities, and impact with exact `1:1` parity across tables, KPI cards, and SVG charts.
- **Limitations:** Reflect Phase 1 external read-only scope; do not claim post-implementation production revenue impact (`0` changes applied to live stores).

### D. Technical Testing Evidence
- **Origin:** Outputs from `verificar_vazamento_github.py` (`EXIT CODE 0`), `etapa2_testes_estaticos.py`, live headless Chromium subagents (`1280×800`, `768×1024`, `390×844`), and local copy check by Gabriel.
- **Purpose:** Prove zero JS console errors, proper SVG rendering, zero mobile horizontal overflow, and zero secret/PII leaks.
- **Limitations:** CLI `node --check`, `page.emulateMedia('print')`, and native physical Microsoft Edge and Safari runs were unavailable inside the sandbox and are logged transparently in [`../tests/public-validation-checklist.en.md`](../tests/public-validation-checklist.en.md).

### E. Retrospective Accounts
- **Origin:** Authorial statement by Gabriel Gomes da Silva logged on `14/12/2026` describing the social-media observation, spontaneous audit initiative, and `~25-hour` intensive development estimate (`docs/journey-journal.en.md`, Parts I and VIII).
- **Purpose:** Contextualize personal initiative and human authorship without fabricating client requests or post logs.
- **Limitations:** `~25-hour` duration is author-reported rather than independently timed; source posts are not republished to uphold anonymization.
