---
ia-translated: true
id: flushsync
title: flushSync 🧪
---

import CanaryAPIWarning from './\_canary-channel-api-warning.mdx';

<CanaryAPIWarning />

:::warning

Usar `flushSync` é incomum e pode prejudicar o desempenho do seu app. Prefira deixar o React agendar as atualizações sempre que possível.

:::

`flushSync` permite forçar o React a aplicar, de forma síncrona, as atualizações feitas dentro de um callback. Ele tem o mesmo comportamento do [`flushSync` do `react-dom`](https://react.dev/reference/react-dom/flushSync).

```tsx
flushSync(callback);
```

---

## Uso {#usage}

### Lendo o layout logo após uma atualização {#reading-the-layout-right-after-an-update}

Normalmente, o React agrupa as atualizações de state e as processa depois. Na maioria das vezes, é isso que você quer. Às vezes, porém, você precisa que o resultado de uma atualização seja confirmado imediatamente, por exemplo:

- Você precisa ler o layout das views atualizadas de forma síncrona, por exemplo com [`getBoundingClientRect()`](element-nodes).
- Você reage a uma mudança de tamanho em um callback de [`ResizeObserver`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) e a atualização precisa aparecer no mesmo frame da mudança de tamanho, para que o usuário nunca veja um estado intermediário.
- Você integra com uma API nativa que espera que a UI esteja atualizada quando um callback retornar.

Envolva as atualizações em `flushSync` para que o React as aplique antes de a chamada retornar:

```tsx
import {useRef, useState} from 'react';
import {Button, View, flushSync} from 'react-native';

function ExpandablePanel({children, onExpand}) {
  const ref = useRef(null);
  const [isExpanded, setIsExpanded] = useState(false);

  function handlePress() {
    flushSync(() => {
      setIsExpanded(true);
    });
    // The panel is already expanded here, so this reads its new size.
    onExpand(ref.current.getBoundingClientRect());
  }

  return (
    <View ref={ref}>
      <Button title="Expand" onPress={handlePress} />
      {isExpanded ? children : null}
    </View>
  );
}
```

### Atualizando a UI em resposta a uma mudança de tamanho {#updating-the-ui-in-response-to-a-size-change}

`ResizeObserver` chama o seu callback depois que o layout é calculado e antes de a UI ser atualizada na tela. Atualizações agendadas no callback normalmente são aplicadas em um frame posterior, então o usuário vê brevemente a UI antiga no novo tamanho. Envolva-as em `flushSync` para exibi-las no mesmo frame da mudança de tamanho:

```tsx
import {useEffect, useRef, useState} from 'react';
import {View, flushSync} from 'react-native';

function ResponsiveRow({children}) {
  const ref = useRef(null);
  const [isCompact, setIsCompact] = useState(false);

  useEffect(() => {
    const observer = new ResizeObserver(entries => {
      const {width} = entries[0].contentRect;
      flushSync(() => {
        setIsCompact(width < 400);
      });
    });
    observer.observe(ref.current);
    return () => observer.disconnect();
  }, []);

  return (
    <View
      ref={ref}
      style={{flexDirection: isCompact ? 'column' : 'row'}}>
      {children}
    </View>
  );
}
```

---

## Referência {#reference}

### `flushSync(callback?)`

Chame `flushSync` para forçar o React a processar qualquer trabalho pendente e atualizar a UI de forma síncrona.

```tsx
flushSync(() => {
  setSomething(123);
});
```

#### Parâmetros {#parameters}

**`callback`** (opcional)

Uma função. O React a chama imediatamente e processa de forma síncrona as atualizações que ela agendar. O React também processa qualquer outro trabalho síncrono pendente, por exemplo, atualizações agendadas em um handler de evento discreto, como `onPress`.

Se você não passar um callback, o React processa apenas o trabalho síncrono pendente.

#### Retorno {#returns}

O valor retornado por `callback`, ou `undefined` se você não passar um callback.

#### Ressalvas {#caveats}

- `flushSync` pode prejudicar significativamente o desempenho. Use com moderação.
- Atualizações dentro de `flushSync` sempre usam a prioridade mais alta, mesmo que você a chame dentro de [`startTransition`](https://react.dev/reference/react/startTransition). Atualizações agendadas depois que `flushSync` retorna mantêm a prioridade original.
- Se você chamar `flushSync` enquanto o React já está renderizando ou fazendo commit (por exemplo, a partir do corpo de um component, de `useLayoutEffect` ou de `useEffect`), o React não consegue aplicar as atualizações de forma síncrona. Ele registra um erro em desenvolvimento e aplica as atualizações depois da renderização atual.
- `flushSync` pode forçar os limites de [Suspense](https://react.dev/reference/react/Suspense) pendentes a mostrar o estado de fallback.
- `flushSync` só se aplica ao renderer do React Native. Atualizações em outras raízes do React no mesmo ambiente JavaScript (por exemplo, raízes criadas com `react-test-renderer` em testes) não são afetadas. Nos testes, use [`act`](https://react.dev/reference/react/act).
