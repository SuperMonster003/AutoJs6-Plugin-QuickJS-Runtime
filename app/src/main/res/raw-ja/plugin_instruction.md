QuickJS Runtime は AutoJs6 で QuickJS エンジンを使って JavaScript を実行できるようにします. `"quickjs";` で始まるスクリプトは本プラグインの独立したプロセスで実行され, 実行のたびに新しいエンジンインスタンスが使われます. 標準の JavaScript と出力機能だけを提供するため, 画面やデバイスを操作しない計算用のスクリプトに向いています.

### はじめに

1. AutoJs6 のプラグインセンターで本プラグインが有効になっていることを確認します.
2. `.js` または `.mjs` ファイルの 1 行目に `"quickjs";` と書くか, ファイル名を `*.quickjs.js` (スクリプト) または `*.quickjs.mjs` (ES module) にします.
3. AutoJs6 でいつも通りファイルを実行します. 出力は AutoJs6 のコンソールに表示されます.

### スクリプトでの使い方

通常のスクリプトでは BigInt などの標準 JavaScript の機能を使えます:

```js
"quickjs";

console.log("Hello, QuickJS");
console.log("2^64 =", 2n ** 64n);
console.log(scriptArgs[0]);
```

ES module (ファイル名が `*.quickjs.mjs`) はトップレベルの `await` に対応します:

```js
const value = await Promise.resolve(6 * 7);
console.log("answer:", value);
```

- グローバルオブジェクトは標準 JavaScript の組み込みオブジェクト, `console` (log, info, debug, warn, error), `print`, `scriptArgs` だけです.
- AutoJs6 の自動化 API, Java オブジェクト, ファイル, ネットワーク, タイマーはなく, 他のファイルもインポートできません. これらの機能が必要な場合は AutoJs6 に組み込まれた Rhino エンジンか Node.js Runtime プラグインを使ってください.

### 動作要件

- Android 7.0 以降, AutoJs6 6.8.0 以降.
- arm64-v8a, armeabi-v7a, x86_64, x86 のデバイスに対応します. 本プラグインに追加の権限は不要です.

### よくある質問

**スクリプトが実行中に終了される理由**

既定では 1 回の実行は最長 60 秒, メモリは最大 64 MiB, 出力 (標準出力と標準エラーの合計) は最大 4 MiB で, いずれかを超えるとスクリプトは終了されます. 長時間の処理や出力の多い処理には Rhino か Node.js Runtime を使ってください.

**パッケージ化したアプリでの利用可否**

利用できません. パッケージ化したアプリは QuickJS に対応していません.

QuickJS で使えるすべてのエントリは [AutoJs6 ドキュメント > ランタイム API (Runtime APIs)](https://supermonster003.github.io/AutoJs6-Documentation/#/runtimeApis) を, エンジンの言語サポートは [QuickJS の公式ドキュメント](https://bellard.org/quickjs/quickjs.html) を, その他の情報は [プロジェクトページ](https://github.com/SuperMonster003/AutoJs6-Plugin-QuickJS-Runtime) を参照してください.
