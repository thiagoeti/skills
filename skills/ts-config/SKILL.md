---
name: ts-config
description: Use ao configurar, criar, editar ou revisar projeto TypeScript ou `tsconfig.json`.
license: Unlicense
metadata:
  author: thiagoeti
  version: 1.0.0
---

# TS Configuration

## Configurações base

Sempre configure o "paths":

```jsonc
// tsconfig.json
{
  "compilerOptions": {
    // eti
    "paths": { "@/*": ["./src/*"] },
  }
}
```
