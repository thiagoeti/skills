---
name: web-social-share
description: Use quando trabalhar em og:* ou Open Graph. Metadados para compartilhar.
license: Unlicense
metadata:
  author: thiagoeti
  version: 1.0.0
---

# Social Share

Foco: prévia de link no WhatsApp.
**Cada página tem imagem, título e descrição próprios**, nunca repetidos em outra página.

## Regra nº 1: principal

- Imagem já existe → não mexer.
- Não existe → criar.
- Página alterada → conferir se a imagem ainda corresponde ao conteúdo, se não, criar uma nova;

**Se solicitado atualização, atualize sem questionar.**

## Estrutura

**Use sempre a URI da página** como caminho e nome do HTML e da imagem: `/blog/post` → `.og/blog/post.html` e `.og/blog/post.jpg`. A home (`/`) é `index`.

```txt
.
├── .og/                      # source of truth: HTML and its image
│   ├── index.html
│   ├── index.jpg
│   ├── about.html
│   ├── about.jpg
│   ├── contact.html
│   └── contact.jpg
└── public/                   # recreated on build
    └── og/                   # copy of the .jpg files only
        ├── index.jpg         # /        → /og/index.jpg
        ├── about.jpg         # /about   → /og/about.jpg
        └── contact.jpg       # /contact → /og/contact.jpg
```

- `public/` é recriado: o print é salvo em `.og/` e só uma cópia do `.jpg` vai para `public/og/`.
- A cópia faz parte do script que recria o `public/`, nunca é manual.
- Página removida → apagar o HTML e a imagem dela em `.og/`.

## Imagem

Feita em HTML e exportada por print. **A criação é livre**: composição, cores, tipografia, ilustração, foto, formas e textura. Cada página pede uma ideia visual própria, ligada ao seu conteúdo e à identidade da marca; trocar só o texto de um mesmo layout não basta.

No WhatsApp ela aparece com ~270px de largura (4 a 5 vezes menor) e pode ter as bordas cortadas. Por isso, o padrão é:

- **Caixa**: HTML e print com exatamente 800×800, sem rolagem.
- **Foco**: uma ideia principal, entendida em um segundo, com poucas palavras.
- **Escala**: componentes GRANDES, que ocupem a caixa, pois será reduzido no print. Não coube → cortar conteúdo, nunca diminuir.
- **Arquivo**: JPG qualidade 85, **< 200 KB**. Nunca SVG, AVIF ou GIF animado.
- **Tema**: usar o tema do projeto (cores, fontes, logo e estilo visual), lido do próprio código, nunca inventado. A imagem deve parecer parte do site; a criatividade fica na composição.

## Tags

- Nunca omitir nenhuma tag do bloco abaixo.
- No HTML enviado pelo servidor, nunca inseridas via JavaScript.
- Endereços absolutos `https://` e sem UTM.
- `og:title` com até ~60 caracteres, sem o nome da marca; `og:description` com até ~100.
- `og:type` é `website`; `article` só em posts.
- `og:locale` no idioma da página, com underscore (`pt_BR`).

```html
<meta property="og:type" content="website">
<meta property="og:title" content="About us">
<meta property="og:description" content="Meet the team building simple tools for small businesses.">
<meta property="og:url" content="https://example.com/about">
<meta property="og:site_name" content="Brand">
<meta property="og:locale" content="en_US">
<meta property="og:image" content="https://example.com/og/about.jpg">
<meta property="og:image:width" content="800">
<meta property="og:image:height" content="800">
<meta property="og:image:alt" content="Brand team working around a table">
<meta name="twitter:card" content="summary">
```

## Validar

1. Conferir cada página tem sua própria imagem e seus próprios metadados. Vale para qualquer framework (Astro, Next.js ou outro).
2. Conferir cada imagem: componentes grandes, texto legível e nada cortado.

## HTML

Todo HTML de `.og/` leva `noindex` no `<head>`: ele só serve para gerar a imagem e não deve aparecer em buscadores se for publicado por engano.

```html
<meta name="robots" content="noindex">
```
