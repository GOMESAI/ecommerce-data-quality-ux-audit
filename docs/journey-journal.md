# Jornal da Jornada do Projeto | Project Journey Journal

> **[🇧🇷 Português (PT-BR)](./journey-journal.md) | [🇺🇸 English (EN)](./journey-journal.en.md)**  
> **Autor e Responsável Intelectual:** Gabriel Gomes da Silva (Engenharia de Dados & Auditoria Digital)  
> **Natureza Documental:** Narrativa autoral em primeira pessoa complementar aos documentos técnicos do repositório (`docs/case-study.md`, `docs/human-llm-collaboration.md`, `docs/technical-decisions.md` e `docs/testing-and-validation.md`). Os diários privados originais permanecem preservados em versão imutável fora deste pacote público.

---

## Protocolo de Classificação de Evidências (Seção 6)

Para garantir precisão metodológica e evitar qualquer mistura entre vivência autoral, registros da época e validação automatizada, cada bloco desta jornada é classificado segundo cinco categorias explícitas:
1. **`Registro contemporâneo`** — anotado durante a própria sessão de trabalho nos registros originais.
2. **`Relato retrospectivo do autor`** — reconstruído por Gabriel Gomes da Silva sobre a origem e a duração global da iniciativa.
3. **`Evidência técnica verificável`** — comprovado diretamente por código-fonte, HTML/CSS/SVG, JSON, saídas de scanner ou testes em navegador.
4. **`Interpretação metodológica`** — síntese arquitetural posterior mantendo coerência com os fatos observados.
5. **`Informação não comprovada`** — sinalizada explicitamente quando um ponto não possui medição independente ou evidência conclusiva.

---

## PARTE I — A Origem da Iniciativa

### Como tudo começou: observação, iniciativa e identificação da oportunidade
> *Classificação: **`Relato retrospectivo do autor`**, registrado em **14/12/2026**. A iniciativa espontânea descrita abaixo precedeu qualquer alinhamento comercial ou contratação formal.*

> “Minha participação nesse projeto começou antes da criação de qualquer painel, relatório ou estrutura de análise.
>
> Durante minha navegação nas redes sociais, encontrei publicações relacionadas ao lançamento de um novo site de uma operação comercial do segmento de moda. Em uma dessas publicações, a própria responsável pela gestão mencionava a necessidade de incorporar determinadas métricas relacionadas às roupas.
>
> A partir dessa observação, decidi acessar o site espontaneamente, buscando compreender sua estrutura, seu funcionamento e a experiência oferecida aos usuários.
>
> Durante essa exploração inicial, identifiquei bugs, inconsistências e oportunidades de melhoria que poderiam comprometer a experiência de navegação e a qualidade das informações apresentadas.
>
> Percebi que existia uma oportunidade de desenvolver algo mais abrangente do que uma simples lista de sugestões.
>
> Resolvi aprofundar a análise e transformar minhas observações em um trabalho estruturado de auditoria, qualidade de dados, experiência digital e desenvolvimento de uma solução de acompanhamento executivo.
>
> Para isso, iniciei um processo de engenharia de prompts e colaboração com um modelo de linguagem, estabelecendo orientações, critérios, tarefas, verificações e sucessivas revisões.
>
> O desenvolvimento foi conduzido de maneira intensiva e, aproximadamente 25 horas após o início do trabalho estruturado, a solução principal estava concluída.”

**Notas de Rigor Metodológico sobre este Relato:**
- Não foram atribuídas datas ou horários às publicações observadas em redes sociais nem inventadas mensagens privadas ou capturas dessas postagens;
- A duração de **aproximadamente 25 horas** representa a **estimativa retrospectiva informada pelo autor**, não uma medição automática de ponto ou telemetria independente;
- O acesso inicial ocorreu exclusivamente de forma espontânea pela superfície pública das lojas, distinto de quaisquer contatos posteriores com a gestão da marca.

---

## PARTE II — Início da Engenharia de Prompts
> *Classificação predominante: **`Registro contemporâneo`** + **`Interpretação metodológica`**.*

Quando decidi transformar aquela exploração inicial em um projeto profissional completo, percebi logo nos primeiros momentos que pedir "analise este site" a um modelo de linguagem produziria apenas comentários genéricos. Passei então a estruturar o trabalho com engenharia de prompts orientada a papéis e checkpoints:

