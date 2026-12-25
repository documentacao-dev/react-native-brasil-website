---
ia-translated: true
id: pressable
title: Pressable
---

import RNRepoLink from '@site/core/RNRepoLink';

Pressable é um wrapper de Core Component que pode detectar vários estágios de interações de toque em qualquer um de seus filhos definidos.

```tsx
<Pressable onPress={onPressFunction}>
  <Text>I'm pressable!</Text>
</Pressable>
```

## Como funciona {#how-it-works}

Em um elemento envolvido por `Pressable`:

- [`onPressIn`](#onpressin) é chamado quando um toque é ativado.

  :::note
  Um `Pressable` dentro de um `ScrollView` aguarda 130 milissegundos antes de chamar `onPressIn`. Isso dá à scroll view tempo para assumir o toque antes que o feedback de pressionar apareça. O atraso não se aplica fora de um `ScrollView`.
  :::

- [`onPressOut`](#onpressout) é chamado quando o gesto de toque é desativado.

Após pressionar [`onPressIn`](#onpressin), uma de duas coisas acontecerá:

1. A pessoa removerá o dedo, disparando [`onPressOut`](#onpressout) seguido por [`onPress`](#onpress).
2. Se a pessoa deixar o dedo por mais de 500 milissegundos antes de removê-lo, [`onLongPress`](#onlongpress) é disparado. ([`onPressOut`](#onpressout) ainda será disparado quando o dedo for removido.)

<img src="/docs/assets/d_pressable_pressing.svg" width="1000" alt="Diagrama dos eventos onPress em sequência." />

Dedos não são os instrumentos mais precisos, e é comum que usuários acidentalmente ativem o elemento errado ou percam a área de ativação. Para ajudar, `Pressable` tem um `HitRect` opcional que você pode usar para definir quão longe um toque pode ser registrado a partir do elemento envolvido. Toques podem começar em qualquer lugar dentro de um `HitRect`.

`PressRect` permite que toques se movam além do elemento e seu `HitRect` enquanto mantêm a ativação e são elegíveis para um "press"—pense em deslizar seu dedo lentamente para longe de um botão que você está pressionando.

:::note
A área de toque nunca se estende além dos limites da view pai e o Z-index de views irmãs sempre tem precedência se um toque atingir duas views sobrepostas.
:::

<figure>
  <img src="/docs/assets/d_pressable_anatomy.svg" width="1000" alt="Diagrama de HitRect e PressRect e como eles funcionam." />
  <figcaption>
    Você pode definir <code>HitRect</code> com <code>hitSlop</code> e definir <code>PressRect</code> com <code>pressRetentionOffset</code>.
  </figcaption>
</figure>

:::info
`Pressable` usa a API `Pressability` do React Native. Para aplicar o tratamento de toque a um componente existente sem adicionar um wrapper `Pressable`, veja [`usePressability`](#usepressability). Para mais informações sobre a máquina de estados de Pressability, veja sua <RNRepoLink href="/packages/react-native/Libraries/Pressability/Pressability.js#L342">implementação</RNRepoLink>.
:::

## Exemplo {#example}

```SnackPlayer name=Pressable
import {useState} from 'react';
import {Pressable, StyleSheet, Text, View} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const App = () => {
  const [timesPressed, setTimesPressed] = useState(0);

  let textLog = '';
  if (timesPressed > 1) {
    textLog = timesPressed + 'x onPress';
  } else if (timesPressed > 0) {
    textLog = 'onPress';
  }

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <Pressable
          onPress={() => {
            setTimesPressed(current => current + 1);
          }}
          style={({pressed}) => [
            {
              backgroundColor: pressed ? 'rgb(210, 230, 255)' : 'white',
            },
            styles.wrapperCustom,
          ]}>
          {({pressed}) => (
            <Text style={styles.text}>{pressed ? 'Pressed!' : 'Press Me'}</Text>
          )}
        </Pressable>
        <View style={styles.logBox}>
          <Text testID="pressable_press_console">{textLog}</Text>
        </View>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
  },
  text: {
    fontSize: 16,
  },
  wrapperCustom: {
    borderRadius: 8,
    padding: 6,
  },
  logBox: {
    padding: 20,
    margin: 10,
    borderWidth: StyleSheet.hairlineWidth,
    borderColor: '#f0f0f0',
    backgroundColor: '#f9f9f9',
  },
});

export default App;
```

## Substituindo componentes Touchable {#replacing-touchable-components}

Use `Pressable` para substituir os componentes Touchable descontinuados. Estes exemplos mostram equivalentes comuns; ajuste os estilos e o feedback de interação para combinar com o seu app.

### `TouchableOpacity`

Defina a opacidade com base no estado `pressed`:

```tsx
<Pressable
  onPress={onPress}
  style={({pressed}) => [
    styles.button,
    {backgroundColor: '#61DAFB', opacity: pressed ? 0.2 : 1},
  ]}>
  <Text>Press me</Text>
</Pressable>
```

### `TouchableHighlight`

Mude a cor de fundo enquanto pressionado para criar um efeito de underlay:

```tsx
<Pressable
  onPress={onPress}
  style={({pressed}) => [
    styles.button,
    {backgroundColor: pressed ? '#087EA4' : '#61DAFB'},
  ]}>
  <Text>Press me</Text>
</Pressable>
```

### `TouchableNativeFeedback`

Use `android_ripple` para mostrar um efeito ripple no Android:

```tsx
<Pressable
  onPress={onPress}
  android_ripple={{color: '#61DAFB'}}
  style={styles.button}>
  <Text>Press me</Text>
</Pressable>
```

### `TouchableWithoutFeedback`

Use `Pressable` sem um estilo de pressionado quando não quiser feedback visual:

```tsx
<Pressable onPress={onPress}>
  <Text>Press me</Text>
</Pressable>
```

## Hooks

### `usePressability`

Use `usePressability` para adicionar o tratamento de toque diretamente a um componente host existente, como uma `View`, sem adicionar um wrapper `Pressable`.
Para a maioria dos casos, `Pressable` é suficiente, mas às vezes usar os event handlers de pressability diretamente pode ser útil.

```tsx
import type {PropsWithChildren} from 'react';
import {usePressability, View} from 'react-native';

function CustomPressable({
  onPress,
  children,
}: PropsWithChildren<{onPress: () => void}>) {
  const eventHandlers = usePressability({onPress});
  return <View {...eventHandlers}>{children}</View>;
}
```

O hook aceita um [`PressabilityConfig`](pressable#pressabilityconfig) e retorna `PressabilityEventHandlers` para espalhar no componente host. Ambos os tipos são exportados de `react-native`.

```tsx
usePressability(config?: PressabilityConfig | null): PressabilityEventHandlers | null;
```

Passe `null` ou `undefined` para adiar a inicialização. O hook retorna `null` até ser inicializado. Após a inicialização, ele permanece ativo até o componente ser desmontado.

## Props

### `android_disableSound` <div className="label android">Android</div>

Se verdadeiro, não reproduz o som do sistema Android ao pressionar.

| Type    | Default |
| ------- | ------- |
| boolean | `false` |

### `android_ripple` <div className="label android">Android</div>

Habilita o efeito ripple do Android e configura suas propriedades. O campo `color` aceita tanto cores simples quanto valores de [`PlatformColor`](platformcolor), então você pode referenciar atributos de tema como `?attr/colorAccent`. Quando um `PlatformColor` é usado, o ripple é atualizado automaticamente quando a configuração do sistema muda (por exemplo, ao alternar entre o modo claro e o escuro).

| Type                                   |
| -------------------------------------- |
| [RippleConfig](pressable#rippleconfig) |

### `children`

Ou children ou uma função que recebe um booleano refletindo se o componente está sendo pressionado no momento.

| Type                     |
| ------------------------ |
| [React Node](react-node) |

### `delayLongPress`

Duração (em milissegundos) desde `onPressIn` até `onLongPress` ser chamado.

| Type   | Default |
| ------ | ------- |
| number | `500`   |

### `disabled`

Se o comportamento de toque está desabilitado.

| Type    | Default |
| ------- | ------- |
| boolean | `false` |

### `hitSlop`

Define distância adicional fora do elemento na qual um toque pode ser detectado.

| Type                   |
| ---------------------- |
| [Rect](rect) or number |

### `onHoverIn`

Chamado quando o hover é ativado para fornecer feedback visual.

| Type                                                                                                      |
| --------------------------------------------------------------------------------------------------------- |
| `md ({ nativeEvent: [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) }) => void` |

### `onHoverOut`

Chamado quando o hover é desativado para desfazer o feedback visual.

| Type                                                                                                      |
| --------------------------------------------------------------------------------------------------------- |
| `md ({ nativeEvent: [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) }) => void` |

### `onLongPress`

Chamado se o tempo após `onPressIn` durar mais de 500 milissegundos. Este período de tempo pode ser customizado com [`delayLongPress`](#delaylongpress).

| Type                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPress`

Chamado após `onPressOut`.

| Type                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPressIn`

Chamado imediatamente quando um toque é iniciado, antes de `onPressOut` e `onPress`.

| Type                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPressMove`

Chamado quando a localização do toque se move.

| Type                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `onPressOut`

Chamado quando um toque é liberado.

| Type                                                   |
| ------------------------------------------------------ |
| `md ({nativeEvent: [PressEvent](pressevent)}) => void` |

### `pressRetentionOffset`

Distância adicional fora desta view na qual um toque é considerado um press antes de `onPressOut` ser disparado.

| Type                   | Default                                      |
| ---------------------- | -------------------------------------------- |
| [Rect](rect) or number | `{bottom: 30, left: 20, right: 20, top: 20}` |

### `style`

Ou estilos de view ou uma função que recebe um booleano refletindo se o componente está sendo pressionado no momento e retorna estilos de view.

| Type                                                                                            |
| ----------------------------------------------------------------------------------------------- |
| [View Style](view-style-props) or `md ({ pressed: boolean }) => [View Style](view-style-props)` |

### `testOnly_pressed`

Usado apenas para documentação ou testes (por exemplo, snapshot testing).

| Type    | Default |
| ------- | ------- |
| boolean | `false` |

### `unstable_pressDelay`

Duração (em milissegundos) para aguardar após pressionar antes de chamar `onPressIn`. Esta prop sobrescreve o atraso padrão de 130 milissegundos para um `Pressable` dentro de um `ScrollView` quando o atraso de pressionar da scroll view está habilitado; defina como `0` para restaurar o comportamento padrão anterior.

| Type   |
| ------ |
| number |

## Type Definitions

### RippleConfig

Configuração do efeito ripple para a propriedade `android_ripple`.

| Type   |
| ------ |
| object |

**Properties:**

| Name       | Type                                              | Description                                                                                                                                                                                                                                                                |
| ---------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| color      | [color](colors) ou [PlatformColor](platformcolor) | Define a cor do efeito ripple.                                                                                                                                                                                                                                             |
| borderless | boolean                                           | Define se o efeito ripple não deve incluir borda.                                                                                                                                                                                                                          |
| radius     | number                                            | Define o raio do efeito ripple.                                                                                                                                                                                                                                            |
| foreground | boolean                                           | Defina como true para adicionar o efeito ripple ao primeiro plano da view, em vez do plano de fundo. Isso é útil se uma de suas views filhas tem um plano de fundo próprio, ou se você está, por exemplo, exibindo imagens, e não quer que o ripple seja coberto por elas. |
| alpha      | number                                            | Controla a opacidade do ripple. Aceita um valor entre `0.0` (totalmente transparente) e `1.0` (totalmente opaco). O valor é aplicado sobre qualquer alpha já presente na cor.                                                                                              |

### PressabilityConfig

Configuração do hook [`usePressability`](#usepressability).

| Type   |
| ------ |
| object |

**Properties:**

| Name                 | Type                                           | Description                                                                      |
| -------------------- | ---------------------------------------------- | -------------------------------------------------------------------------------- |
| android_disableSound | boolean                                        | Desabilita o som do sistema Android quando `onPress` é disparado.                |
| blockNativeResponder | boolean                                        | Impede que outros componentes se tornem o responder enquanto o toque está ativo. |
| cancelable           | boolean                                        | Se um gesto pai, como um evento de rolagem, pode interromper o toque.            |
| delayHoverIn         | number                                         | Duração para aguardar após o hover entrar antes de chamar `onHoverIn`.           |
| delayHoverOut        | number                                         | Duração para aguardar após o hover sair antes de chamar `onHoverOut`.            |
| delayLongPress       | number                                         | Duração após `delayPressIn` antes de um toque ser considerado um long press.     |
| delayPressIn         | number                                         | Duração para aguardar após pressionar antes de chamar `onPressIn`.               |
| delayPressOut        | number                                         | Duração para aguardar após soltar antes de chamar `onPressOut`.                  |
| disabled             | boolean                                        | Se a inicialização do gesto de toque está desabilitada.                          |
| hitSlop              | [Rect](rect) or number                         | Distância adicional fora do elemento na qual um toque pode começar.              |
| minPressDuration     | number                                         | Duração mínima entre chamar `onPressIn` e `onPressOut`.                          |
| onBlur               | `md (event: BlurEvent) => unknown`             | Chamado depois que o elemento perde o foco.                                      |
| onFocus              | `md (event: FocusEvent) => unknown`            | Chamado depois que o elemento recebe o foco.                                     |
| onHoverIn            | `md (event: MouseEvent) => unknown`            | Chamado quando o hover é ativado para fornecer feedback visual.                  |
| onHoverOut           | `md (event: MouseEvent) => unknown`            | Chamado quando o hover é desativado para desfazer o feedback visual.             |
| onLongPress          | `md (event: GestureResponderEvent) => unknown` | Chamado quando um gesto de long press foi disparado.                             |
| onPress              | `md (event: GestureResponderEvent) => unknown` | Chamado quando um gesto de toque foi disparado.                                  |
| onPressIn            | `md (event: GestureResponderEvent) => unknown` | Chamado quando o toque é ativado para fornecer feedback visual.                  |
| onPressMove          | `md (event: GestureResponderEvent) => unknown` | Chamado quando a localização do toque se move.                                   |
| onPressOut           | `md (event: GestureResponderEvent) => unknown` | Chamado quando o toque é desativado para desfazer o feedback visual.             |
| pressRectOffset      | [Rect](rect) or number                         | Distância adicional fora da área de toque na qual um toque permanece ativo.      |
