---
ia-translated: true
id: global-self
title: self
---

[`self`](https://developer.mozilla.org/en-US/docs/Web/API/Window/self) é um alias para [`globalThis`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/globalThis), como definido nas especificações da Web.

O uso de `globalThis` é recomendado em vez de `self`.

`globalThis` (e, portanto, `self`) é um [`EventTarget`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget), então [`addEventListener()`](global-addEventListener), [`removeEventListener()`](global-removeEventListener) e [`dispatchEvent()`](global-dispatchEvent) estão disponíveis como globais.
