# bluewing とは
bluewing は`Vue.js`で作成した、`Vue.js`のためのUIコンポーネントライブラリです。

# デモサイト
製作中。近日公開予定です。

# 使い方
## インポート方法
`blue-wing` という名前でライブラリが公開されています。
例えば下記のようなコマンドでVueプロジェクトに追加してください。

```
yarn add blue-wing
```

※Nuxt.js には対応しておりません。


例えば下記のような記述でインポートができます。
```
<script>
import * as Components from 'blue-wing'

export default {
  components: {
    LinkButton: Components.LinkButton,
    HeaderContents: Components.Header,
    FooterContents: Components.Footer,
    HeadLine: Components.HeadLine,
    Slider: Components.Slider,
    EyeCatch: Components.EyeCatch,
    ResponsiveTable: Components.ResponsiveTable
  }
}
</script>
```

## コンポーネント一覧
1. Header Contents
1. Footer Contents
1. HeadLine
1. ParallaxImage
1. Slider
1. Link Button
1. Responsive Table