1. **Separação em fases de acesso:** fixei desde o início que a **Fase 1** operaria exclusivamente via URL pública em modo somente-leitura, bloqueando qualquer pedido de senha administrativa ou simulação destrutiva de pedidos, e deixando uma eventual **Fase 2** interna condicionada à autorização documentada com menor privilégio.
2. **Enquadramento em Engenharia de Dados:** solicitei explicitamente uma reavaliação técnica sob a ótica de *Data Engineer Sênior* — deslocando o olhar de "ajustes visuais isolados" para telemetria HTTP real, qualidade de schema em metadados estruturados (`JSON-LD`), rastreabilidade de catálogo e consistência ponta a ponta.
3. **Critério de solucionabilidade:** impus uma regra prática para evitar frustração na apresentação à gestora: só deveriam compor o diagnóstico executivo os problemas em que eu e as ferramentas conseguíssemos atuar concretamente (painel ou tema), mantendo limitações fechadas da plataforma apenas na camada técnica interna.
4. **Exigência de diário autônomo e verificação visual:** determinei a manutenção de um registro cronológico paralelo na minha máquina local e a abertura dos sites ao vivo para confirmar cada bug e também documentar o que já funcionava bem nas duas operações (**Loja A — Moda Casual** e **Loja B — Moda Festa**).

---

## PARTE III — Investigação e Metodologia
> *Classificação predominante: **`Registro contemporâneo`** + **`Evidência técnica verificável`**.*

A investigação foi desenhada em **8 frentes complementares** (documentadas em detalhe em [`methodology.md`](./methodology.md)):
1. **Stack & Infraestrutura:** identificação da arquitetura SaaS compartilhada pelas duas operações e do tema legado utilizado em ambas.
2. **Rede & Telemetria MarTech:** leitura direta de requisições HTTP observáveis (`networkRequests()`), que revelou erros `HTTP 404` no envio de eventos na Loja B, erro `HTTP 401` em blocos sociais nas duas lojas e ausência de disparo externo detectável de Google Analytics 4. *(Sempre respeitando a distinção epistêmica: "não detectado externamente" não significa afirmar ausência interna definitiva antes de ver os códigos da Fase 2.)*
3. **Data Quality de Catálogo (`JSON-LD` + Sitemap):** ao auditar os blocos estruturados de produto, encontrei a descoberta mais crítica do projeto — dois SKUs da Loja B (`SKU-B01` e `SKU-B02`) estavam cadastrados literalmente com **`1080 KGM`** (`1.080 kg`) e **`1500 KGM`** (`1.500 kg`), enquanto um SKU de controle (`SKU-B04`) registrava **`0.62 KGM`** (`0,62 kg`). Como o teto logístico dos Correios é `30 kg`, as modalidades PAC e SEDEX desapareciam na simulação de frete dessas peças. Também identifiquei taxa de ruptura de **`38,9%` (`7` de `18` peças)** esgotadas na vitrine Destaques da Loja B.
4. **SEO Técnico & URLs:** canonicals e links internos misturando prefixo `www` e domínio raiz, páginas-chave sem cabeçalho `<h1>` semântico e metas repetidas.
5. **Performance & Assets:** comportamento de carregamento lento de imagens em rolagem e otimização posterior das evidências.
6. **Jornada E2E de Conversão:** percurso completo da Home à entrada do checkout sem criar pedido financeiro real, acrescido de uma etapa assistida de cadastro de conta na Loja A conduzida comigo ao vivo.
7. **Responsividade Mobile (`390×844`):** verificação em smartphone revelando faixa de cookies cobrindo o preço Pix e botões abaixo da altura mínima recomendada de toque (`44 px`), além de barra de rolagem horizontal no desktop da Loja A cortando o selo de segurança.
8. **Superfície Legal & Privacidade:** checagem de CNPJ, Razão Social, Termos de Uso, canais de WhatsApp divergentes na mesma página e fluxo transacional de e-mails.

Sob minha supervisão, todo achado passou por **segunda passagem independente anti-alucinação** e pelo filtro de `3` faixas: dos **`48` achados técnicos brutos** levantados, consolidei **`35` melhorias acionáveis** (`20` na Loja A e `15` na Loja B; `2` Críticas, `7` Altas, `19` Médias e `7` Baixas), sendo **`28` (`80,0%`) no Escopo Base** (painel e CSS avançado) e **`7` (`20,0%`) Condicionadas** à abertura de código do tema, separando os outros **`13`** itens como núcleo fechado ou terceiros fora de alcance direto.

