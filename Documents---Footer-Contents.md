## Footer Contents とは
フッターに配置できそうなコンテンツのコンポーネントを作成できます。

### 指定できる項目
`style-object`
オブジェクト

`textColor` 文字列

文字色を指定

`backgroundColor` 文字列

背景色を指定

`linkColor`
文字列

リンクの文字色を指定

`image-object`
オブジェクト

`image`
文字列

画像アドレスを指定

`link`
文字列

画像のリンク先を指定

`height`
文字列

画像の高さを指定

`copy-right`
文字列

コピーライトを指定

### 例
```
<template>
      <div>
        <FooterComponent :style-object="styleObject" :image-object="imageObject" :copy-right="'株式会社させきくん'">
          <p>
            住所や電話番号など
          </p>
        </FooterComponent>
      </div>
    </template>

    <script>
    export default {
      data() {
        return {
          styleObject: {
            textColor: '#fff',
            backgroundColor: '#00bcd4',
            linkColor: '#ffd'
          },
          imageObject: {
            image: 'https://sasekikun.co.jp/images/logo_w.svg',
            link: 'https://sasekikun.co.jp',
            height: '47px'
          }
        }
      }
    }
    </script>
```