---
id: global-structuredClone
title: structuredClone
ia-translated: true
---

A função global [`structuredClone()`](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone), conforme definida nas especificações Web. Ela cria uma cópia profunda de um valor, incluindo referências circulares.

```ts
structuredClone(value: unknown, options?: {transfer?: Array<unknown>}): unknown;
```

```tsx
const original = {date: new Date(), tags: new Set(['a', 'b'])};
original.self = original;

const copy = structuredClone(original);
copy.date instanceof Date; // true
copy.self === copy; // true
```

---

# Referência {#reference}

## Valores suportados {#supported-values}

- Primitivos, incluindo `bigint` (mas não `symbol`).
- Objetos wrapper `Boolean`, `Number` e `String`, e também `Date`.
- Objetos simples e arrays. Apenas propriedades próprias enumeráveis com chave string são copiadas, e getters são copiados como valores simples. Chaves symbol, protótipos e métodos de classe são descartados.
- `Map`, `Set` e `RegExp`.
- `ArrayBuffer`, typed arrays e `DataView`.
- `Error` e suas subclasses integradas.

Passar uma função, um `symbol` ou um objeto como uma `Promise` ou um `WeakMap` lança uma [`DOMException`](https://developer.mozilla.org/en-US/docs/Web/API/DOMException) do tipo `DataCloneError`.

## Diferenças em relação à especificação Web {#differences-from-the-web-specification}

:::note
A opção `transfer` é aceita, mas ignorada: objetos transferíveis, como `ArrayBuffer`, são copiados, não movidos, e o original não é desanexado.
:::