---

## PARTE IV — Desenvolvimento das Soluções
> *Classificação predominante: **`Registro contemporâneo`** + **`Evidência técnica verificável`**.*

Organizei as soluções de forma modular para nunca misturar confidencialidade técnica, linguagem executiva de decisão e escopo comercial:
- **Separação em 3 ambientes independentes:** construí o **Painel Técnico Privado** (`48` itens, riscos e editabilidade), o **Painel Executivo** (focado em clareza para a gestora, com apenas as `35` entregas acionáveis e zero jargão desnecessário ou preços internos) e o **Painel Comercial** (escopo, horas e manutenção corretiva claramente separada de evoluções).
- **Painel Central Integrado (`Workspace Shell`):** quando precisei unificar meu ambiente local de análise, adotei uma arquitetura inspirada em workspaces profissionais de dados — barra superior fixa, menu lateral recolhível, alternância de lentes (*Técnico* vs. *Executivo*), busca global por atalho `Ctrl+K`, tema Claro/Escuro e visualizador interno sem caracteres corrompidos.
- **Governança Documentada para Fase 2:** estruturei um Termo de Autorização claro distinguindo **Opção 2-A** (somente diagnóstico interno em leitura) e **Opção 2-B** (diagnóstico interno seguido do início das correções aprovadas, com backup prévio), exigindo assinatura eletrônica com trilha de integridade e convite nominal sem senha principal.
- **Consolidação do Painel Executivo Autossuficiente:** evoluiu para um único arquivo HTML5 completo com **`12` seções executivas**, KPIs calculados dinamicamente em runtime (`computeStats`), `2` gráficos SVG, galeria com zoom/teclado (`←`/`→`/`Esc`), filtros com limpeza e exportação CSV e impressão estruturada em PDF.

---

## PARTE V — Colaboração Humano–LLM
> *Classificação predominante: **`Registro contemporâneo`** + **`Evidência técnica verificável`**.*

Trabalhar com agentes e LLMs não significou delegar decisões às cegas. Diversos episódios documentados nos registros originais provam que a supervisão humana foi decisiva para manter a veracidade do trabalho *(sem inventar diálogos fictícios)*:

1. **Correção factual sobre e-mails transacionais (`Registro contemporâneo`):** ao testar o webmail, a sandbox bloqueou a origem externa de e-mail e o agente relatou apenas um e-mail sem link de ativação. Eu conduzi o cadastro ao vivo na tela ao lado, conferi a caixa de entrada real e corrigi o diagnóstico: haviam chegado **dois e-mails sequenciais** enviados por endereço padrão da plataforma, sem logotipo nem canal oficial — gerando `5` recomendações concretas de melhoria transacional.
2. **Derrubada de falsos positivos via dupla passagem (`Registro contemporâneo`):** na primeira versão, a leitura automática apontou sitemap vazio e ausência de fotos em lançamentos. Ao exigir uma rechecagem rigorosa, descobrimos que a leitura de texto em XML retornava zero por característica do parser e que as capturas precoces pegavam o *lazy-loading* antes de finalizar. Na segunda passagem comprovamos `465` URLs válidas no sitemap e `7/7` imagens carregando normalmente — originando nossa **Regra de Dupla Passagem**.
3. **Bloqueio de escopo após teste real via Pix (`Registro contemporâneo`):** durante minha simulação de compra via Pix, constatei na tela de acompanhamento que a cliente não possui botão para cancelar pedido ou adicionar itens ao pagamento em andamento. Avaliamos juntos a camada fechada do checkout e, em vez de prometer uma customização impossível, classificamos como limitação de plataforma fora do escopo de código com mitigação via atendimento e e-mails.
4. **Controle de lente Executiva e precificação (`Registro contemporâneo`):** em auditoria ao vivo de versões intermediárias, identifiquei que informações de preço ainda apareciam onde a gestora não deveria vê-las. Determinei segregação rigorosa garantindo zero exposição de preços ou anotações internas no Painel Executivo e no portfólio público.
5. **Bloqueio por falha de renderização e overflow no portfólio (`Evidência técnica verificável`):** mesmo na preparação do pacote público, exigi execução real em navegador Desktop e Mobile em vez de confiar em leitura estática do código — o que capturou na hora `6` diagramas SVG quebrados por `&` em XML e quebra incorreta de título no cabeçalho mobile.

