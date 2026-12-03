QuickJS Runtime 让 AutoJs6 使用 QuickJS 引擎运行 JavaScript: 以 `"quickjs";` 开头的脚本在本插件的独立进程中执行, 每次运行都使用全新的引擎实例. 它只提供标准 JavaScript 与输出功能, 适合运行与界面和设备无关的计算类脚本.

### 开始使用

1. 确认 AutoJs6 插件中心里本插件已启用.
2. 在 `.js` 或 `.mjs` 文件的第一行写 `"quickjs";`, 或把文件命名为 `*.quickjs.js` (脚本) 或 `*.quickjs.mjs` (ES module).
3. 在 AutoJs6 中照常运行该文件, 输出显示在 AutoJs6 的控制台中.

### 在脚本中使用

普通脚本, 可以使用 BigInt 等标准 JavaScript 功能:

```js
"quickjs";

console.log("Hello, QuickJS");
console.log("2^64 =", 2n ** 64n);
console.log(scriptArgs[0]);
```

ES module (文件名为 `*.quickjs.mjs`) 支持顶层 `await`:

```js
const value = await Promise.resolve(6 * 7);
console.log("answer:", value);
```

- 全局对象只有标准 JavaScript 内建对象, `console` (log, info, debug, warn, error), `print` 与 `scriptArgs`.
- 不提供 AutoJs6 的自动化 API, Java 对象, 文件, 网络与定时器, 也不能导入其他文件. 需要这些功能时, 请使用 AutoJs6 自带的 Rhino 引擎或 Node.js Runtime 插件.

### 运行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 支持 arm64-v8a, armeabi-v7a, x86_64 与 x86 设备. 本插件不需要额外的权限.

### 常见问题

**脚本运行中被结束的原因**

每次运行默认最长 60 秒, 内存默认不超过 64 MiB, 输出 (标准输出与标准错误合计) 不超过 4 MiB, 超出任一项时脚本被结束. 长时间运行或输出较多的任务请改用 Rhino 或 Node.js Runtime.

**打包应用中是否可用**

不可用. 打包应用不支持 QuickJS.

QuickJS 中可用的全部入口见 [AutoJs6 文档 > 运行时 API (Runtime APIs)](https://supermonster003.github.io/AutoJs6-Documentation/#/runtimeApis), 引擎的语言支持见 [QuickJS 官方文档](https://bellard.org/quickjs/quickjs.html), 其他信息见 [项目主页](https://github.com/SuperMonster003/AutoJs6-Plugin-QuickJS-Runtime).
