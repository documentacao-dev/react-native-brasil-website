---
ia-translated: true
id: imagebackground
title: '🗑️ ImageBackground'
---

<<<<<<< pt
:::warning[Descontinuado]
Use uma [`View`](view.md) com uma [`Image`](image.md) posicionada de forma absoluta.
||||||| base_en
:::warning[Deprecated]
Use a [`View`](view.md) with an absolutely positioned [`Image`](image.md) instead.
=======
:::warning[Deprecated]
Use a [`View`](view.md) with the [`backgroundImage`](view-style-props.md#backgroundimage) style and the `url()` function instead.
>>>>>>> new_en
:::

Uma solicitação de recurso comum de desenvolvedores familiarizados com a web é `background-image`. Para lidar com este caso de uso, você pode usar o componente `<ImageBackground>`, que possui os mesmos props que `<Image>`, e adicionar quaisquer children que você desejar para sobrepor em cima dele.

Note que você deve especificar alguns atributos de estilo de largura e altura.

Você pode não querer usar `<ImageBackground>` em alguns casos, já que a implementação é básica. Consulte o [código-fonte](https://github.com/react/react-native/blob/main/packages/react-native/Libraries/Image/ImageBackground.js) do `<ImageBackground>` para mais informações e crie seu próprio componente customizado quando necessário.

## Exemplo {#example}

```SnackPlayer name=ImageBackground
import {ImageBackground, StyleSheet, Text} from 'react-native';
import {SafeAreaView, SafeAreaProvider} from 'react-native-safe-area-context';

const image = {uri: 'https://legacy.reactjs.org/logo-og.png'};

const App = () => (
  <SafeAreaProvider>
    <SafeAreaView style={styles.container} edges={['left', 'right']}>
      <ImageBackground source={image} resizeMode="cover" style={styles.image}>
        <Text style={styles.text}>Inside</Text>
      </ImageBackground>
    </SafeAreaView>
  </SafeAreaProvider>
);

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  image: {
    flex: 1,
    justifyContent: 'center',
  },
  text: {
    color: 'white',
    fontSize: 42,
    lineHeight: 84,
    fontWeight: 'bold',
    textAlign: 'center',
    backgroundColor: '#000000c0',
  },
});

export default App;
```

---

# Referência {#reference}

## Props

### [Image Props](image.md#props)

Herda [Image Props](image.md#props).

---

### `imageStyle`

| Tipo                                |
| ----------------------------------- |
| [Image Style](image-style-props.md) |

---

### `imageRef`

Um ref setter que será atribuído ao [element node](element-nodes) do componente `Image` interno quando montado.

---

### `style`

| Tipo                              |
| --------------------------------- |
| [View Style](view-style-props.md) |
