# E-commerce Data Quality, Telemetry & UX Audit — Case Study & Portfolio

> **[🇧🇷 Português (PT-BR)](./README.md) | [🇺🇸 English (EN)](./README.en.md)**  
> **Autor:** Gabriel Gomes da Silva — Engenharia de Dados & Auditoria Digital  
> **Modelo de Engenharia:** Human-LLM Collaborative Engineering (Supervisão Humana + Agentes sob Governança)  
> **Status:** Pacote público **100% sanitizado (LGPD)** | **Publicado no GitHub Pages** (mediante autorização da contratante)  
> **Painel Interativo Ao Vivo (Bilíngue `PT/EN`):** [https://gomesai.github.io/ecommerce-data-quality-ux-audit/](https://gomesai.github.io/ecommerce-data-quality-ux-audit/)  
> **Repositório GitHub:** [https://github.com/GOMESAI/ecommerce-data-quality-ux-audit](https://github.com/GOMESAI/ecommerce-data-quality-ux-audit)

---

## Visão Executiva para Recrutadores

Este repositório documenta a auditoria técnica, a engenharia de dados e a consolidação de interface conduzidas sobre duas operações brasileiras de e-commerce de moda (**Loja A — Moda Casual** e **Loja B — Moda Festa**, anonimizadas) em arquitetura SaaS padrão. O trabalho originou-se de uma iniciativa espontânea em rede social e desenvolveu-se em ciclo intensivo de aproximadamente `25 horas` *(relato retrospectivo do autor registrado em `14/12/2026`, não medição independente)*.

### Principais Métricas Reconciliadas
- **Funil de Viabilidade:** `48` achados técnicos brutos em `8` frentes → **`35` melhorias acionáveis** (`20` Loja A + `15` Loja B), filtrando `13` limitações de núcleo fechado/terceiros (`0` executadas em produção até Fase 2).
- **Severidade:** `2` Críticas (`5,7%`), `7` Altas (`20,0%`), `19` Médias (`54,3%`) e `7` Baixas (`20,0%`).
- **Camada de Execução:** `28` ações (`80,0%`) no Escopo Base (painel/CSS) + `7` ações (`20,0%`) Condicionadas a acesso ao tema/plano.
- **Data Quality (`JSON-LD`):** detecção de pesos cadastrados em `1080 KGM` (`1.080 kg`) e `1500 KGM` (`1.500 kg`) frente ao teto de `30 kg` dos Correios e ao SKU controle `0.62 KGM` (`0,62 kg`), bloqueando PAC e SEDEX.
- **Telemetria & Catálogo:** detecção via `networkRequests()` de `HTTP 404` (eventos Meta), `HTTP 401` (feed social) e ruptura de `38,9%` (`7/18`) na vitrine Destaques.
- **Engenharia de Software:** evolução de `20` arquivos/ZIP (`868.018` B) para painel executivo offline único (`443.042` B; `0` CDNs, `0` erros JS em `1280×800`, `768×1024` e `390×844`) + edição sanitizada bilíngue em [`index.html`](./index.html).

---

## Navegação Bilíngue Completa (Seções 8, 10 e 11)

| Português (PT-BR) | English (EN) | Finalidade |
| :--- | :--- | :--- |
| [`index.html`](./index.html) | *(alternador `🌐 EN/PT` no topo)* | Painel interativo autossuficiente (12 seções, KPIs dinâmicos, SVGs, `Ctrl+K`, CSV e `@media print`). |
| [`docs/journey-journal.md`](./docs/journey-journal.md) | [`docs/journey-journal.en.md`](./docs/journey-journal.en.md) | **Jornal da Jornada (8 Partes):** origem espontânea, prompts, bugs, correções e métricas. |
| [`docs/case-study.md`](./docs/case-study.md) | [`docs/case-study.en.md`](./docs/case-study.en.md) | **Estudo de Caso completo (17 seções)** — narrativa técnica verificável. |
| [`docs/methodology.md`](./docs/methodology.md) | [`docs/methodology.en.md`](./docs/methodology.en.md) | Metodologia de Engenharia de Dados em 8 frentes, dupla passagem e filtro de 3 faixas. |
| [`docs/technology-inventory.md`](./docs/technology-inventory.md) | [`docs/technology-inventory.en.md`](./docs/technology-inventory.en.md) | Inventário tecnológico em 5 classificações com evidência e participação. |
| [`docs/human-llm-collaboration.md`](./docs/human-llm-collaboration.md) | [`docs/human-llm-collaboration.en.md`](./docs/human-llm-collaboration.en.md) | Engenharia Humano–LLM: fluxo de 10 etapas, erros corrigidos e matriz de atribuição. |
| [`docs/technical-decisions.md`](./docs/technical-decisions.md) | [`docs/technical-decisions.en.md`](./docs/technical-decisions.en.md) | **Technical Decision Record (`TDR-01` a `TDR-10`)** com justificativas e validações. |
| [`docs/testing-and-validation.md`](./docs/testing-and-validation.md) | [`docs/testing-and-validation.en.md`](./docs/testing-and-validation.en.md) | Evolução do painel, bugs, HTML vs. ZIP e tabela de portabilidade. |
| [`docs/DATA_SANITIZATION_POLICY.md`](./docs/DATA_SANITIZATION_POLICY.md) | [`docs/DATA_SANITIZATION_POLICY.en.md`](./docs/DATA_SANITIZATION_POLICY.en.md) | Política de privacidade, indexação vs. acesso, reidentificação e `6` autorizações. |
| [`evidence/evidence-index.md`](./evidence/evidence-index.md) | [`evidence/evidence-index.en.md`](./evidence/evidence-index.en.md) | Classificação A–E e catálogo dos `7` [diagramas SVG sintéticos](./evidence/synthetic-diagrams/). |
| [`tests/public-validation-checklist.md`](./tests/public-validation-checklist.md) | [`tests/public-validation-checklist.en.md`](./tests/public-validation-checklist.en.md) | Checklist automatizado e ao vivo validando o pacote bilíngue. |

---

## Nota de Segurança, Indexação e Publicação
O arquivo [`robots.txt`](./robots.txt) e as tags `<meta name="robots">` tratam apenas de rastreamento/indexação por buscadores — **não garantem desindexação absoluta, privacidade ou controle de acesso**. Como o repositório está publicado em GitHub Pages público mediante autorização da contratante, todo o conteúdo segue integralmente sanitizado contra reidentificação.

© 2026 **Gabriel Gomes da Silva** — Engenharia de Dados & Auditoria Digital.  
*Estudo de caso anonimizado conforme LGPD (Lei nº 13.709/2018). Diários privados originais, capturas reais, contratos e valores comerciais permanecem em custódia privada fora deste repositório.*
