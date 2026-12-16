# TECHNICAL DECISION RECORD — DECISÕES DE ARQUITETURA E DESENVOLVIMENTO

> **[🇧🇷 Português (PT-BR)](./technical-decisions.md) | [🇺🇸 English (EN)](./technical-decisions.en.md)**  
> **Nota Metodológica:** Registros `TDR-01` a `TDR-10` estruturados em análise técnica retrospectiva fiel às entradas cronológicas do diário privado e aos artefatos verificados no projeto (complementados por [`journey-journal.md`](./journey-journal.md)).

---

### TDR-01 — Separação Física entre Auditoria Pública (Fase 1) e Interna (Fase 2)
- **Data:** Dezembro/2026
- **Contexto:** Necessidade de diagnosticar duas lojas sem possuir credenciais nem expor dados de clientes.
- **Problema:** Risco jurídico (LGPD) e operacional de acessar áreas administrativas sem autorização formal prévia.
- **Alternativas consideradas:** Solicitar senha principal antecipadamente vs. limitar a Fase 1 à observabilidade pública somente-leitura.
- **Solução escolhida:** Dividir em Fase 1 pública + Termo de Autorização Documentada para Fase 2-A (leitura) / 2-B (execução com menor privilégio).
- **Justificativa:** Protege cliente e profissional e evita solicitar credenciais sem escopo de viabilidade fechado.
- **Responsável pela decisão:** Gabriel Gomes da Silva.
- **Participação do LLM:** Estruturação técnica das `8` frentes públicas e redação do fluxo 2-A / 2-B.
- **Consequências positivas:** Zero exposição de PII e zero impacto em produção.
- **Limitações:** Métricas internas (como configuração de GA4 não visível na rede pública) ficam pendentes até Fase 2-A.
- **Evidência:** Estrutura de checkpoints e template sanitizado na Seção 11 de [`index.html`](../index.html).
- **Testes de validação:** Auditoria contínua de zero alterações em produção durante todo o projeto.

---

### TDR-02 — Regra de Dupla Passagem e Filtro de Solucionabilidade em 3 Faixas
- **Data:** Dezembro/2026
- **Contexto:** Diagnóstico inicial apresentou falsos positivos pontuais e itens insolúveis em checkout fechado.
- **Problema:** Prometer correções impossíveis no núcleo SaaS ou basear decisões em observações únicas de navegador.
- **Alternativas consideradas:** Entregar lista bruta de `48` achados vs. filtrar o que é realmente acionável.
- **Solução escolhida:** Revalidação em segunda sessão independente + classificação em 3 faixas, apresentando à gestora somente as `35` melhorias acionáveis.
- **Justificativa:** Garante rigor científico e transparência comercial/técnica.
- **Responsável pela decisão:** Gabriel Gomes da Silva (revisão rigorosa) e agente executor.
- **Participação do LLM:** Execução da segunda passagem e tabulação de erratas.
- **Consequências positivas:** Eliminação de falsos positivos (sitemap e *lazy-load*) e alinhamento `1:1` entre escopo e viabilidade.
- **Limitações:** Exige tempo adicional de rechecagem antes de cada relatório.
- **Evidência:** Reconciliação `48 → 35` (`28` Escopo Base + `7` Condicionadas) em [`case-study.md`](./case-study.md).
- **Testes de validação:** Verificação cruzada numérica automatizada em todas as matrizes e scripts de build.

---

