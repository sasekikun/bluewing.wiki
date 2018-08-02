Parallax Image
画像をパララックス効果付きで表示させるコンポーネントです。

## 指定すべき項目
`src` 文字列

画像アドレスを指定

## 指定できる項目
`height` 数値

画像の高さを指定

デフォルトは600

`speed` 数値

パララックス効果の画像のスクロールの速さを指定

デフォルトは0.5

### 例

```
<template>
  <ParallaxImage :height="400" :speed="0.6" src="'/images/example.jpg'"/>
</template>
```