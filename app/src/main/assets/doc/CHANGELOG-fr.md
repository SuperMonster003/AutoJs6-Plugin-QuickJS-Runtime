******

### Historique des versions

******

# v1.0.5

###### 2026/12/04

* `Amélioration` Réécriture des instructions affichées dans le Centre des plugins en quatre parties: prise en main, utilisation dans les scripts, prérequis et questions fréquentes
* `Amélioration` Remplacement des liens vers autojs6.com par leurs adresses GitHub (ce domaine expire en mars 2027)

# v1.0.4

###### 2026/10/05

* `Amélioration` Les icônes de l'application et du centre de plugins utilisent un éclair coloré sur fond transparent, en conservant les proportions, marges, dégradés et ombres internes du SVG, avec une génération reproductible dans Icon Studio
* `Amélioration` Les icônes du centre de plugins utilisent les tailles, positions, images claires et sombres et fonds circulaires réglés dans Icon Studio, avec les sources et paramètres permettant de les reproduire
* `Amélioration` Les icônes des informations d'application Android utilisent les illustrations et les fonds clairs et sombres d'Icon Studio, en conservant les images transparentes du centre de plugins et les choix du lanceur

# v1.0.3

###### 2026/09/19

* `Correction` Avertissements de lecture SDK XML v4 avec AGP 9.1 et contrôles d'alignement natif des APK déclenchés par erreur lors de l'assemblage des tests unitaires JVM, avec les plugins de compilation partagés 1.8.3
* `Amélioration` compileSdk et targetSdk passent à 37 (Android 17) ; le comportement du plugin ne dépend pas de la nouvelle cible

# v1.0.2

###### 2026/09/13

* `Correction` Utiliser des dates de compilation en anglais indépendamment de la langue de la machine

# v1.0.1

###### 2026/09/13

* `Amélioration` Vérification à la compilation de l'alignement des pages de 16 KB des bibliothèques natives 64 bits, avec contrôle du contrat manifest et rapports JSON
* `Amélioration` Harmonisation de l'activation, des métadonnées, de la documentation traduite et de la collecte des APK signés

# v1.0.0

###### 2026/09/02

* `Conseil` La première version accepte un instantané JavaScript immuable et ne fournit ni globales AutoJs6, pont Java, fichiers, réseau, timers, addons natifs, ni imports multi-fichiers
* `Fonctionnalité` Exécute JavaScript avec le moteur officiel intégré QuickJS 2026-06-04 choisi par la directive `"quickjs";` ou les marqueurs `*.quickjs.js` et `*.quickjs.mjs`, sans transférer l'exécution vers Rhino, Node.js ou Bun
* `Fonctionnalité` Découvre un runtime service protégé via AIDL versionné, transfère la source avec `ParcelFileDescriptor` et diffuse des événements stdout et stderr bornés par callbacks oneway
* `Fonctionnalité` Prend en charge scripts et modules ES mono-fichier avec BigInt, Unicode, jobs Promise, top-level await, erreurs, timeout, limites de sortie, mémoire et stack, annulation et préchauffage
* `Fonctionnalité` Livre les APK `arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86` et `universal` avec le même contrat natif
* `Fonctionnalité` Fournit activation Wake, métadonnées PluginInfo complètes, instructions, README et changelog dans 10 langues
* `Amélioration` Crée un `JSRuntime` et un `JSContext` neufs par requête dans le processus isolé `:quickjs_runtime` et omet `quickjs-libc` ainsi que les helpers fichiers et réseau
* `Amélioration` Fixe les sources officielles identiques octet par octet par URL, SHA-256 d'archive, commit upstream, taille et SHA-256 de chaque fichier
* `Amélioration` Compile les bibliothèques natives avec alignement 16 KB, vérifie ELF PT_LOAD et données APK non compressées, puis réussit les trois suites d'instrumentation Binder et QuickJS sur un émulateur x86_64 `google_apis_ps16k` API 37 avec `PAGE_SIZE=16384`
* `Amélioration` Couvre le runtime sur appareils arm64 réels Android 9, 12, 13 et 15, plus tests JVM et instrumentation, Android Lint, vérification source et inventaire APK
* `Dépendance` Intègre les sources officielles QuickJS 2026-06-04 sous licence MIT au commit [`3d5e064e9dd67c70f7962836505a7fa067bf0a4e`](https://github.com/bellard/quickjs/commit/3d5e064e9dd67c70f7962836505a7fa067bf0a4e)
