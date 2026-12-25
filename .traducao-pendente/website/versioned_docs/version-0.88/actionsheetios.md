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

<<<<<<< pt
Exibe um action sheet do iOS. O objeto `options` deve conter uma ou mais das seguintes propriedades:

- `options` (array de strings) - uma lista de títulos de botões (obrigatório)
- `cancelButtonIndex` (int) - índice do botão de cancelamento em `options`
- `cancelButtonTintColor` (string) - a [cor](colors) usada para alterar a cor do texto do botão de cancelamento
- `destructiveButtonIndex` (int ou array de ints) - índices dos botões destrutivos em `options`
- `title` (string) - um título para mostrar acima do action sheet
- `message` (string) - uma mensagem para mostrar abaixo do título
- `anchor` (number) - o nó ao qual o action sheet deve ser ancorado (usado para iPad)
- `tintColor` (string) - a [cor](colors) usada para títulos de botões não destrutivos
- `disabledButtonIndices` (array de numbers) - uma lista de índices de botões que devem ser desabilitados
- `userInterfaceStyle` (string) - o estilo de interface usado para o action sheet, pode ser definido como `light` ou `dark`, caso contrário o estilo padrão do sistema será usado
||||||| base_en
Display an iOS action sheet. The `options` object must contain one or more of:

- `options` (array of strings) - a list of button titles (required)
- `cancelButtonIndex` (int) - index of cancel button in `options`
- `cancelButtonTintColor` (string) - the [color](colors) used for the change the text color of the cancel button
- `destructiveButtonIndex` (int or array of ints) - indices of destructive buttons in `options`
- `title` (string) - a title to show above the action sheet
- `message` (string) - a message to show below the title
- `anchor` (number) - the node to which the action sheet should be anchored (used for iPad)
- `tintColor` (string) - the [color](colors) used for non-destructive button titles
- `disabledButtonIndices` (array of numbers) - a list of button indices which should be disabled
- `userInterfaceStyle` (string) - the interface style used for the action sheet, can be set to `light` or `dark`, otherwise the default system style will be used
=======
Display an iOS action sheet. The `options` object is an [`ActionSheetIOSOptions`](actionsheetios#actionsheetiosoptions).
>>>>>>> new_en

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

<<<<<<< pt
- um valor booleano indicando sucesso ou falha
- uma string que, em caso de sucesso, indica o método de compartilhamento
||||||| base_en
- a boolean value signifying success or failure
- a string that, in the case of success, indicates the method of sharing
=======
- a boolean value signifying success or failure
- a string that, in the case of success, indicates the method of sharing

## Type Definitions

### ActionSheetIOSOptions

| Type   |
| ------ |
| object |

**Properties:**

| Name                                                         | Type                       | Description                                                                     |
| ------------------------------------------------------------ | -------------------------- | ------------------------------------------------------------------------------- |
| options <div className="label basic required">Required</div> | array of strings           | A list of button titles.                                                        |
| title                                                        | string                     | A title to show above the action sheet.                                         |
| message                                                      | string                     | A message to show below the title.                                              |
| destructiveButtonIndex                                       | number or array of numbers | Indices of destructive buttons in `options`.                                    |
| cancelButtonIndex                                            | number                     | Index of cancel button in `options`.                                            |
| anchor                                                       | number                     | The node to which the action sheet should be anchored (used for iPad).          |
| tintColor                                                    | [color](colors)            | The color used for non-destructive button titles.                               |
| cancelButtonTintColor                                        | [color](colors)            | The color used for the text of the cancel button.                               |
| disabledButtonTintColor                                      | [color](colors)            | The color used for the text of disabled buttons.                                |
| userInterfaceStyle                                           | string                     | The interface style used for the action sheet, can be set to `light` or `dark`. |
| disabledButtonIndices                                        | array of numbers           | A list of button indices which should be disabled.                              |
>>>>>>> new_en
