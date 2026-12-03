QuickJS Runtime 讓 AutoJs6 使用 QuickJS 引擎執行 JavaScript: 以 `"quickjs";` 開頭的指令碼在本外掛的獨立行程中執行, 每次執行都使用全新的引擎實例. 它只提供標準 JavaScript 與輸出功能, 適合執行與介面和裝置無關的計算類指令碼.

### 開始使用

1. 確認 AutoJs6 外掛中心裡本外掛已啟用.
2. 在 `.js` 或 `.mjs` 檔案的第一行寫 `"quickjs";`, 或把檔案命名為 `*.quickjs.js` (指令碼) 或 `*.quickjs.mjs` (ES module).
3. 在 AutoJs6 中照常執行該檔案, 輸出顯示在 AutoJs6 的主控台中.

### 在指令碼中使用

一般指令碼, 可以使用 BigInt 等標準 JavaScript 功能:

```js
"quickjs";

console.log("Hello, QuickJS");
console.log("2^64 =", 2n ** 64n);
console.log(scriptArgs[0]);
```

ES module (檔名為 `*.quickjs.mjs`) 支援頂層 `await`:

```js
const value = await Promise.resolve(6 * 7);
console.log("answer:", value);
```

- 全域物件只有標準 JavaScript 內建物件, `console` (log, info, debug, warn, error), `print` 與 `scriptArgs`.
- 不提供 AutoJs6 的自動化 API, Java 物件, 檔案, 網路與計時器, 也不能匯入其他檔案. 需要這些功能時, 請使用 AutoJs6 內建的 Rhino 引擎或 Node.js Runtime 外掛.

### 執行需求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 支援 arm64-v8a, armeabi-v7a, x86_64 與 x86 裝置. 本外掛不需要額外的權限.

### 常見問題

**指令碼執行中被結束的原因**

每次執行預設最長 60 秒, 記憶體預設不超過 64 MiB, 輸出 (標準輸出與標準錯誤合計) 不超過 4 MiB, 超出任一項時指令碼被結束. 長時間執行或輸出較多的工作請改用 Rhino 或 Node.js Runtime.

**打包應用程式中是否可用**

無法使用. 打包的應用程式不支援 QuickJS.

QuickJS 中可用的全部入口見 [AutoJs6 文件 > 執行環境 API (Runtime APIs)](https://supermonster003.github.io/AutoJs6-Documentation/#/runtimeApis), 引擎的語言支援見 [QuickJS 官方文件](https://bellard.org/quickjs/quickjs.html), 其他資訊見 [專案主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-QuickJS-Runtime).
