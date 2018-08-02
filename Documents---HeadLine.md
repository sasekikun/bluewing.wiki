## HeadLine
h2見出し用コンポーネントです。

## 指定できる項目
`text-color` 文字列

文字色を指定

`font-size` 文字列

フォントサイズを指定

`text-align` 文字列

center, right, left どれかを指定

### 例

```
<template>
  <div>
    <HeadLine :text-color="'pink'" :font-size="'2em'" :text-align="'center'">NEWS!!!</HeadLine>
  </div>
</template>
```