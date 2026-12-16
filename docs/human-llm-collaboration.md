# HUMAN-LLM COLLABORATIVE ENGINEERING — SUPERVISION, VALIDATION & QUALITY ASSURANCE

> **[🇧🇷 Português (PT-BR)](./human-llm-collaboration.md) | [🇺🇸 English (EN)](./human-llm-collaboration.en.md)**  
> **Propósito:** Demonstrar, com base em registros reais do projeto (ver também Parte V de [`journey-journal.md`](./journey-journal.md)), como conduzi, questionei, corrigi e homologuei ferramentas e agentes de Inteligência Artificial sob governança técnica humana.

---

## 1. Fluxo Real de Engenharia em 10 Etapas

1. **Identificação do problema pelo responsável:** definição do gargalo de negócio/técnico (ex.: avaliar lojas apenas via superfície pública sem risco operacional, depois consolidar entrega em HTML único offline e portfólio sem vazamentos).
2. **Definição do objetivo e critérios:** criação de regras de não-destrutividade, filtro de solucionabilidade e separação estrita entre camadas Técnica Privada, Executiva e Portfólio.
3. **Elaboração de instruções e restrições:** especificação em módulos sequenciais, checkpoints obrigatórios de aprovação e diretrizes de Engenharia de Dados.
4. **Análise crítica da solução proposta pela IA:** revisão de cada relatório, código HTML/JS e captura gerada pelo agente.
5. **Identificação de inconsistências e lacunas:** confronto direto entre a saída da IA e o comportamento real observado no navegador/caixa de entrada.
6. **Solicitação de correções e refinamentos:** comandos direcionados de revisão, remoção de falsos positivos e redesign estrutural.
7. **Avaliação do código e das alterações:** inspeção de integridade de arquivos, hashes `SHA-256`, links relativos e separação de dados sensíveis.
8. **Testes reais de funcionamento:** execução em ambiente isolado (Chromium Desktop `1280×800`, Tablet `768×1024`, Mobile `390×844`, mais teste isolado no computador do usuário).
9. **Rejeição ou aprovação das soluções:** reprovação de entregas intermediárias com pendências (ex.: HTML único anterior que mantinha `./documentos/` relativos ou SVGs com XML quebrado) até sanear integralmente.
10. **Consolidação da versão homologada:** promoção controlada somente após validação completa e preservação imutável de backups.

---

## 2. Casos Concretos em que a Supervisão Humana Corrigiu a IA

| Ocorrência Real | Falha / Insuficiência Inicial da IA | Intervenção Crítica de Gabriel | Resolução Validada |
| :--- | :--- | :--- | :--- |
| **1. Auditoria de E-mails Transacionais** | Webmail bloqueado na sandbox levou o agente a relatar apenas `1` e-mail sem link de ativação. | Realizou o cadastro assistido ao vivo e corrigiu o fato: chegaram `2` e-mails sequenciais sem logotipo e com remetente genérico da plataforma. | Reanálise dos fluxos e inclusão de `5` recomendações estruturais de e-mail transacional no diagnóstico. |
| **2. Falsos Positivos de Primeira Passagem** | Leitura inicial relatou sitemap vazio (`innerText` em XML retorna vazio) e ausência de fotos capturadas antes do *lazy-load*. | Exigiu rigor anti-alucinação para não reportar problemas irreais. | Segunda passagem independente refutou os falsos positivos (`465` URLs no sitemap e `7/7` fotos ativas) e instituiu a Regra de Dupla Passagem. |
| **3. Limite de Tela Pós-Pix** | Fluxo inicial de auditoria ainda não contemplava ações do comprador após gerar o QR Code Pix. | Identificou na simulação própria que não há opção de cancelar/adicionar itens no Pix em andamento. | Avaliação de viabilidade classificou como núcleo fechado não editável (`INVIÁVEL`) com mitigação via canais de atendimento — evitando promessa técnica falsa. |
| **4. Erro de Carga Local & Vazamento entre Lentes** | HTML único inicial falhou/abriu truncado em código (`ERR_CONNECTION_RESET` > `60 KB`) e a versão de transição vazou precificação/arquivos privados na lente Executiva. | Reportou o erro ao vivo, forneceu referência arquitetural de workspace e exigiu segregação rigorosa + remoção de preços na camada da gestora. | Otimização de imagens (`720 px` Q72), servidor HTTP/1.1 UTF-8 de testes, separação real das lentes e posterior consolidação em `443 KB` autocontido. |
| **5. Reconciliação de Pacotes Comerciais** | Divergência documental entre `47` vs `48` registros e dúvida se itens condicionais integravam o pacote base. | Determinou auditoria integral cruzada para eliminar duplicidades e contradições antes da entrega. | Reconciliação exata (`48` brutos → `35` acionáveis = `28` base + `7` condicionados; `13` fora de escopo direto). |
| **6. Bugs na QA do Portfólio Sanitizado** | Primeira compilação gerou `6` SVGs (`E03`–`E08`) com `&` não escapado no XML e título do cabeçalho causando overflow mobile (`434 px > 375 px`). | Exigência prévia de testes reais em navegador Desktop + Mobile antes de aprovar qualquer entrega. | Adicionado escape XML + validação `ElementTree.fromstring()` nos build/testes e quebra responsiva do título (`0` overflow). |

---

## 3. Matriz de Atribuição de Responsabilidades (Seção 5)

| Dimensão | Responsabilidade | Evidência Verificável |
| :--- | :--- | :--- |
| **Identificação do problema** | **Compartilhada (Humano + IA)** | Gabriel definiu escopo de negócio, fluxo Pix/e-mails e bugs de interface; os scripts e subagente navegador identificaram falhas de `JSON-LD`, HTTP `401/404` e CSS. |
| **Definição metodológica** | **Gabriel Gomes da Silva (com estruturação assistida por IA)** | Diretriz de Data Engineer Sênior, fases Pública vs. Interna, check-points obrigatórios e filtro de solucionabilidade. |
| **Decisão técnica** | **Gabriel Gomes da Silva** | Aprovação de arquivo único autocontido, separação de ambientes, bloqueio contra publicação sem autorização e escopo contratual modular. |
| **Produção de código** | **IA sob especificação e revisão humana** | Geração dos scripts Python, HTML5/CSS3/JS e diagramas SVG a partir dos requisitos e correções direcionadas por Gabriel. |
| **Revisão crítica** | **Gabriel Gomes da Silva + Verificação Cruzada** | Correções factuais (e-mails, Pix), rejeição de promessas fora de escopo e auditoria anti-alucinação. |
| **Testes** | **Agente (Estático + Chromium) + Gabriel (Duplo clique/PC real)** | `etapa2_testes_estaticos.py`, `verificar_vazamento_github.py`, subagentes `browser` e cópia isolada validada pelo usuário antes da promoção. |
| **Aprovação final** | **Gabriel Gomes da Silva (e Contratante para deploy externo)** | Trava sequencial preservada antes da promoção oficial (`10_`) e bloqueio duplo mantido antes de qualquer publicação no GitHub (`11_`). |
