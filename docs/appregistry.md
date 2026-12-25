---
ia-translated: true
id: appregistry
title: AppRegistry
---

<div className="banner-native-code-required">
  <h3>Projeto com Código Nativo Necessário</h3>
  <p>Se você está usando o fluxo de trabalho gerenciado do Expo, há apenas um componente de entrada registrado com <code>AppRegistry</code> e ele é tratado automaticamente (ou através do <a href="https://docs.expo.dev/versions/latest/sdk/expo/#registerrootcomponentcomponent">registerRootComponent</a>). Você não precisa usar esta API.</p>
</div>

`AppRegistry` é o ponto de entrada JS para executar todos os aplicativos React Native. Os componentes raiz do aplicativo devem se registrar com `AppRegistry.registerComponent`, então o sistema nativo pode carregar o bundle para o aplicativo e então realmente executar o aplicativo quando estiver pronto invocando `AppRegistry.runApplication`.

```tsx
import {Text, AppRegistry} from 'react-native';

const App = () => (
  <View>
    <Text>App1</Text>
  </View>
);

AppRegistry.registerComponent('Appname', () => App);
```

Para "parar" um aplicativo quando uma view deve ser destruída, chame `AppRegistry.unmountApplicationComponentAtRootTag` com a tag que foi passada para `runApplication`. Estes devem sempre ser usados como um par.

`AppRegistry` deve ser importado cedo na sequência de `require` para garantir que o ambiente de execução JS esteja configurado antes que outros módulos sejam importados.

---

# Referência {#reference}

## Métodos {#methods}

### `getAppKeys()`

```tsx
static getAppKeys(): string[];
```

Retorna um array de strings.

---

### `getRegistry()`

```tsx
static getRegistry(): {sections: string[]; runnables: Runnable[]};
```