### TDR-03 — Fonte Única de Verdade em JSON (`dataset mestre` → Painéis)
- **Data:** Dezembro/2026
- **Contexto:** Versões iniciais mantinham números duplicados entre CSV, PDF e painéis HTML distintos (`47` vs `48`, `18` vs `16`).
- **Problema:** Divergências manuais entre indicadores de documentos diferentes.
- **Alternativas consideradas:** Atualizar manualmente cada HTML vs. centralizar um JSON mestre alimentando geradores Python.
- **Solução escolhida:** Build-time generation a partir de fonte estruturada única + recálculo dinâmico em JavaScript (`computeStats`).
- **Justificativa:** Impede divergência entre KPIs, gráficos SVG e tabela detalhada.
- **Responsável pela decisão:** Arquitetura sugerida na auditoria integral e aprovada por Gabriel.
- **Participação do LLM:** Implementação do pipeline de build e função JS de cálculo dinâmico.
- **Consequências positivas:** Consistência matemática automática (`35 = 20 + 15`, `2/7/19/7`, `28 + 7`).
- **Limitações:** Requer executar o script gerador quando o JSON mestre é atualizado.
- **Evidência:** Função `computeStats()` e tabela da Seção 8 em [`index.html`](../index.html).
- **Testes de validação:** Filtro dinâmico validado no Chromium para `ALL`, `Loja A` e `Loja B`.

---

### TDR-04 — Arquitetura HTML5 Autossuficiente Zero-Dependências para Uso Offline (`file://`)
- **Data:** Dezembro/2026
- **Contexto:** A gestora precisa abrir o painel por duplo clique em outro computador sem Node, Python, servidor web ou internet.
- **Problema:** Uso de `fetch()` em arquivos locais `.json` sofre bloqueio CORS em `file://`; pacotes com múltiplas pastas quebram quando apenas o `.html` é copiado.
- **Alternativas consideradas:** Servidor local empacotado vs. pacote com `20` arquivos em ZIP vs. **arquivo HTML único com CSS, JS, dados e mídia embutidos**.
- **Solução escolhida:** Consolidação total em arquivo HTML5 único (`PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html`, `443.042` B) com `fetch()` e CDNs eliminados, e Blob downloads internos.
- **Justificativa:** Portabilidade imediata por duplo clique em qualquer computador desktop.
- **Responsável pela decisão:** Gabriel Gomes da Silva.
- **Participação do LLM:** Engenharia de incorporação Base64 (imagens e binários PDF/DOCX na edição da gestora) e Blob download.
- **Consequências positivas:** Funciona isoladamente (`1` arquivo, `1` requisição HTTP, `0` dependências externas).
- **Limitações:** Navegadores móveis podem restringir downloads Blob em esquema `file://` local, exigindo hospedagem HTTPS caso se deseje abertura direta no celular.
- **Evidência:** Seção 8 e Seção 12 de [`testing-and-validation.md`](./testing-and-validation.md).
- **Testes de validação:** Isolamento estrito em diretório contendo apenas `1` arquivo e validação ao vivo no Chromium.

---

### TDR-05 — Otimização Visual Web (`720 px`, Lanczos Q72) e Separação de Custódia `SHA-256`
- **Data:** Dezembro/2026
- **Contexto:** HTMLs pesados anteriores geravam `ERR_CONNECTION_RESET` em servidores simples locais e havia divergência de hashes entre capturas originais e versões web.
- **Problema:** Tratar hash da imagem comprimida como se fosse o original viola rastreabilidade forense.
- **Alternativas consideradas:** Usar imagens sem compressão (> `5 MB`) vs. comprimir sem registrar transformação vs. documentar dupla custódia SHA-256.
- **Solução escolhida:** Padronizar imagens otimizadas para web (`720 px` Q72) e criar tabela explícita diferenciando `SHA-256 Original` vs. `SHA-256 Incorporada` (e omitir ambos na edição sanitizada de portfólio).
- **Justificativa:** Desempenho fluido mantendo transparência integral sobre transformações de evidências.
- **Responsável pela decisão:** Gabriel Gomes da Silva + Auditoria de Rastreabilidade.
- **Participação do LLM:** Pipeline Pillow (`LANCZOS`) e checagem criptográfica Base64.
- **Consequências positivas:** Redução expressiva de payload e custódia auditável.
- **Limitações:** Exige preservar os arquivos originais em backup imutável separado.
- **Evidência:** Tabela de rastreabilidade na Seção 7 de [`index.html`](../index.html) e [`evidence-index.md`](../evidence/evidence-index.md).
- **Testes de validação:** Conferência bit a bit de `7/7` imagens decodificadas do HTML privado contra o backup.

