# App de refeições para dieta

App web estática (um único `index.html`) que gera refeições por calorias/proteína/orçamento, com produtos e preços verificados de Pingo Doce, Continente e Lidl (Portugal) e lista de compras por loja.

Publicada no Cloudflare Pages. Para atualizar preços: exportar a nova versão da app, substituir `index.html` (mantendo as tags de ícone/manifest no `<head>`) e fazer push para `main` — o Pages faz deploy automático se estiver ligado a este repositório.

Os ícones PNG estão guardados em base64 (`icons/*.png.b64`) porque a ferramenta de push só aceita texto; o comando de build do Cloudflare Pages reconstrói os PNG:
`for f in hero.webp.b64 icons/*.png.b64; do base64 -d "$f" > "${f%.b64}"; done` com diretório de saída `.`.
