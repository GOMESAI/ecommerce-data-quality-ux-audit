# Evolução do Painel, Registro de Bugs & Validação de Portabilidade (Seções 6 e 7)

> **[🇧🇷 Português (PT-BR)](./testing-and-validation.md) | [🇺🇸 English (EN)](./testing-and-validation.en.md)**  
> **Referência Narrativa:** Ver relato cronológico completo na Parte VI e Parte VII de [`journey-journal.md`](./journey-journal.md).

---

## 1. Reconstituição da Evolução do Painel Executivo

| Fase | Entregável | Arquitetura & Problemas Enfrentados | Decisão / Evolução Aplicada |
| :--- | :--- | :--- | :--- |
| **v1.0** | Três painéis HTML segregados (`06_PAINEIS...`) | Painel executivo (`605 KB` com imagens brutas) truncava carga via `http.server` simples (`ERR_CONNECTION_RESET`). | Padronização web das imagens (`720 px`, Lanczos Q72 → `14–44 KB`) e servidor HTTP/1.1 UTF-8 de validação. |
| **v2.0** | Painel Central + Workspace Shell (`Esmeralda & Grafite`) | Vazamento inicial de precificação/arquivos privados na lente Executiva; sidebar mobile aberta por padrão; falta de botão de retorno ao início e busca `Ctrl+K` parcial. | Correção integral de `11` falhas reais em auditoria ao vivo no Chromium: lentes isoladas, botão de retorno, sidebar recolhida no mobile e busca indexando rotas + itens. |
| **Pacote Offline (20 arquivos / ZIP)** | `10_PACOTE_EXECUTIVO...` (`20` arquivos + `.zip` `868.018` B) | A versão portátil preliminar (`384.440` B) mantinha `7` links `./documentos/` relativos quebrados caso o HTML fosse copiado sozinho; KPIs/SVGs fixos; menções documentais obsoletas. | Auditoria integral determinou consolidação total em arquivo HTML único autossuficiente. |
| **Definitiva Privada (Gestora)** | `PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html` (`443.042` B) | Necessidade de eliminar qualquer pasta auxiliar (`assets/`, `documentos/`), corrigir notação de pesos (`1080 KGM`) e distinguir hashes originais vs. comprimidos. | HTML único com CSS/JS inline, `7` fotos Base64, PDF/DOCX originais via Blob, KPIs e gráficos SVG recalculados dinamicamente e `12` seções estruturadas. |
| **Portfólio Público Sanitizado** | `ecommerce-data-quality-ux-audit/index.html` (`129.244` B) | Proteção LGPD e mitigação anti-reidentificação exigiram remover marca, plataforma/tema, fotos reais, contratos e preços mantendo métricas de engenharia. | Substituição por `7` diagramas vetoriais SVG, template genérico de governança, matriz completa de `35` ações e documentação técnica em `docs/`. |

---

## 2. Registro Técnico de Bugs Identificados e Corrigidos (Seção 6.3)

| Bug | Causa Identificada | Correção | Teste Executado | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| **Truncamento `ERR_CONNECTION_RESET` no carregamento remoto** | Payload HTML de `605 KB` com imagens não otimizadas servido por HTTP simples em janela de leitura curta. | Otimização de imagens (`720 px` JPEG Q72) na versão privada e consolidação final autocontida sem `fetch()`. | Carregamento isolado em Chromium (`1280×800`). | **Confirmado & Resolvido (`200 OK`, `1` req HTTP)** |
| **Exposição de precificação na lente Executiva (v2 inicial)** | Seletor CSS/JS não ocultava blocos financeiros ao alternar modo de visualização. | Segregação física entre Painel Executivo e Comercial + remoção completa de preços no arquivo da gestora e no portfólio. | Varredura automatizada anti-vazamento + inspeção visual. | **Confirmado & Resolvido (`0` preços expostos)** |
| **Links relativos `./documentos/` quebrados no HTML portátil antigo** | Âncoras apontavam para pasta externa inexistente ao copiar o `.html` isolado. | Incorporação dos binários do Termo em Base64 com download via `Blob` (privado) e template `.txt` sanitizado (portfólio). | Teste de cópia isolada (`1` único arquivo em pasta) + clique em botões de download. | **Confirmado & Resolvido** |
| **Diagramas SVG `E03`–`E08` não renderizando na 1ª QA do portfólio** | Caractere `&` não escapado em títulos/subtítulos invalidava o parser `image/svg+xml`. | Aplicado `xml.sax.saxutils.escape` no gerador + asserção `ElementTree.fromstring()` em build e scanner. | Validação XML + renderização ao vivo no Chromium. | **Confirmado & Resolvido (`7/7` SVGs `445,71 × 259,99 px`)** |
| **Overflow horizontal no cabeçalho mobile (`390×844`)** | Regra `.ws-brand-title { white-space: nowrap; }` fazia o título longo atingir `434,49 px > 375,2 px`. | Quebra natural (`white-space: normal; flex: 1; min-width: 0;`) dentro de `@media (max-width: 768px)`. | Inspeção de *boundingBox* em viewport `390×844` no Chromium. | **Confirmado & Resolvido (`363,2 px <= 375,2 px`, `0` overflow)** |
| **Reset ocasional no servidor de QA (`8768`)** | `socketserver.TCPServer` single-threaded bloqueava múltiplas conexões simultâneas do navegador. | Troca do servidor auxiliar de testes para `http.server.ThreadingHTTPServer`. | Recarregamentos seguidos no Chromium Desktop e Mobile. | **Confirmado & Resolvido** *(obs.: timeout padrão `load` de 10s no webview sandbox foi contornado com `waitUntil: 'commit'` + `waitFor`)* |

