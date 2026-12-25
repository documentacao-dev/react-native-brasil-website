---
ia-translated: true
id: alert
title: Alert
---

Inicia um diálogo de alerta com o título e mensagem especificados.

Opcionalmente forneça uma lista de botões. Tocar em qualquer botão disparará o respectivo callback onPress e dispensará o alerta. Por padrão, o único botão será um botão 'OK'.

Esta é uma API que funciona tanto no Android quanto no iOS e pode mostrar alertas estáticos. Alertas que solicitam ao usuário inserir algumas informações estão disponíveis apenas no iOS.

## Exemplo {#example}

```SnackPlayer name=Alert%20Example&supportedPlatforms=ios,android
import {StyleSheet, Button, Alert} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const App = () => {
  const createTwoButtonAlert = () =>
    Alert.alert('Alert Title', 'My Alert Msg', [
      {
        text: 'Cancel',
        onPress: () => console.log('Cancel Pressed'),
        style: 'cancel',
      },
      {text: 'OK', onPress: () => console.log('OK Pressed')},
    ]);

  const createThreeButtonAlert = () =>
    Alert.alert('Alert Title', 'My Alert Msg', [
      {
        text: 'Ask me later',
        onPress: () => console.log('Ask me later pressed'),
      },
      {
        text: 'Cancel',
        onPress: () => console.log('Cancel Pressed'),
        style: 'cancel',
      },
      {text: 'OK', onPress: () => console.log('OK Pressed')},
    ]);

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <Button title={'2-Button Alert'} onPress={createTwoButtonAlert} />
        <Button title={'3-Button Alert'} onPress={createThreeButtonAlert} />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'space-around',
    alignItems: 'center',
  },
});

export default App;
```

## iOS

