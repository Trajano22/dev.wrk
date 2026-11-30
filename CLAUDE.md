# Dev.wrk — site para clientes

Site estático de uma página para clientes contratarem serviços (sites, sistemas, jogos, social media, design), tudo sob orçamento.
Arquivos: `index.html` + `style.css` + `script.js` + `img/`. Sem build e sem dependências. Responder sempre em português.

- **No ar:** https://dev-wrk.vercel.app (o antigo prodigoo.vercel.app redireciona para cá)
- **Repositório:** github.com/Trajano22/dev.wrk (branch `main`). O Vercel publica sozinho a cada `git push`.
- **Nome da marca:** Dev.wrk (antes Prodigo_o e Olethros_s). O símbolo é o cubo com `>_` em `img/logo.svg`.

## Como rodar e testar
- Abrir o `index.html` no navegador, ou: `python -m http.server 5501` dentro da pasta e acessar http://localhost:5501.
- Testar no computador e no celular (375 px) antes de publicar.
- Ao mudar `style.css` ou `script.js`, aumentar o `?v=` nos links do `index.html` para o navegador não usar a versão velha.

## Visual
- Paleta: `#0E1D21` (fundo), `#122E34`, `#253F47`, `#677E8A`, `#ABAFB5`, branco `#E9ECEE` (títulos, nome e símbolo).
- Fontes: Plus Jakarta Sans (títulos) e Inter (textos). O usuário quer texto legível e **sem degradê/esmaecimento** nos títulos e frases.
- Cards de trabalho: capa com mosaico (1 grande + 2 pequenas); imagens extras só no lightbox. Filtro usa `data-cat` (pode ter mais de uma categoria separada por espaço).

## Regras
- Prints do MOVIX (sistema de trabalho, dados reais): **borrar placas, nomes e dados pessoais**. Não citar o nome da empresa no site.
- Contato: WhatsApp (92) 99212-0062. O formulário monta a mensagem e abre o WhatsApp (não há servidor).
- `git push` publica o site: só fazer quando o usuário pedir. Commits em português, curtos.