---

## 3. Diferenciação Técnica Obrigatória: Painel HTML5 vs. Arquivo ZIP (Seção 7.1)

| Critério | **A. Arquivo Principal do Painel (`.html`)** | **B. Contêiner ZIP de Distribuição (`.zip`)** |
| :--- | :--- | :--- |
| **Natureza Técnica** | Documento HTML5 + CSS3 + JS autossuficiente interpretado diretamente pelo navegador (`PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html` / `index.html`). | Arquivo compactado de empacotamento/transporte (`PACOTE_EXECUTIVO_GESTORA_PRONTO_PARA_ENVIAR.zip` preservado no backup histórico). |
| **É executável diretamente?** | **Sim (no navegador):** duplo clique abre e executa interface, gráficos e downloads offline sem servidor. | **Não é executável:** precisa ser extraído antes de abrir o HTML contido (exceto navegação superficial do Windows). |
| **Estado Atual de Entrega** | Promovido como **entregável único definitivo** para a gestora (`10_`) e em `index.html` para portfólio (`11_`). | Mantido apenas em backup histórico; descartado como forma principal de entrega. |

---

## 4. Matriz de Testes de Portabilidade e Dispositivos (Seção 7.2)

| Cenário / Dispositivo | Navegador / Ambiente | Procedimento | Resultado Observado | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Desktop Sandbox (`1280×800`) — Edição Gestora** | Chromium (sandbox) via preview isolado (`1` arquivo) | Navegação 12 seções, KPIs, `7/7` fotos Base64, lightbox, filtros/CSV, downloads PDF/DOCX via Blob | `200 OK`, `1/1` req HTTP, `0` erros JS | **APROVADO** |
| **Tablet Sandbox (`768×1024`) — Edição Gestora** | Chromium (sandbox) | Verificação de largura máxima e colapso da sidebar | `768 <= 768 px`, `0` erros JS | **APROVADO** |
| **Mobile Sandbox (`390×844`) — Edição Gestora & Portfólio** | Chromium (sandbox) | Abertura/fechamento `☰ Menu`, leitura sem barra horizontal | `363,2 <= 375,2 px`, `0` overflow, `0` erros JS | **APROVADO** |
| **Validação Local no PC do Responsável** | Chrome / Edge (Windows, cópia em pasta isolada) | Cópia do arquivo HTML único para pasta de teste por Gabriel e abertura direta antes da promoção | Aprovado pelo responsável para promoção oficial | **DOCUMENTADO / CONFIRMADO PELO USUÁRIO** |
| **Validação Sintática CLI `node --check`** | Windows CLI local | Tentativa de execução direta | `node.exe` ausente no PATH (validado por runtime Chromium) | **BLOQUEADO POR LIMITAÇÃO DO AMBIENTE** |
| **Emulação `page.emulateMedia('print')` / Impressora** | Chromium sandbox | Emulação programática | API bloqueada na sandbox (CSS `@media print` verificado) | **BLOQUEADO POR LIMITAÇÃO DO AMBIENTE** |
| **Microsoft Edge / Safari macOS / Abertura Física `file://` sem Internet em Outro PC** | Ambientes externos | Teste direto fora da sandbox | Sem acesso direto da sandbox a Edge/Safari/outro PC físico | **PENDENTE (Sujeito a validação física no destino)** |
