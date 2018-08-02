## Slider とは
画像とそのリンク先を指定し、スライダーアニメーションのコンポーネントを作ることができます

### 指定すべき項目
`images`
配列

`url`
文字列

画像アドレスを指定

`link`
文字列

画像のリンク先があれば指定

### 指定できる項目
`images-width`
数値

画像の横幅（単位 px）

`images-height`
数値

画像の縦幅（単位 px）

`images-margin-righ`
数値

画像の右のマージン（単位は自動でpxになります）

`duration`
文字列

スライダーアニメーションの秒数

（文字列のためシングルコーテーションでさらに括ってください）


### 例

```
    <template>
      <div>
        <slider :images="images" :images-width="250" :images-height="250" :images-margin-right="5" :duration="'7s'"/>
      </div>
    </template>

    <script>
    export default {
      data() {
        return {
          images: [
            {
              url:
                'static/images/image.jpg'
            },
            {
              url: 'static/images/image2.jpg',
              link: 'https://yahoo.co.jp'
            },
            {
              url: 'static/images/image3.jpg',
              link: 'https://www.google.co.jp/'
            }
          ]
        }
      }
    }
    </script>
```

### 留意点
画像の個数や横幅によっては、ある画像と画像の間に余白が自動で入る仕様になっています。

