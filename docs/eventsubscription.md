---
id: eventsubscription
title: Tipo de objeto EventSubscription
ia-translated: true
---

O objeto `EventSubscription` é retornado pelos métodos que registram um event listener, por exemplo [`AppState.addEventListener()`](appstate#addeventlistener). Ele representa esse listener. Guarde o objeto e chame o método [`remove()`](#remove) dele quando você não precisar mais do listener.

As APIs que retornam um `EventSubscription` não têm um método `removeEventListener()`. Chame `remove()` na assinatura no lugar.

## Exemplo {#example}

Assine dentro de um effect e remova a assinatura na função de limpeza. Isso interrompe o listener quando o componente é desmontado.

```tsx
useEffect(() => {
  const subscription = AppState.addEventListener(
    'change',
    nextAppState => {
      console.log('AppState', nextAppState);
    },
  );

  return () => {
    subscription.remove();
  };
}, []);
```

## Métodos {#methods}

### `remove()`

```tsx
remove(): void;
```

Remove o listener para o qual esta assinatura foi criada. O listener não é chamado para eventos emitidos depois da chamada. Chamar `remove()` de novo não tem efeito.

## Usado por {#used-by}

- [`AccessibilityInfo`](accessibilityinfo#addeventlistener)
- [`Appearance`](appearance#addchangelistener)
- [`AppState`](appstate#addeventlistener)
- [`BackHandler`](backhandler#addeventlistener)
- [`Dimensions`](dimensions#addeventlistener)
- [`Keyboard`](keyboard#addlistener)
- [`Linking`](linking#addeventlistener)
- [`CodegenTypes.EventEmitter`](the-new-architecture/native-modules-custom-events)