---

## PARTE VI — Engenharia, Bugs e Correções
> *Classificação predominante: **`Evidência técnica verificável`** + **`Registro contemporâneo`**.*

### Bug 01 — Falha de carga local (`net::ERR_CONNECTION_RESET`) em HTML pesado
1. **Problema identificado:** painéis HTML com imagens embutidas brutas (`> 60 KB` até `605 KB`) falhavam ao carregar em servidor Python simples local.
2. **Como foi percebido:** teste ao vivo em navegador remoto retornou erro de conexão reiniciada ao abrir o painel executivo anterior.
3. **Impacto:** inviabilizava a inspeção interativa confiável durante o desenvolvimento local.
4. **Minha decisão ou orientação:** solicitei investigar a causa-raiz no carregamento e tornar a arquitetura fluida como o painel de referência de Ciência de Dados em Saúde.
5. **Solução implementada:** otimização das capturas privadas em largura máxima de `720 px` (Lanczos, JPEG qualidade `72`, reduzindo para `14 KB–44 KB` na versão web intermediária) e adoção de servidor HTTP/1.1 multi-thread UTF-8 para validação.
6. **Responsável pela execução:** diagnóstico e ajuste codificados pelo agente sob minha validação ao vivo.
7. **Método de verificação:** carregamento em navegador Chromium monitorando aba de rede e console JS.
8. **Resultado:** carregamentos estáveis com HTTP `200 OK` e `0` falhas nas imagens.
9. **Evidência correspondente:** registro contemporâneo das Entradas 20–21 e `docs/testing-and-validation.md`.

### Bug 02 — HTML abrindo em código bruto, botões sem retorno e vazamento de precificação
1. **Problema identificado:** abertura inicial em texto HTML, ausência de botão de retorno ao menu principal, sidebar mobile iniciando aberta e preços/rotas privadas visíveis na lente Executiva.
2. **Como foi percebido:** detectei diretamente na tela ao abrir o arquivo e acionei reauditoria completa no navegador ao lado.
3. **Impacto:** exposição de camada comercial à gestora e experiência de navegação confusa em computador e celular.
4. **Minha decisão ou orientação:** exigi correção imediata do render, criação de retorno ao menu principal, remoção total de precificação na visão da gestora e novo refinamento cromático profissional.
5. **Solução implementada:** separação estrita por classes/lentes de exibição e posteriormente desmembramento físico em painel executivo autônomo, adição de `#backHomeBtn`, colapso automático da sidebar em `<= 768 px` e busca global indexando matriz e documentos.
6. **Responsável pela execução:** refatoração pelo agente com verificação e aprovação minhas.
7. **Método de verificação:** navegação interativa em Desktop e Mobile (`390×844`) no Chromium.
8. **Resultado:** `0` vazamentos financeiros na camada executiva e fluxo completo funcionando sem erros de console.
9. **Evidência correspondente:** Entradas 21–22 e `06_PAINEIS_CHECKPOINT4/RELATORIO_VALIDACAO_E_SEPARACAO_PAINEIS.md` (ambiente privado).

### Bug 03 — Quebra de links relativos (`./documentos/`), indicadores estáticos e divergência de hashes/pesos
1. **Problema identificado:** na auditoria sobre a versão portátil preliminar (`384.440` B), permaneciam `7` links relativos para `./documentos/`, KPIs/SVGs estavam fixos (*hardcoded*), textos de documentação citavam pasta antiga e `.cmd` ausente, pesos em `KGM` podiam gerar interpretação ambígua e hashes das imagens otimizadas diferiam dos originais sem explicação.
2. **Como foi percebido:** auditoria estática linha a linha do pacote de `20` arquivos antes da homologação final da gestora.
3. **Impacto:** ao copiar apenas o HTML para outro computador, os links do Termo quebravam; e a leitura de hashes/pesos carecia de precisão documental.
4. **Minha decisão ou orientação:** determinei consolidação absoluta em **um único HTML autossuficiente** antes de aprovar a promoção definitiva para a pasta oficial.
5. **Solução implementada:** incorporação dos binários exatos `.pdf` e `.docx` do Termo em Base64 com download via `Blob`, cálculo dinâmico dos KPIs e SVGs em JS, tabela de rastreabilidade de `8` colunas separando hash original vs. derivado, e redação explícita de `1080 KGM` (`1.080 kg`) / `1500 KGM` (`1.500 kg`) frente ao controle `0.62 KGM`.
6. **Responsável pela execução:** implementado no gerador de build final sob meus critérios de aceite.
7. **Método de verificação:** script estático criptográfico (`etapa2_testes_estaticos.py`), isolamento de `1` único arquivo em pasta de teste no PC e Chromium (`1280×800`, `768×1024`, `390×844`).
8. **Resultado:** `PAINEL_EXECUTIVO_GESTORA_OFFLINE_FINAL.html` (`443.042` B) validado com `1` requisição HTTP, `0` erros JS e promovido após minha confirmação.
9. **Evidência correspondente:** `RELATORIO_AUDITORIA_E_HOMOLOGACAO_FINAL.md` (privado) e [`testing-and-validation.md`](./testing-and-validation.md).

