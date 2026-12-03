QuickJS Runtime lets AutoJs6 run JavaScript with the QuickJS engine: scripts that start with `"quickjs";` run in this plugin's separate process, with a fresh engine instance for every run. It only provides standard JavaScript and output, which suits computing scripts that do not touch the screen or the device.

### Getting started

1. Make sure this plugin is enabled in the AutoJs6 Plugin Center.
2. Write `"quickjs";` on the first line of a `.js` or `.mjs` file, or name the file `*.quickjs.js` (script) or `*.quickjs.mjs` (ES module).
3. Run the file in AutoJs6 as usual; the output appears in the AutoJs6 console.

### Using it in scripts

A plain script can use BigInt and other standard JavaScript features:

```js
"quickjs";

console.log("Hello, QuickJS");
console.log("2^64 =", 2n ** 64n);
console.log(scriptArgs[0]);
```

An ES module (file name `*.quickjs.mjs`) supports top-level `await`:

```js
const value = await Promise.resolve(6 * 7);
console.log("answer:", value);
```

- The only globals are the standard JavaScript built-ins, `console` (log, info, debug, warn, error), `print` and `scriptArgs`.
- There are no AutoJs6 automation APIs, Java objects, files, network or timers, and other files cannot be imported. For these features, use the Rhino engine built into AutoJs6 or the Node.js Runtime plugin.

### Requirements

- Android 7.0 or later and AutoJs6 6.8.0 or later.
- arm64-v8a, armeabi-v7a, x86_64 and x86 devices are supported. This plugin needs no extra permission.

### FAQ

**Why a script is stopped while running**

By default each run lasts at most 60 seconds, uses at most 64 MiB of memory and writes at most 4 MiB of output (standard output and standard error together); the script is stopped when it goes beyond any of them. Use Rhino or Node.js Runtime for long-running tasks or large output.

**Using it in packaged apps**

Not possible. Packaged apps do not support QuickJS.

See [AutoJs6 documentation > Runtime APIs](https://supermonster003.github.io/AutoJs6-Documentation/#/runtimeApis) for every entry available in QuickJS, the [QuickJS documentation](https://bellard.org/quickjs/quickjs.html) for the language support of the engine, and the [project homepage](https://github.com/SuperMonster003/AutoJs6-Plugin-QuickJS-Runtime) for more information.
