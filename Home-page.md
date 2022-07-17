# 巴哈姆特電玩資訊站首頁

## 確認觀看廣告

`dialog` ID 應該是當頁已建立 `dialog` tag 次數。例如：該頁第一次建立 `dialog`，`id="dialogify_1"`，第三次為 `id="dialogify_3"`。

```html
<dialog id="dialogify_{int}" class="dialogify fixed">
  <form method="dialog">
    <!-- ... -->
    <button type="submit">確定</button>
    <!-- ... -->
  </form>
</dialog>
```
