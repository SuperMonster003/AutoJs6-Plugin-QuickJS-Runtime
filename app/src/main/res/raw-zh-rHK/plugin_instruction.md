QuickJS Runtime 讓 AutoJs6 使用 QuickJS 引擎運行 JavaScript: 以 `"quickjs";` 開頭的腳本在本插件的獨立進程中執行, 每次運行都使用全新的引擎實例. 它只提供標準 JavaScript 與輸出功能, 適合運行與界面和設備無關的計算類腳本.

### 開始使用

1. 確認 AutoJs6 插件中心裏本插件已啟用.
2. 在 `.js` 或 `.mjs` 文件的第一行寫 `"quickjs";`, 或把文件命名為 `*.quickjs.js` (腳本) 或 `*.quickjs.mjs` (ES module).
3. 在 AutoJs6 中照常運行該文件, 輸出顯示在 AutoJs6 的控制台中.

### 在腳本中使用

普通腳本, 可以使用 BigInt 等標準 JavaScript 功能:

```js
"quickjs";

console.log("Hello, QuickJS");
console.log("2^64 =", 2n ** 64n);
console.log(scriptArgs[0]);
```

ES module (文件名為 `*.quickjs.mjs`) 支持頂層 `await`:

```js
const value = await Promise.resolve(6 * 7);
console.log("answer:", value);
```

- 全局對象只有標準 JavaScript 內建對象, `console` (log, info, debug, warn, error), `print` 與 `scriptArgs`.
- 不提供 AutoJs6 的自動化 API, Java 對象, 文件, 網絡與定時器, 也不能導入其他文件. 需要這些功能時, 請使用 AutoJs6 自帶的 Rhino 引擎或 Node.js Runtime 插件.

### 運行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 支持 arm64-v8a, armeabi-v7a, x86_64 與 x86 設備. 本插件不需要額外的權限.

### 常見問題

**腳本運行中被結束的原因**

每次運行默認最長 60 秒, 內存默認不超過 64 MiB, 輸出 (標準輸出與標準錯誤合計) 不超過 4 MiB, 超出任一項時腳本被結束. 長時間運行或輸出較多的任務請改用 Rhino 或 Node.js Runtime.

**打包應用中是否可用**

不可用. 打包應用不支持 QuickJS.

QuickJS 中可用的全部入口見 [AutoJs6 文檔 > 運行時 API (Runtime APIs)](https://supermonster003.github.io/AutoJs6-Documentation/#/runtimeApis), 引擎的語言支持見 [QuickJS 官方文檔](https://bellard.org/quickjs/quickjs.html), 其他信息見 [項目主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-QuickJS-Runtime).
