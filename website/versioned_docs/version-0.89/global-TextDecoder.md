---
id: global-TextDecoder
title: TextDecoder
ia-translated: true
---

A classe global [`TextDecoder`](https://developer.mozilla.org/en-US/docs/Web/API/TextDecoder), conforme definida nas especificações Web. Ela decodifica bytes em strings.

```tsx
const decoder = new TextDecoder();
decoder.decode(new Uint8Array([104, 195, 169, 121])); // 'héy'
```

---

# Referência {#reference}

## Constructor

```ts
new TextDecoder(label?: string, options?: {fatal?: boolean, ignoreBOM?: boolean});
```

`label` tem como padrão `'utf-8'`. Os labels são comparados conforme definido no [Encoding Standard](https://encoding.spec.whatwg.org/#names-and-labels), então aliases como `'utf8'`, `'latin1'` ou `'ascii'` funcionam.

Diferente dos navegadores, apenas estas codificações são suportadas:

- `utf-8`
- `utf-16le`, `utf-16be`
- Codificações de byte único: `ibm866`, `iso-8859-2` a `iso-8859-8`, `iso-8859-8-i`, `iso-8859-10`, `iso-8859-13` a `iso-8859-16`, `koi8-r`, `koi8-u`, `macintosh`, `windows-874`, `windows-1250` a `windows-1258` e `x-mac-cyrillic`. Os labels `'latin1'`, `'iso-8859-1'` e `'ascii'` resolvem para `windows-1252`.

Codificações legadas multi-byte, como `shift_jis`, `euc-jp`, `euc-kr`, `gbk`, `gb18030` e `big5`, assim como `x-user-defined`, não são suportadas. Qualquer label não suportado lança um `RangeError`.

## Propriedades de instância {#instance-properties}

### `encoding`

O nome normalizado da codificação, por exemplo `'windows-1252'` para o label `'latin1'`.

### `fatal`

`true` se entradas inválidas lançarem um `TypeError`. Por padrão (`false`), bytes inválidos são substituídos por U+FFFD.

### `ignoreBOM`

`true` se um byte order mark no início for mantido na saída. Por padrão (`false`), ele é removido.

## Métodos de instância {#instance-methods}

### `decode()`

```ts
decode(
  input?: ArrayBuffer | ArrayBufferView,
  options?: {stream?: boolean},
): string;
```

Decodifica `input` (um `ArrayBuffer`, typed array ou `DataView`). Com `{stream: true}`, uma sequência multi-byte incompleta no fim é mantida e completada pela próxima chamada de `decode()`.
