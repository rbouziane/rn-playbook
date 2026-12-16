# Navigation

React Navigation : structure des stacks, typage des params, écrans, tabs, utilitaire centralisé.

## Règles en bref

- Navigators dans `app/navigators/`, écrans dans `features/X/screens/` (kebab-case + `-screen`)
- Noms d'écrans/stacks : enums `SCREEN_NAME` / `STACK_NAME` — jamais de string littérale
- Chaque navigator exporte son `XxxParamList` ; params = **identifiants primitifs uniquement** (jamais d'objet)
- Hiérarchie : tunnel (non connecté) / tabs (écrans racines seuls) / details stack (tous les écrans profonds)
- Hors composant écran → `NavigatorUtils`, jamais `useNavigation()`
- Deep links : un scheme par environnement, chemins déclarés seulement quand un lien en a besoin (contrat public)

Le détail ci-dessous.

---

## Navigation

### Localisation

- **Navigators** → `app/navigators/` (PascalCase, ex : `AppNavigator.tsx`, `ItemsStack.tsx`)
- **Écrans** → `features/X/screens/screen-name.tsx` (kebab-case + suffixe `-screen`)
- Constantes de noms d'écrans/stacks → `~navigators/constants/Screen` (enums `SCREEN_NAME`, `STACK_NAME`)

### Règles générales

- Chaque stack/navigator est un composant `memo()` avec `export default` à la fin
- Naming :
  - Navigator racine → suffixe `Navigator` (ex : `AppNavigator`)
  - Sous-stacks → suffixe `Stack` (ex : `ItemsStack`)
- Navigation hors composant écran → **`NavigatorUtils`** (voir ci-dessous), jamais `useNavigation()`

### Typage des params (ParamList)

Chaque navigator **exporte son `XxxParamList`**. Les clés sont les valeurs de l'enum `SCREEN_NAME` / `STACK_NAME` (computed properties). Sans param → `undefined`. Avec params → objet typé inline. Navigator imbriqué → `NavigatorScreenParams<EnfantParamList>`, requis par la config des deep links et par la navigation typée vers un écran d'un onglet.

**Params = identifiants primitifs uniquement** (`itemId: string`, `mode: GAME_MODE`…). Jamais d'objet métier complet (`item: Item`) : l'écran cible récupère la donnée via son hook de query (cache TanStack), ce qui évite les données périmées, les params non sérialisables et les problèmes de deep linking.

```ts
export type ItemsStackParamList = {
  [SCREEN_NAME.ITEMS]: undefined;
  [SCREEN_NAME.ITEM_DETAIL]: {
    itemId: string;
  };
};

const Stack = createNativeStackNavigator<ItemsStackParamList>();
```

### Stack typique

```tsx
import { memo } from 'react';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { themeScreen } from '~shared/theme/themeScreen';
import { SCREEN_NAME } from '~navigators/constants/Screen';
import { translate } from '~i18n/translate';
import { ScreenOptions } from './AppNavigator';
import ItemsScreen from '~features/items/screens/items-screen';
import ItemDetailScreen from '~features/items/screens/item-detail-screen';

export type ItemsStackParamList = {
  [SCREEN_NAME.ITEMS]: undefined;
  [SCREEN_NAME.ITEM_DETAIL]: {
    itemId: string;
  };
};

const Stack = createNativeStackNavigator<ItemsStackParamList>();

const ItemsStack = memo(() => {
  return (
    <Stack.Navigator initialRouteName={SCREEN_NAME.ITEMS}>
      <Stack.Group screenOptions={themeScreen.headerStyle}>
        <Stack.Screen
          name={SCREEN_NAME.ITEMS}
          options={ScreenOptions({
            title: translate('items.title'),
            showHelpButton: true,
          })}
          component={ItemsScreen}
        />
        <Stack.Screen
          name={SCREEN_NAME.ITEM_DETAIL}
          options={ScreenOptions({
            title: translate('items.detail'),
            showBackButton: true,
          })}
          component={ItemDetailScreen}
        />
      </Stack.Group>
    </Stack.Navigator>
  );
});

export default ItemsStack;
```

### `screenOptions` centralisés

Factory `ScreenOptions({ title, showBackButton, showHelpButton })` exposée par `AppNavigator.tsx` et réutilisée par tous les stacks. Pour cacher le header / appliquer le style standard, utiliser `themeScreen.hideHeader` et `themeScreen.headerStyle` depuis `~shared/theme/themeScreen` — plus `themeScreen.statusBar[colorScheme]` dans les `screenOptions` de chaque stack (cf. [`platform.md`](./platform.md#barres-système)) (seule exception à l'import agrégé `theme` : les presets de navigation ont leur propre module).

### Hiérarchie : auth, tabs, écrans profonds

Trois principes structurent toute la navigation :

1. **Séparation par état d'authentification** au niveau root (`TUNNEL_STACK` non connecté vs `CONNECTED_STACK` connecté)
2. **Tab navigator = écrans racines uniquement**. Chaque onglet est un mini-stack avec **un seul** écran (l'écran racine de l'onglet)
3. **Stack de détails séparée**, placée au même niveau que le tab navigator. Elle contient **tous** les écrans profonds. Conséquence : ils ne voient pas la tab bar **par construction** (pas besoin de la masquer manuellement)

```
AppNavigator (root stack)
├── TUNNEL_STACK              (utilisateur non connecté)
│   ├── LOGIN
│   ├── SIGNUP
│   └── ...
│
└── CONNECTED_STACK           (utilisateur connecté)
    ├── TAB_NAVIGATOR         (uniquement les écrans racines)
    │   ├── HomeTab     → HomeStack     → HOME
    │   ├── ItemsTab    → ItemsStack    → ITEMS
    │   └── AccountTab  → AccountStack  → ACCOUNT
    │
    └── DETAILS_STACK         (écrans profonds, sans tab bar par construction)
        ├── ITEM_DETAIL
        ├── ITEM_EDIT
        └── ...
```

**Règle stricte** : aucun écran de détail dans le tab navigator ou dans les mini-stacks d'onglet. Quand un nouvel écran est créé, choisir son emplacement selon ces règles :

- C'est l'écran racine d'un onglet → mini-stack de l'onglet
- C'est un écran de détail / sous-page accessible depuis n'importe où → `DETAILS_STACK`
- C'est un écran lié à l'auth (login, signup, mot de passe oublié) → `TUNNEL_STACK`

### Récupération des params dans un écran

Typage strict via `RouteProp` sur le `ParamList` du stack et la clé d'écran.

```tsx
import { useRoute, RouteProp } from '@react-navigation/native';

type ItemDetailRouteProp = RouteProp<
  ItemsStackParamList,
  SCREEN_NAME.ITEM_DETAIL
>;

const ItemDetailScreen = memo(() => {
  const route = useRoute<ItemDetailRouteProp>();
  const itemId = route.params.itemId;

  return <View />;
});
```

### `useNavigation` typé dans un écran

```tsx
import { useNavigation } from '@react-navigation/native';
import { NativeStackNavigationProp } from '@react-navigation/native-stack';

type ItemDetailNavigationProp = NativeStackNavigationProp<
  ItemsStackParamList,
  SCREEN_NAME.ITEM_DETAIL
>;

const navigation = useNavigation<ItemDetailNavigationProp>();
```

Hors d'un écran (services, hooks utilitaires, callbacks profonds) → utiliser **`NavigatorUtils`** (voir ci-dessous), jamais `useNavigation()`.

### Utilitaire de navigation centralisé

Toute navigation **hors composant écran** passe par une classe utilitaire `NavigatorUtils` qui wrappe le `navigationRef`. Ça permet :

- d'appeler `navigate()` / `goBack()` depuis n'importe où (services, reducers, hooks non-React, callbacks de libs natives)
- de centraliser les checks de sécurité (`isReady()`, `canGoBack()`)
- d'éviter les crashs si la navigation est appelée trop tôt (avant que le navigator soit monté)

Le ref se crée une fois et se branche sur le `NavigationContainer` — sans ce branchement, `isReady()` reste faux et chaque appel est ignoré en silence :

```ts
// ~navigators/navigation-utilities.ts
import { createNavigationContainerRef } from '@react-navigation/native';

export const navigationRef = createNavigationContainerRef();
```

```tsx
// App.tsx
<NavigationContainer ref={navigationRef} theme={navigationTheme}>
```

```ts
// ~navigators/NavigatorUtils.ts
import { CommonActions } from '@react-navigation/native';

import { navigationRef } from '~navigators/navigation-utilities';

class NavigatorUtils {
  /**
   * Navigate to a screen by name with optional params.
   */
  static navigate(name: string, params?: Record<string, unknown>) {
    if (!navigationRef.isReady()) {
      return;
    }

    navigationRef.dispatch(
      CommonActions.navigate(name, params, { merge: true }),
    );
  }

  /**
   * Go back to the previous screen.
   */
  static goBack() {
    if (navigationRef.isReady() && navigationRef.canGoBack()) {
      navigationRef.goBack();
    }
  }
}

export default NavigatorUtils;
```

`navigationRef` n'est pas typé sur un ParamList global, donc `navigationRef.navigate(name, params)` ne compile pas sans cast. `CommonActions.navigate` accepte un nom en `string` : aucun `as`, et le typage fort reste porté par les `useNavigation()` typés des écrans. La forme objet `navigate({ name, params, merge })` est dépréciée depuis React Navigation 7 (avertissement en console) : toujours `(name, params, options)`.

Usage :

```ts
import NavigatorUtils from '~navigators/NavigatorUtils';

// ✅ Depuis un service, un hook, un callback natif…
NavigatorUtils.navigate(SCREEN_NAME.ITEM_DETAIL, { itemId: 'abc' });
NavigatorUtils.goBack();
```

Étendre la classe avec d'autres méthodes au besoin (`reset`, `popToTop`, `replace`…).

### Modals

Un écran modal se déclare dans la stack concernée avec `presentation` dans ses options (`'modal'` ou `'formSheet'` iOS, `'containedModal'` Android si besoin). Règles :

- Un modal plein écran de navigation = un écran comme un autre (enum `SCREEN_NAME`, ParamList, feature)
- Un overlay ponctuel (confirmation, picker) = un composant (`Modal` RN ou bottom sheet), **pas** un écran de navigation
- Critère : si on doit pouvoir y naviguer / en revenir avec le back natif → écran modal ; sinon → composant

### Reset, popToTop, goBack

| Cas                                              | Méthode      |
| ------------------------------------------------ | ------------ |
| Retour à l'écran précédent                       | `goBack()`   |
| Retour à la racine du stack courant              | `popToTop()` |
| Réinitialiser la stack (ex : après login/logout) | `reset()`    |

`reset()` empêche le retour en arrière — à utiliser après un changement d'état d'authentification ou de flow critique.

### Deep links

Un lien profond ouvre l'app sur un écran : `monprojet://listing/42`. Trois morceaux : le scheme déclaré côté natif, la config `linking` de React Navigation, et le splash qui traite l'URL de lancement à froid (cf. [`splash.md`](./splash.md#lancement-par-un-lien-ou-une-notification)).

**Un scheme par environnement.** Les trois apps s'installent côte à côte (cf. [`environment.md`](./environment.md)) : si elles déclarent le même scheme, l'OS en ouvre une au hasard. Chaque environnement a le sien : `monprojet-dev://`, `monprojet-preprod://`, `monprojet://`.

iOS : un build setting `APP_URL_SCHEME` par configuration, à côté d'`APP_DISPLAY_NAME`, lu par `Info.plist`. Un nom avec un tiret s'écrit entre guillemets dans le `project.pbxproj` (`APP_URL_SCHEME = "monprojet-dev";`).

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLName</key>
    <string>$(PRODUCT_BUNDLE_IDENTIFIER)</string>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>$(APP_URL_SCHEME)</string>
    </array>
  </dict>
</array>
```

La transmission des URL au JS est dans le `SceneDelegate` du template (`RCTLinkingManager` dans `scene(_:openURLContexts:)` et `scene(_:continue:)`, `connectionOptions` passé à `startReactNative` pour le démarrage à froid) : vérifier qu'elle y est, ne rien ajouter.

Android : un placeholder par flavor, avec `+=` pour ne pas écraser ceux que pose le plugin React Native (`usesCleartextTraffic`), et un intent-filter sur `MainActivity` (déjà en `launchMode="singleTask"` dans le template) :

```gradle
productFlavors {
    dev     { dimension "env"; applicationIdSuffix ".dev";     manifestPlaceholders += [appUrlScheme: "monprojet-dev"] }
    preprod { dimension "env"; applicationIdSuffix ".preprod"; manifestPlaceholders += [appUrlScheme: "monprojet-preprod"] }
    prod    { dimension "env"; manifestPlaceholders += [appUrlScheme: "monprojet"] }
}
```

```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="${appUrlScheme}" />
</intent-filter>
```

Côté JS, le scheme est choisi par l'environnement. Il vit en trois endroits (Xcode, Gradle, JS) qu'aucun outil ne compare : le commentaire le dit.

```ts
// navigators/constants/Linking.ts
// Must match APP_URL_SCHEME (Xcode build settings) and appUrlScheme (Android flavors): each app installed side by
// side answers its own scheme only.
export const URL_SCHEME = {
  [ENV_NAME.DEV]: 'monprojet-dev',
  [ENV_NAME.PREPROD]: 'monprojet-preprod',
  [ENV_NAME.PROD]: 'monprojet',
} satisfies Record<ENV_NAME, string>;
```

**Config `linking` : un chemin seulement quand un lien en a besoin.** Un chemin livré est un contrat public : il part dans un SMS, un QR code, une notification, et doit être tenu tant qu'un lien ancien circule. On n'en déclare donc pas « pour plus tard » : la config démarre vide, et chaque chemin arrive avec la fonctionnalité qui émet le lien (partage, QR code, notification).

```ts
// navigators/linking.ts
// A path is a public contract once shipped (SMS, QR code, notification): declare one only when a link needs it.
export const linking: LinkingOptions<AppNavigatorParamList> = {
  prefixes: [`${URL_SCHEME[ENV.name]}://`],
  config: {
    // A modal opened from a link keeps the tabs underneath to close back onto.
    initialRouteName: STACK_NAME.TAB_NAVIGATOR,
    screens: {},
  },
  // The splash opens the launch URL itself, so a cold start always shows it.
  getInitialURL: () => null,
};
```

`initialRouteName` à la racine : sans lui, un lien vers un écran modal de l'`AppNavigator` produit un état réduit à ce modal, et sa fermeture ne mène nulle part.

**Typage imposé par une config imbriquée.** Dès qu'un chemin vise un écran dans un navigator imbriqué (onglet, stack d'onglet), `LinkingOptions` exige que chaque navigator parent déclare son enfant avec `NavigatorScreenParams` (cf. [Typage des params](#typage-des-params-paramlist)). `NavigationContainer` et la ref déduisent sinon leur param list de la déclaration globale `ReactNavigation.RootParamList`, absente du projet : on leur passe le type explicitement.

```tsx
export const navigationRef = createNavigationContainerRef<AppNavigatorParamList>();

<NavigationContainer<AppNavigatorParamList>
  ref={navigationRef}
  linking={linking}
  theme={navigationTheme}
>
```

**Universal links (iOS) / App Links (Android)** : un lien `https://` ouvre l'app si elle est installée, la page web sinon. Ils demandent un domaine, les associated domains (iOS), `android:autoVerify="true"` avec `<data android:scheme="https" android:host="…">`, et les fichiers de vérification servis par le domaine (`apple-app-site-association`, `assetlinks.json`). Le préfixe `https://…` s'ajoute alors à `prefixes`.

**Tester** (rebuild natif après tout changement de scheme ou d'intent-filter) — app fermée, le splash doit s'afficher puis ouvrir l'écran visé, et app ouverte :

```sh
xcrun simctl openurl booted "monprojet-dev://listing/42"
adb shell am start -W -a android.intent.action.VIEW -d "monprojet-dev://listing/42" com.monprojet.dev
```

Les tests unitaires de la résolution ne dépendent pas des chemins réels : ils mockent `~navigators/linking` avec une config de test (cf. [`splash.md`](./splash.md#test)).
