---
ia-translated: true
id: global-resizeobserversize
title: ResizeObserverSize 🧪
---

import CanaryAPIWarning from './\_canary-channel-api-warning.mdx';

<CanaryAPIWarning />

A interface [`ResizeObserverSize`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverSize), conforme definida nas especificações Web. Ela armazena o tamanho de uma caixa como dimensões separadas de inline e de bloco.

Instâncias de `ResizeObserverSize` são retornadas pelas propriedades `borderBoxSize`, `contentBoxSize` e `devicePixelContentBoxSize` de [`ResizeObserverEntry`](global-resizeobserverentry). Elas não podem ser construídas diretamente.

---

# Reference

## Instance properties

### `blockSize`

Veja a [documentação no MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverSize/blockSize).

O tamanho da caixa na dimensão de bloco. O React Native sempre usa um modo de escrita horizontal, então esta é a altura da caixa.

### `inlineSize`

Veja a [documentação no MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverSize/inlineSize).

O tamanho da caixa na dimensão inline. O React Native sempre usa um modo de escrita horizontal, então esta é a largura da caixa.
