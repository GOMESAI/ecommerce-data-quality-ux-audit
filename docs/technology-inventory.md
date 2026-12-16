# Inventário Tecnológico & Competências Comprovadas (Seção 4)

> **[🇧🇷 Português (PT-BR)](./technology-inventory.md) | [🇺🇸 English (EN)](./technology-inventory.en.md)**  
> **Regra de Integridade:** Nenhuma tecnologia abaixo foi listada apenas por citação teórica. Cada item indica sua categoria exata de uso, a evidência concreta no projeto e o nível de participação humana (em consonância com [`journey-journal.md`](./journey-journal.md)).

---

## Classificações Adotadas
1. **Efetivamente utilizada** — empregada diretamente nos artefatos produzidos e validados.
2. **Utilizada com assistência de LLM** — desenvolvida/refinada no ciclo iterativo Humano–LLM com validação humana posterior.
3. **Apenas analisada ou pesquisada** — avaliada durante a auditoria das lojas ou viabilidade técnica, sem escrita direta de código nela.
4. **Planejada, mas ainda não implementada** — prevista para execução apenas após autorização da Fase 2/implementação.
5. **Cuja utilização precisa de confirmação** — inferida externamente ou pendente de acesso administrativo interno.

---

## 1. Desenvolvimento e Interfaces

| Tecnologia | Classificação | Evidência no Projeto | Participação Demonstrada |
| :--- | :--- | :--- | :--- |
| **HTML5 Semântico** | Utilizada com assistência de LLM | `PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html` (`12` seções) e `index.html` | Definição de arquitetura single-file e validação visual/estrutural em navegador |
| **CSS3 (Grid, Flexbox, `@media print`, CSS Vars)** | Utilizada com assistência de LLM | Estilos inline, modo Claro/Escuro, layout de impressão e correção mobile `390×844` | Identificação de overflow no cabeçalho mobile e validação multi-viewport |
| **JavaScript (ES6+ Vanilla, DOM, Blob API)** | Utilizada com assistência de LLM | Roteamento por hash, KPIs dinâmicos (`computeStats`), filtros, CSV e Blob download | Auditoria de zero erros no console e validação funcional de todos os controles |
| **SVG Vetorial Inline & Data URI** | Utilizada com assistência de LLM | `2` gráficos dinâmicos + `7` diagramas em `evidence/synthetic-diagrams/` | Detecção de falha XML (`&` não escapado) e exigência de validação `ElementTree` |
| **Acessibilidade Básica (`aria-*`, foco/teclado)** | Utilizada com assistência de LLM | Navegação `Ctrl+K`, lightbox `←`/`→`/`Esc`, `aria-label` e contraste | Revisão de legibilidade e testes interativos por teclado |

---

## 2. Engenharia, Automação e Qualidade

| Tecnologia / Prática | Classificação | Evidência no Projeto | Participação Demonstrada |
| :--- | :--- | :--- | :--- |
| **Python 3.12 (Scripts de Build & Auditoria)** | Utilizada com assistência de LLM | Scripts modulares de geração HTML/DOCX/PDF, backup, verificação e scanner LGPD | Especificação de regras de paridade (`48/35/28+7`) e critérios de aceite |
| **Criptografia de Integridade (`SHA-256`)** | Efetivamente utilizada | Manifestos de backup imutável e cadeia de custódia das evidências | Exigência de rastreabilidade ponta a ponta entre original e derivada |
| **Processamento de Imagem (*Pillow* Lanczos)** | Utilizada com assistência de LLM | Padronização web das capturas privadas (`max-w 720 px`, JPEG Q72) | Solução para eliminar travamentos de carga em HTMLs pesados |
| **Geração Documental (`OpenXML` & `PDF 1.4`)** | Utilizada com assistência de LLM | Minuta contratual e Termos editáveis preservados no ambiente privado | Definição de cláusulas modulares e campos de conferência |
| **PowerShell 5.1 (Automação Windows)** | Efetivamente utilizada | Conferência de hashes (`Get-FileHash`), inventário e limpeza controlada | Execução e validação local no ambiente Windows |
| **Git / GitHub Pages (Previsão de Deploy)** | Planejada, ainda não implementada | Guias locais + `.gitignore` / `.nojekyll` em `ecommerce-data-quality-ux-audit/` | Bloqueio explícito mantendo `.git` ausente até autorização formal |

---

## 3. Dados, Telemetria e Auditoria E-commerce

| Tecnologia / Conceito | Classificação | Evidência no Projeto | Participação Demonstrada |
| :--- | :--- | :--- | :--- |
| **Dados Estruturados (`JSON-LD` / `Schema.org`)** | Efetivamente utilizada | Auditoria de `weight` (`1080 KGM` vs. `0.62 KGM`) e catálogo | Diagnóstico sob ótica de Engenharia de Dados e qualidade cadastral |
| **Inspeção HTTP & Telemetria (`networkRequests`)** | Efetivamente utilizada | Detecção de `HTTP 404` (Meta), `HTTP 401` (feed social) e fluxos | Análise crítica de falhas de rastreamento |
| **Data Quality & Reconciliação (`JSON` / `CSV`)** | Efetivamente utilizada | Consolidação `48` → `35` ações e eliminação de duplicidades | Identificação de divergências numéricas e filtro de solucionabilidade |
| **Google Analytics 4 / Meta Pixel / CAPI** | Apenas analisada ou pesquisada *(e utilização interna precisa de confirmação)* | Eventos externos não detectados na Loja A; `HTTP 404` observado na Loja B | Classificação rigorosa como *não detectado externamente* até Fase 2 |
| **CLI de Tema / FTP SaaS** | Planejada / Apenas analisada | Viabilidade dos `7` itens condicionados de tema (Escopo Condicionado) | Separação entre escopo garantido e dependente de plano |

---

## 4. Inteligência Artificial e Governança

| Tecnologia / Prática | Classificação | Evidência no Projeto | Participação Demonstrada |
| :--- | :--- | :--- | :--- |
| **Engenharia de Prompts & Orquestração por Checkpoints** | Efetivamente utilizada | Prompts estruturados com travas humanas, auditoria e dupla passagem | Autoria integral das diretrizes e critérios de aprovação por etapa |
| **Agentes LLM & Subagente Browser Instrumentado** | Efetivamente utilizada | Navegação remota E2E e QA automatizada Desktop/Tablet/Mobile | Supervisão contínua, teste assistido paralelo e rejeição de falhas |
| **Validação Anti-Alucinação & Scanner LGPD** | Efetivamente utilizada | Erratas documentadas e `verificar_vazamento_github.py` | Correção de dados reais (e-mails/prints) e bloqueio contra vazamentos |
