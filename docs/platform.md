# Plateforme — safe areas, system bars, permissions, accessibilité

Tout ce qui touche à l'OS : zones sûres, barres système, différences iOS/Android, permissions, a11y.

## Règles en bref

- App **edge-to-edge** : le contenu passe sous les barres système, les insets gèrent le clearance
- Insets via `useSafeAreaInsets()` appliqués en **padding ciblé** — pas de `SafeAreaView` englobant par défaut
- Style de la barre d'état via l'option `statusBarStyle` de native-stack, posée sur **chaque** stack depuis le theme — jamais le composant `StatusBar` de RN
- Android : pas de voile système derrière les 3 boutons (`enforceNavigationBarContrast=false`) — la barre d'onglets passe dessous, les autres écrans posent un voile maison de la couleur exacte du voile natif
- **Chaque plateforme suit ses propres normes** : Material 3 sur Android, Liquid Glass (Human Interface Guidelines) sur iOS. Un rendu qui diffère d'une plateforme à l'autre n'est pas un défaut à corriger
- **Le vrai composant de la plateforme avant une copie** : UIKit sur iOS, la librairie Material de Google sur Android ; on ne redessine que ce qui n'existe pas en natif
- **Liquid Glass seulement sur ce qui flotte** au-dessus du contenu (retour, fermeture, actions) et sur les boutons, jamais sur le contenu ni sur un toast ; aucun verre sur Android
- Différences de plateforme : `Platform.select({ ios, android })` inline pour une valeur, fichier `.ios.tsx`/`.android.tsx` pour un comportement
- Toute demande de permission passe par un hook dédié qui gère les 3 états : non demandée / accordée / refusée (avec chemin vers les réglages)
- Tout élément interactif : `accessibilityLabel` traduit + zone de touche ≥ 44pt

---

## Edge-to-edge & safe areas

L'app est edge-to-edge (Android : `edgeToEdgeEnabled=true` dans `android/gradle.properties`, actif par défaut dans le template RN — le paquet `react-native-edge-to-edge` est déprécié et ne s'installe plus) : le contenu dessine sous la status bar et la navigation bar, et c'est aux écrans de ménager le clearance avec les insets.

```tsx
import { useSafeAreaInsets } from 'react-native-safe-area-context';

const GameScreen = memo(() => {
  const insets = useSafeAreaInsets();

  return (
    <View style={[styles.container, { paddingTop: insets.top, paddingBottom: insets.bottom }]}>
      {/* ... */}
    </View>
  );
});
```

Règles :

