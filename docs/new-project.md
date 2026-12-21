# Nouveau projet

Bootstrap d'un projet React Native + TypeScript conforme au playbook, de la génération au premier build vérifié.

## Règles en bref

- **Pas d'Expo** : `npx @react-native-community/cli@latest init MonProjet --version <x.y.z> --pm yarn --install-pods false` — RN nu, config native accessible, iOS sur CocoaPods
- Version de RN dictée par **reanimated**, jamais par `latest` : son `peerDependencies` se vérifie **avant** de générer
- Nom du projet en **PascalCase ASCII** sans tiret ni chiffre initial : il devient le module natif, le scheme Xcode et l'`applicationId`
- Playbook branché **avant la première ligne de code** : `yarn add -D "rn-playbook@github:rbouziane/rn-playbook" && npx rn-playbook init`
- Tout le code applicatif vit sous **`app/`**, importé via l'alias `~` — jamais de source à la racine
- Socle de dépendances installé **en une passe**, puis `bundle exec pod install` + rebuild natif complet
- Ordre des plugins babel non négociable : **react-compiler en premier, worklets/reanimated en dernier**
- Bootstrap terminé = `yarn quality` vert + build **release** lancé sur les deux plateformes

Le détail ci-dessous. Chaque étape renvoie au fichier de doc qui fait autorité sur le domaine.

---

## 1. Générer le projet

**Fixer la version de RN avant de générer.** `reanimated` compile contre les internals de RN et pince donc son peer sur quelques mineures ; il sort après RN. La dernière RN stable n'est en général pas encore couverte.

```sh
npm info react-native-reanimated peerDependencies
```

Générer la version la plus haute que ce range couvre, en la passant explicitement :

```sh
npx @react-native-community/cli@latest init MonProjet --version <x.y.z> --pm yarn --install-pods false
cd MonProjet
```

Hors range, `yarn add` sort une erreur de peer sans recouvrement et le build natif casse ensuite sans message exploitable. La montée se fait plus tard, quand reanimated suit : un `yarn up` délibéré, jamais subi.

