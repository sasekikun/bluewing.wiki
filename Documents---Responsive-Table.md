## Responsive Table
レスポンシブ対応のテーブルを作成できます。デザインは2種類あります。

### 指定できる項目
1. `items`
配列

配列の中に下記のth, tdを入れてください

`th`
文字列

`td`
文字列


2. `class-name`

border_style , gray_styleの2つのうちのどれか一つを入力

（デフォルトは gray_style）

### 例

```
    <template>
      <div>
      <ResponsiveTable :items="items" :class-name="'border_style'"/>
      </div>
    </template>

    <script>
    export default {
      data() {
        return {
          items: [
            {
              th: '社名',
              td: '株式会社させきくん'
            },
            {
              th: '所在地',
              td: '〒980-0802  仙台市青葉区二日町14－3－203号'
            },
            {
              th: '電話',
              td: '092-999-9999'
            }
          ]
        }
      }
    }
    </script>
```