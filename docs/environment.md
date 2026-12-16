# Environnements & configuration

Trois environnements, un fichier `.env` par environnement, une seule porte d'accès typée dans le code.

## Règles en bref

- Trois environnements : **`dev`**, **`preprod`**, **`prod`** — mêmes clés partout, jamais une clé qui n'existe que dans un seul
- Config injectée par **`react-native-config`** : les valeurs sont **compilées dans le binaire**, pas lues au runtime
- Le `.env` est choisi par le **flavor** (Android) et par la **configuration** Xcode (iOS) — jamais par la ligne de commande
- **Aucun secret réel dans un `.env`** — tout ce qui est dans le binaire est extractible en quelques minutes (cf. [Secrets](#secrets--ce-qui-na-rien-à-faire-dans-un-env))
- Accès uniquement via **`~shared/constants/Env`**, jamais `Config.XXX` dans un composant ou un service
- `.env.*` **jamais commités** ; un `.env.example` commité liste les clés attendues, sans valeur
- Les 3 environnements s'installent **côte à côte** sur un même device (suffixe d'`applicationId`, nom affiché distinct, scheme de deep link distinct — cf. [`navigation.md`](./navigation.md#deep-links))
- Ajout d'une clé = les 3 fichiers `.env` + `.env.example` + le type + la CI, dans le même commit

Le détail ci-dessous. Bootstrap initial → [`new-project.md`](./new-project.md).

---

## Installation

```sh
yarn add react-native-config
cd ios && bundle exec pod install
```

Paquet natif : rebuild complet obligatoire (cf. [`build-release.md`](./build-release.md#installer-un-paquet-natif--procédure)). Un changement de valeur dans un `.env` est **aussi** un changement natif : il faut rebuilder, un reload Metro ne suffit pas.

## Fichiers `.env`

Un fichier par environnement, à la racine :

```
.env.dev
.env.preprod
.env.prod
.env.example      # commité — les clés, sans les valeurs
```

```sh
# .env.preprod
ENV_NAME=preprod
API_URL=https://api.preprod.monprojet.com
SENTRY_DSN=https://xxx@sentry.io/yyy
```

Règles :

- **Mêmes clés dans les trois fichiers.** Une clé absente d'un environnement donne `undefined` au runtime, sans erreur de build — la panne apparaît en prod
- `.gitignore` : `.env*` sauf `.env.example` (`!.env.example`)
- Valeurs en SCREAMING_SNAKE_CASE, pas de quotes, pas d'espace autour du `=`
- Toute nouvelle clé est ajoutée **partout en même temps** : 3 `.env`, `.env.example`, le type, les variables CI

## Branchement natif

### Android

Le mapping flavor → fichier `.env` se déclare dans `android/app/build.gradle`, **avant** l'application du plugin :

```gradle
project.ext.envConfigFiles = [
    dev:     ".env.dev",
    preprod: ".env.preprod",
    prod:    ".env.prod",
]
apply from: project(':react-native-config').projectDir.getPath() + "/dotenv.gradle"
```

> Les clés de cette map sont matchées sur le nom du **variant** en minuscules (`devDebug`, `preprodRelease`…) : un flavor sans entrée correspondante tombe silencieusement sur `.env`. Vérifier une valeur à l'écran après le premier build de chaque flavor.

Les `productFlavors` correspondants portent l'identité de l'app par environnement :

```gradle
flavorDimensions "env"
productFlavors {
    dev     { dimension "env"; applicationIdSuffix ".dev";     resValue "string", "app_name", "MonProjet Dev" }
    preprod { dimension "env"; applicationIdSuffix ".preprod"; resValue "string", "app_name", "MonProjet Preprod" }
    prod    { dimension "env" }
}
```

L'`applicationIdSuffix` est ce qui permet d'avoir les trois builds installés simultanément.

Le nom affiché de prod reste dans `src/main/res/values/strings.xml` ; les `resValue` des autres flavors le **surchargent** (priorité flavor > main), il n'y a pas de conflit de ressource.

Dès qu'il y a des flavors, il faut aussi lister les variants debuggables dans le bloc `react {}` d'`android/app/build.gradle` — la valeur par défaut ne connaît que `debug` / `debugOptimized`, qui ne matchent plus rien :

```gradle
react {
    debuggableVariants = [
        "devDebug", "devDebugOptimized",
        "preprodDebug", "preprodDebugOptimized",
        "prodDebug", "prodDebugOptimized",
    ]
}
```

Sans ça le build passe quand même, mais le JS est **bundlé dans l'APK debug** au lieu d'être servi par Metro : plus de fast refresh, et un rebuild natif complet à chaque modification de code. Le symptôme se vérifie en listant l'APK — un `assets/index.android.bundle` dans un debug signale l'oubli.

### iOS

Une **configuration** Xcode par environnement (Debug/Release dupliquées, ex. `Debug-dev`, `Release-dev`), et un **scheme** par environnement pointant dessus.

- Bundle identifier distinct par configuration (`com.monprojet.dev`, `.preprod`)
- Les schemes sont **partagés** (`Shared` coché dans Xcode) sinon ils ne sont pas commités et la CI ne les voit pas
- Le nom affiché passe par un build setting (`APP_DISPLAY_NAME`) référencé depuis `Info.plist` (`CFBundleDisplayName`), défini par configuration

**Déclarer les configurations dans le `Podfile`**, sinon CocoaPods range toute configuration qu'il ne connaît pas en *release* :

```ruby
project 'MonProjet', {
  'Debug-dev' => :debug,     'Release-dev' => :release,
  'Debug-preprod' => :debug, 'Release-preprod' => :release,
  'Debug-prod' => :debug,    'Release-prod' => :release,
}
```

`pod install` réussit sans, **sans erreur ni warning** — mais les pods (React Native inclus) se compilent alors optimisés et sans `DEBUG=1` dans les builds debug. Le contrôle : sur une configuration `Debug-*` du projet `Pods`, `SWIFT_OPTIMIZATION_LEVEL` doit valoir `-Onone` et `GCC_PREPROCESSOR_DEFINITIONS` contenir `DEBUG=1`.

**Choisir le `.env` par configuration.** `react-native-config` lit la variable `ENVFILE` dans l'environnement de son script phase — et ce script phase vit sur la **target pod** `react-native-config`, qui n'hérite pas des build settings de la target app. Le poser sur l'app ne sert donc à rien : le `.env` n'est pas lu et `GeneratedDotEnv.m` sort vide, sans erreur de build. Le mapping se fait en `post_install` :

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    next unless target.name == 'react-native-config'

    target.build_configurations.each do |build_configuration|
      env = %w[dev preprod prod].find { |e| build_configuration.name.end_with?("-#{e}") }
      next if env.nil?

      build_configuration.build_settings['ENVFILE'] = ".env.#{env}"
    end
  end
end
```

L'environnement est ainsi porté par la configuration : un build lancé depuis Xcode prend le bon `.env`, au lieu de retomber silencieusement sur `.env`. À défaut, il reste la variable de shell — `ENVFILE=.env.preprod yarn ios --scheme MonProjetPreprod` — mais elle n'engage que la ligne de commande.

### Scripts

Un script par environnement et par plateforme. Le `.env` n'a pas à y figurer : il est déjà porté par le flavor (Android) et par la configuration (iOS).

```json
"android:dev": "react-native run-android --mode=devDebug --appIdSuffix=dev",
"android:preprod": "react-native run-android --mode=preprodDebug --appIdSuffix=preprod",
"android:prod": "react-native run-android --mode=prodDebug",
"ios:preprod": "react-native run-ios --scheme MonProjetPreprod --mode Debug-preprod"
```

Côté Android, `--appIdSuffix` sur chaque flavor qui porte un `applicationIdSuffix` : le CLI lit l'`applicationId` du `defaultConfig` sans le suffixe du flavor. Sans le flag, il installe le bon APK mais lance l'application de prod (ou échoue si elle n'est pas installée).

Si les identifiants ne suivent pas le schéma `<prod>.<suffixe>` (ex. `com.monprojet.dev.app` pour un prod `com.monprojet.app`), un suffixe ne peut pas les produire : chaque flavor déclare son propre `applicationId`, et le script passe l'identifiant complet avec `--appId` :

```gradle
productFlavors {
    dev     { dimension "env"; applicationId "com.monprojet.dev.app" }
    preprod { dimension "env"; applicationId "com.monprojet.preprod.app" }
    prod    { dimension "env" }  // applicationId du defaultConfig : com.monprojet.app
}
```

```json
"android:dev": "react-native run-android --mode=devDebug --appId=com.monprojet.dev.app"
```

Le `namespace` ne bouge pas : c'est le package du code Kotlin et de `BuildConfig` (et donc de la règle R8 de `react-native-config`), indépendant de l'identifiant publié.

Côté iOS, `--scheme` **et** `--mode` : le scheme seul laisse le CLI sur sa configuration par défaut, qui n'existe plus une fois `Debug`/`Release` remplacées par les configurations d'environnement.

Supprimer les scripts `android` et `ios` du template : sans `--mode`, ils visent `debug` / `Debug`, qui n'existent plus.

## Accès dans le code

`react-native-config` renvoie des **strings** non typées. On ne le consomme jamais directement : une seule porte, dans `~shared/constants/Env`, qui type, convertit et centralise.

```ts
// app/shared/constants/Env.ts
import Config from 'react-native-config';

export enum ENV_NAME {
  DEV = 'dev',
  PREPROD = 'preprod',
  PROD = 'prod',
}

const requireEnv = (key: string, value?: string): string => {
  if (!value) {
    throw new Error(`[Env] Missing key: ${key}`);
  }

  return value;
};

export const ENV = {
  name: requireEnv('ENV_NAME', Config.ENV_NAME) as ENV_NAME,
  apiUrl: requireEnv('API_URL', Config.API_URL),
  isProd: Config.ENV_NAME === ENV_NAME.PROD,
};
```

```ts
// ✅
import { ENV } from '~shared/constants/Env';

const api = axios.create({ baseURL: ENV.apiUrl });

// ❌ — non typé, non validé, dispersé
import Config from 'react-native-config';
axios.create({ baseURL: Config.API_URL });
```

Règles :

- Le `throw` au chargement est volontaire : une clé manquante casse **au démarrage**, pas au premier appel réseau en prod
- Les booléens et nombres sont convertis ici (`=== 'true'`, `Number(...)`) — jamais une string `'false'` baladée dans le code
- `ENV.isProd` plutôt que `__DEV__` pour une décision **métier** ; `__DEV__` reste pour le débug (un build preprod est un build release avec `__DEV__ === false`)
- Pas de valeur par défaut silencieuse : mieux vaut un crash au boot qu'un build preprod qui tape l'API de prod sans le dire

## Secrets — ce qui n'a rien à faire dans un `.env`

`react-native-config` écrit ses valeurs dans le binaire (`BuildConfig` Android, `Info.plist` iOS). **Un `strings` sur l'APK les affiche.** Ce n'est pas un coffre-fort, c'est de la configuration.

| Type de valeur | Où |
| --- | --- |
| URL d'API, nom d'env, flags de feature, ID publics (Firebase, Sentry DSN) | `.env` ✅ |
| Clé d'API tierce à privilèges, secret d'auth, credentials | **Backend uniquement** — l'app appelle une route qui les utilise |
| Token utilisateur, clé de chiffrement locale | **Keychain / MMKV chiffré** (cf. [`storage.md`](./storage.md)) |

Si une clé tierce doit absolument vivre côté client (SDK qui l'exige), la traiter comme publique : la restreindre côté fournisseur (bundle id, referrer, quotas), et pouvoir la révoquer.

## Firebase & fichiers de config par environnement

Un projet Firebase par environnement → un `google-services.json` / `GoogleService-Info.plist` par environnement, déclarés avec l'identifiant de l'environnement (`com.monprojet.preprod`…). Ces fichiers ne se committent pas : la CI les injecte.

**Variante acceptée : un seul projet Firebase, une app par environnement.** Le `google-services.json` du projet liste alors les trois apps : **un seul fichier**, dans `android/app/google-services.json` (pas de copie par flavor), et le plugin retient le client dont le `package_name` correspond à l'`applicationId` du variant. Côté iOS il reste un plist par app, rangé et copié comme ci-dessous. `.gitignore` : `android/app/google-services.json` à la place du motif par flavor. Crashlytics et Analytics restent séparés par app dans la console ; ce qui est **partagé**, ce sont les données et réglages de niveau projet (Auth, Firestore, Storage, paramètres Remote Config) — un build dev écrit dans la même base que la prod, et un paramètre Remote Config se différencie par une condition sur l'app. À réserver aux projets qui n'utilisent Firebase que pour Crashlytics / Analytics / Remote Config.

```
android/app/src/dev/google-services.json
android/app/src/preprod/google-services.json
android/app/src/prod/google-services.json
ios/Firebase/dev/GoogleService-Info.plist
ios/Firebase/preprod/GoogleService-Info.plist
ios/Firebase/prod/GoogleService-Info.plist
```

```gitignore
android/app/src/*/google-services.json
ios/Firebase/*/GoogleService-Info.plist
```

**Android** : rien à configurer, le plugin `com.google.gms.google-services` cherche de lui-même dans `src/<flavor>/`. Il échoue au build si le fichier du variant manque, en listant les chemins cherchés.

**iOS** : les plists ne sont **pas** ajoutés au target (un seul fichier du même nom peut finir dans le bundle). Une build setting `APP_ENV` (`dev` / `preprod` / `prod`) par configuration de la target app, et une build phase *Run Script* placée juste après *Copy Bundle Resources* — donc avant les scripts `[RNFB]` qui lisent le plist :

```sh
SOURCE="${PROJECT_DIR}/Firebase/${APP_ENV}/GoogleService-Info.plist"
if [ ! -f "$SOURCE" ]; then
  echo "error: Missing $SOURCE (Firebase config for the ${APP_ENV} environment)."
  exit 1
fi
cp "$SOURCE" "${BUILT_PRODUCTS_DIR}/${UNLOCALIZED_RESOURCES_FOLDER_PATH}/GoogleService-Info.plist"
```

Déclarer `$(PROJECT_DIR)/Firebase/$(APP_ENV)/GoogleService-Info.plist` en *Input File* et `$(BUILT_PRODUCTS_DIR)/$(UNLOCALIZED_RESOURCES_FOLDER_PATH)/GoogleService-Info.plist` en *Output File* : obligatoire si `ENABLE_USER_SCRIPT_SANDBOXING` est activé, et Xcode ne relance la phase que si l'entrée change.

## Remote Config

Config **modifiable sans release** (feature flags, seuils, mise à jour forcée), lue au runtime — à l'inverse du `.env`, compilé dans le binaire. Ni secret, ni valeur dont l'absence casse l'app.

```sh
yarn add @react-native-firebase/remote-config   # même version que @react-native-firebase/app
cd ios && bundle exec pod install
```

Paquet natif : rebuild complet. Le SDK iOS passe par Swift Package comme le reste de Firebase (linkage dynamique déjà requis, cf. [`new-project.md`](./new-project.md#firebase)).

### Règles

- **Une seule porte typée** (`REMOTE_CONFIG`), comme `~shared/constants/Env` : jamais `getValue(remoteConfig, 'xxx')` dispersé dans les composants
- **Module `shared/remoteConfig/`** (cf. [`architecture.md`](./architecture.md#module-transverse-dans-shared)) : `services/remoteConfig.ts`, `hooks/useRemoteConfigRefresh.ts`, `hooks/useRemoteConfigValue.ts`
- **Valeur par défaut dans le code** pour chaque clé (`DEFAULTS`) : premier lancement, hors-ligne et fetch en échec retombent dessus. Une clé sans défaut renvoie `false` / `0` / `''` sans erreur
- **Fetch lancé dans `index.js`, avant `AppRegistry`, sans `await`** : le rendu ne dépend jamais du réseau. `initRemoteConfig()` est idempotente et ne rejette jamais : un écran qui doit voir la valeur de la console (splash qui gate une mise à jour forcée) **attend la même promesse**, sans second fetch. Le splash est le seul écran autorisé à l'attendre ; le timeout de 10 s borne cette attente
- **Délai minimal levé au lancement, rétabli ensuite** : il court depuis le dernier fetch réussi, lancements précédents compris — sans ça, deux démarrages rapprochés relisent le cache et ne voient jamais la console. 2 h en prod pour le reste de la session (Firebase refuse les fetchs trop fréquents), `0` hors prod
- **Re-fetch au retour au premier plan** (`useRemoteConfigRefresh`, appelé une fois dans `App`) : une session jamais fermée garderait sinon ses valeurs de lancement des jours. Le délai rétabli le limite à un vrai appel réseau par intervalle
- **Un composant qui suit une valeur pendant la session** la lit via `useRemoteConfigValue(REMOTE_CONFIG.xxx)` : il rend avec le défaut, puis à nouveau quand un fetch active la valeur de la console. Une lecture ponctuelle (dans un handler) appelle le getter directement
- **Un fetch refusé pour throttling n'est pas une erreur** : pas de `recordError`, les valeurs déjà activées restent servies. Toute autre erreur se logue (`console.error` + Crashlytics) et ne casse rien
- Clés en `snake_case`, identiques dans `DEFAULTS` et dans la console ; ajout d'une clé = défaut + accesseur typé + paramètre console, dans le même commit
- **Une valeur par environnement = une condition sur l'app** dans la console, jamais une seconde clé : les paramètres vivent au niveau du projet Firebase, partagé par les apps (cf. [Firebase](#firebase--fichiers-de-config-par-environnement))

### Service

```ts
// app/shared/remoteConfig/services/remoteConfig.ts
import {
  getCrashlytics,
  recordError,
} from '@react-native-firebase/crashlytics';
import {
  fetchAndActivate,
  getBoolean,
  getRemoteConfig,
} from '@react-native-firebase/remote-config';

import { ENV } from '~shared/constants/Env';

const DEFAULTS = {
  force_update: false,
};

const MINIMUM_FETCH_INTERVAL_MS = ENV.isProd ? 2 * 60 * 60 * 1000 : 0;
const FETCH_TIMEOUT_MS = 10 * 1000;

const remoteConfig = getRemoteConfig();

const setMinimumFetchInterval = (millis: number) => {
  remoteConfig.settings = {
    minimumFetchIntervalMillis: millis,
    fetchTimeoutMillis: FETCH_TIMEOUT_MS,
  };
};

const isThrottled = (error: unknown): boolean => {
  const { code, message } = (error ?? {}) as { code?: string; message?: string };

  return `${code} ${message}`.toLowerCase().includes('throttl');
};

const reportError = (error: unknown, name: string) => {
  if (isThrottled(error)) {
    return;
  }

  console.error(`[Error] ${name}: ${(error as Error)?.message}`);
  recordError(getCrashlytics(), error as Error, `[Error] ${name}`);
};

type Listener = () => void;

const listeners = new Set<Listener>();

export const subscribeToRemoteConfig = (listener: Listener): (() => void) => {
  listeners.add(listener);

  return () => {
    listeners.delete(listener);
  };
};

const fetchAndNotify = async () => {
  if (await fetchAndActivate(remoteConfig)) {
    listeners.forEach(listener => listener());
  }
};

const fetchAtLaunch = async (): Promise<void> => {
  try {
    remoteConfig.defaultConfig = DEFAULTS;
    // The throttle spans app launches: without lifting it, a cold start soon
    // after the previous one would never reach the console.
    setMinimumFetchInterval(0);

    try {
      await fetchAndNotify();
    } finally {
      setMinimumFetchInterval(MINIMUM_FETCH_INTERVAL_MS);
    }
  } catch (error) {
    reportError(error, 'initRemoteConfig');
  }
};

let launchFetch: Promise<void> | undefined;

export const initRemoteConfig = (): Promise<void> => {
  launchFetch ??= fetchAtLaunch();

  return launchFetch;
};

export const refreshRemoteConfig = async (): Promise<void> => {
  try {
    await fetchAndNotify();
  } catch (error) {
    reportError(error, 'refreshRemoteConfig');
  }
};

export const REMOTE_CONFIG = {
  isForceUpdate: () => getBoolean(remoteConfig, 'force_update'),
};
```

`defaultConfig` et `settings` s'**assignent** (API modulaire alignée sur le SDK web) : le setter met l'appel natif en file, et tout fetch attend cette file — pas besoin d'`await`.

### Branchement

```js
// index.js
import { initRemoteConfig } from './app/shared/remoteConfig/services/remoteConfig';

initRemoteConfig();
```

```ts
// app/shared/remoteConfig/hooks/useRemoteConfigRefresh.ts — appelé une fois dans App
export const useRemoteConfigRefresh = (): void => {
  const appStateRef = useRef(AppState.currentState);

  useEffect(() => {
    const subscription = AppState.addEventListener('change', status => {
      const wasActive = appStateRef.current === 'active';

      appStateRef.current = status;

      // 'change' also fires on the brief 'inactive' of a call or the app switcher.
      if (!wasActive && status === 'active') {
        refreshRemoteConfig();
      }
    });

    return () => subscription.remove();
  }, []);
};
```

```ts
// app/shared/remoteConfig/hooks/useRemoteConfigValue.ts
// `read` must return a primitive (a REMOTE_CONFIG getter): useSyncExternalStore
// needs a stable snapshot.
export const useRemoteConfigValue = <T>(read: () => T): T =>
  useSyncExternalStore(subscribeToRemoteConfig, read);
```

### Tests

Mock dans `jest.setup.js` (cf. [`new-project.md`](./new-project.md#jestsetupjs)). Le service garde sa promesse de lancement et ses listeners au niveau du module : chaque test le recharge (`jest.resetModules()` puis `require`), avec `jest.doMock('react-native-config', …)` pour tester le délai de prod. À couvrir : init idempotente, délai levé puis rétabli, notification seulement si des valeurs sont activées, throttling non reporté, init qui résout malgré un fetch en échec.

## CI

- Les valeurs vivent dans les **secrets du runner**, pas dans le repo ; le job écrit le `.env` avant le build
- Un job par environnement, avec le scheme / flavor correspondant
- Vérifier au moins une fois par environnement que `ENV.name` affiché dans l'app correspond bien au build livré — l'erreur la plus fréquente est un build preprod pointant l'API de prod

## Checklist — ajout d'une clé

- [ ] Ajoutée dans les 3 `.env` **et** dans `.env.example`
- [ ] Exposée et typée dans `~shared/constants/Env`
- [ ] Ajoutée aux secrets CI des 3 environnements
- [ ] Rebuild natif (pas un simple reload Metro) avant de conclure qu'elle ne marche pas