- `npx react-native init` est **mort** : le template est passé au CLI communautaire, seule commande valable aujourd'hui
- `--pm yarn` évite le `package-lock.json` que le playbook interdit (cf. [`best-practices.md`](./best-practices.md#gestionnaire-de-paquets--yarn-jamais-npm))
- `--install-pods false` garde iOS sur **CocoaPods** sans installer les pods (ils s'installent après le socle, étape 4). Sans ce flag, le CLI génère depuis RN 0.87 un projet iOS en **Swift Package Manager**, que le reste du playbook (Podfile, `pod install`, configurations par environnement) ne couvre pas. `--skip-spm` force aussi CocoaPods, mais installe les pods tout de suite
- Vérifier que la **New Architecture** est active (`newArchEnabled=true` dans `android/gradle.properties`) — elle l'est par défaut, ne pas la désactiver pour faire passer un paquet non compatible : c'est le paquet qu'on remplace
- Vérifier que l'**edge-to-edge** Android est actif (`edgeToEdgeEnabled=true` dans `android/gradle.properties`) — il l'est par défaut ; c'est lui qui remplace le paquet `react-native-edge-to-edge`, déprécié (cf. [`platform.md`](./platform.md#edge-to-edge--safe-areas))
- Premier commit du template **tel quel**, avant toute modification : le diff du bootstrap reste lisible

Yarn 4 (Berry) : imposer `nodeLinker: node-modules` dans `.yarnrc.yml`. Metro et CocoaPods ne savent pas résoudre PnP — sans ça, le build natif casse sans message exploitable.

Puis créer la branche d'intégration attendue par gitflow (cf. [`git-workflow.md`](./git-workflow.md)) :

```sh
git checkout -b develop
```

**Identité native, tout de suite** — la reprendre plus tard, une fois des services natifs déclarés dessus (Firebase, deep links, provisioning), coûte dix fois plus cher :

- `applicationId` (`android/app/build.gradle`) et `PRODUCT_BUNDLE_IDENTIFIER` (Xcode) en reverse-DNS
- Nom affiché : `android/app/src/main/res/values/strings.xml` et `Info.plist` (`CFBundleDisplayName`)
- Icônes sur les deux plateformes, splash natif réduit à la couleur de fond (cf. [`splash.md`](./splash.md))

## 2. Brancher le playbook

```sh
yarn add -D "rn-playbook@github:rbouziane/rn-playbook"
npx rn-playbook init
```

Le specifier complet est requis : Yarn ≥ 2 (celui du template) refuse la forme courte `rbouziane/rn-playbook` (`didn't match the required format (package-name@range)`).

`init` installe la config ESLint, le `CLAUDE.md`, les assets Claude et les scripts qualité — détail et branchements manuels dans le [README](../README.md#installation-dans-un-projet). Remplir les placeholders `<...>` du `CLAUDE.md` généré dans la foulée : stack réelle, scopes de commit, specs.

La base ESLint étendue inclut `plugin:prettier/recommended`, que le template ne fournit pas : ajouter `yarn add -D eslint-plugin-prettier@^4`. La v4 tant que le template est sur Prettier 2 (2.8.8 en RN 0.88) ; la v5 exige Prettier 3.

## 3. Poser l'arborescence et l'alias `~`

Créer `app/` et y déplacer `App.tsx`. La structure cible (features, shared, navigators, api, i18n) est décrite dans [`architecture.md`](./architecture.md#arborescence-racine) — **ne créer que les dossiers réellement utilisés**, pas de squelette vide.

Supprimer le `__tests__/` du template dans la foulée : les tests sont colocalisés, il n'y a pas de dossier de tests global (cf. [`testing.md`](./testing.md#localisation--naming)).

C'était le seul test du projet : passer le script `test` à `"jest --passWithNoTests"`, sinon `jest` sort en erreur (*No tests found*) et `yarn quality` reste rouge jusqu'au premier test colocalisé.

L'alias se déclare à deux endroits, sous peine d'un typecheck vert et d'un runtime cassé :

```json
// tsconfig.json — résolution TypeScript
{
  "extends": "@react-native/typescript-config",
  "compilerOptions": {
    "paths": { "~*": ["./app/*"] }
  }
}
```

Pas de `baseUrl` : il est déprécié et sort en **erreur**. `paths` seul suffit, il se résout relativement au `tsconfig.json`.

```js
// babel.config.js — résolution Metro à l'exécution
['module-resolver', { root: ['./app'], alias: { '^~(.+)': './app/\\1' } }],
```

L'alias est une **regex**, pas la clé simple `'~'` : une clé simple ne matche que l'import `~` ou `~/quelque-chose`, alors que la convention écrit `~shared/theme`, sans slash après le `~`. Avec la clé simple, le typecheck passe (c'est `paths` qui le résout) et Metro échoue à l'exécution sur `Cannot find module '~shared/theme'` — exactement le double branchement que cette section impose.

Mettre à jour l'`index.js` racine pour pointer sur `./app/App`.

## 4. Installer le socle

Une seule passe, puis `cd ios && bundle exec pod install` (la version de CocoaPods du `Gemfile`, pas celle du système). Chaque ligne est imposée par une convention — pas de substitution sans mise à jour de la doc correspondante.

| Domaine | Paquets | Doc |
| --- | --- | --- |
| Navigation | `@react-navigation/native` `@react-navigation/native-stack` `react-native-screens` `react-native-safe-area-context` | [`navigation.md`](./navigation.md) |
| Animations & gestes | `react-native-reanimated` `react-native-gesture-handler` | [`animations.md`](./animations.md) |
| Data | `@tanstack/react-query` `axios` `@react-native-community/netinfo` (pause hors ligne de TanStack) | [`data-fetching.md`](./data-fetching.md) |
| Storage | `react-native-mmkv` `react-native-nitro-modules` (peer obligatoire de MMKV ≥ 4) `react-native-keychain` `react-native-get-random-values` (clé de chiffrement : Hermes n'a pas `crypto`) | [`storage.md`](./storage.md) |
| Listes & UI | `@shopify/flash-list` (skeletons : primitives maison, sans paquet) | [`performance.md`](./performance.md), [`skeletons.md`](./skeletons.md) |
| Assets | `react-native-svg` `@d11/react-native-fast-image` + `-D react-native-svg-transformer` `react-native-asset` | [`assets.md`](./assets.md) |
| i18n | `i18n-js` + `react-native-localize` (locale device) | [`i18n.md`](./i18n.md) |
| Formulaires | `react-hook-form` (dès ~3 champs interdépendants) `react-native-keyboard-controller` (évitement clavier) | [`forms.md`](./forms.md) |
| Crash reporting | `@react-native-firebase/app` `@react-native-firebase/crashlytics` | [`data-fetching.md`](./data-fetching.md#gestion-derreur) |
| Environnements | `react-native-config` | [`environment.md`](./environment.md) |
| Build | `-D babel-plugin-react-compiler` `babel-plugin-transform-remove-console` `babel-plugin-module-resolver` | [`build-release.md`](./build-release.md) |
| Tests | `-D @testing-library/react-native` `test-renderer` | [`testing.md`](./testing.md) |

Depuis RN 0.79, `pod install` affiche un avis de dépréciation qui renvoie vers `yarn ios`. Ne pas suivre cette piste pour installer les pods : en RN 0.88, `yarn ios --force-pods` / `--only-pods` déduit la New Architecture d'un flag que RN ne pose plus dans le projet Pods, lance donc `pod install` avec `RCT_NEW_ARCH_ENABLED=0`, et les paquets qui exigent la New Architecture (`@react-native-firebase/app`) font échouer l'installation. `bundle exec pod install` reste la commande.

Tout paquet natif ajouté ensuite suit la [procédure d'installation](./build-release.md#installer-un-paquet-natif--procédure) : compatibilité New Architecture, `pod install`, rebuild complet, QA release.

## 5. Configurer la toolchain

### `babel.config.js`

L'ordre des plugins est une contrainte dure : **react-compiler premier** (cf. [`build-release.md`](./build-release.md#react-compiler)), **worklets dernier**.

```js
module.exports = api => {
  const isProduction = api.env('production');
  api.cache.using(() => isProduction);

  return {
    presets: ['module:@react-native/babel-preset'],
    plugins: [
      ['babel-plugin-react-compiler', { target: '19' }],
      [
        'module-resolver',
        { root: ['./app'], alias: { '^~(.+)': './app/\\1' } },
      ],
      ...(isProduction
        ? [['transform-remove-console', { exclude: ['error', 'warn'] }]]
        : []),
      'react-native-worklets/plugin',
    ],
  };
};
```

`target` de react-compiler = le **major de React installé**, pas une valeur figée : il se met à jour avec React.

Reanimated ≥ 4 : le plugin s'appelle `react-native-worklets/plugin` (paquet `react-native-worklets`). En ≤ 3, c'est `react-native-reanimated/plugin`. Dans les deux cas il reste **le dernier de la liste**, et toute modif du fichier impose `yarn start --reset-cache`.

### `metro.config.js`

Brancher le transformer SVG, sans quoi un `import BombSvg from '...svg'` renvoie une string ([`assets.md`](./assets.md#svg)) :

```js
const config = {
  transformer: {
    babelTransformerPath: require.resolve('react-native-svg-transformer'),
  },
  resolver: {
    assetExts: defaultConfig.resolver.assetExts.filter(ext => ext !== 'svg'),
    sourceExts: [...defaultConfig.resolver.sourceExts, 'svg'],
  },
};
```

Déclarer aussi le module `*.svg` dans un `app/types/svg.d.ts` pour que TypeScript suive :

```ts
declare module '*.svg' {
  import type { FC } from 'react';
  import type { SvgProps } from 'react-native-svg';

  const content: FC<SvgProps>;
  export default content;
}
```

### `react-native.config.js`

```js
module.exports = { assets: ['./app/shared/assets/fonts'] };
```

Puis `npx react-native-asset` après chaque ajout de font.

### Environnements

Poser les trois environnements **avant la première feature** : rétro-ajouter des flavors Android et des schemes Xcode sur un projet vivant est un chantier natif. Fichiers `.env`, flavors, schemes et accès typé → [`environment.md`](./environment.md).

### Firebase

Les paquets seuls ne suffisent pas — sans les fichiers de config, l'app crashe au boot :

- Android : plugins `com.google.gms.google-services` **et** `com.google.firebase.crashlytics` — `classpath` dans le `build.gradle` racine, `apply plugin` dans celui de l'app. Le second est exigé par `@react-native-firebase/crashlytics` (c'est lui qui envoie le mapping R8 des builds release). Versions : celles de `sdkVersions.android` dans `node_modules/@react-native-firebase/app/package.json` (`gmsGoogleServicesGradle`, `firebaseCrashlyticsGradle`)
- iOS : `import FirebaseCore` + `FirebaseApp.configure()` en tête de `application(_:didFinishLaunchingWithOptions:)` dans `AppDelegate.swift`. Ni le template ni react-native-firebase ne l'ajoutent (seul le plugin Expo le fait) : sans cet appel, l'app Firebase par défaut n'existe pas côté natif
- Fichiers de config (`google-services.json`, `GoogleService-Info.plist`) : un par environnement, rangés par flavor côté Android et copiés par une build phase côté iOS → [`environment.md`](./environment.md#firebase--fichiers-de-config-par-environnement). Tant qu'ils manquent, le build échoue — c'est voulu
- iOS : `use_frameworks! :linkage => :dynamic` dans le `Podfile`, à la place du bloc `USE_FRAMEWORKS` du template. Le SDK Firebase iOS (13+) n'est plus distribué qu'en Swift Package ; en linkage statique, chaque pod react-native-firebase en embarque sa propre copie et le link casse en symboles dupliqués — `pod install` refuse d'ailleurs de continuer sans. La variable d'environnement `USE_FRAMEWORKS=dynamic` marche aussi mais doit être posée à chaque `pod install`, CI comprise : la ligne du `Podfile` est le fix durable

### `jest.setup.js`

Mocker **une fois** les modules natifs (MMKV, keychain, crashlytics, reanimated, gesture-handler, safe area, localize, netinfo) et les déclarer dans `setupFiles` — jamais de mock natif recopié par fichier de test (cf. [`testing.md`](./testing.md#fixtures--mocks)).

```js
// jest.config.js
module.exports = {
  preset: '@react-native/jest-preset',
  setupFiles: ['./jest.setup.js'],
  resolver: 'react-native-reanimated/jest/resolver',
  transformIgnorePatterns: [
    'node_modules/(?!((jest-)?react-native|@react-native(-community)?|react-native-.*|@react-native-.*|@react-navigation)/)',
  ],
};
```

- **`resolver`** : sans lui, Reanimated et Worklets chargent leur entrée native sous Jest et le mock plante au chargement (`Cannot read properties of undefined (reading 'loadUnpackersWithCode')`)
- **`transformIgnorePatterns`** : le preset ne transforme que `react-native` et `@react-native/*`. Le mock de Reanimated est livré en TypeScript, d'autres libs en ESM : sans élargir le motif, `SyntaxError: Cannot use import statement outside a module`

```js
// jest.setup.js
import 'react-native-gesture-handler/jestSetup';

jest.mock('react-native-reanimated', () =>
  require('react-native-reanimated/mock'),
);

// MMKV bascule seul sur une instance en mémoire sous Jest ; seul son import Nitro doit être neutralisé.
jest.mock('react-native-nitro-modules', () => ({
  NitroModules: { createHybridObject: jest.fn() },
}));

jest.mock('react-native-keychain', () => ({
  setGenericPassword: jest.fn(() => Promise.resolve(false)),
  getGenericPassword: jest.fn(() => Promise.resolve(false)),
  hasGenericPassword: jest.fn(() => Promise.resolve(false)),
  resetGenericPassword: jest.fn(() => Promise.resolve(true)),
}));

jest.mock('@react-native-firebase/crashlytics', () => {
  const instance = { log: jest.fn(), recordError: jest.fn() };

  return {
    getCrashlytics: jest.fn(() => instance),
    log: jest.fn(),
    recordError: jest.fn(),
  };
});

jest.mock('@react-native-firebase/remote-config', () => {
  // Setter mocks: the service assigns these properties, as on the real instance.
  const remoteConfig = {};
  Object.defineProperty(remoteConfig, 'settings', { set: jest.fn() });
  Object.defineProperty(remoteConfig, 'defaultConfig', { set: jest.fn() });

  return {
    getRemoteConfig: jest.fn(() => remoteConfig),
    fetchAndActivate: jest.fn(() => Promise.resolve(true)),
    getBoolean: jest.fn(() => false),
  };
});

jest.mock(
  'react-native-safe-area-context',
  () => require('react-native-safe-area-context/jest/mock').default,
);

// react-native-localize ships no mock: tests run in the default locale.
jest.mock('react-native-localize', () => ({
  findBestLanguageTag: jest.fn(() => ({ languageTag: 'fr', isRTL: false })),
}));

jest.mock('@react-native-community/netinfo', () =>
  require('@react-native-community/netinfo/jest/netinfo-mock.js'),
);

// Les valeurs d'env sont compilées dans le binaire : les tests reçoivent une config dev fixe.
jest.mock('react-native-config', () => {
  const config = { ENV_NAME: 'dev', API_URL: 'https://api.test' };

  return { __esModule: true, default: config, Config: config };
});
```

- **MMKV** (≥ 4) n'a pas besoin de mock : il détecte Jest et sert une instance en mémoire. Mais `react-native-nitro-modules` appelle `TurboModuleRegistry.getEnforcing('NitroModules')` dès l'import, d'où le stub
- **`react-native-config`** est mocké pour que `~shared/constants/Env` (qui `throw` sur une clé manquante) reste importable dans les tests. Garder les clés du mock alignées sur `.env.example`
- **Remote Config** : `settings` et `defaultConfig` sont des setters espionnés, pour vérifier ce que le service assigne et dans quel ordre ; compléter avec les `getXxx` utilisés (cf. [`environment.md`](./environment.md#remote-config))
- **Safe area** : le mock officiel fournit des insets fixes ; sans lui, tout composant qui lit les insets ou rend un `SafeAreaView` plante (`No safe area value available`)
- **`react-native-localize`** (v3) ne livre plus de mock et lève `TurboModuleRegistry.getEnforcing(...): 'RNLocalize' could not be found` dès qu'un test importe `translate` — compléter le mock avec les fonctions qu'utilise `~i18n/translate`
- **NetInfo** : mock officiel, importé par `~api/queryClient`
- **Keychain** et **Crashlytics** n'ont pas de mock officiel : compléter les mocks avec les fonctions effectivement utilisées par l'app

### Android release

Activer `enableProguardInReleaseBuilds` et `shrinkResources` dans `android/app/build.gradle`, et créer `proguard-rules.pro` — détail et pièges dans [`build-release.md`](./build-release.md#r8proguard-android).

### Signature & distribution

Poser Fastlane, le keystore d'upload et le *Team* Xcode avant le premier envoi à des testeurs — modèle dans `templates/fastlane/`, détail dans [`release.md`](./release.md). Le keystore se crée une fois et se sauvegarde hors du repo : il signe toutes les versions suivantes.

## 6. Vérifier avant d'écrire la première feature

```sh
yarn ios && yarn android     # build debug sur les deux plateformes
yarn quality                 # lint + typecheck + test
```

Checklist de sortie de bootstrap :

- [ ] Un import `~shared/...` résout au **typecheck et au runtime**
- [ ] Un `.svg` importé rend bien un composant
- [ ] `console.log` absent d'un build release, `console.error` toujours présent
- [ ] Un composant compilé par React Compiler (`useMemoCache` dans la sortie babel, cf. [`forms.md`](./forms.md#diagnostiquer))
- [ ] Les 3 environnements buildent et s'installent **côte à côte** sur un même device
- [ ] Build **release** lancé et navigué sur les deux plateformes — pas seulement debug
- [ ] `bundle exec fastlane lanes` liste les lanes, `Gemfile.lock` commité
- [ ] `yarn quality` vert, `yarn.lock` commité

Ensuite seulement : première feature, en suivant [`recipes.md`](./recipes.md#créer-une-feature).
