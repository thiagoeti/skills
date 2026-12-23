---
name: web-llms-txt
description: Use quando trabalhar em `llms.txt`, índice ou markdown para IA.
license: Unlicense
metadata:
  author: thiagoeti
  version: 1.0.0
---

# llms.txt

O site completo em um único Markdown, para a IA ler sem rastejar HTML.

**Deve ter todo o conteúdo público do site, de todas as páginas.**
**Atualize tudo sempre que qualquer criação ou alteração nas páginas do projeto ocorrer.**

## Estrutura

`public/` é recriado e o que estiver só nele se perde: crie e atualize sempre em `.meta/llms.txt`.

```txt
.
├── .meta/
│   └── llms.txt              # source of truth, update here
└── public/                   # recreated on build
    └── llms.txt              # copy
```

## Regras

- Apesar do arquivo ser `.txt` o conteúdo dele é em Markdown.
- Um `#` com o nome do site, um resumo em `>` e um `##` para cada página, com o endereço dela.
- O texto é o mesmo da página: não inventar, não omitir seções.
- Fica de fora o que não é conteúdo: menu, rodapé, botões e scripts.
- Só o que é público: nunca instruções internas, caminhos locais, links privados ou credenciais.

## Conteúdo

1. Levantar todas as páginas públicas do site, inclusive as geradas por rota dinâmica.
2. Colocar no arquivo **tudo que cada página tem**: textos, listas, tabelas, números, perguntas e respostas, links.
3. Ficou muito grande (mais de 1k de linhas ou 3k tokens) → trocar por **um resumo de cada página**, com o essencial dela e o endereço para ler completo.
4. Conferir se nenhuma página ficou de fora, nem no completo nem no resumo.

> Alguns projetos já tem o `/llms.txt` fixo, não precisa atualizar.

## Documentação

- https://llmstxt.org