### Bug 04 — Diagramas SVG (`E03`–`E08`) quebrados no XML e overflow horizontal no cabeçalho mobile (`390×844`)
1. **Problema identificado:** na primeira compilação da versão sanitizada do portfólio, apenas `E01` renderizou em `#sec-07`; os SVGs `E03` a `E08` apareceram com ícone quebrado por `&` não escapado em XML; além disso, no mobile (`390×844`), `.ws-brand-title` com `white-space: nowrap` atingia `434,49 px` excedendo a largura útil (`375,2 px`).
2. **Como foi percebido:** identificado na passagem real de QA no Chromium (`127.0.0.1:8768`) antes de aceitar o pacote sanitizado.
3. **Impacto:** `6` de `7` evidências visuais indisponíveis no portfólio e barra de rolagem horizontal em smartphones.
4. **Minha decisão ou orientação:** rejeitar aprovações apenas visuais e corrigir a causa-raiz no código (sem mascarar via `overflow-x: hidden`).
5. **Solução implementada:** uso de `xml.sax.saxutils.escape` + validação rigorosa `xml.etree.ElementTree.fromstring()` em build e scanner; quebra natural `white-space: normal` e `flex: 1; min-width: 0;` no CSS mobile; troca do servidor auxiliar de QA para `ThreadingHTTPServer`.
6. **Responsável pela execução:** correção aplicada pelo agente e validada em nova execução real no navegador.
7. **Método de verificação:** scanner Python + revalidação ao vivo em Chromium Desktop (`1280×800`) e Mobile (`390×844`).
8. **Resultado:** `7/7` SVGs renderizados (`445,71 × 259,99 px` na galeria e `720 × 420 px` no lightbox) e `maxRight = 363,20 px <= 375,20 px` (`0` overflow).
9. **Evidência correspondente:** [`evidence-index.md`](../evidence/evidence-index.md) e [`tests/public-validation-checklist.md`](../tests/public-validation-checklist.md).

---

## PARTE VII — Consolidação e Homologação
> *Classificação predominante: **`Evidência técnica verificável`** + **`Registro contemporâneo`**.*

A entrega passou por cinco estágios progressivos de amadurecimento:
1. **Painéis Independentes:** consolidação inicial separando públicos (Técnico, Executivo e Comercial).
2. **Workspace Shell:** unificação local interativa para análise comparativa e gestão documental.
3. **Pacote Multi-Arquivo + ZIP (`868.018` B):** pacote offline em pasta portátil diferenciando explicitamente o **contêiner ZIP (transporte não executável)** do **HTML5 interpretado pelo navegador**.
4. **Arquivo Único Autossuficiente (`443.042` B):** remoção de todas as pastas auxiliares, incorporação integral de mídia e Termo Fase 2, teste em diretório isolado com `1` único arquivo no meu próprio ambiente e promoção definitiva após minha aprovação expressa, preservando integralmente o backup imutável original.
5. **Preparo Sanitizado Bilíngue para Portfólio:** criação de estrutura limpa (`33` arquivos em `ecommerce-data-quality-ux-audit/`), separação física em `4` zonas, exclusão de identificadores e mitigação de reidentificação indireta, validação dupla (`verificar_vazamento_github.py` + Chromium) e bloqueio estrito de publicação (`.git` inexistente) enquanto aguardo autorização específica da cliente e minha revisão final.

*(Transparência de validação: testes de sintaxe CLI via `node --check`, `page.emulateMedia('print')` e execução física direta em Microsoft Edge e Safari permanecem registrados como **`Informação não comprovada` / pendentes de ambiente externo**, nunca simulados como aprovados.)*

