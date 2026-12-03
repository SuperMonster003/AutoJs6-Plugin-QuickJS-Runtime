QuickJS Runtime permite que AutoJs6 ejecute JavaScript con el motor QuickJS: los scripts que empiezan por `"quickjs";` se ejecutan en el proceso independiente de este plugin, con una instancia nueva del motor en cada ejecución. Solo ofrece JavaScript estándar y salida, por lo que es adecuado para scripts de cálculo que no actúan sobre la pantalla ni el dispositivo.

### Primeros pasos

1. Compruebe que este plugin está activado en el Centro de plugins de AutoJs6.
2. Escriba `"quickjs";` en la primera línea de un archivo `.js` o `.mjs`, o nombre el archivo `*.quickjs.js` (script) o `*.quickjs.mjs` (módulo ES).
3. Ejecute el archivo en AutoJs6 como de costumbre; la salida aparece en la consola de AutoJs6.

### Uso en scripts

Un script normal puede usar BigInt y otras funciones del JavaScript estándar:

```js
"quickjs";

console.log("Hello, QuickJS");
console.log("2^64 =", 2n ** 64n);
console.log(scriptArgs[0]);
```

Un módulo ES (nombre de archivo `*.quickjs.mjs`) admite `await` de nivel superior:

```js
const value = await Promise.resolve(6 * 7);
console.log("answer:", value);
```

- Los únicos objetos globales son los integrados del JavaScript estándar, `console` (log, info, debug, warn, error), `print` y `scriptArgs`.
- No hay API de automatización de AutoJs6, objetos Java, archivos, red ni temporizadores, y no se pueden importar otros archivos. Para estas funciones, use el motor Rhino integrado en AutoJs6 o el plugin Node.js Runtime.

### Requisitos

- Android 7.0 o posterior y AutoJs6 6.8.0 o posterior.
- Se admiten dispositivos arm64-v8a, armeabi-v7a, x86_64 y x86. Este plugin no necesita permisos adicionales.

### Preguntas frecuentes

**Motivos por los que un script se detiene durante la ejecución**

Por defecto, cada ejecución dura como máximo 60 segundos, usa como máximo 64 MiB de memoria y escribe como máximo 4 MiB de salida (salida estándar y de error juntas); el script se detiene si supera cualquiera de estos límites. Use Rhino o Node.js Runtime para tareas largas o con mucha salida.

**Uso en aplicaciones empaquetadas**

No es posible. Las aplicaciones empaquetadas no admiten QuickJS.

Consulte [Documentación de AutoJs6 > Runtime APIs](https://supermonster003.github.io/AutoJs6-Documentation/#/runtimeApis) para todas las entradas disponibles en QuickJS, la [documentación de QuickJS](https://bellard.org/quickjs/quickjs.html) para el soporte del lenguaje en el motor y la [página del proyecto](https://github.com/SuperMonster003/AutoJs6-Plugin-QuickJS-Runtime) para más información.
