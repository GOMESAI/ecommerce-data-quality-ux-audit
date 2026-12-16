# Metodologia de Engenharia de Dados & Auditoria Digital (8 Frentes)

> **[🇧🇷 Português (PT-BR)](./methodology.md) | [🇺🇸 English (EN)](./methodology.en.md)**  
> **Autor:** Gabriel Gomes da Silva | **Complemento:** [`case-study.md`](./case-study.md) e [`journey-journal.md`](./journey-journal.md)

---

## 1. Princípio Operacional: Fase 1 (Pública) vs. Fase 2 (Interna com Menor Privilégio)
- **Fase 1 (Observabilidade Externa Somente-Leitura):** executada sem credenciais administrativas, via navegador e leitura pública de marcação HTML, metadados estruturados (`JSON-LD`), `robots.txt`, sitemaps XML e tráfego HTTP observável.
- **Fase 2 (Auditoria Interna Condicionada):** reservada estritamente após aceite formal em Termo de Autorização com escolha entre **2-A** (somente leitura interna) e **2-B** (execução em staging/backup após aprovação).

---

## 2. Regra Zero de Segurança e Ética (Não-Destrutividade)
1. Nunca finalizar compras reais em produção nem gerar registros financeiros indevidos.
2. Nunca testar credenciais sem autorização ou interagir com mecanismos anti-bot/CAPTCHA.
3. Utilizar CEPs públicos genéricos (ex.: `01310-100`) para validação comparativa de frete.
4. Esvaziar o carrinho após encerrar cada bateria de testes.

---

## 3. Pipeline de Coleta em 8 Frentes Técnicas

| Frente | Foco Técnico | Sinais Auditados & Exemplos de Achados |
| :--- | :--- | :--- |
| **1. Stack & Infra** | Arquitetura SaaS | Identificação do modelo de hospedagem, tema legado e limites operacionais observáveis. |
| **2. Rede & Telemetry** | Tráfego HTTP MarTech | Inspecionamento de `networkRequests()` revelando `HTTP 404` (Meta Loja B), `HTTP 401` (feed social) e ausência de disparo GA4 público. |
| **3. Data Quality** | `JSON-LD` & Catálogo | Auditoria de `weight`, `sku` e disponibilidade: `1080 KGM` / `1500 KGM` (> `30 kg` Correios) vs. controle `0.62 KGM`; ruptura de `38,9%` (`7/18`) nos Destaques. |
| **4. SEO Técnico** | URLs & Metadados | Mapeamento de canonicals mistos (`www` vs. raiz), ausência de `<h1>` semântico em páginas-chave e descrições curtas/duplicadas. |
| **5. Assets & Media** | Imagens & Payload | Verificação de *lazy-loading* e padronização das capturas privadas em `720 px` JPEG Q72 com custódia `SHA-256`. |
| **6. Jornada E2E** | Funil de Compra Desktop | Navegação Home → Busca válida/vazia → Filtros → PDP → Frete → Carrinho → Pré-Checkout Pix e validação transacional de 2 e-mails. |
| **7. Mobile UX** | Responsividade `390×844` | Medição de sobreposição (cookies sobre preço Pix), altura mínima de toque (`< 44 px`) e overflow horizontal em desktop. |
| **8. Legal & LGPD** | Superfície Regulatória | Conferência de Razão Social, CNPJ, Termos de Uso, canais oficiais sem duplicidade e política de consentimento. |

---

## 4. Regra de Dupla Passagem Anti-Alucinação
Todo achado coletado em primeira passagem passou por uma **segunda validação independente** antes de entrar nos painéis definitivos. Afirmações não reproduzidas na checagem cruzada foram reclassificadas em registro de erratas (ex.: verificação de que o sitemap possuía `465` URLs válidas e as fotos de lançamentos carregavam após a conclusão do *lazy-loading*).

---

## 5. Filtro de Solucionabilidade (48 Achados → 35 Ações) & Classificação Epistêmica
- **Faixa 1 — Escopo Base (`28` ações / `80,0%`):** viáveis via painel administrativo e CSS avançado.
- **Faixa 2 — Escopo Condicionado (`7` ações / `20,0%`):** dependentes de acesso estrutural ao tema pelo plano contratado.
- **Faixa 3 — Fora de Alçada (`13` itens excluídos da entrega direta):** núcleo fechado de checkout (ex.: impossibilidade de botões pós-Pix em tela proprietária), serviços terceirizados pagos ou eventos externos de DNS — documentados apenas no estudo técnico privado para transparência, nunca prometidos à contratante.
- **Rigor de Classificação:** itens de rastreamento não vistos em requisições HTTP externas são classificados estritamente como *não detectados externamente* até confirmação interna.