- **Padding ciblé par inset** plutôt que `SafeAreaView` : on choisit quels bords respecter (un fond plein écran ignore les insets, son contenu les respecte)
- Les composants réutilisables **ne consomment pas les insets eux-mêmes** — c'est l'écran (ou son layout) qui les applique, sinon ils s'additionnent
- Listes : le clearance bas passe par `contentContainerStyle={{ paddingBottom: insets.bottom }}`, pas par un padding sur la liste (le scroll doit aller sous la barre)
- Écran avec header React Navigation : le header gère déjà le top — ne pas ajouter `insets.top`
- Insets **latéraux** (barres système sur le côté d'un pliable déplié) : consommés une fois par le layout d'écran standard, cf. [`adaptive-layout.md`](./adaptive-layout.md#barres-système-latérales)

## Barres système

- Le style (icônes claires/sombres) suit le **theme**, décidé à un seul endroit : `themeScreen.statusBar[colorScheme]`, étalé dans les `screenOptions` de **chaque** navigator stack (racine et stacks d'onglet)
- **Jamais le composant `StatusBar` de RN** : avec native-stack, iOS est en `UIViewControllerBasedStatusBarAppearance = YES` (requis par `statusBarStyle`), et le composant y est ignoré ; sur Android, il se dispute la barre avec react-native-screens
- Un écran sans `statusBarStyle` n'hérite de rien de fiable : react-native-screens retombe sur `light` sur Android (icônes blanches sur fond clair au retour d'un écran qui en posait un) et sur un `auto` qui ne suit pas toujours un changement de thème sur iOS. D'où l'option sur **tous** les stacks, pas seulement là où elle change
- Changement ponctuel justifié (ex : scanner plein écran sur fond noir) : `statusBarStyle` dans les `options` de cet écran, qui priment sur les `screenOptions` — rien à restaurer

```ts
// shared/theme/themeScreen.ts
const statusBar = {
  [COLOR_SCHEME.LIGHT]: { statusBarStyle: 'dark' },
  [COLOR_SCHEME.DARK]: { statusBarStyle: 'light' },
} satisfies Record<COLOR_SCHEME, NativeStackNavigationOptions>;
```

```tsx
// navigators/XxxStack.tsx
const { colorScheme } = useTheme();

<Stack.Navigator
  screenOptions={{
    ...themeScreen.headerStyle,
    ...themeScreen.statusBar[colorScheme],
  }}
>
```

### Barre de navigation Android (3 boutons)

En edge-to-edge, React Native lit l'attribut de thème `android:enforceNavigationBarContrast` (vrai par défaut) : Android pose alors **son** voile blanc translucide derrière les 3 boutons, qui tranche avec la barre d'onglets ou le fond de l'app — une démarcation visible. Le désactiver, et poser un voile maison seulement là où il faut :

```xml
<!-- android/app/src/main/res/values/styles.xml, dans AppTheme -->
<!-- No system scrim behind the navigation buttons: the tab bar background runs under them, and screens without it lay their own (NavigationBarScrim). -->
<item name="android:enforceNavigationBarContrast" tools:targetApi="29">false</item>
<!-- Without the system scrim, React Native no longer sets the button colour: dark buttons on the light theme. -->
<item name="android:windowLightNavigationBar" tools:targetApi="27">true</item>
```

(`xmlns:tools="http://schemas.android.com/tools"` sur `<resources>`.) Le second attribut est indispensable : sans voile système, RN ne règle plus la couleur des boutons, qui restent blancs sur fond clair.

Avec un mode sombre, deux étages :

- **Au lancement** : l'attribut pointe sur un booléen qui bascule dans `values-night` — boutons clairs sur fond sombre quand le système est en sombre
- **Ensuite** : `uiMode` est dans les `configChanges` du template RN, donc un changement de thème (système, ou `Appearance.setColorScheme` — cf. [`theming.md`](./theming.md#source-du-thème--appearance-pas-de-context)) ne recrée pas l'activité et l'attribut garde sa valeur de lancement. `MainActivity` recolore les boutons à chaque changement — y compris quand le choix enregistré est réappliqué au démarrage

```xml
<!-- values/bools.xml ; values-night/bools.xml : false -->
<bool name="light_navigation_bar">true</bool>

<!-- values/styles.xml -->
<item name="android:windowLightNavigationBar" tools:targetApi="27">@bool/light_navigation_bar</item>
```

```kotlin
// MainActivity.kt
// uiMode is in configChanges, so a scheme change (system or Appearance.setColorScheme) does not recreate the
// activity: windowLightNavigationBar keeps its launch value and the navigation buttons must be recoloured here.
override fun onConfigurationChanged(newConfig: Configuration) {
  super.onConfigurationChanged(newConfig)
  val isNight =
      (newConfig.uiMode and Configuration.UI_MODE_NIGHT_MASK) == Configuration.UI_MODE_NIGHT_YES
  WindowInsetsControllerCompat(window, window.decorView).isAppearanceLightNavigationBars = !isNight
}
```

- **Écran avec barre d'onglets native** : la barre (`BottomNavigationView` de react-native-screens) reçoit les insets et s'étend sous les boutons — son fond continue jusqu'en bas, sans démarcation
- **Écran sans barre d'onglets** : le contenu défile sous les boutons, et le layout d'écran pose un `NavigationBarScrim` de la **couleur exacte du voile natif** — l'utilisateur ne doit pas voir que c'est du custom. Absent en navigation par gestes (la poignée reste dégagée, comme le fait Android)
- **Splash et écrans plein fond sans contenu qui défile** : aucun scrim, le fond court sous les boutons (cf. [`splash.md`](./splash.md#barres-système))

```ts
// shared/theme/colors.ts
// Android's own light scrim behind the navigation buttons (DecorView), so the custom one cannot be told apart.
navigationBarScrim: '#FFFFFFE6',
// Palette sombre : '#1B1B1B80' (system_bar_background_semi_transparent)
```

```tsx
// shared/layout/components/NavigationBarScrim.tsx
import { memo } from 'react';
import { Platform, StyleSheet, View } from 'react-native';
import { useSafeAreaInsets } from 'react-native-safe-area-context';
import { theme } from '~shared/theme';

// Below this height the bar is the gesture handle, which Android leaves clear; the three buttons take 48 dp.
const BUTTONS_BAR_MIN_HEIGHT = 40;

// Android only: the system scrim is off (enforceNavigationBarContrast), so a screen whose content scrolls
// under the navigation buttons lays a band of its background behind them. iOS has only the home indicator.
const NavigationBarScrim = memo(() => {
  const insets = useSafeAreaInsets();

  if (Platform.OS !== 'android' || insets.bottom < BUTTONS_BAR_MIN_HEIGHT) {
    return null;
  }

  return (
    <View
      pointerEvents="none"
      style={[styles.container, { height: insets.bottom }]}
    />
  );
});

const styles = StyleSheet.create({
  container: {
    position: 'absolute',
    left: 0,
    right: 0,
    bottom: 0,
    backgroundColor: theme.colors.navigationBarScrim,
  },
});

export default NavigationBarScrim;
```

Le layout d'écran standard le rend par défaut et l'écarte sur les écrans d'onglet (prop du type `isTabScreen`), qui ajoutent aussi `insets.bottom` en fin de scroll sur Android quand il n'y a pas de barre d'onglets.

## Différences iOS / Android

### Normes de chaque plateforme

L'app suit **au maximum** les normes de chaque OS : **Material 3** sur Android, **Liquid Glass** (Human Interface Guidelines) sur iOS. Un utilisateur Android attend un dialogue Material, un utilisateur iPhone une feuille d'actions : copier l'un sur l'autre donne une app étrangère aux deux. Le rendu diffère donc d'une plateforme à l'autre, et c'est voulu.

- Composant système d'abord : dialogue, feuille d'actions, menu, sélecteur de date, barre d'onglets et en-têtes natifs plutôt qu'une copie en JS dessinée pareil partout
- Quand React Native n'expose pas le composant natif (ex. un dialogue Material à choix unique, que `Alert` ne sait pas faire), un petit TurboModule dans `shared/native/` l'ouvre, plutôt qu'un équivalent JS
- Le thème natif Android hérite de `Theme.Material3.DayNight` et reçoit les couleurs du theme, pour que les composants système (dialogues) portent la marque. Cela ne suffit pas pour `Alert`, qui garde l'ancien style : cf. [Alert en Material 3](#alert-en-material-3)
- **Sur Android, Material 3 ou rien** : un composant natif à l'ancien style (AppCompat, Holo : en-tête sarcelle, boutons « CANCEL / OK » en capitales, `PopupMenu` gris carré) est refusé, même s'il est « natif ». Dans l'ordre :
  1. la variante Material 3 de la librairie React Native quand elle existe (`@react-native-community/datetimepicker` : `design="material"`)
  2. le composant de Google (`com.google.android.material`), branché par une vue native de l'app (cf. [Brancher un composant Material](#brancher-un-composant-material))
  3. en dernier recours, un dessin aux mesures de m3.material.io, comme le menu déroulant : le `PopupMenu` d'Android garde l'ancien style
- La marque (couleurs, typo, ton) reste commune ; ce sont la forme et le comportement des composants qui suivent la plateforme

| Besoin                                  | Solution                                   |
| --------------------------------------- | ------------------------------------------ |
| Une valeur qui diffère (padding, offset)| `Platform.select({ ios: 8, android: 12 })` |
| Un comportement qui diffère             | Fichiers `MyComponent.ios.tsx` / `MyComponent.android.tsx` |
| Une API absente d'une plateforme        | Guard explicite `if (Platform.OS === 'ios')` avec accolades |

| Élément | iOS | Android |
| --- | --- | --- |
| Bouton (principal, secondaire) | `UIButton`, configuration Liquid Glass sur iOS 26 | `MaterialButton` |
| Bouton retour | Chevron, rond de 44 en Liquid Glass | Flèche (`arrow_back`) de 24, rond uni de 40, sans ombre |
| Fermeture d'une feuille | Croix, rond de 44 en Liquid Glass | Croix, rond uni, sans ombre |
| Interrupteur | `Switch` de React Native (UIKit) | `MaterialSwitch` |
| Choix entre 2 à 4 vues | `UISegmentedControl` | `MaterialButtonToggleGroup`, choix coché |
| Case à cocher, choix unique | Dessin de l'app | `MaterialCheckBox`, `MaterialRadioButton` |
| Menu déroulant | `UIMenu` | Dessin Material 3 |
| Calendrier, alerte | UIKit | Material 3, aux couleurs du thème natif |

Restent à la marque, identiques partout : recherche, filtres, boutons + / −, cartes, toast. Le bouton principal garde les couleurs de la marque, mais c'est celui de la plateforme.

Ne jamais laisser un `Platform.OS === ...` enfoui profondément dans une logique métier : l'extraire dans une constante nommée ou un util.

### Alert en Material 3

`Alert` de React Native ouvre un `AlertDialog` AppCompat, pas un `MaterialAlertDialogBuilder`. Il lit donc `alertDialogTheme`, et non `materialAlertDialogTheme` : même avec un thème `Theme.Material3`, il s'affiche avec des coins presque carrés et un petit titre. Le thème suffit à le corriger, sans code Kotlin :

```xml
<!-- values/styles.xml -->
<style name="BaseAppTheme" parent="Theme.Material3.DayNight.NoActionBar">
    <item name="alertDialogTheme">@style/ThemeOverlay.App.Alert</item>
    <!-- React Native draws the title with the activity's theme, not the dialog's. -->
    <item name="android:windowTitleStyle">@style/MaterialAlertDialog.Material3.Title.Text</item>
</style>

<style name="ThemeOverlay.App.Alert" parent="ThemeOverlay.Material3.MaterialAlertDialog">
    <item name="android:windowBackground">@drawable/alert_background</item>
</style>
```

`MaterialAlertDialogBuilder` dessine le fond arrondi en code. `Alert` ne passe pas par lui, il faut donc le fournir :

```xml
<!-- drawable/alert_background.xml -->
<inset xmlns:android="http://schemas.android.com/apk/res/android"
    android:insetLeft="@dimen/mtrl_alert_dialog_background_inset_start"
    android:insetTop="@dimen/mtrl_alert_dialog_background_inset_top"
    android:insetRight="@dimen/mtrl_alert_dialog_background_inset_end"
    android:insetBottom="@dimen/mtrl_alert_dialog_background_inset_bottom">
    <shape android:shape="rectangle">
        <corners android:radius="@dimen/m3_alert_dialog_corner_size" />
        <solid android:color="?attr/colorSurfaceContainerHigh" />
    </shape>
</inset>
```

- Le changement est natif : il demande un rebuild Android
- Si l'app a déjà un style pour `materialAlertDialogTheme` (couleurs des boutons), `ThemeOverlay.App.Alert` en hérite, pour que toutes les boîtes de dialogue se ressemblent

### Liquid Glass (iOS 26)

Le verre est la matière des contrôles qui **flottent** : il laisse deviner ce qui défile dessous. Posé sur le contenu (carte, champ, puce de filtre), il brouille la hiérarchie ; sous un toast, il rend le texte moins lisible — le toast garde un fond presque opaque.

- Seule exception, les boutons : `UIButton` porte le verre du système (`prominentGlassButtonConfiguration`, `glassButtonConfiguration`), même dans un formulaire
- `@callstack/liquid-glass`, isolé dans `NativeGlass.ios.tsx` ; `NativeGlass.tsx` rend `null` ailleurs et exporte `HAS_NATIVE_GLASS = false`
- Un seul `GlassButton` partagé (retour, fermeture, actions flottantes), pas un verre par écran
- `interactive`, et le verre **enveloppe** le `Pressable` : posé en fond derrière lui, il ne réagit pas au doigt
- `colorScheme` toujours explicite (`light`, ou `dark` sur un écran sombre) : sinon le verre suit le thème du téléphone, pas celui de l'app
- Pas d'ombre ajoutée : le verre porte la sienne
- Avant iOS 26 et sur Android, un fond uni prévu pour chaque bouton (`plainStyle`)

```tsx
<LiquidGlassView interactive colorScheme="light" style={styles.round}>
  <Pressable accessibilityRole="button" accessibilityLabel={translate('common.back')} style={styles.fill} onPress={onPress}>
    <ChevronBackIcon />
  </Pressable>
</LiquidGlassView>
```

Barre d'onglets : iOS 26 ignore la couleur des icônes inactives et les dessine en noir. Pour distinguer l'onglet actif, deux PNG par onglet, couleurs comprises, avec `tinted: false` sur les **deux** (des types différents font planter react-native-screens).

### Brancher un composant Material

Une vue Fabric dans l'app, sans librairie de plus : la spec dans `shared/native/XxxNativeComponent.ts` (`codegenNativeComponent`, `excludedPlatforms: ['iOS']`), `"type": "all"` dans le `codegenConfig`, un `SimpleViewManager` Kotlin, et `Xxx.android.tsx` qui garde les props de la version iOS.

- **L'app décide, la vue demande** : un appui émet un événement sans changer l'état ; la vue change quand la prop revient. Si elle change d'elle-même, une réponse en retard annule l'appui suivant
- **La mise en page est à refaire à la main** : React Native ignore `requestLayout()` d'une vue native. Après un changement qui déplace le contenu (une coche qui apparaît), appeler `measure` puis `layout` **tout de suite** ; dans un `post`, une image s'affiche mal placée
- **Couleurs passées depuis le theme** en props, pas lues dans le thème Android. Si l'app n'a pas de mode sombre, envelopper le contexte dans `Theme_Material3_Light` : sinon la vue s'assombrit avec le téléphone
- Case et rond de choix : la vue montre l'état, c'est la **ligne** qui prend l'appui et porte l'accessibilité
- Tester l'**appui**, lentement puis vite, pas seulement le rendu. Toute modification native demande de reconstruire l'app, un rechargement ne suffit pas

```kotlin
// A tap only asks: the app answers with the state to show.
override fun toggle() {
  onChange?.invoke(!isChecked)
}
```

## Permissions

Chaque permission (notifications, caméra…) est encapsulée dans un **hook dédié** (`useNotificationPermission`) qui expose l'état et les actions :

- 3 états gérés : `notRequested` / `granted` / `denied`
- Demander la permission **au moment de l'usage**, jamais au boot, avec un écran/modal d'explication avant la popup système
- Refus définitif : proposer un lien vers les réglages (`Linking.openSettings()`), ne jamais re-spammer la popup

## Accessibilité

Minimum obligatoire sur tout élément interactif :

- `accessibilityLabel` **traduit** (`translate()`) si le contenu visuel ne se suffit pas (icône seule, image)
- `accessibilityRole` (`button`, `header`, `switch`…)
- Zone de touche ≥ 44×44pt — compléter avec `hitSlop` si le visuel est plus petit
- États exposés : `accessibilityState={{ disabled, selected, checked }}`
- Ne pas bloquer la mise à l'échelle des polices sans raison (`allowFontScaling` reste au défaut ; si un layout casse, le corriger plutôt que figer la police)
