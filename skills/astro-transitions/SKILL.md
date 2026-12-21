---
name: astro-transitions
description: Use ao trabalhar com Astro em transição ou animação entre páginas, navegação sem recarregar, card que vira página, manter player ou estado entre páginas, tema piscando ao navegar, ClientRouter, transition:name, transition:animate, transition:persist, navigate() ou ::view-transition. Define o que anima, o que persiste e o ciclo de scripts na troca de página.
license: Unlicense
metadata:
  author: thiagoeti
  version: 1.0.0
---

# Astro - View Transitions

- [Astro - View Transitions](https://docs.astro.build/en/guides/view-transitions/)
- [MDN - View Transition API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API)

## Diretivas

| Caso | Use |
|---|---|
| Página inteira | `<html transition:animate="none">` no layout base; sem isso tudo faz `fade` |
| Mesmo objeto nas duas páginas (card → título) | `` transition:name={`post-${slug}`} `` + `transition:animate="initial"` nas duas pontas |
| Estado que sobrevive à troca (player, island) | `transition:persist`; manter as props antigas → `transition:persist-props` |
| Navegar por JS | `navigate(href)` de `astro:transitions/client`; valide `href`, ele não sanitiza |
| Link ou form que precisa recarregar | `data-astro-reload` |

## Regras

- Com `none` no `<html>`, elemento sem `transition:animate` não anima.
- `transition:name` repetido na mesma página → o navegador pula a transição.
- Imagem que muda de proporção → `::view-transition-old(nome)` e `::view-transition-new(nome)` com `height: 100%` e `object-fit`, senão estica.
- Duração e curva no `<html>` com os tokens do tema: `[&::view-transition-group(*)]:[animation-duration:…]`.
- Não escreva `prefers-reduced-motion` para a transição: o `<ClientRouter />` já desliga todas as animações.
- Listener em `document`/`window`: registre no topo do script, que roda uma vez; dentro de `astro:page-load` acumula a cada navegação.
- Timer e observer criados em `astro:page-load` → encerre em `astro:before-swap`.
- Tema por classe no `<html>` → `<script is:inline>` que reaplica em `astro:after-swap`, senão pisca o tema claro.
- Teste avançar e voltar.
