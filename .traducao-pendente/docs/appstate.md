---
ia-translated: true
id: appstate
title: AppState
---

`AppState` pode informar se o aplicativo está em primeiro plano ou em segundo plano, e notificá-lo quando o estado mudar.

AppState é frequentemente usado para determinar a intenção e o comportamento adequado ao lidar com notificações push.

### App States

<<<<<<< pt
- `active` - O aplicativo está sendo executado em primeiro plano
- `background` - O aplicativo está sendo executado em segundo plano. O usuário está:
  - em outro aplicativo
  - na tela inicial
  - [Android] em outra `Activity`, incluindo atividades temporárias do sistema, como seletores de credenciais de preenchimento automático (mesmo que tenham sido iniciadas pelo seu aplicativo ou pelo sistema)
- [iOS] `inactive` - Este é um estado que ocorre ao fazer a transição entre primeiro plano e segundo plano, e durante períodos de inatividade, como ao entrar na visualização de multitarefa, abrir a Central de Notificações ou no caso de uma chamada recebida.
||||||| base_en
- `active` - The app is running in the foreground
- `background` - The app is running in the background. The user is either:
  - in another app
  - on the home screen
  - [Android] on another `Activity`, including temporary system activities such
    as autofill credential pickers (even if launched by your app or the system)
- [iOS] `inactive` - This is a state that occurs when transitioning between foreground & background, and during periods of inactivity such as entering the multitasking view, opening the Notification Center or in the event of an incoming call.
=======
- `active` - The app is running in the foreground.
- `background` - The app is running in the background. The user is either:
  - in another app
  - on the home screen
  - <div className="label android">Android</div> on another `Activity`, including temporary system activities such
    as autofill credential pickers (even if launched by your app or the system)
- <div className="label ios">iOS</div> `inactive` - This is a state that occurs when transitioning between foreground/background, and during periods of inactivity such as entering the multitasking view, opening the Notification Center or in the event of an incoming call.
- <div className="label ios">iOS</div> `extension` - The app is running in an extension context.
- <div className="label ios">iOS</div> `unknown` - The current app state is not yet available.
>>>>>>> new_en

<<<<<<< pt
Para mais informações, consulte [a documentação da Apple](https://developer.apple.com/documentation/uikit/app_and_scenes/managing_your_app_s_life_cycle)
||||||| base_en
For more information, see [Apple's documentation](https://developer.apple.com/documentation/uikit/app_and_scenes/managing_your_app_s_life_cycle)
=======
For more information, see [Apple documentation](https://developer.apple.com/documentation/uikit/managing-your-app-s-life-cycle) and [Android documentation](https://developer.android.com/guide/components/activities/activity-lifecycle).
>>>>>>> new_en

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

The `useAppState` hook returns the current app state and subscribes to state changes. When the state changes, the component that calls this hook re-renders.

```tsx title="useAppState Hook Example"
import {useAppState, Text} from 'react-native';

const AppStateHookExample = () => {
  const appState = useAppState();
  return <Text>Current state is: {appState}</Text>;
};

export default AppStateHookExample;
```

The hook returns one of the [app state values](#app-states). It returns `unknown` until `AppState` reports a recognized state.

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

Configura uma função que será chamada sempre que o tipo de evento especificado em AppState ocorrer. Valores válidos para `eventType` estão [listados acima](#events). Retorna o `EventSubscription`.

## Properties

### `currentState`

```tsx
static currentState: AppStateStatus;
```

### `isAvailable`

```tsx
static isAvailable: boolean;
```