---

### TDR-06 — Esclarecimento Inequívoco da Notação de Pesos (`1080 KGM` e `1500 KGM` vs. `0.62 KGM`)
- **Data:** Dezembro/2026
- **Contexto:** Dados públicos `JSON-LD` exibem `1080 KGM` e `1500 KGM`, enquanto na convenção brasileira ponto/vírgula pode gerar leitura ambígua.
- **Problema:** Risco de interpretar equivocadamente `1.080 kg` como `1,08 kg` ou alterar o banco sem pesagem real.
- **Alternativas consideradas:** Arredondar para gramas presumidas vs. explicitar valor literal e unidade `KGM`, comparando com SKU controle e registrando pendência física.
- **Solução escolhida:** Documentar literalmente `1080 KGM` (`1.080 kg`) e `1500 KGM` (`1.500 kg`) frente ao controle `0.62 KGM` (`0,62 kg`), exigindo pesagem física em balança na Fase 2.
- **Justificativa:** Fidelidade aos dados brutos observados sem suposições operacionais.
- **Responsável pela decisão:** Auditoria Técnica + Aprovação de Gabriel.
- **Participação do LLM:** Extração do `JSON-LD` e atualização do texto explicativo na Seção 5 e Diagrama `E01`.
- **Consequências positivas:** Elimina ambiguidade de leitura executiva e técnica.
- **Limitações:** Peso físico exato da peça com embalagem depende da Fase 2.
- **Evidência:** Bloco de estudo de caso na Seção 5 de [`index.html`](../index.html) e [`E01_schema_weight_anomaly.svg`](../evidence/synthetic-diagrams/E01_schema_weight_anomaly.svg).
- **Testes de validação:** Inspeção textual e renderização visual no painel.

---

### TDR-07 — Substituição do `overflow-x: clip` Global por Correção na Origem do Layout
- **Data:** Dezembro/2026
- **Contexto:** CSS legado e título de topo no mobile extrapolavam a largura de tela (`375,2 px`).
- **Problema:** Aplicar `overflow-x: hidden` global mascara bugs em vez de corrigi-los e pode quebrar elementos fixos/rolagem.
- **Alternativas consideradas:** Esconder via `overflow-x: clip` em `html/body` vs. ajustar diretamente os elementos excedentes.
- **Solução escolhida:** Removido `overflow-x: clip` global no staging e ajustado `.ws-brand-title` (`white-space: normal`, `flex: 1`, `min-width: 0`) em `@media (max-width: 768px)`.
- **Justificativa:** Resolução estrutural de layout sem efeitos colaterais.
- **Responsável pela decisão:** Diretriz arquitetural executada e aprovada por Gabriel.
- **Participação do LLM:** Diagnóstico por *boundingBox* em Chromium mobile (`390×844`) e aplicação da regra CSS.
- **Consequências positivas:** `0` elementos excedendo a viewport no mobile (`maxRight = 363,2 px <= 375,2 px`).
- **Limitações:** Requer verificação individual em eventuais adições futuras de tabelas largas (envolvidas por `.table-wrap`).
- **Evidência:** Resultados mobile em [`testing-and-validation.md`](./testing-and-validation.md).
- **Testes de validação:** Teste ao vivo pós-correção em Chromium `390×844`.

---

