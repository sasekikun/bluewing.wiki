## Link Button とは
文字とそのリンク先を指定し、リンクボタンが作れます

## 指定すべき項目
`to`
文字列

リンク先のURLを指定してください。外部リンクのときはシングルコーテーションを外して指定してください。

## 指定できる項目
`styleObject`
オブジェクト

`color`
文字列

文字色を指定

`colorHover`
文字列

マウスオーバー時の文字色を指定

`borderColor`
文字列

枠線の色を指定

`borderColorHover`
文字列

マウスオーバー時の枠線の色を指定

`backgroundColor`
文字列

背景色を指定

`backgroundColorHover`
文字列

マウスオーバー時の背景色を指定


### 例

```
    <template>
      <div>
      <LinkButton :style-object="styleObject" to="'/'">リンクボタン</LinkButton>
      </div>
    </template>

    <script>
    export default {
      data() {
        return {
          styleObject: {
            color: '#00f',
            colorHover: '#f00',
            borderColor: '#00f',
            borderColorHover: '#f00',
            backgroundColor: '#ddf',
            backgroundColorHover: '#fdd'
          }
        }
      }
    }
    </script>
```