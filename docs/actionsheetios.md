---
ia-translated: true
id: actionsheetios
title: ActionSheetIOS
---

Exibe o componente nativo do iOS [Action Sheet](https://developer.apple.com/design/human-interface-guidelines/action-sheets).

## Exemplo {#example}

```SnackPlayer name=ActionSheetIOS%20Example&supportedPlatforms=ios
import {useState} from 'react';
import {ActionSheetIOS, Button, StyleSheet, Text} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const App = () => {
  const [result, setResult] = useState('🔮');

  const onPress = () =>
    ActionSheetIOS.showActionSheetWithOptions(
      {
        options: ['Cancel', 'Generate number', 'Reset'],
        destructiveButtonIndex: 2,
        cancelButtonIndex: 0,
        userInterfaceStyle: 'dark',
      },
      buttonIndex => {
        if (buttonIndex === 0) {
          // cancel action
        } else if (buttonIndex === 1) {
          setResult(String(Math.floor(Math.random() * 100) + 1));
        } else if (buttonIndex === 2) {
          setResult('🔮');
        }
      },
    );

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <Text style={styles.result}>{result}</Text>
        <Button onPress={onPress} title="Show Action Sheet" />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
  },
  result: {
    fontSize: 64,
    textAlign: 'center',
  },
});

export default App;
```

# Referência {#reference}

## Métodos {#methods}

### `showActionSheetWithOptions()`

```tsx
static showActionSheetWithOptions: (
  options: ActionSheetIOSOptions,
  callback: (buttonIndex: number) => void,
);
```

Exibe um action sheet do iOS. O objeto `options` é um [`ActionSheetIOSOptions`](actionsheetios#actionsheetiosoptions).

A função 'callback' recebe um parâmetro, o índice baseado em zero do item selecionado.

Exemplo mínimo:

```tsx
ActionSheetIOS.showActionSheetWithOptions(
  {
    options: ['Cancel', 'Remove'],
    destructiveButtonIndex: 1,
    cancelButtonIndex: 0,
  },
  buttonIndex => {
    if (buttonIndex === 1) {
      /* destructive action */
    }
  },
);
```

---

### `dismissActionSheet()`

```tsx
static dismissActionSheet();
```

Descarta o action sheet do iOS mais superior apresentado, se nenhum action sheet estiver presente, um aviso é exibido.

---

### `showShareActionSheetWithOptions()`

```tsx
static showShareActionSheetWithOptions: (
  options: ShareActionSheetIOSOptions,
  failureCallback: (error: Error) => void,
  successCallback: (success: boolean, method: string) => void,
);
```

Exibe a folha de compartilhamento do iOS. O objeto `options` deve conter um ou ambos `message` e `url` e pode adicionalmente ter um `subject` ou `excludedActivityTypes`:

- `url` (string) - uma URL para compartilhar
- `message` (string) - uma mensagem para compartilhar
- `subject` (string) - um assunto para a mensagem
- `excludedActivityTypes` (array) - as atividades a serem excluídas do ActionSheet

:::note
Se `url` apontar para um arquivo local, ou for uma uri codificada em base64, o arquivo para o qual aponta será carregado e compartilhado diretamente. Dessa forma, você pode compartilhar imagens, vídeos, arquivos PDF, etc. Se `url` apontar para um arquivo ou endereço remoto, deve estar em conformidade com o formato de URL conforme descrito em [RFC 2396](https://www.ietf.org/rfc/rfc2396.txt). Por exemplo, uma URL da web sem um protocolo adequado (HTTP/HTTPS) não será compartilhada.
:::

A função 'failureCallback' recebe um parâmetro, um objeto de erro. A única propriedade definida neste objeto é uma propriedade opcional `stack` do tipo `string`.

A função 'successCallback' recebe dois parâmetros:

- um valor booleano indicando sucesso ou falha
- uma string que, em caso de sucesso, indica o método de compartilhamento

## Definições de tipos {#type-definitions}

### ActionSheetIOSOptions

| Type   |
| ------ |
| object |

**Propriedades:**

| Name                                                         | Type                       | Description                                                                                |
| ------------------------------------------------------------ | -------------------------- | ------------------------------------------------------------------------------------------ |
| options <div className="label basic required">Required</div> | array of strings           | Uma lista de títulos de botões.                                                            |
| title                                                        | string                     | Um título para mostrar acima do action sheet.                                              |
| message                                                      | string                     | Uma mensagem para mostrar abaixo do título.                                                |
| destructiveButtonIndex                                       | number or array of numbers | Índices dos botões destrutivos em `options`.                                               |
| cancelButtonIndex                                            | number                     | Índice do botão de cancelamento em `options`.                                              |
| anchor                                                       | number                     | O nó ao qual o action sheet deve ser ancorado (usado para iPad).                           |
| tintColor                                                    | [color](colors)            | A cor usada para os títulos dos botões não destrutivos.                                    |
| cancelButtonTintColor                                        | [color](colors)            | A cor usada para o texto do botão de cancelamento.                                         |
| disabledButtonTintColor                                      | [color](colors)            | A cor usada para o texto dos botões desabilitados.                                         |
| userInterfaceStyle                                           | string                     | O estilo de interface usado para o action sheet, pode ser definido como `light` ou `dark`. |
| disabledButtonIndices                                        | array of numbers           | Uma lista de índices dos botões que devem ser desabilitados.                               |
