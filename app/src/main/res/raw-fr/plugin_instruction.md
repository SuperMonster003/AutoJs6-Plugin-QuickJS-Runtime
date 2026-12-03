QuickJS Runtime permet à AutoJs6 d'exécuter du JavaScript avec le moteur QuickJS: les scripts qui commencent par `"quickjs";` s'exécutent dans le processus séparé de ce plugin, avec une nouvelle instance du moteur à chaque exécution. Il ne fournit que le JavaScript standard et la sortie, ce qui convient aux scripts de calcul qui n'agissent ni sur l'écran ni sur l'appareil.

### Prise en main

1. Vérifiez que ce plugin est activé dans le Centre des plugins d'AutoJs6.
2. Écrivez `"quickjs";` sur la première ligne d'un fichier `.js` ou `.mjs`, ou nommez le fichier `*.quickjs.js` (script) ou `*.quickjs.mjs` (module ES).
3. Exécutez le fichier dans AutoJs6 comme d'habitude; la sortie s'affiche dans la console d'AutoJs6.

### Utilisation dans les scripts

Un script ordinaire peut utiliser BigInt et les autres fonctions du JavaScript standard:

```js
"quickjs";

console.log("Hello, QuickJS");
console.log("2^64 =", 2n ** 64n);
console.log(scriptArgs[0]);
```

Un module ES (nom de fichier `*.quickjs.mjs`) prend en charge `await` au niveau supérieur:

```js
const value = await Promise.resolve(6 * 7);
console.log("answer:", value);
```

- Les seuls objets globaux sont les objets intégrés du JavaScript standard, `console` (log, info, debug, warn, error), `print` et `scriptArgs`.
- Il n'y a ni API d'automatisation d'AutoJs6, ni objets Java, ni fichiers, ni réseau, ni minuteries, et les autres fichiers ne peuvent pas être importés. Pour ces fonctions, utilisez le moteur Rhino intégré à AutoJs6 ou le plugin Node.js Runtime.

### Prérequis

- Android 7.0 ou version ultérieure et AutoJs6 6.8.0 ou version ultérieure.
- Les appareils arm64-v8a, armeabi-v7a, x86_64 et x86 sont pris en charge. Ce plugin n'a besoin d'aucune autorisation supplémentaire.

### Questions fréquentes

**Raisons pour lesquelles un script est arrêté en cours d'exécution**

Par défaut, chaque exécution dure au plus 60 secondes, utilise au plus 64 MiB de mémoire et écrit au plus 4 MiB de sortie (sortie standard et sortie d'erreur ensemble); le script est arrêté s'il dépasse l'une de ces limites. Utilisez Rhino ou Node.js Runtime pour les tâches longues ou les sorties volumineuses.

**Utilisation dans les applications empaquetées**

Impossible. Les applications empaquetées ne prennent pas en charge QuickJS.

Voir [Documentation AutoJs6 > Runtime APIs](https://supermonster003.github.io/AutoJs6-Documentation/#/runtimeApis) pour toutes les entrées disponibles dans QuickJS, la [documentation de QuickJS](https://bellard.org/quickjs/quickjs.html) pour la prise en charge du langage par le moteur, et la [page du projet](https://github.com/SuperMonster003/AutoJs6-Plugin-QuickJS-Runtime) pour plus d'informations.
