# Checklist de Validação do Pacote Público Sanitizado Bilíngue (Seção 9.6 & 12)

> **[🇧🇷 Português (PT-BR)](./public-validation-checklist.md) | [🇺🇸 English (EN)](./public-validation-checklist.en.md)**  
> **Pasta Auditada:** `ecommerce-data-quality-ux-audit/` (`33` arquivos bilíngues)  
> **Data do Último Ciclo de Testes:** 2026-12-15  
> **Estado de Publicação:** **PUBLICADO & VALIDADO AO VIVO** em [https://gomesai.github.io/ecommerce-data-quality-ux-audit/](https://gomesai.github.io/ecommerce-data-quality-ux-audit/) (branch `main`, GitHub Pages HTTPS)

---

## 1. Resultados dos Testes Automatizados & Estáticos (`verificar_vazamento_github.py`)
| Verificação | Critério Exigido | Resultado Observado |
| :--- | :--- | :--- |
| Estrutura de arquivos autorizada (`33` arquivos bilíngues) | Exclusivamente os `33` arquivos da estrutura Seção 11 (`README`/`docs`/`evidence`/`tests` em PT-BR e EN + `index.html`) | **APROVADO (`33/33` arquivos validados)** |
| Auditoria anti-vazamento & anti-reidentificação | `EXIT CODE 0`, `0` alertas em conteúdo, comentários HTML, SVGs e metadados | **APROVADO (`EXIT CODE 0`, `0` vazamentos)** |
| Integridade XML dos `7` diagramas `.svg` + `7` SVGs inline | Validação via `xml.etree.ElementTree.fromstring()` sem erro | **APROVADO (`7` externos + `7` inline XML válidos)** |
| Links relativos Markdown (PT-BR ↔ EN) e `#sec-*` | Todos os `22` arquivos Markdown e âncoras resolvem sem quebra | **APROVADO (`0` links quebrados)** |
| Ausência de dependências externas / CDNs | `0` URLs `http(s)://` em `src=` / `href=` no `index.html` | **APROVADO (`0` dependências externas)** |

---

## 2. Resultados dos Testes Ao Vivo em Navegador (Chromium em `127.0.0.1:8770` e Produção `https://gomesai.github.io/ecommerce-data-quality-ux-audit/`)
| Teste Funcional / Responsivo | Escopo | Resultado Observado |
| :--- | :--- | :--- |
| Carga HTTP limpa (`1` requisição HTTP, `200 OK`, `0` erros JS) | Desktop (`1280×800`) | **APROVADO em Produção GitHub Pages (`200 OK`, `0` erros JS, `0` CDNs)** |
| Alternador bilíngue `🌐 EN / PT` na barra superior | Desktop & Mobile | **APROVADO (`pt-BR ↔ en`, banners, sidebar, SVGs e botões)** |
| Navegação nas `12` seções + `#backHomeBtn` + referências | Desktop (`1280×800`) | **APROVADO (`12/12` seções + link `journey-journal` em `#sec-12`)** |
| KPIs dinâmicos (`ALL`, `Loja A`, `Loja B`) + `2` gráficos SVG | Seção 3 | **APROVADO (`35/28/7`, `20/16/4`, `15/12/3` + `2` SVGs bilíngues)** |
| Renderização dos `7` diagramas SVG + Lightbox (`←`/`→`/`Esc`) | Seção 7 | **APROVADO (`7/7` `445,71 × 259,99 px` + `E01↔E03` + `Esc`)** |
| Matriz `35` melhorias, estado vazio, `Limpar filtros` e CSV | Seção 8 | **APROVADO (`35 → 0 → 35` + download `11.6 kB`)** |
| Busca global `Ctrl+K`, tema Claro/Escuro e download `.txt` | Global + Seção 11 | **APROVADO (busca `'frete'` `4` hits, tema `light/dark`, download `969 B`)** |
| Mobile (`390×844`): `0` erros JS, `0` overflow horizontal (inclusive c/ `🌐`), `☰ Menu` | Mobile (`390×844`) | **APROVADO (`maxRight <= 363,20 px <= 375,20 px` em PT e EN; drawer abre/fecha)** |

---

## 3. Itens Limitados pelo Ambiente / Pendentes para Pós-Autorização
- Validação em Microsoft Edge, Safari físico, CLI `node --check`, `page.emulateMedia('print')` e abertura direta pós-deploy em URL HTTPS no celular: **PENDENTE / BLOQUEADA POR LIMITAÇÃO DA SANDBOX** (conferir após autorização específica de publicação).
