# Política de Privacidade, Indexação, Anonimização e Autorizações (Seções 9.1, 9.2 e 9.5)

> **[🇧🇷 Português (PT-BR)](./DATA_SANITIZATION_POLICY.md) | [🇺🇸 English (EN)](./DATA_SANITIZATION_POLICY.en.md)**  
> **Responsável:** Gabriel Gomes da Silva (Engenharia de Dados)  
> **Legislação de Referência:** Lei Geral de Proteção de Dados Pessoais (LGPD — Lei nº 13.709/2018)

---

## 1. Segregação Física entre Estrutura Privada e Pública (Seção 9.4)
- **Estrutura Privada (NUNCA sobe ao Git):** diários originais imutáveis, anexos técnicos retrospectivos, capturas reais `.jpg`, documentos comerciais/contratos, relatórios internos, backups `SHA-256`, scripts/scanners locais e documentos de governança.
- **Estrutura Pública (`ecommerce-data-quality-ux-audit/`):** `README` (`PT/EN`), painel HTML5 sanitizado (`index.html`), estudo de caso, metodologia, inventário tecnológico, colaboração Humano–LLM, decisões técnicas, testes e validações, política de sanitização, evidências sintéticas `.svg` e Jornal da Jornada sanitizado.

---

## 2. Política de Indexação vs. Controle de Acesso (Ajuste 9.1)

Para evitar equívocos técnicos comuns em hospedagem estática, este projeto diferencia formalmente cinco conceitos independentes:

| Conceito | Definição Técnica Correta | Limite Prático |
| :--- | :--- | :--- |
| **1. Rastreamento (*Crawling*)** | Descoberta e leitura de URLs por robôs automatizados (orientada por `robots.txt`). | É apenas uma diretiva voluntária; rastreadores não obedientes podem ignorá-la. |
| **2. Indexação (*Indexing*)** | Inclusão da URL nos resultados de buscadores (orientada por `<meta name="robots" content="noindex">`). | Se `robots.txt` bloquear o rastreamento (`Disallow: /`), o buscador pode **não ler** o `noindex` e ainda assim listar a URL descoberta por links externos. |
| **3. Privacidade** | Ausência de dados pessoais ou empresariais identificáveis/sensíveis no conteúdo servido. | Deve ser garantida na origem (sanitização), nunca delegada a headers de buscador. |
| **4. Autenticação** | Verificação formal de identidade (usuário/token/SSO) antes de servir qualquer resposta HTTP útil. | Ausente em páginas estáticas públicas do GitHub Pages gratuito. |
| **5. Acesso público por URL** | Qualquer pessoa com o link `https://` consegue carregar o HTML e ler todo o código-fonte entregue. | **Regra do repositório:** tudo que entra em `ecommerce-data-quality-ux-audit/` é seguro mesmo em acesso aberto por URL. |

**Configuração Recomendada:**
- **Enquanto aguarda autorização:** manter [`robots.txt`](../robots.txt) em `Disallow: /`, `<meta name="robots" content="noindex, nofollow">` em [`index.html`](../index.html) e **nenhuma publicação externa ativa** (`.git` ausente). **Ressalva:** `robots.txt` **não garante desindexação**.
- **Após autorização para portfólio profissional:** alterar [`robots.txt`](../robots.txt) para `Allow: /` e remover `noindex` do `index.html` se o objetivo for descoberta por recrutadores em buscadores — ou, se desejar apenas compartilhamento por link direto (*link-only*), liberar o rastreamento no `robots.txt` mantendo `<meta name="robots" content="noindex, nofollow">` para permitir que o buscador leia a diretiva `noindex`. Para proteção real por senha/SSO, utilizar camada Zero Trust / Access em vez de GitHub Pages público.

---

## 3. Auditoria de Reidentificação Indireta (Ajuste 9.2)
A simples exclusão do nome comercial da contratante não comprova anonimização se combinações de dados permitirem reconhecimento por quem conhece a operação:

| Vetor Avaliado | Análise de Risco | Mitigação Aplicada (Sem Alterar Métricas Reais) |
| :--- | :--- | :--- |
| **Nome, Domínios & Localidade** | Identificação direta | `Loja A (Moda Casual)`, `Loja B (Moda Festa)`, `*.exemplo.com.br`, `Cidade-Sede Regional`. |
| **Stack + Tema Específicos** | Combinação facilita busca reversa no varejo | Generalizados para `Plataforma SaaS de E-commerce (tema legado padrão)`. |
| **Nomes de Produtos & Vitrine** | URLs ou títulos únicos de peças | Convertidos em `SKU-B01`..`SKU-B05` e `blocos de categorias promocionais`, mantendo `1080 KGM`, `1500 KGM`, `0.62 KGM` e `38,9%` (`7/18`). |
| **Métricas Comerciais & Parcelamento** | Combinação específica de parcelas/preços | Valores comerciais privados (`R$`) totalmente removidos; textos de parcelas generalizados como divergência sem citar regras exclusivas da vitrine. |
| **Datas / Horários & E-mails** | Cruzamento de logs operacionais | Horários exatos de testes removidos; mantida apenas `14/12/2026` no relato retrospectivo da Seção 3 e `Dezembro/2026` nos painéis. |
| **Evidências Visuais** | Layouts/fotos reais expõem marca e modelos | Substituídas integralmente por `7` diagramas vetoriais `.svg` sintéticos claramente rotulados. |

---

## 4. Separação das Seis Autorizações Distintas (Ajuste 9.5)
Nenhuma autorização abrange automaticamente as demais:

| Tipo de Autorização | Situação Atual | Observação |
| :--- | :---: | :--- |
| **1. Autorização para execução da Fase 1 pública** | Concluída em leitura externa | Sem alterações em produção |
| **2. Autorização para acesso administrativo interno (Fase 2)** | **Pendente** | Regida por Termo privado próprio (`2-A`/`2-B`) |
| **3. Autorização para utilização de dados derivados anonimizados** | **Pendente de formalização** | Base deste pacote sanitizado |
| **4. Autorização para divulgação como estudo de caso** | **Pendente** | Não presumida pela entrega executiva |
| **5. Autorização para publicação no GitHub / GitHub Pages** | **Pendente (Bloqueada)** | `.git` inexistente |
| **6. Autorização para utilização em portfólio profissional** | **Pendente** | Exige aprovação expressa da contratante + autor |

---

## 5. Auditoria Dupla Pré-Publicação
Todos os arquivos públicos passam por scanner automatizado (`verificar_vazamento_github.py` exigindo `EXIT CODE 0`, comentários HTML, links relativos e XML dos SVGs) **e revisão manual humana obrigatória**.
