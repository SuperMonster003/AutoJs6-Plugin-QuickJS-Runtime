QuickJS Runtime은 AutoJs6가 QuickJS 엔진으로 JavaScript를 실행하게 합니다. `"quickjs";`로 시작하는 스크립트는 이 플러그인의 별도 프로세스에서 실행되며, 실행할 때마다 새 엔진 인스턴스를 사용합니다. 표준 JavaScript와 출력 기능만 제공하므로 화면이나 기기를 다루지 않는 계산용 스크립트에 적합합니다.

### 시작하기

1. AutoJs6 플러그인 센터에서 이 플러그인이 활성화되어 있는지 확인합니다.
2. `.js` 또는 `.mjs` 파일의 첫 줄에 `"quickjs";`를 쓰거나 파일 이름을 `*.quickjs.js` (스크립트) 또는 `*.quickjs.mjs` (ES module) 로 정합니다.
3. AutoJs6에서 평소처럼 파일을 실행합니다. 출력은 AutoJs6 콘솔에 표시됩니다.

### 스크립트에서 사용하기

일반 스크립트에서는 BigInt 등 표준 JavaScript 기능을 사용할 수 있습니다:

```js
"quickjs";

console.log("Hello, QuickJS");
console.log("2^64 =", 2n ** 64n);
console.log(scriptArgs[0]);
```

ES module (파일 이름 `*.quickjs.mjs`) 은 최상위 `await`를 지원합니다:

```js
const value = await Promise.resolve(6 * 7);
console.log("answer:", value);
```

- 전역 객체는 표준 JavaScript 내장 객체, `console` (log, info, debug, warn, error), `print`, `scriptArgs`뿐입니다.
- AutoJs6 자동화 API, Java 객체, 파일, 네트워크, 타이머가 없으며 다른 파일을 가져올 수도 없습니다. 이런 기능이 필요하면 AutoJs6에 내장된 Rhino 엔진이나 Node.js Runtime 플러그인을 사용하십시오.

### 요구 사항

- Android 7.0 이상, AutoJs6 6.8.0 이상.
- arm64-v8a, armeabi-v7a, x86_64, x86 기기를 지원합니다. 이 플러그인은 추가 권한이 필요 없습니다.

### 자주 묻는 질문

**스크립트가 실행 중에 종료되는 이유**

기본적으로 한 번의 실행은 최대 60초, 메모리는 최대 64 MiB, 출력 (표준 출력과 표준 오류 합계) 은 최대 4 MiB이며, 이 중 하나라도 넘으면 스크립트가 종료됩니다. 오래 실행되거나 출력이 많은 작업에는 Rhino나 Node.js Runtime을 사용하십시오.

**패키징한 앱에서 사용할 수 있는지 여부**

사용할 수 없습니다. 패키징한 앱은 QuickJS를 지원하지 않습니다.

QuickJS에서 사용할 수 있는 모든 항목은 [AutoJs6 문서 > 런타임 API (Runtime APIs)](https://supermonster003.github.io/AutoJs6-Documentation/#/runtimeApis)를, 엔진의 언어 지원은 [QuickJS 공식 문서](https://bellard.org/quickjs/quickjs.html)를, 그 밖의 정보는 [프로젝트 페이지](https://github.com/SuperMonster003/AutoJs6-Plugin-QuickJS-Runtime)를 참고하십시오.