---

## PARTE VIII — Reflexão Autoral
> *Classificação: **`Relato retrospectivo do autor`**.*

Olhando para trás, o que mais valorizo neste projeto não foi a quantidade de linhas de HTML geradas, mas o aprendizado prático de método. Começar com uma observação espontânea em rede social exigiu disciplina para transformar curiosidade técnica em auditoria útil sem invadir sistemas nem prometer soluções fora de alcance.

Trabalhar lado a lado com LLMs me mostrou na prática onde a ferramenta acelera e onde a supervisão humana é insubstituível: a IA estrutura rapidamente pipelines, tabelas e interfaces, mas pode aceitar premissas erradas, deixar passar dependências relativas ou interpretar mal contextos que só o teste real na tela e a leitura crítica revelam. Assumir o papel de revisor — exigindo dupla passagem, corrigindo fatos operacionais, rejeitando bugs e protegendo com rigor os dados da cliente — foi o que transformou rascunhos técnicos em um entregável executivo sólido e em um portfólio verificável.

---

## Métricas Obrigatórias Reconciliadas (Seção 7)

| Indicador | Registro Validado | Origem & Método de Contabilização | Classificação |
| :--- | :--- | :--- | :--- |
| **Tempo de desenvolvimento** | Aproximadamente `25 horas` *(relato do autor; duração independente: não mensurada)* | Declaração retrospectiva registrada em `14/12/2026` | `Relato retrospectivo do autor` |
| **Achados identificados** | `48` achados técnicos brutos | Soma dos registros auditados (`CB-01..CB-20`, `CF-01..CF-15`, `CB-X1..CB-X8`, `CF-X1..CF-X5`) | `Evidência técnica verificável` |
| **Melhorias classificadas** | `35` acionáveis (`20` Loja A + `15` Loja B): `2` Críticas, `7` Altas, `19` Médias, `7` Baixas; **`28` Escopo Base + `7` Condicionadas** *(além de `13` excluídas por núcleo fechado/terceiros)* | Contagem programática no banco JSON e no painel (`computeStats`) | `Evidência técnica verificável` |
| **Melhorias implementadas em produção nas lojas** | `0` *(Fase 2 / implementação não autorizada nem iniciada)* | Registro operacional da Fase 1 somente-leitura | `Registro contemporâneo` |
| **Decisões técnicas** | `10` decisões formalizadas (`TDR-01` a `TDR-10`) | Documentadas em `docs/technical-decisions.md` | `Interpretação metodológica` |
| **Bugs identificados no desenvolvimento** | `4` grandes ocorrências compostas documentadas na Parte VI *(cobrindo `11` falhas de revisão na v2 + `2` falhas de QA no portfólio)* | Logs de revisão v2, diário original e relatórios Chromium | `Registro contemporâneo` + `Evidência técnica` |
| **Bugs corrigidos e comprovados** | `4/4` ocorrências da Parte VI confirmadas como resolvidas em testes posteriores | Revalidação ao vivo em Chromium e scanner Python | `Evidência técnica verificável` |
| **Testes executados** | Validação estática/criptográfica, scanner anti-vazamento (`EXIT 0`) e bateria Chromium Desktop (`1280×800`), Tablet (`768×1024`) e Mobile (`390×844`) + teste isolado local no PC do autor | Saídas de scripts + relatórios de subagente navegador; Edge, Safari, `node --check` e `emulateMedia('print')` bloqueados/pendentes | `Evidência técnica verificável` + `Documento` |
| **Funcionalidades desenvolvidas** | `12` seções interativas, KPIs dinâmicos + filtro por loja, `2` gráficos SVG, busca `Ctrl+K`, tema Claro/Escuro, galeria `7` evidências + lightbox teclado, filtros + limpar + CSV, downloads Blob, alternador `PT/EN` (portfólio) e `@media print` | Inspeção de código-fonte e execução em navegador | `Evidência técnica verificável` |
| **Arquivos consolidados** | **Edição Gestora:** `1` HTML único oficial (`443.042` B) substituindo `20` arquivos/ZIP (`868.018` B)<br>**Edição Portfólio Público:** `33` arquivos bilíngues estruturados (`index.html` + `docs/` + `evidence/` + `tests/`) | Inventário direto em disco (PowerShell `Get-ChildItem`) | `Evidência técnica verificável` |
| **Integridade (`SHA-256`)** | Verificada em `100%` dos backups, nos `2` diários originais imutáveis e no HTML definitivo da gestora *(hashes privados omitidos no pacote público)* | `hashlib.sha256()` / `Get-FileHash` antes e depois | `Evidência técnica verificável` |
| **Sanitização** | `0` vazamentos detectados (`EXIT CODE 0`) em conteúdo, comentários HTML, XML SVG e links relativos + auditoria anti-reidentificação | `verificar_vazamento_github.py` + revisão manual | `Evidência técnica verificável` |
| **Pendências** | Autorização específica da contratante para publicação externa; testes nativos em Edge/Safari físicos, `node --check` e impressão física; Fase 2 interna para pesagem física e código do tema | Checklist de validação e relatório final | `Evidência técnica` / `Pendente` |

