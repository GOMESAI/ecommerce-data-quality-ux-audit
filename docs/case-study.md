# E-COMMERCE DATA QUALITY, TELEMETRY & UX AUDIT — HUMAN-LLM COLLABORATIVE ENGINEERING CASE STUDY

> **[🇧🇷 Português (PT-BR)](./case-study.md) | [🇺🇸 English (EN)](./case-study.en.md)**  
> **Autoria e Responsabilidade Técnica:** Gabriel Gomes da Silva (Engenharia de Dados & Auditoria Digital)  
> **Supervisão & Ferramentas:** Execução conduzida pelo autor com apoio de agentes/LLMs sob validação humana e dupla passagem analítica  
> **Ciclo do Projeto:** Dezembro/2026 *(edição sanitizada para portfólio técnico — LGPD; narrativa autoral em [`journey-journal.md`](./journey-journal.md))*

---

## 1. Resumo Executivo
Este estudo de caso documenta a auditoria técnica ponta a ponta de duas operações brasileiras de e-commerce de moda (**Loja A — Moda Casual** e **Loja B — Moda Festa**, anonimizadas) operando em arquitetura SaaS padrão, aliada à engenharia de um painel executivo offline autossuficiente entregue em arquivo HTML5 único (`443.042` bytes na edição privada da gestora; reconstruído neste portfólio em [`index.html`](../index.html)).

Partindo de `48` achados técnicos brutos em `8` frentes de inspeção, aplicou-se um filtro rigoroso de solucionabilidade em `3` faixas para isolar **`35` melhorias acionáveis** (`20` na Loja A e `15` na Loja B), sendo `28` (`80,0%`) viáveis via painel administrativo/CSS e `7` (`20,0%`) condicionadas ao acesso estrutural ao tema pelo plano vigente. O projeto iniciou-se por iniciativa espontânea em rede social e concluiu a solução principal em ciclo intensivo de aproximadamente `25 horas` *(relato retrospectivo do autor registrado em `14/12/2026`, detalhado em [`journey-journal.md`](./journey-journal.md))*. O projeto evidenciou ainda o ciclo completo de **engenharia colaborativa Humano–LLM**, com múltiplas intervenções humanas para refutar falsos positivos, corrigir bugs de renderização e assegurar proteção integral de dados.

---

## 2. Contexto e Objetivo
Operações de varejo digital em plataformas SaaS frequentemente acumulam perdas invisíveis de conversão: erros silenciosos de unidade no cadastro logístico, discrepâncias de rastreamento MarTech, quebras de contraste e obstruções de interface no smartphone. Ao mesmo tempo, apresentar achados técnicos complexos a uma gestora não técnica exige separar:
1. O que é **estritamente privado de engenharia** (riscos internos, scripts, custos);
2. O que é **decisão executiva clara** para a contratante;
3. O que depende de **governança prévia** antes de qualquer alteração em produção.

O objetivo foi diagnosticar exclusivamente pela superfície pública (Fase 1, modo somente-leitura), classificar viabilidade real antes de propor escopo e entregar um produto portátil utilizável sem dependências técnicas na máquina da gestora.

---

## 3. Escopo da Auditoria
- **Alvos (anonimizados):** Loja A (`loja-a.exemplo.com.br`) e Loja B (`loja-b.exemplo.com.br`).
- **Modo de operação:** Fase 1 pública não destrutiva (`0` pedidos reais finalizados, `0` escrita em produção, exclusão de itens de teste no carrinho ao fim de cada sessão) e preparação documental de governança para eventual Fase 2 interna (mediante autorização expressa).
- **Exclusões transparentes:** componentes de núcleo fechado da plataforma SaaS (checkout proprietário sob conformidade PCI-DSS), serviços pagos externos e dados cadastrais de clientes reais.

---

## 4. Metodologia Elaborada
A metodologia completa (detalhada em [`methodology.md`](./methodology.md)) estruturou-se em quatro pilares:
1. **Regra Zero Não-Destrutiva:** coleta estritamente observacional; proibição de interagir com barreiras anti-bot ou criar registros financeiros reais.
2. **Coleta em 8 Frentes de Engenharia de Dados:** Stack, Telemetria HTTP (`networkRequests`), Data Quality de Catálogo (`JSON-LD` + Sitemap), SEO Técnico, Performance & Assets, Jornada E2E Desktop, Responsividade Mobile (`390×844`) e Superfície Legal/LGPD.
3. **Regra de Dupla Passagem Anti-Alucinação:** nenhum achado entra no relatório sem rechecagem independente; suposições não reproduzidas foram movidas para registro de errata.
4. **Filtro de Solucionabilidade em 3 Faixas:** separação entre Painel Administrativo/CSS (**Faixa 1**, `28` itens), Código do Tema (**Faixa 2**, `7` itens) e Núcleo Fechado/Terceiros (**Faixa 3**, `13` itens não prometidos como ajuste direto de código).

