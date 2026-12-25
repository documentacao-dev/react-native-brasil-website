---
ia-translated: true
id: share
title: Share
---

import Tabs from '@theme/Tabs'; import TabItem from '@theme/TabItem'; import constants from '@site/core/TabsConstants';

## Exemplo {#example}

<Tabs groupId="language" queryString defaultValue={constants.defaultSnackLanguage} values={constants.snackLanguages}>
<TabItem value="javascript">

```SnackPlayer name=Example&supportedPlatforms=ios,android&ext=js
import {Alert, Share, Button} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const ShareExample = () => {
  const onShare = async () => {
    try {
      const result = await Share.share({
        message:
          'React Native | A framework for building native apps using React',
      });
      if (result.action === Share.sharedAction) {
        if (result.activityType) {
          // shared with activity type of result.activityType
        } else {
          // shared
        }
      } else if (result.action === Share.dismissedAction) {
        // dismissed
      }
    } catch (error) {
      Alert.alert(error.message);
    }
  };
  return (
    <SafeAreaProvider>
      <SafeAreaView>
        <Button onPress={onShare} title="Share" />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

export default ShareExample;
```

</TabItem>
<TabItem value="typescript">

```SnackPlayer name=Example&supportedPlatforms=ios,android&ext=tsx
import {Alert, Share, Button} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const ShareExample = () => {
  const onShare = async () => {
    try {
      const result = await Share.share({
        message:
          'React Native | A framework for building native apps using React',
      });
      if (result.action === Share.sharedAction) {
        if (result.activityType) {
          // shared with activity type of result.activityType
        } else {
          // shared
        }
      } else if (result.action === Share.dismissedAction) {
        // dismissed
      }
    } catch (error: any) {
      Alert.alert(error.message);
    }
  };
  return (
    <SafeAreaProvider>
      <SafeAreaView>
        <Button onPress={onShare} title="Share" />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

export default ShareExample;
```

</TabItem>
</Tabs>

# Referência {#reference}

## Métodos {#methods}

### `share()`

```tsx
static share(content: ShareContent, options?: ShareOptions);
```

Abre um diálogo para compartilhar conteúdo de texto.

No iOS, retorna uma Promise que será invocada com um objeto contendo `action` e `activityType`. Se o usuário dispensar o diálogo, a Promise ainda será resolvida com action sendo `Share.dismissedAction` e todas as outras chaves sendo undefined. Note que algumas opções de compartilhamento não aparecerão ou funcionarão no simulador iOS.

No Android, retorna uma Promise que sempre será resolvida com action sendo `Share.sharedAction`.

**Propriedades:**

<<<<<<< pt
| Nome                                                            | Tipo   | Descrição                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------------------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| content <div className="label basic required">Obrigatório</div> | object | `message` - uma mensagem para compartilhar<br/>`url` - uma URL para compartilhar <div className="label ios">iOS</div><br/>`title` - título da mensagem <div className="label android">Android</div><hr/>Pelo menos um de `url` e `message` é obrigatório.                                                                                                                                        |
| options                                                         | object | `dialogTitle` <div className="label android">Android</div><br/>`excludedActivityTypes` <div className="label ios">iOS</div><br/>`subject` - um assunto para compartilhar via email <div className="label ios">iOS</div><br/>`tintColor` <div className="label ios">iOS</div><br/>`anchor` - o nó ao qual a action sheet deve ser ancorada (usado para iPad) <div className="label ios">iOS</div> |
||||||| base_en
| Name                                                         | Type   | Description                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------------------------ | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| content <div className="label basic required">Required</div> | object | `message` - a message to share<br/>`url` - a URL to share <div className="label ios">iOS</div><br/>`title` - title of the message <div className="label android">Android</div><hr/>At least one of `url` and `message` is required.                                                                                                                                                          |
| options                                                      | object | `dialogTitle` <div className="label android">Android</div><br/>`excludedActivityTypes` <div className="label ios">iOS</div><br/>`subject` - a subject to share via email <div className="label ios">iOS</div><br/>`tintColor` <div className="label ios">iOS</div><br/>`anchor` - the node to which the action sheet should be anchored (used for iPad) <div className="label ios">iOS</div> |
=======
| Name                                                         | Type                               | Description                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------------------------ | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| content <div className="label basic required">Required</div> | [ShareContent](share#sharecontent) | `message` - a message to share<br/>`url` - a URL to share <div className="label ios">iOS</div><br/>`title` - title of the message <div className="label android">Android</div><hr/>At least one of `url` and `message` is required.                                                                                                                                                          |
| options                                                      | [ShareOptions](share#shareoptions) | `dialogTitle` <div className="label android">Android</div><br/>`excludedActivityTypes` <div className="label ios">iOS</div><br/>`subject` - a subject to share via email <div className="label ios">iOS</div><br/>`tintColor` <div className="label ios">iOS</div><br/>`anchor` - the node to which the action sheet should be anchored (used for iPad) <div className="label ios">iOS</div> |
>>>>>>> new_en

---

## Propriedades {#properties}

### `sharedAction`

```tsx
static sharedAction: 'sharedAction';
```

O conteúdo foi compartilhado com sucesso.

---

### `dismissedAction` <div className="label ios">iOS</div>

```tsx
static dismissedAction: 'dismissedAction';
```

<<<<<<< pt
O diálogo foi dispensado.
||||||| base_en
The dialog has been dismissed.
=======
The dialog has been dismissed.

## Type Definitions

### ShareContent

The object takes one of two shapes: either `message` is required and `url` is optional, or `url` is required and `message` is optional.

| Type   |
| ------ |
| object |

**Properties with a required `message`:**

| Name                                                         | Type   |
| ------------------------------------------------------------ | ------ |
| message <div className="label basic required">Required</div> | string |
| title                                                        | string |
| url                                                          | string |

**Properties with a required `url`:**

| Name                                                     | Type   |
| -------------------------------------------------------- | ------ |
| message                                                  | string |
| title                                                    | string |
| url <div className="label basic required">Required</div> | string |

---

### ShareOptions

| Type   |
| ------ |
| object |

**Properties:**

| Name                  | Type             |
| --------------------- | ---------------- |
| dialogTitle           | string           |
| excludedActivityTypes | array of strings |
| tintColor             | [color](colors)  |
| subject               | string           |
| anchor                | number           |
>>>>>>> new_en