---

## Procedimento Permanente de Atualização do Jornal (Seção 11)

Qualquer alteração futura relevante no projeto ou pós-publicação deverá adicionar uma nova entrada ao final de `docs/journey-journal.md` e sua tradução equivalente em `docs/journey-journal.en.md` **sem reescrever nem apagar registros anteriores**, seguindo exatamente os `11` campos abaixo e atualizando os documentos técnicos impactados:

```markdown
### Atualização — AAAA-MM-DD | [Título Curto da Etapa]
- **Data:** AAAA-MM-DD
- **Etapa:** [Nome da etapa / checkpoint]
- **Problema ou necessidade:** [Descrição objetiva em 1ª pessoa]
- **Minha decisão ou orientação:** [Decisão tomada por Gabriel Gomes da Silva]
- **Participação do LLM:** [O que o agente executou / propôs]
- **Solução implementada:** [Alteração técnica aplicada]
- **Arquivos afetados:** [Lista de caminhos]
- **Testes executados:** [Scanner, navegador, dispositivos]
- **Resultado:** [Aprovado / Reprovado / Bloqueado]
- **Evidências:** [Saída observada / relatório]
- **Pendências:** [O que permanece em aberto]
```

---

### Atualização — 2026-12-15 | Publicação Autorizada no GitHub Pages & Validação Ao Vivo
- **Data:** 2026-12-15
- **Etapa:** Publicação controlada do portfólio sanitizado e ativação do GitHub Pages (após autorização da contratante).
- **Problema ou necessidade:** Disponibilizar o estudo de caso bilíngue e o painel interativo em URL HTTPS acessível em computador e celular, preservando integralmente os dados privados fora do repositório.
- **Minha decisão ou orientação:** Após receber autorização da cliente para integração sanitizada sem dados identificáveis, aprovei o envio exclusivo da pasta `ecommerce-data-quality-ux-audit\` para o repositório público `GOMESAI/ecommerce-data-quality-ux-audit` e validação pós-deploy.
- **Participação do LLM:** Executou auditoria pré-init (`EXIT CODE 0`), inicializou `.git` isolado na pasta sanitizada (`33` arquivos), realizou `git push` para `main`, configurou GitHub Pages e conduziu validação completa em produção via Chromium.
- **Solução implementada:** Repositório publicado em `https://github.com/GOMESAI/ecommerce-data-quality-ux-audit` e servido via GitHub Pages HTTPS em `https://gomesai.github.io/ecommerce-data-quality-ux-audit/`.
- **Arquivos afetados:** `.git` (restrito a `ecommerce-data-quality-ux-audit\`), `README.md`, `README.en.md`, `tests/public-validation-checklist.md`, `tests/public-validation-checklist.en.md`, `docs/journey-journal.md` e `docs/journey-journal.en.md`.
- **Testes executados:** Scanner anti-vazamento (`--post-init`), inspeção ao vivo em `https://gomesai.github.io/ecommerce-data-quality-ux-audit/` em Desktop (`1280×800`) e Mobile (`390×844`) + requisição de SVG sintético (`E01`).
- **Resultado:** Aprovado (`200 OK`, `0` erros JS, `1` req HTTP principal + `200 OK` no SVG, `🌐 EN↔PT`, `7/7` diagramas, CSV, template `.txt` e `0` overflow horizontal mobile em PT e EN).
- **Evidências:** Commit `eb06e85` + novo commit de sincronização documental na branch `main` e execução Chromium `9a2574e5`.
- **Pendências:** Testes físicos externos em Safari/Edge fora da sandbox; eventuais alterações futuras nas lojas da contratante dependem da Fase 2.
