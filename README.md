# Pendências · guia de publicação (Netlify)

Arquivos: `index.html` (o jogo inteiro) e `og.png` (prévia do LinkedIn).

## Publicar sem programar
1. Acesse https://app.netlify.com/drop e crie uma conta gratuita.
2. Arraste a pasta `pendencias-jogo` (ou o .zip) para a página.
3. Netlify devolve um endereço `https://nome-aleatorio.netlify.app`. Em "Site configuration", você pode trocar o nome.

## Ajustes depois de publicar
No `index.html`:
- Procure `og:image` e troque `https://SEU-SITE.netlify.app/og.png` pelo seu endereço real. Sem isso o LinkedIn não mostra a imagem.
- Procure `const CONFIG` e preencha `contoUrl` (link do conto), `siteUrl` e `autor`.
- Suba de novo a pasta. Para forçar o LinkedIn a atualizar a prévia: https://www.linkedin.com/post-inspector/

## Mudar textos
Todo o conteúdo está no bloco `STEPS` do `index.html`. Cada etapa tem `options`, com `res` (consequência), `cost`, `pend` (pendência) e `stance` (procedimento, parcial ou vao).
