---
name: astro-amplitude
description: Use quando trabalhar em projetos Astro com Amplitude Analytics.
---

# astro-amplitude

## Padrão

O Amplitude é **sempre via CDN** (Unified Script: SDK + Session Replay). Nunca instale pacote do Amplitude.

Pergunte só quando o pedido deixar dúvida sobre o **escopo**: só autocapture, ou também eventos customizados e identificação.

## Chave

Uma variável (a key do Amplitude é pública):

```env
PUBLIC_AMPLITUDE_API_KEY=sua_chave
```

## Ambientes

Amplitude só no build (`astro build`). No `astro dev`, nada é renderizado nem inicializado.

- Condicione por `import.meta.env.PROD` e pela chave: `PROD` é `false` no `astro dev` e `true` no build.
- Nunca chave falsa nem `undefined` na URL: `cdn.amplitude.com/script/undefined.js` dá 404 e erro no console.

## Script

Uma vez, no `<head>` do layout base. O primeiro script precisa de `is:inline`; no segundo, `define:vars` já implica `is:inline`:

```astro
---
const apiKey = import.meta.env.PROD && import.meta.env.PUBLIC_AMPLITUDE_API_KEY;
---
{apiKey && (
  <>
    <script is:inline src={`https://cdn.amplitude.com/script/${apiKey}.js`}></script>
    <script define:vars={{ apiKey }}>
      window.amplitude.add(window.sessionReplay.plugin({ sampleRate: 0.1 }));
      window.amplitude.init(apiKey, {
        fetchRemoteConfig: true,
        autocapture: {
          attribution: true,
          fileDownloads: true,
          formInteractions: true,
          pageViews: true,
          sessions: true,
          elementInteractions: true,
          networkTracking: true,
          webVitals: true,
          frustrationInteractions: true,
        },
      });
    </script>
  </>
)}
```

- `sampleRate`: fração das sessões gravadas (0 a 1). `1` só para teste. Padrão do SDK: `0` (não grava nada).
- `add()` do plugin antes do `init()`.
- `fetchRemoteConfig: true`: as configurações de autocapture em *Data > Settings > Autocapture* sobrescrevem as locais, por recurso.
- Com `<ClientRouter />`: o page view é enviado a cada navegação. Não reinicialize.
- Session Replay mascara `<input>` por padrão. Use `.amp-mask` (texto), `.amp-block` (elemento) e `.amp-unmask`.
- CSP: `script-src https://*.amplitude.com`; `connect-src https://*.amplitude.com`; `worker-src blob:`.

## Eventos customizados e identificação

Crie um wrapper tipado em `src/lib/analytics.ts`, sobre o global `window.amplitude`:

- `track()` com mapa tipado de eventos e propriedades.
- `login()`: `setUserId()` + `identify()` com `new window.amplitude.Identify().set(...)` para as propriedades do usuário.
- `logout()`: `reset()`.
- Sem chave (dev), `window.amplitude` não existe: o wrapper vira no-op.

Com `<ClientRouter />`, registre listeners de componentes dentro de `astro:page-load`, pois o DOM é trocado a cada navegação.