---

## 5. Critérios de Avaliação
- **Severidade de Negócio & Dados:** Crítica (`P0`: bloqueia entrega/frete ou oculta conteúdo essencial), Alta (`P1`: degrada telemetria ou confiança visual), Média (`P2`: atrito UX/contraste/mobile) e Baixa (`P3`: refinamento e padronização).
- **Distinção Epistêmica:** separação explícita entre **confirmado na rede HTTP**, **observado no DOM** e **não detectado externamente** (sem declarar ausência interna definitiva antes de acesso administrativo na Fase 2).
- **Aceitação de Interface:** ausência de erros JS no console, zero overflow horizontal em `1280×800`, `768×1024` e `390×844`, alvos de toque `>= 44 px` e contraste legível.

---

## 6. Tecnologias Utilizadas
Construção baseada em padrões web puros (**HTML5**, **CSS3**, **JavaScript ES6+**, **SVG vetorial**, **Blob API**, `@media print`), scripts **Python 3.12** para automação de build, geração documental (`OpenXML` / `PDF 1.4`), otimização de mídia (*Pillow* Lanczos) e validação de integridade **SHA-256**, além de inspeção em **Chromium** instrumentado e orquestração assistida por LLMs. O inventário completo classificado em `5` níveis encontra-se em [`technology-inventory.md`](./technology-inventory.md).

---

## 7. Processo de Trabalho com LLM
Conduzi o projeto em fluxo de **10 etapas** sob supervisão humana contínua ([`human-llm-collaboration.md`](./human-llm-collaboration.md)). Casos concretos comprovaram o papel decisivo da revisão crítica humana:
- Correção factual sobre os `2` e-mails transacionais recebidos no cadastro (o agente havia relatado apenas `1` por bloqueio de webmail na sandbox);
- Refutação de falsos positivos iniciais via segunda passagem (sitemap tido como vazio tinha `465` URLs; imagens tidas como ausentes haviam sido capturadas antes do término do *lazy-loading*);
- Diagnóstico e resolução de `ERR_CONNECTION_RESET` em HTML grande via servidor local simples, vazamento de dados comerciais entre lentes de visualização e defeitos reais detectados na QA final (caracteres `&` sem escape XML em SVGs e quebra de título no cabeçalho mobile).

---

## 8. Minha Participação e Autoria
A definição arquitetural em fases (pública vs. interna sob menor privilégio LGPD), o foco analítico de Engenharia de Dados, os testes assistidos em jornada de cadastro e pré-checkout Pix, a rejeição de escopos inviáveis no núcleo fechado, a revisão crítica das saídas da IA e a aprovação sequencial por *checkpoints* foram conduzidos diretamente por mim (**Gabriel Gomes da Silva**), utilizando os agentes/LLMs como aceleradores de coleta, codificação e verificação sujeitos à homologação humana.

---

## 9. Desenvolvimento do Painel
O entregável visual evoluiu através de ciclos documentados ([`testing-and-validation.md`](./testing-and-validation.md)):
- **Ciclo 1–2:** Três painéis separados (Técnico, Executivo e Comercial) + Painel Central integrado (`Workspace Shell`).
- **Ciclo 3–4:** Fonte única de verdade JSON (`48/35/28+7/13`), reconstrução de pacote offline de `20` arquivos, geração de portfólio portátil (`384 KB`, ainda com `7` links `./documentos/` relativos) e compactação em ZIP (`868.018` B).
- **Ciclo 5 (Definitivo):** Consolidação integral em **um único HTML5 autossuficiente** (`443.042` B) incorporando dados, `7` imagens Base64, binários do Termo via Blob, KPIs e gráficos SVG recalculados dinamicamente em runtime, além da edição **portfólio sanitizada** neste repositório (`129.244` B).

---

## 10. Correções e Melhorias
Entre os `35` itens entregáveis e os bugs corrigidos durante o próprio desenvolvimento destacam-se:
- **Qualidade de Dados Logísticos:** detecção de valores `1080 KGM` (`1.080 kg`) e `1500 KGM` (`1.500 kg`) excedendo o teto de `30 kg` dos Correios (vs. SKU controle `0.62 KGM`), acompanhada de esclarecimento inequívoco na notação brasileira e pendência de pesagem física em balança antes de salvar em painel.
- **Telemetria & Catálogo:** `HTTP 404` em disparos para Meta (Loja B), `HTTP 401` no feed social e `38,9%` (`7/18`) de itens esgotados na vitrine de Destaques.
- **Correções no Próprio Painel:** eliminação de `7` links relativos quebráveis, cálculo dinâmico de indicadores/SVGs, escape XML nos `7` diagramas vetoriais e eliminação de overflow horizontal em `390×844`.

---

