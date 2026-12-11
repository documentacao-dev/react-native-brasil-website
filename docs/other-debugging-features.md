---
ia-translated: true
id: other-debugging-features
title: Outros recursos de depuração
---

import Tabs from '@theme/Tabs'; import TabItem from '@theme/TabItem'; import constants from '@site/core/TabsConstants';

Esta página aborda recursos adicionais de depuração, além de métodos legados de depuração de JavaScript. Se você está começando com um app novo de React Native ou Expo, recomendamos usar o [React Native DevTools](./react-native-devtools).

## Monitor de Desempenho {#performance-monitor}

No Android e no iOS, uma sobreposição de desempenho dentro do app pode ser ativada durante o desenvolvimento selecionando **"Perf Monitor"** no Dev Menu. Saiba mais sobre esse recurso [aqui](/docs/performance).

![Sobreposição do Monitor de Desempenho no iOS e no Android](/docs/assets/debugging-performance-monitor.jpg)

:::info
O Monitor de Desempenho roda dentro do app e serve como um guia. Recomendamos investigar as ferramentas nativas do Android Studio e do Xcode para medições de desempenho precisas.
:::

## Ferramentas de Desenvolvedor do Safari (depuração direta com JSC) {#safari-developer-tools-direct-jsc-debugging}

Você pode usar o Safari para depurar a versão iOS do seu app quando estiver usando o [JavaScriptCore](https://trac.webkit.org/wiki/JavaScriptCore) (JSC) como runtime do app.

1. **Somente dispositivos físicos**: abra o app Settings, navegue até Safari > Advanced e certifique-se de que "Web Inspector" esteja ativado.
2. No seu Mac, abra o Safari e habilite o menu Develop. Ele fica em Safari > Settings..., depois na aba Advanced, e então selecione "Show features for web developers".
3. Encontre seu dispositivo no menu Develop e selecione o item "JSContext" no submenu. Isso abrirá o Web Inspector do Safari, que inclui os painéis Console e Sources, semelhantes ao Chrome DevTools.

![Abrindo o Web Inspector do Safari](/docs/assets/debugging-safari-developer-tools.jpg)

:::tip
Embora source maps possam não estar habilitados por padrão, você pode seguir [este guia](https://blog.nparashuram.com/2019/10/debugging-react-native-ios-apps-with.html) ou [este vídeo](https://www.youtube.com/watch?v=GrGqIIz51k4) para habilitá-los e definir breakpoints nos lugares certos do código-fonte.
:::

:::tip
Toda vez que o app é recarregado, um novo JSContext é criado. Escolher "Automatically Show Web Inspectors for JSContexts" poupa você de selecionar manualmente o JSContext mais recente.
:::
