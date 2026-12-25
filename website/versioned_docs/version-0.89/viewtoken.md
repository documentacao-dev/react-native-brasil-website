---
id: viewtoken
title: ViewToken Object Type
ia-translated: true
---

O objeto `ViewToken` é retornado como uma das propriedades no callback `onViewableItemsChanged` (por exemplo, no componente [FlatList](flatlist)). Ele é definido em [`ViewabilityHelper.js`](https://github.com/react/react-native/blob/main/packages/virtualized-lists/Lists/ViewabilityHelper.js) e exportado pelo pacote `react-native` como `ListViewToken`.

## Exemplo {#example}

```js
{
  item: {key: "key-12"},
  key: "key-12",
  index: 11,
  isViewable: true
}
```

## Chaves e valores {#keys-and-values}

### `index`

Identificador numérico único atribuído ao elemento de dados.

Esta propriedade pode ser `null` quando o elemento visível não é um item do array de dados, por exemplo quando um cabeçalho ou rodapé de seção se torna visível em [`SectionList`](sectionlist).

| Tipo   | Opcional |
| ------ | -------- |
| number | Sim      |

### `isViewable`

Especifica se pelo menos alguma parte do elemento da lista está visível no viewport.

| Tipo    | Opcional |
| ------- | -------- |
| boolean | Não      |

### `item`

Dados do item

| Tipo | Opcional |
| ---- | -------- |
| any  | Não      |

### `key`

Identificador de chave atribuído ao elemento de dados extraído para o nível superior.

| Tipo   | Opcional |
| ------ | -------- |
| string | Não      |

### `section`

Dados da seção do item quando usado com `SectionList`.

| Tipo | Opcional |
| ---- | -------- |
| any  | Sim      |

## Usado por {#used-by}

- [`FlatList`](flatlist)
- [`SectionList`](sectionlist)
- [`VirtualizedList`](virtualizedlist)
