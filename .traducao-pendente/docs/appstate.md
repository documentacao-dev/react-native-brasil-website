---
ia-translated: true
id: appstate
title: AppState
---

`AppState` pode informar se o aplicativo está em primeiro plano ou em segundo plano, e notificá-lo quando o estado mudar.

AppState é frequentemente usado para determinar a intenção e o comportamento adequado ao lidar com notificações push.

### App States

- `active` - O aplicativo está sendo executado em primeiro plano.
- `background` - O aplicativo está sendo executado em segundo plano. O usuário está:
  - em outro aplicativo
  - na tela inicial
  - <div className="label android">Android</div> em outra `Activity`, incluindo atividades temporárias do sistema, como seletores de credenciais de preenchimento automático (mesmo que tenham sido iniciadas pelo seu aplicativo ou pelo sistema)
- <div className="label ios">iOS</div> `inactive` - Este é um estado que ocorre ao fazer a transição entre primeiro plano/segundo plano, e durante períodos de inatividade, como ao entrar na visualização de multitarefa, abrir a Central de Notificações ou no caso de uma chamada recebida.
- <div className="label ios">iOS</div> `extension` - O aplicativo está sendo executado em um contexto de extensão.
- <div className="label ios">iOS</div> `unknown` - O estado atual do aplicativo ainda não está disponível.

Para mais informações, consulte [a documentação da Apple](https://developer.apple.com/documentation/uikit/managing-your-app-s-life-cycle) e [a documentação do Android](https://developer.android.com/guide/components/activities/activity-lifecycle).

## Usage

Para ver o estado atual, você pode verificar `AppState.currentState`, que será mantido atualizado.

:::info
Se você estiver usando a arquitetura legada, `currentState` será `null` na inicialização até que seja obtido de forma assíncrona do lado nativo.
:::

```SnackPlayer name=AppState%20Example
import {useRef, useState, useEffect} from 'react';
import {AppState, StyleSheet, Text} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const AppStateExample = () => {
  const appState = useRef(AppState.currentState);
  const [appStateVisible, setAppStateVisible] = useState(appState.current);

  useEffect(() => {
    const subscription = AppState.addEventListener('change', nextAppState => {
      if (
        appState.current?.match(/inactive|background/) &&
        nextAppState === 'active'
      ) {
        console.log('App has come to the foreground!');
      }

      appState.current = nextAppState;
      setAppStateVisible(appState.current);
      console.log('AppState', appState.current);
    });

    return () => {
      subscription.remove();
    };
  }, []);

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <Text>Current state is: {appStateVisible}</Text>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default AppStateExample;
```

Este exemplo sempre parecerá mostrar "Current state is: active" porque o aplicativo só é visível para o usuário quando no estado `active`. Se você quiser experimentar com o código, recomendamos usar seu próprio dispositivo ao invés da prévia incorporada.

### Hook

O hook `useAppState` retorna o estado atual do aplicativo e se inscreve nas mudanças de estado. Quando o estado muda, o componente que chama esse hook é renderizado novamente.

```tsx title="useAppState Hook Example"
import {useAppState, Text} from 'react-native';

const AppStateHookExample = () => {
  const appState = useAppState();
  return <Text>Current state is: {appState}</Text>;
};

export default AppStateHookExample;
```

O hook retorna um dos [valores de estado do aplicativo](#app-states). Ele retorna `unknown` até que o `AppState` informe um estado reconhecido.

---

# Reference

## Events

### `change`

Este evento é recebido quando o estado do aplicativo mudou. O listener é chamado com um dos [valores atuais do estado do aplicativo](appstate#app-states).

### `memoryWarning` <div className="label ios">iOS</div>

Dispara quando o aplicativo recebe um aviso de memória do sistema operacional.

### `focus` <div className="label android">Android</div>

Recebido quando o aplicativo ganha foco (o usuário está interagindo com o aplicativo).

### `blur` <div className="label android">Android</div>

Recebido quando o usuário não está interagindo ativamente com o aplicativo. Útil em situações em que o usuário puxa para baixo a [gaveta de notificações](https://developer.android.com/guide/topics/ui/notifiers/notifications#bar-and-drawer). `AppState` não mudará, mas o evento `blur` será disparado.

## Methods

### `addEventListener()`

```tsx
static addEventListener(
  type: AppStateEvent,
  listener: (state: AppStateStatus) => void,
): EventSubscription;
```

<<<<<<< pt
Configura uma função que será chamada sempre que o tipo de evento especificado em AppState ocorrer. Valores válidos para `eventType` estão [listados acima](#events). Retorna o `EventSubscription`.
||||||| base_en
Sets up a function that will be called whenever the specified event type on AppState occurs. Valid values for `eventType` are
[listed above](#events). Returns the `EventSubscription`.
=======
Sets up a function that will be called whenever the specified event type on AppState occurs. Valid values for `eventType` are
[listed above](#events). Returns the [`EventSubscription`](eventsubscription).
>>>>>>> new_en

## Properties

### `currentState`

```tsx
static currentState: AppStateStatus;
```

### `isAvailable`

```tsx
static isAvailable: boolean;
```
