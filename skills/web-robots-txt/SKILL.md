---
name: web-robots-txt
description: Use quando trabalhar em robots.txt.
license: Unlicense
metadata:
  author: thiagoeti
  version: 1.0.0
---

# Robots.txt

O `/robots.txt` controla **rastreamento**.

## Regra nº 1: principal

- Imagem já existe → não mexer.
- Não existe → criar.

**Se solicitado atualização, atualize sem questionar.**

## Estrutura

`public/` é recriado e o que estiver só nele se perde: crie e edite sempre em `.meta/robots.txt`.

```txt
.
├── .meta/
│   └── robots.txt            # source of truth, edit here
└── public/                   # recreated on build
    └── robots.txt            # copy
```

## Regras

- Deve conter endereço para o sitemap.
- Utilize mais para Disallow, em casos específicos.
- Normalmente Allow para tudo.
- Nunca bloqueie `Googlebot` para barrar IA — derruba a Busca. O token é `Google-Extended`.

- **NUNCA altere nada sem confirmação.**

## Rastejo ≠ índice

Para desindexar: **permita o rastejo** e sirva `noindex` (meta ou `X-Robots-Tag`). `Disallow` + `noindex` na mesma URL → o `noindex` nunca é lido e a URL fica indexada.

## Exemplo base

O site pode ter arquivos próprios para melhorar a leitura por IA: `llms.txt`, `index.md` e `index.json`. Quando existirem, indique-os em comentários no `robots.txt`; liste só os que o site realmente publica.

```txt
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap.xml

# AI-readable content
# LLMs: https://example.com/llms.txt
# Markdown: https://example.com/index.md
# JSON: https://example.com/index.json
```
