---
ia-translated: true
id: global-resizeobserverentry
title: ResizeObserverEntry 🧪
---

import CanaryAPIWarning from './\_canary-channel-api-warning.mdx';

<CanaryAPIWarning />

A interface [`ResizeObserverEntry`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry), conforme definida nas especificações Web. Ela descreve as novas dimensões de um elemento observado depois que o tamanho dele mudou.

Instâncias de `ResizeObserverEntry` são entregues a um callback de [`ResizeObserver`](global-resizeobserver) no parâmetro `entries`. Elas não podem ser construídas diretamente.

---

# Reference

## Instance properties

### `borderBoxSize`

Veja a [documentação no MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/borderBoxSize).

Um array de objetos [`ResizeObserverSize`](global-resizeobserversize) com o novo tamanho da border box do elemento observado. No React Native, esse array sempre contém um único valor.

### `contentBoxSize`

Veja a [documentação no MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/contentBoxSize).

Um array de objetos [`ResizeObserverSize`](global-resizeobserversize) com o novo tamanho da content box do elemento observado (o tamanho dele sem bordas e padding). No React Native, esse array sempre contém um único valor.

### `contentRect`

Veja a [documentação no MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/contentRect).

Um `DOMRectReadOnly` com a nova content box do elemento observado. Os valores `x` e `y` são o padding à esquerda e o padding no topo do elemento.

### `devicePixelContentBoxSize`

Veja a [documentação no MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/devicePixelContentBoxSize).

Um array de objetos [`ResizeObserverSize`](global-resizeobserversize) com o novo tamanho da content box do elemento observado em pixels de dispositivo. Os valores são arredondados para o inteiro mais próximo. No React Native, esse array sempre contém um único valor.

### `target`

Veja a [documentação no MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/target).

O [elemento](element-nodes) cujo tamanho mudou.
