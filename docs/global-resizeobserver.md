---
ia-translated: true
id: global-resizeobserver
title: ResizeObserver 🧪
---

import CanaryAPIWarning from './\_canary-channel-api-warning.mdx';

<CanaryAPIWarning />

A interface global [`ResizeObserver`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver), conforme definida nas especificações Web. Ela informa mudanças nas dimensões da content box ou da border box de um elemento.

Diferente da prop `onLayout`, o `ResizeObserver` permite observar qualquer [elemento](element-nodes) de fora do componente que o renderiza, escolher qual caixa observar e observar vários elementos com um único observer.

As notificações são entregues de forma assíncrona, depois que a tarefa que alterou o layout e suas microtasks terminarem. Os callbacks são executados antes de essa mudança de layout ser pintada na tela.

```tsx
function MyComponent() {
  const ref = useRef(null);

  useEffect(() => {
    const element = ref.current;
    if (element == null) {
      return;
    }

    const observer = new ResizeObserver(entries => {
      for (const entry of entries) {
        const {inlineSize, blockSize} = entry.borderBoxSize[0];
        console.log(`New size: ${inlineSize}x${blockSize}`);
      }
    });

    observer.observe(element, {box: 'border-box'});

    return () => observer.disconnect();
  }, []);

  return <View ref={ref} />;
}
```

---

# Reference

## Constructor

### `ResizeObserver()`

Veja a [documentação no MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/ResizeObserver).

Cria um novo objeto `ResizeObserver` que executará uma função de callback especificada quando o tamanho de qualquer um dos elementos observados mudar.

```ts
new ResizeObserver(callback);
```

#### Parameters

**`callback`**

Uma função chamada quando o tamanho de um elemento observado muda. Ela também é chamada com o tamanho inicial de cada elemento que você começa a observar, e com tamanho 0 quando um elemento observado é removido ou ocultado com `display: 'none'`. O callback recebe dois parâmetros:

- `entries`: Um array de objetos [`ResizeObserverEntry`](global-resizeobserverentry), um para cada elemento observado cujo tamanho mudou.
- `observer`: A instância de `ResizeObserver` que invocou o callback.

## Instance methods

### `disconnect()`

Veja a [documentação no MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/disconnect).

Interrompe a observação de qualquer alvo pelo objeto `ResizeObserver`.

### `observe()`

Veja a [documentação no MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/observe).

Faz o `ResizeObserver` começar a observar um [elemento](element-nodes) alvo.

```ts
observe(target, options?)
```

Chamar `observe()` de novo para o mesmo alvo, com a mesma opção `box`, não tem efeito. Chamá-lo com uma opção `box` diferente substitui a observação anterior.

#### Parameters {#parameters-1}

**`target`**

O [elemento](element-nodes) a ser observado.

**`options`** (opcional)

Um objeto opcional com as seguintes propriedades:

| Name  | Type   | Description                                                                                                                                                                                                 |
| ----- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `box` | string | Quais mudanças do modelo de caixa observar. Os valores possíveis são `"content-box"`, `"border-box"` e `"device-pixel-content-box"`. O padrão é `"content-box"` se não for especificado. |

### `unobserve()`

Veja a [documentação no MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/unobserve).

Faz o `ResizeObserver` parar de observar um elemento alvo específico.
