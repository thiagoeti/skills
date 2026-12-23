---
name: web-sitemap-xml
description: Use que trabalhar no sitemap.
license: Unlicense
metadata:
  author: thiagoeti
  version: 1.0.0
---

# Sitemap.xml

**Coloque todas rotas sempre.**
**Atualize tudo sempre que qualquer alteração nas páginas do projeto ocorrer.**

## Regra nº 1: principal

- Imagem já existe → não mexer.
- Não existe → criar.
- Página criada ou alterada → atualize.

**Se solicitado atualização, atualize sem questionar.**

## Estrutura

`public/` é recriado e o que estiver só nele se perde: crie e atualize sempre em `.meta/sitemap.xml`.

```txt
.
├── .meta/
│   └── sitemap.xml           # source of truth, update here
└── public/                   # recreated on build
    └── sitemap.xml           # copy
```

## Regras

- Gere a partir da fonte de verdade rotas, nunca rastejando o próprio site.
- `lastmod` tente colocar a data real de alteração do conteúdo.
- `<priority>` e `<changefreq>`: o Google ignora. Não use.
- Escape: `&` → `&amp;`; um `&` cru invalida o arquivo inteiro. Não-ASCII percent-encoded. UTF-8.
- Confirme antes de substituir um sitemap em produção.

## Qual URL entra

| Entra | Fica de fora |
|---|---|
| canônica de si mesma | variante com parâmetro, filtro, ordenação, busca interna |
| responde 200 | 3xx, 404, 5xx |
| indexável | `noindex` ou bloqueada no `robots.txt` |
| pública | login, carrinho, checkout |

## Exemplo base

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2026-09-14</lastmod>
  </url>
  <url>
    <loc>https://example.com/about</loc>
    <lastmod>2026-08-02</lastmod>
  </url>
  <url>
    <loc>https://example.com/contact</loc>
    <lastmod>2026-05-20</lastmod>
  </url>
</urlset>
```