No iOS você pode especificar qualquer número de botões. Cada botão pode opcionalmente especificar um estilo ou ser enfatizado, as opções disponíveis são representadas pelo enum [AlertButtonStyle](#alertbuttonstyle-ios) e o campo `isPreferred` em [AlertButton](alert#alertbutton).

## Android

No Android no máximo três botões podem ser especificados. O Android tem um conceito de botão neutro, negativo e positivo:

- Se você especificar um botão, ele será o 'positivo' (como 'OK')
- Dois botões significam 'negativo', 'positivo' (como 'Cancel', 'OK')
- Três botões significam 'neutro', 'negativo', 'positivo' (como 'Later', 'Cancel', 'OK')

<<<<<<< pt
Alertas no Android podem ser dispensados tocando fora da caixa de alerta. Isso é desabilitado por padrão e pode ser habilitado fornecendo um parâmetro opcional [AlertOptions](alert#alertoptions) com a propriedade cancelable definida como `true`, ou seja,<br/>`{cancelable: true}`.
||||||| base_en
Alerts on Android can be dismissed by tapping outside of the alert box. It is disabled by default and can be enabled by providing an optional [AlertOptions](alert#alertoptions) parameter with the cancelable property set to `true` i.e.<br/>`{cancelable: true}`.
=======
If you specify more than three buttons, only the first three are used and the rest are ignored.

Alerts on Android can be dismissed by tapping outside of the alert box. It is disabled by default and can be enabled by providing an optional [AlertOptions](alert#alertoptions) parameter with the cancelable property set to `true` i.e.<br/>`{cancelable: true}`.
>>>>>>> new_en

O evento de cancelamento pode ser tratado fornecendo uma propriedade de callback `onDismiss` dentro do parâmetro `options`.

### Exemplo <div className="label android">Android</div> {#example-android}

```SnackPlayer name=Alert%20Android%20Dissmissable%20Example&supportedPlatforms=android
import {StyleSheet, Button, Alert} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const showAlert = () =>
  Alert.alert(
    'Alert Title',
    'My Alert Msg',
    [
      {
        text: 'Cancel',
        onPress: () => Alert.alert('Cancel Pressed'),
        style: 'cancel',
      },
    ],
    {
      cancelable: true,
      onDismiss: () =>
        Alert.alert(
          'This alert was dismissed by tapping outside of the alert dialog.',
        ),
    },
  );

const App = () => (
  <SafeAreaProvider>
    <SafeAreaView style={styles.container}>
      <Button title="Show alert" onPress={showAlert} />
    </SafeAreaView>
  </SafeAreaProvider>
);

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});

export default App;
```

---

# Referência {#reference}

## Métodos {#methods}

### `alert()`

```tsx
static alert (
  title: string,
  message?: string,
  buttons?: AlertButton[],
  options?: AlertOptions,
);
```

**Parâmetros:**

| Name                                                       | Type                               | Description                                                           |
| ---------------------------------------------------------- | ---------------------------------- | --------------------------------------------------------------------- |
| title <div className="label basic required">Required</div> | string                             | O título do diálogo. Passar `null` ou string vazia ocultará o título. |
| message                                                    | string                             | Uma mensagem opcional que aparece abaixo do título do diálogo.        |
| buttons                                                    | [AlertButton](alert#alertbutton)[] | Um array opcional contendo a configuração de botões.                  |
| options                                                    | [AlertOptions](alert#alertoptions) | Uma configuração opcional do Alert.                                   |

---

### `prompt()` <div className="label ios">iOS</div>

```tsx
static prompt: (
  title: string,
  message?: string,
  callbackOrButtons?: ((text: string) => void) | AlertButton[],
  type?: AlertType,
  defaultValue?: string,
  keyboardType?: string,
);
```

Cria e exibe um prompt para inserir algum texto na forma de Alert.

<<<<<<< pt
**Parâmetros:**
||||||| base_en
**Parameters:**
=======
With the `'login-password'` type, the callback and the `onPress` of each button receive an object `{login: string, password: string}` instead of a string.

**Parameters:**
>>>>>>> new_en

| Name                                                       | Type                                            | Description                                                                                                                                                                                                              |
| ---------------------------------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| title <div className="label basic required">Required</div> | string                                          | O título do diálogo.                                                                                                                                                                                                     |
| message                                                    | string                                          | Uma mensagem opcional que aparece acima da entrada de texto.                                                                                                                                                             |
| callbackOrButtons                                          | function<hr/>[AlertButton](alert#alertbutton)[] | Se for passada uma função, ela será chamada com o valor do prompt<br/>`(text: string) => void`, quando o usuário tocar em 'OK'.<hr/>Se for passado um array, os botões serão configurados com base no conteúdo do array. |
| type                                                       | [AlertType](alert#alerttype-ios)                | Isso configura a entrada de texto.                                                                                                                                                                                       |
| defaultValue                                               | string                                          | O texto padrão na entrada de texto.                                                                                                                                                                                      |
| keyboardType                                               | string                                          | O tipo de teclado do primeiro campo de texto (se existir). Um dos [keyboardTypes](textinput#keyboardtype) do TextInput.                                                                                                  |
| options                                                    | [AlertOptions](alert#alertoptions)              | Uma configuração opcional do Alert.                                                                                                                                                                                      |

#### Example

```SnackPlayer name=Alert%20Prompt&supportedPlatforms=ios&ext=tsx
import {useState} from 'react';
import {
  Alert,
  Button,
  PlatformColor,
  Pressable,
  StyleSheet,
  Text,
  View,
} from 'react-native';
import {SafeAreaProvider, SafeAreaView} from 'react-native-safe-area-context';

const TYPES = [
  'default',
  'plain-text',
  'secure-text',
  'login-password',
] as const;

type PromptType = (typeof TYPES)[number];

const KEYBOARD_TYPES = ['default', 'email-address', 'numeric', 'phone-pad'];

const App = () => {
  const [type, setType] = useState<PromptType>('plain-text');
  const [keyboardType, setKeyboardType] = useState('default');
  const [result, setResult] = useState('Nothing submitted yet.');

  const openPrompt = () =>
    Alert.prompt(
      'Prompt Title',
      'My prompt message',
      [
        {
          text: 'Cancel',
          style: 'cancel',
          onPress: () => setResult('Prompt cancelled.'),
        },
        {
          text: 'Submit',
          onPress: (value: unknown) => {
            if (type === 'login-password') {
              // For 'login-password', iOS passes an object instead of a string.
              const {login, password} = value as {
                login: string;
                password: string;
              };
              setResult(`Login: "${login}"\nPassword: "${password}"`);
            } else if (type === 'default') {
              setResult('Submitted (no input).');
            } else {
              setResult(`Text: "${value}"`);
            }
          },
        },
      ],
      type,
      undefined,
      keyboardType,
    );

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        <Text style={styles.label}>type</Text>
        <View style={styles.chips}>
          {TYPES.map(item => (
            <Chip
              key={item}
              label={item}
              selected={type === item}
              onPress={() => setType(item)}
            />
          ))}
        </View>

        <Text style={styles.label}>keyboardType</Text>
        <View style={styles.chips}>
          {KEYBOARD_TYPES.map(item => (
            <Chip
              key={item}
              label={item}
              selected={keyboardType === item}
              onPress={() => setKeyboardType(item)}
            />
          ))}
        </View>

        <Button title="Open prompt" onPress={openPrompt} />
        <Text style={styles.result}>{result}</Text>
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const Chip = ({
  label,
  selected,
  onPress,
}: {
  label: string;
  selected: boolean;
  onPress: () => void;
}) => (
  <Pressable
    onPress={onPress}
    style={[styles.chip, selected && styles.chipSelected]}>
    <Text style={[styles.chipText, selected && styles.chipTextSelected]}>
      {label}
    </Text>
  </Pressable>
);

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    padding: 16,
    gap: 12,
    backgroundColor: PlatformColor('systemBackground'),
  },
  label: {
    fontWeight: 'bold',
    color: PlatformColor('label'),
  },
  chips: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 8,
  },
  chip: {
    paddingVertical: 6,
    paddingHorizontal: 12,
    borderRadius: 16,
    borderWidth: 1,
    borderColor: '#007aff',
  },
  chipSelected: {
    backgroundColor: '#007aff',
  },
  chipText: {
    color: '#007aff',
  },
  chipTextSelected: {
    color: '#fff',
  },
  result: {
    marginTop: 8,
    color: PlatformColor('label'),
  },
});

export default App;
```

---

## Definições de tipos {#type-definitions}

### AlertButtonStyle <div className="label ios">iOS</div>

Um estilo de botão de Alert do iOS.

| Type |
| ---- |
| enum |

**Constantes:**

| Value           | Description                  |
| --------------- | ---------------------------- |
| `'default'`     | Estilo de botão padrão.      |
| `'cancel'`      | Estilo de botão de cancelar. |
| `'destructive'` | Estilo de botão destrutivo.  |

#### Example

```SnackPlayer name=Alert%20Button%20Styles&supportedPlatforms=ios&ext=tsx
import {useState} from 'react';
import {
  Alert,
  Button,
  PlatformColor,
  Pressable,
  StyleSheet,
  Switch,
  Text,
  View,
} from 'react-native';
import {SafeAreaProvider, SafeAreaView} from 'react-native-safe-area-context';

const STYLES = ['default', 'cancel', 'destructive'] as const;

type ButtonStyle = (typeof STYLES)[number];

type ButtonConfig = {
  text: string;
  style: ButtonStyle;
  isPreferred: boolean;
};

const App = () => {
  const [buttons, setButtons] = useState<ButtonConfig[]>([
    {text: 'Cancel', style: 'cancel', isPreferred: false},
    {text: 'Delete', style: 'destructive', isPreferred: false},
    {text: 'OK', style: 'default', isPreferred: true},
  ]);

  const setStyle = (index: number, style: ButtonStyle) =>
    setButtons(current =>
      current.map((button, i) => {
        if (i === index) {
          return {...button, style};
        }
        // iOS allows a single 'cancel' button.
        return style === 'cancel' && button.style === 'cancel'
          ? {...button, style: 'default'}
          : button;
      }),
    );

  const setPreferred = (index: number, isPreferred: boolean) =>
    setButtons(current =>
      current.map((button, i) => ({
        ...button,
        // iOS allows a single preferred button.
        isPreferred: i === index ? isPreferred : false,
      })),
    );

  const showAlert = () =>
    Alert.alert(
      'Alert Title',
      'My Alert Msg',
      buttons.map(({text, style, isPreferred}) => ({
        text,
        style,
        isPreferred,
        onPress: () => console.log(`${text} pressed`),
      })),
    );

  return (
    <SafeAreaProvider>
      <SafeAreaView style={styles.container}>
        {buttons.map((button, index) => (
          <View key={button.text} style={styles.row}>
            <Text style={styles.label}>{button.text}</Text>
            <View style={styles.chips}>
              {STYLES.map(style => (
                <Pressable
                  key={style}
                  onPress={() => setStyle(index, style)}
                  style={[
                    styles.chip,
                    button.style === style && styles.chipSelected,
                  ]}>
                  <Text
                    style={[
                      styles.chipText,
                      button.style === style && styles.chipTextSelected,
                    ]}>
                    {style}
                  </Text>
                </Pressable>
              ))}
            </View>
            <View style={styles.preferred}>
              <Text style={styles.preferredText}>isPreferred</Text>
              <Switch
                value={button.isPreferred}
                onValueChange={value => setPreferred(index, value)}
              />
            </View>
          </View>
        ))}
        <Button title="Show alert" onPress={showAlert} />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    padding: 16,
    gap: 16,
    backgroundColor: PlatformColor('systemBackground'),
  },
  row: {
    gap: 8,
  },
  label: {
    fontWeight: 'bold',
    color: PlatformColor('label'),
  },
  chips: {
    flexDirection: 'row',
    gap: 8,
  },
  chip: {
    paddingVertical: 6,
    paddingHorizontal: 12,
    borderRadius: 16,
    borderWidth: 1,
    borderColor: '#007aff',
  },
  chipSelected: {
    backgroundColor: '#007aff',
  },
  chipText: {
    color: '#007aff',
  },
  chipTextSelected: {
    color: '#fff',
  },
  preferred: {
    flexDirection: 'row',
    alignItems: 'center',
    gap: 8,
  },
  preferredText: {
    color: PlatformColor('label'),
  },
});

export default App;
```

---

### AlertType <div className="label ios">iOS</div>

Um tipo de Alert do iOS.

| Type |
| ---- |
| enum |

**Constantes:**

| Value              | Description                        |
| ------------------ | ---------------------------------- |
| `'default'`        | Alerta padrão sem entradas         |
| `'plain-text'`     | Alerta de entrada de texto simples |
| `'secure-text'`    | Alerta de entrada de texto seguro  |
| `'login-password'` | Alerta de login e senha            |

---

### AlertButton

Um objeto descrevendo a configuração de um botão no alerta.

| Type             |
| ---------------- |
| array of objects |

**Objects properties:**

<<<<<<< pt
| Name                                             | Type                                           | Description                                                                |
| ------------------------------------------------ | ---------------------------------------------- | -------------------------------------------------------------------------- |
| text                                             | string                                         | Rótulo do botão.                                                           |
| onPress                                          | function                                       | Função de callback quando o botão é pressionado.                           |
| style <div className="label ios">iOS</div>       | [AlertButtonStyle](alert#alertbuttonstyle-ios) | Estilo do botão, no Android esta propriedade será ignorada.                |
| isPreferred <div className="label ios">iOS</div> | boolean                                        | Se o botão deve ser enfatizado, no Android esta propriedade será ignorada. |
||||||| base_en
| Name                                             | Type                                           | Description                                                                    |
| ------------------------------------------------ | ---------------------------------------------- | ------------------------------------------------------------------------------ |
| text                                             | string                                         | Button label.                                                                  |
| onPress                                          | function                                       | Callback function when button is pressed.                                      |
| style <div className="label ios">iOS</div>       | [AlertButtonStyle](alert#alertbuttonstyle-ios) | Button style, on Android this property will be ignored.                        |
| isPreferred <div className="label ios">iOS</div> | boolean                                        | Whether button should be emphasized, on Android this property will be ignored. |
=======
| Name                                             | Type                                           | Description                                                                                              |
| ------------------------------------------------ | ---------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| text                                             | string                                         | Button label.                                                                                            |
| onPress                                          | function                                       | Callback function when button is pressed. For `login-password` prompts, it receives `{login, password}`. |
| style <div className="label ios">iOS</div>       | [AlertButtonStyle](alert#alertbuttonstyle-ios) | Button style, on Android this property will be ignored.                                                  |
| isPreferred <div className="label ios">iOS</div> | boolean                                        | Whether button should be emphasized, on Android this property will be ignored.                           |
>>>>>>> new_en

---

### AlertOptions

| Type   |
| ------ |
| object |

**Propriedades:**

| Name                                                    | Type     | Description                                                                                                                                |
| ------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| cancelable <div className="label android">Android</div> | boolean  | Define se o alerta pode ser dispensado tocando fora da caixa de alerta.                                                                    |
| userInterfaceStyle <div className="label ios">iOS</div> | string   | O estilo de interface usado para o alerta, pode ser definido como `light` ou `dark`, caso contrário o estilo padrão do sistema será usado. |
| onDismiss <div className="label android">Android</div>  | function | Função de callback disparada quando o alerta foi dispensado.                                                                               |