Retorna um objeto [Registry](appregistry#registry).

---

### `getRunnable()`

```tsx
static getRunnable(appKey: string): : Runnable | undefined;
```

Retorna um objeto [Runnable](appregistry#runnable).

**Parâmetros:**

| Nome                                                           | Tipo   |
| -------------------------------------------------------------- | ------ |
| appKey <div className="label basic required">Obrigatório</div> | string |

---

### `getSectionKeys()`

```tsx
static getSectionKeys(): string[];
```

Retorna um array de strings.

---

### `getSections()`

```tsx
static getSections(): Record<string, Runnable>;
```

Retorna um objeto [Runnables](appregistry#runnables).

---

### `registerCancellableHeadlessTask()`

```tsx
static registerCancellableHeadlessTask(
  taskKey: string,
  taskProvider: TaskProvider,
  taskCancelProvider: TaskCancelProvider,
);
```

Registra uma headless task que pode ser cancelada. Uma headless task é um pedaço de código que executa sem uma UI.

**Parâmetros:**

| Nome                                                                                     | Tipo                                                 | Descrição                                                                                                                                                                                                                        |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| taskKey<br/><div className="label basic required two-lines">Obrigatório</div>            | string                                               | O id nativo para esta instância de task que foi usado quando startHeadlessTask foi chamado.                                                                                                                                      |
| taskProvider<br/><div className="label basic required two-lines">Obrigatório</div>       | [TaskProvider](appregistry#taskprovider)             | Uma função que retorna uma promise e recebe alguns dados passados do lado nativo como único argumento. Quando a promise é resolvida ou rejeitada, o lado nativo é notificado deste evento e pode decidir destruir o contexto JS. |
| taskCancelProvider<br/><div className="label basic required two-lines">Obrigatório</div> | [TaskCancelProvider](appregistry#taskcancelprovider) | uma função que retorna void e não recebe argumentos; quando um cancelamento é solicitado, a função sendo executada por taskProvider deve encerrar e retornar o mais rápido possível.                                             |

---

### `registerComponent()`

```tsx
static registerComponent(
  appKey: string,
  componentProvider: ComponentProvider,
  rootConfigOrDeprecatedSection?: RootConfig | boolean,
): string;
```

Registra um componente raiz para a chave do app informada. Depois, o sistema nativo pode executar o app chamando `runApplication` com a mesma chave.

**Parâmetros:**

| Nome                                                                      | Tipo                                                     | Descrição                                                                                                  |
| ------------------------------------------------------------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| appKey <div className="label basic required">Obrigatório</div>            | string                                                   | A chave usada para executar o app.                                                                         |
| componentProvider <div className="label basic required">Obrigatório</div> | ComponentProvider                                        | Uma função que retorna o componente raiz.                                                                  |
| rootConfigOrDeprecatedSection                                             | [RootConfig](appregistry#rootconfig) <br/>ou<br/>boolean | Opções para a raiz React criada para este app. As opções que você não informar mantêm seus valores padrão. |

Por exemplo, para enviar erros de renderização não tratados para o seu próprio serviço de relatório de erros:

```tsx
AppRegistry.registerComponent('Appname', () => App, {
  onUncaughtError(error, errorInfo) {
    reportError(error, errorInfo.componentStack);
  },
});
```

:::warning[Deprecated]
Passar um boolean como terceiro argumento para registrar uma seção está obsoleto e gera um aviso no log. Use [`registerSection()`](appregistry#registersection) no lugar.
:::

---

### `registerConfig()`

```tsx
static registerConfig(config: AppConfig[]);
```

**Parâmetros:**

| Nome                                                           | Tipo                                 |
| -------------------------------------------------------------- | ------------------------------------ |
| config <div className="label basic required">Obrigatório</div> | [AppConfig](appregistry#appconfig)[] |

---

### `registerHeadlessTask()`

```tsx
static registerHeadlessTask(
  taskKey: string,
  taskProvider: TaskProvider,
);
```

Registra uma headless task. Uma headless task é um pedaço de código que executa sem uma UI.

Esta é uma maneira de executar tarefas em JavaScript enquanto seu aplicativo está em segundo plano. Pode ser usado, por exemplo, para sincronizar dados atualizados, lidar com notificações push, ou tocar música.

**Parâmetros:**

| Nome                                                                           | Tipo                                     | Descrição                                                                                                                                                                                                                        |
| ------------------------------------------------------------------------------ | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| taskKey <div className="label basic required two-lines">Obrigatório</div>      | string                                   | O id nativo para esta instância de task que foi usado quando startHeadlessTask foi chamado.                                                                                                                                      |
| taskProvider <div className="label basic required two-lines">Obrigatório</div> | [TaskProvider](appregistry#taskprovider) | Uma função que retorna uma promise e recebe alguns dados passados do lado nativo como único argumento. Quando a promise é resolvida ou rejeitada, o lado nativo é notificado deste evento e pode decidir destruir o contexto JS. |

---

### `registerRunnable()`

```tsx
static registerRunnable(appKey: string, func: Runnable): string;
```

**Parâmetros:**

| Nome                                                           | Tipo     |
| -------------------------------------------------------------- | -------- |
| appKey <div className="label basic required">Obrigatório</div> | string   |
| run <div className="label basic required">Obrigatório</div>    | function |

---

### `registerSection()`

```tsx
static registerSection(
  appKey: string,
  component: ComponentProvider,
  renderRootOptions?: RootConfig,
);
```

Registra um componente como uma seção navegável.

**Parâmetros:**

| Nome                                                              | Tipo                                 |
| ----------------------------------------------------------------- | ------------------------------------ |
| appKey <div className="label basic required">Obrigatório</div>    | string                               |
| component <div className="label basic required">Obrigatório</div> | ComponentProvider                    |
| renderRootOptions                                                 | [RootConfig](appregistry#rootconfig) |

---

### `runApplication()`

```tsx
static runApplication(appKey: string, appParameters: any): void;
```

Carrega o bundle JavaScript e executa o aplicativo.

**Parâmetros:**

| Nome                                                                  | Tipo   |
| --------------------------------------------------------------------- | ------ |
| appKey <div className="label basic required">Obrigatório</div>        | string |
| appParameters <div className="label basic required">Obrigatório</div> | any    |

---

### `setComponentProviderInstrumentationHook()`

```tsx
static setComponentProviderInstrumentationHook(
  hook: ComponentProviderInstrumentationHook,
);
```

**Parâmetros:**

| Nome                                                         | Tipo     |
| ------------------------------------------------------------ | -------- |
| hook <div className="label basic required">Obrigatório</div> | function |

Uma função `hook` válida aceita o seguinte como argumentos:

| Nome                                                                            | Tipo                                               |
| ------------------------------------------------------------------------------- | -------------------------------------------------- |
| component <div className="label basic required">Obrigatório</div>               | [ComponentProvider](appregistry#componentprovider) |
| scopedPerformanceLogger <div className="label basic required">Obrigatório</div> | IPerformanceLogger                                 |

A função também deve retornar um Component React.

---

### `setWrapperComponentProvider()`

```tsx
static setWrapperComponentProvider(
  provider: WrapperComponentProvider,
);
```

**Parâmetros:**

| Nome                                                             | Tipo                                                             |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| provider <div className="label basic required">Obrigatório</div> | [WrapperComponentProvider](appregistry#wrappercomponentprovider) |

---

### `startHeadlessTask()`

```tsx
static startHeadlessTask(
  taskId: number,
  taskKey: string,
  data: any,
);
```

Chamado apenas do código nativo. Inicia uma headless task.

**Parâmetros:**

| Nome                                                            | Tipo   | Descrição                                                             |
| --------------------------------------------------------------- | ------ | --------------------------------------------------------------------- |
| taskId <div className="label basic required">Obrigatório</div>  | number | O id nativo para esta instância de task para acompanhar sua execução. |
| taskKey <div className="label basic required">Obrigatório</div> | string | A chave para a task a ser iniciada.                                   |
| data <div className="label basic required">Obrigatório</div>    | any    | Os dados para passar para a task.                                     |

---

### `unmountApplicationComponentAtRootTag()`

```tsx
static unmountApplicationComponentAtRootTag(rootTag: number);
```

Para um aplicativo quando uma view deve ser destruída.

**Parâmetros:**

| Nome                                                            | Tipo   |
| --------------------------------------------------------------- | ------ |
| rootTag <div className="label basic required">Obrigatório</div> | number |

## Definições de Tipo {#type-definitions}

### AppConfig

Configuração de aplicativo para o método `registerConfig`.

| Tipo   |
| ------ |
| object |

**Propriedades:**

| Nome                                                           | Tipo                                               |
| -------------------------------------------------------------- | -------------------------------------------------- |
| appKey <div className="label basic required">Obrigatório</div> | string                                             |
| component                                                      | [ComponentProvider](appregistry#componentprovider) |
| run                                                            | function                                           |
| section                                                        | boolean                                            |
| renderRootOptions                                              | [RootConfig](appregistry#rootconfig)               |

:::note
Espera-se que cada configuração defina ou `component` ou a função `run`. `renderRootOptions` só se aplica às configurações que definem `component`.
:::

### AppParameters

O objeto passado para um [`Runnable`](appregistry#runnable) e para um [`WrapperComponentProvider`](appregistry#wrappercomponentprovider).

| Tipo   |
| ------ |
| object |

**Propriedades:**

| Nome         | Tipo               |
| ------------ | ------------------ |
| initialProps | object             |
| rootTag      | [RootTag](roottag) |

### ComponentProvider

Uma função que retorna um componente React.

| Tipo     |
| -------- |
| function |

### Registry

| Tipo   |
| ------ |
| object |

**Propriedades:**

| Nome      | Tipo                                       |
| --------- | ------------------------------------------ |
| runnables | array de [Runnables](appregistry#runnable) |
| sections  | array de strings                           |

### RootConfig

Opções para a raiz React que o React Native cria quando executa um componente registrado. Elas correspondem às opções `identifierPrefix` e de handler de erro do [`createRoot`](https://react.dev/reference/react-dom/client/createRoot#parameters) do React. Se você não informar uma opção, o React Native usa o padrão dela.

| Tipo   |
| ------ |
| object |

**Propriedades:**

| Nome               | Tipo     | Descrição                                                                                                                                                                                             |
| ------------------ | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| onUncaughtError    | function | Chamado quando um erro é lançado e não é capturado por um error boundary. Recebe o erro e um objeto com `componentStack`. Por padrão, o React Native reporta o erro como uma exceção fatal.           |
| onCaughtError      | function | Chamado quando um error boundary captura um erro. Recebe o erro e um objeto com `componentStack` e `errorBoundary`. Por padrão, o React Native reporta o erro como uma exceção não fatal.             |
| onRecoverableError | function | Chamado quando o React se recupera automaticamente de um erro. Recebe o erro e um objeto com `componentStack`. Por padrão, o React Native registra o erro como um aviso.                              |
| identifierPrefix   | string   | Um prefixo para os IDs gerados por [`useId`](https://react.dev/reference/react/useId). Use para evitar conflitos de ID quando você executa várias raízes ao mesmo tempo. O padrão é uma string vazia. |

:::note
Um handler personalizado substitui o padrão. Por exemplo, se você fornecer `onUncaughtError`, o React Native deixa de reportar erros não tratados como exceções fatais, então eles não aparecem no LogBox. Seu handler passa a ser responsável por reportá-los.
:::

### Runnable

| Tipo   |
| ------ |
| object |

**Propriedades:**

| Nome      | Tipo                                               |
| --------- | -------------------------------------------------- |
| component | [ComponentProvider](appregistry#componentprovider) |
| run       | function                                           |

### Runnables

Um objeto com chave de `appKey` e valor do tipo [`Runnable`](appregistry#runnable).

| Tipo   |
| ------ |
| object |

### Task

Uma `Task` é uma função que aceita quaisquer dados como argumento e retorna uma Promise que resolve para `undefined`.

| Tipo     |
| -------- |
| function |

### TaskCanceller

Um `TaskCanceller` é uma função que não aceita argumentos e retorna void.

| Tipo     |
| -------- |
| function |

### TaskCancelProvider

Um `TaskCancelProvider` válido é uma função que retorna um [`TaskCanceller`](appregistry#taskcanceller).

| Tipo     |
| -------- |
| function |

### TaskProvider

Um `TaskProvider` válido é uma função que retorna uma [`Task`](appregistry#task).

| Tipo     |
| -------- |
| function |

### WrapperComponentProvider

Uma função que retorna um componente React usado para envolver o componente raiz.

| Tipo     |
| -------- |
| function |

**Parâmetros:**

| Nome          | Tipo                                       | Descrição                                                                  |
| ------------- | ------------------------------------------ | -------------------------------------------------------------------------- |
| appParameters | [AppParameters](appregistry#appparameters) | Os parâmetros do aplicativo que está sendo renderizado.                    |
| appKey        | string                                     | A chave com a qual o aplicativo que está sendo renderizado foi registrado. |
