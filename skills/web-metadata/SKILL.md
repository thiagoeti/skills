---
name: web-metadata
description: Use quando trabalhar em HTML `<head>` ou metadados.
license: Unlicense
metadata:
  author: thiagoeti
  version: 1.0.0
---

# Metadados

O `<head>` da página.

## Regras

- TODAS páginas devem ter seus dados diferentes, que definem a página (title, description, canonical, etc..).
- Canonical em URL absoluta sem UTMs.
- `lang` BCP 47 (`pt-BR`) igual ao idioma do conteúdo.

## Bloco obrigatório e ordem

**Esté é o mínimo que toda página deve ter:**

```html
<!doctype html>
<html lang="en">
<head>

	<!-- Base -->
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
	<meta name="robots" content="index, follow" />

	<!-- Page -->
  <title>Page title | Brand</title>
  <meta name="description" content="Page summary.">
	<meta name="author" content="@thiagoeti" />

	<!-- URL -->
  <link rel="canonical" href="https://example.com/page">
	<!-- GEO AI LLMs -->
	<link rel="describedby" href="https://example.com/llms.txt" />
	<link rel="alternate" type="text/markdown" href="https://example.com/index.md" />
	<link rel="alternate" type="application/json" href="https://example.com/index.json" />

	<!-- Brand -->
	<link rel="icon" href="/favicon.ico" sizes="32x32">
  <link rel="icon" href="/logo.svg" type="image/svg+xml">
  <link rel="apple-touch-icon" href="/logo.png">
  <link rel="manifest" href="/site.webmanifest">
  <meta name="theme-color" content="#0f172a">

  <!-- Social: og:* -->

</head>
```