## 11. Arquitetura da Entrega Offline
Para que uma usuária não técnica abra o diagnóstico em outro computador sem Node, Python ou servidor HTTP local, consolidou-se todo o runtime em HTML único clássico (zero `fetch()`, zero módulos ES bloqueáveis por CORS em `file://`, zero CDNs). Documentou-se explicitamente a diferença entre o **painel HTML5 executável no navegador** e o **arquivo ZIP contêiner de arquivamento/envio**, bem como a limitação nativa de navegadores móveis sob esquema `file://` (onde a abertura ideal por 1 toque exige hospedagem HTTPS estática). Ver detalhes e decisões em [`technical-decisions.md`](./technical-decisions.md).

---

## 12. Testes e Resultados
- **Auditoria Estática & Anti-Vazamento (`verificar_vazamento_github.py`):** `EXIT CODE 0`, `0` vazamentos, validação de links relativos/internos e XML íntegro dos `7` SVGs.
- **Navegador Chromium ao vivo:** HTTP `200 OK`, `1` requisição HTTP única, `0` erros no console, `12/12` seções navegáveis, KPIs dinâmicos, filtros + estado vazio + CSV export, busca `Ctrl+K`, download de template via Blob, lightbox `7/7` e `0` overflow horizontal em Desktop (`1280×800`) e Mobile (`390×844`).
- **Limitações honestas do ambiente:** validação CLI via `node --check`, `page.emulateMedia('print')` e navegadores Edge/Safari não estavam disponíveis na sandbox automatizada (registrados em [`testing-and-validation.md`](./testing-and-validation.md) e [`tests/public-validation-checklist.md`](../tests/public-validation-checklist.md)).

---

## 13. Decisões Técnicas
Foram formalizados `10` registros em [`technical-decisions.md`](./technical-decisions.md) (`TDR-01` a `TDR-10`), cobrindo: separação Fase 1/2, fonte única JSON, eliminação de CORS/`fetch()` para `file://`, geração nativa `.docx`/`.pdf` sem dependências externas, segregação de lentes Executiva vs. Técnica, escolha por arquivo único HTML5, notação inequívoca `KGM`, dupla passagem SHA-256 para imagens e mitigação contra reidentificação no portfólio.

---

## 14. Governança e Proteção de Dados
Adotou-se segregação em `4` zonas físicas distintas (ambiente original privado, pacote executivo da gestora, documentação técnica privada e portfólio público sanitizado). Neste repositório público foram removidos marcas, domínios, plataforma/tema específicos, SKUs reais, localidades, fotos originais, contratos, preços internos e hashes privados. Reforçou-se ainda a distinção de segurança: `robots.txt` e `<meta name="robots">` orientam apenas rastreamento e indexação — **não garantem desindexação, privacidade nem autenticação**, mantendo o pacote localmente bloqueado até autorização específica ([`DATA_SANITIZATION_POLICY.md`](./DATA_SANITIZATION_POLICY.md)).

---

## 15. Limitações
- Esta fase cobriu exclusivamente inspeção pública externa + fluxos simulados não destrutivos; hipóteses internas (código do tema, conta GA4 e pesagem física em balança) dependem da Fase 2 mediante autorização expressa.
- O painel entregue não representa implantação de código nas lojas de produção, pois nenhuma alteração nos sites foi executada sem autorização da contratante.
- Testes automatizados em Edge/Safari físicos e impressão física permanecem pendentes de conferência final no ambiente do usuário.

---

## 16. Competências Efetivamente Demonstradas
- **Engenharia de Dados & Qualidade de Metadados:** extração e auditoria de `JSON-LD`, detecção de anomalias de unidade (`1080 KGM` vs `0.62 KGM`), construção de fonte única de verdade e reconciliação quantitativa (`48 → 35`).
- **Telemetria Web & Auditoria Digital:** análise de requisições HTTP (`401`/`404`), rastreabilidade criptográfica `SHA-256` e engenharia de fluxo ponta a ponta.
- **Engenharia de Software Frontend & Empacotamento:** HTML5/CSS3/JS zero-dependências, gráficos SVG dinâmicos, design responsivo sem overflow horizontal, exportação Blob offline e scripts Python de automação e auditoria.
- **Governança LGPD & Engenharia Humano-LLM:** supervisão crítica de agentes de IA, erratas documentadas, controle de acesso por menor privilégio e sanitização anti-reidentificação.

---

## 17. Conclusão Profissional
Este projeto demonstra uma entrega completa de auditoria diagnóstica orientada por dados e engenharia de produto offline — desde a coleta não destrutiva e validação anti-alucinação até a consolidação em arquivo HTML único autossuficiente e este estudo de caso sanitizado. Todo o ciclo comprova rigor técnico na condução assistida por LLMs, priorizando evidências verificáveis, transparência sobre limitações e proteção absoluta dos dados da organização auditada.
