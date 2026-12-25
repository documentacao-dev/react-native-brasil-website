---
ia-translated: true
id: global-global
title: global
---

[`global`](https://nodejs.org/api/globals.html#global) é um alias legado para [`globalThis`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/globalThis), conforme definido em Node.js.

O uso de `globalThis` é recomendado em vez de `global`.

`globalThis` (e, portanto, `global`) é um [`EventTarget`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget), então [`addEventListener()`](global-addEventListener), [`removeEventListener()`](global-removeEventListener) e [`dispatchEvent()`](global-dispatchEvent) ficam disponíveis como globais.