### TDR-08 — Escape XML Obrigatório & Validação de Schemas SVG no Pipeline de Build
- **Data:** Dezembro/2026
- **Contexto:** Primeira versão dos `7` diagramas SVG do portfólio falhou para `E03`–`E08` no navegador por `&` não escapado em títulos/subtítulos.
- **Problema:** Strings válidas em HTML quebram quando injetadas dentro de `image/svg+xml`.
- **Alternativas consideradas:** Escapar manualmente cada texto vs. aplicar sanitização programática + parser XML rigoroso em build e QA.
- **Solução escolhida:** Uso de `xml.sax.saxutils.escape` no gerador e `xml.etree.ElementTree.fromstring()` tanto no build quanto no scanner pré-commit.
- **Justificativa:** Previne regressão silenciosa de ativos vetoriais.
- **Responsável pela decisão:** Ação corretiva após falha capturada na QA ao vivo.
- **Participação do LLM:** Implementação do escape e asserção XML nos scripts.
- **Consequências positivas:** `7/7` SVGs renderizando corretamente em galeria (`445,71 × 259,99 px`) e lightbox (`720 × 420 px`).
- **Limitações:** Aplicável apenas aos SVGs gerados pelo pipeline (outros arquivos manuais também são verificados pelo scanner).
- **Evidência:** [`evidence-index.md`](../evidence/evidence-index.md) e script auditor local.
- **Testes de validação:** Scanner XML + renderização confirmada em Chromium.

---

### TDR-09 — Segregação em 4 Zonas & Mitigação Anti-Reidentificação (Seção 9.1)
- **Data:** Dezembro/2026
- **Contexto:** Preparo de estudo de caso público para recrutadores a partir de auditoria privada de cliente real.
- **Problema:** Simples troca de nome da empresa não impede reidentificação caso plataforma/tema específico, datas exatas, produtos ou promoções únicas permaneçam expostos.
- **Alternativas consideradas:** Subir versão executiva com `robots.txt` vs. construir pacote público estruturalmente sanitizado sem plataforma/tema identificáveis nem fotos/contratos.
- **Solução escolhida:** Isolar `ecommerce-data-quality-ux-audit/` com substituição total de marca, domínio, SKU, cidade, plataforma/tema (`SaaS padrão`), categorias promocionais e troca das `7` fotos por diagramas vetoriais SVG.
- **Justificativa:** Garante conformidade LGPD e protege sigilo empresarial sem perder métricas técnicas de portfólio.
- **Responsável pela decisão:** Gabriel Gomes da Silva (requisito explícito de ocultar dados sensíveis).
- **Participação do LLM:** Mapeamento de reidentificação e scanner textual/XML/comentários.
- **Consequências positivas:** `0` vazamentos detectáveis mantendo `100%` dos indicadores quantitativos.
- **Limitações:** Provedores terceiros padrão do mercado postal/analítico (ex.: Correios, GA4, Meta Pixel) permanecem apenas como referência técnica genérica do domínio brasileiro de e-commerce.
- **Evidência:** [`DATA_SANITIZATION_POLICY.md`](./DATA_SANITIZATION_POLICY.md).
- **Testes de validação:** Scanner automatizado `verificar_vazamento_github.py` (`EXIT CODE 0`).

---

### TDR-10 — Bloqueio Duplo Pré-Publicação (Autorização da Cliente + Confirmação Humana)
- **Data:** Dezembro/2026
- **Contexto:** Risco irreversível de publicar estudo de caso derivado de projeto comercial sem consentimento formal.
- **Problema:** Hospedagem gratuita em GitHub Pages torna o conteúdo acessível a qualquer portador da URL (`robots.txt` orienta rastreamento apenas, não garante desindexação nem bloqueia visitantes).
- **Alternativas consideradas:** Inicializar Git automaticamente em rascunho remoto vs. manter `.git` inexistente localmente até duplo aceite.
- **Solução escolhida:** Proibição total de `git init`/`git push` neste ciclo, documentando fluxo de autorização formal prévia da contratante + aprovação final de Gabriel.
- **Justificativa:** Governança ética, contratual e proteção jurídica irrestrita.
- **Responsável pela decisão:** Gabriel Gomes da Silva.
- **Participação do LLM:** Checklist de 10 passos pré-push e modelos de solicitação à gestora no guia local.
- **Consequências positivas:** Repositório 100% pronto localmente com risco zero de exposição prematura.
- **Limitações:** Link clicável HTTPS definitivo fica condicionado à etapa pós-autorização.
- **Evidência:** Guia metodológico local fora do diretório público + verificação `GIT_DIR_EXISTS=False`.
- **Testes de validação:** Auditoria de estrutura confirmando ausência de `.git` e ausência de repositório remoto configurado.
