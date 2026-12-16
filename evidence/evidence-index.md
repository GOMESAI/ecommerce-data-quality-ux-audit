# Índice e Classificação de Evidências (Ajuste 9.3 — Categorias A–E)

> **[🇧🇷 Português (PT-BR)](./evidence-index.md) | [🇺🇸 English (EN)](./evidence-index.en.md)**  
> **Regra de Transparência (Seção 9.3):** Nenhuma evidência sintética deste repositório deve ser interpretada como captura fotográfica original da loja. Cada classe probatória é separada abaixo com origem, finalidade, limitações e local de custódia.

---

## Classificação Geral das Evidências do Projeto

### A. Evidências Originais Privadas (Fora deste Repositório)
- **Origem:** `7` capturas fotográficas reais em `.jpg` obtidas na Fase 1 (com mascaramento de PII) + `2` diários originais em Markdown + arquivos `.pdf`/`.docx` do Termo e diagnóstico executivo entregues à gestora.
- **Finalidade:** Lastro comprobatório privado das falhas observadas e custódia criptográfica para a contratante.
- **Limitações:** Contêm layout, marca, fotos de produtos e contexto operacional real da cliente.
- **Local de custódia:** Ambiente privado local da estação de trabalho (`99_PRIVADO_DIARIO_DO_PROJETO\DIARIO_ORIGINAL_IMUTAVEL/`, `BACKUP_ORIGINAL_IMUTAVEL_PACOTE_EXECUTIVO/` e `10_PACOTE_EXECUTIVO_GESTORA_OFFLINE\PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html`) com verificação `SHA-256`. **Proibidas em repositório público.**

### B. Evidências Sintéticas (Publicadas em [`synthetic-diagrams/`](./synthetic-diagrams/))
- **Origem:** `7` diagramas vetoriais `.svg` gerados programaticamente do zero em Python (`720×420 px`) e validados com parser XML `ElementTree`.
- **Finalidade:** Demonstrar tecnicamente a recrutadores os schemas `JSON-LD`, códigos HTTP, sobreposições de viewport `390×844` e razões de contraste sem expor identidade visual ou fotos da loja.
- **Limitações:** São representações técnicas esquemáticas criadas para anonimização; não reproduzem fotografias nem layout comercial original.

| ID | Loja (Anonimizada) | Severidade | Arquivo Sintético | Síntese Técnica Representada |
| :---: | :--- | :---: | :--- | :--- |
| **E01** | Loja B (Moda Festa) | **Crítica (P0)** | [`E01_schema_weight_anomaly.svg`](./synthetic-diagrams/E01_schema_weight_anomaly.svg) | `SKU-B01` (`1080 KGM` = `1.080 kg`) e `SKU-B02` (`1500 KGM` = `1.500 kg`) acima do teto `30 kg` dos Correios (vs. controle `SKU-B04` `0.62 KGM`). |
| **E03** | Loja A (Moda Casual) | **Alta (P1)** | [`E03_transactional_email_audit.svg`](./synthetic-diagrams/E03_transactional_email_audit.svg) | Fluxo de `2` e-mails transacionais de cadastro sem logotipo, sem CTAs de retorno e com remetente padrão da plataforma. |
| **E04** | Loja B (Moda Festa) | **Média (P2)** | [`E04_mobile_390_collision.svg`](./synthetic-diagrams/E04_mobile_390_collision.svg) | Viewport `390×844` com faixa fixa de cookies cobrindo preço Pix e botões `< 44 px`. |
| **E05** | Loja A (Moda Casual) | **Média (P2)** | [`E05_desktop_overflow_search.svg`](./synthetic-diagrams/E05_desktop_overflow_search.svg) | Colisão da lupa no input de pesquisa e overflow horizontal recortando selo SSL no rodapé. |
| **E06** | Loja A (Moda Casual) | **Média (P2)** | [`E06_wcag_contrast_banner.svg`](./synthetic-diagrams/E06_wcag_contrast_banner.svg) | Banner promocional com tipografia branca sobre fundo claro (`~1.3:1` vs. mínimo WCAG AA `4.5:1`). |
| **E07** | Ambas as Lojas (A & B) | **Média / Alta** | [`E07_out_of_stock_rupture.svg`](./synthetic-diagrams/E07_out_of_stock_rupture.svg) | Botão `ESGOTADO` de baixo contraste e ruptura de `38,9%` (`7/18`) na vitrine Destaques da Loja B. |
| **E08** | Loja A (Moda Casual) | **Ponto Forte** | [`E08_mobile_pdp_baseline.svg`](./synthetic-diagrams/E08_mobile_pdp_baseline.svg) | Referência positiva: PDP mobile limpa, tabela de medidas e `4` modalidades de entrega quando peso está em `kg`. |

### C. Métricas e Resultados Derivados
- **Origem:** Reconciliação da fonte única JSON e funções runtime em `index.html` (`48` achados brutos → `35` ações = `28` Base + `7` Condicionadas; `20` Loja A + `15` Loja B; `2/7/19/7` criticidades; `38,9%` ruptura).
- **Finalidade:** Quantificar escopo viável, prioridades e taxa de impacto com consistência matemática `1:1` entre tabelas, cards e gráficos SVG.
- **Limitações:** Refletem o recorte da Fase 1 pública; não representam medições de receita pós-implementação em produção (`0` alterações aplicadas nas lojas).

### D. Evidências de Testes Técnicos
- **Origem:** Execuções de `verificar_vazamento_github.py` (`EXIT CODE 0`), `etapa2_testes_estaticos.py`, inspeções via subagentes Chromium (`1280×800`, `768×1024`, `390×844`) e validação local por Gabriel em pasta isolada.
- **Finalidade:** Comprovar funcionamento offline sem erros JS, renderização SVG, ausência de overflow horizontal mobile e ausência de vazamentos.
- **Limitações:** Testes de CLI `node --check`, `page.emulateMedia('print')` e execução direta em Microsoft Edge e Safari não estavam disponíveis na sandbox e permanecem documentados em [`../tests/public-validation-checklist.md`](../tests/public-validation-checklist.md).

### E. Relatos Retrospectivos
- **Origem:** Declaração autoral de Gabriel Gomes da Silva registrada em `14/12/2026` sobre a descoberta nas redes sociais, a iniciativa espontânea e a estimativa de `~25 horas` de desenvolvimento intensivo (`docs/journey-journal.md`, Parte I e VIII).
- **Finalidade:** Contextualizar a motivação empreendedora, a iniciativa humana e o processo autoral sem atribuir à contratante solicitações inexistentes.
- **Limitações:** Duração de `~25 horas` informada pelo autor sem medição independente automatizada; postagens originais não republicadas para preservar anonimização.
