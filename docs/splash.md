# Splash screen

Écran de lancement natif, splash JS, passage vers la première vraie stack.

## Règles en bref

- **Deux temps** : l'écran de lancement natif montre **la couleur de fond, rien d'autre** ; le splash JS (`features/init`) pose le logo, l'anime, puis part
- **Une seule couleur partout** : storyboard iOS, root view iOS, `windowBackground` Android, splash Android 12+ et fond du splash JS = `theme.colors.background` (et sa variante dark). Aucun saut visuel d'une étape à l'autre
- **Thème choisi dans l'app** : Android l'applique dès le fond de lancement grâce au miroir natif ; iOS montre toujours le thème du système au lancement (cf. [`theming.md`](./theming.md#miroir-natif-du-choix-android))
- **Pas de logo dans le natif** : un logo typographique ne se dessine pas fiablement dans un storyboard (fonts custom) ni dans un drawable, et un logo natif décalé d'un pixel de celui du JS se voit. Le logo vit dans le splash JS
- **Pas de paquet de splash** (`react-native-bootsplash`…) : quand les fonds coïncident, la bascule natif → JS est déjà invisible
- **Aucune barre visible** : le fond passe sous la barre d'état et sous la barre de navigation Android, sans bande derrière les boutons
- Le splash est un **rendu conditionnel** de la stack racine : tant qu'il est visible, c'est le seul écran déclaré, puis les vrais écrans le remplacent. Aucun `reset`, et on ne revient jamais dessus au back
- **Le splash s'affiche à chaque lancement à froid**, lien profond compris : la stack racine porte `UNSTABLE_routeNamesChangeBehavior="lastUnhandled"`, React Navigation garde le lien et l'ouvre quand les écrans remplacent le splash. Aucun code de deep link dans le splash
- **Durée fixe et courte** (~1 s) ; il n'attend que ce qui conditionne le premier écran (session, mise à jour forcée), jamais un fetch de contenu
- Animation : layout animations `entering` de reanimated, configs dans `features/init/constants/`
- Logique (attente) dans `useSplashVisibility`, lu par la stack racine, jamais dans le screen ; le hook est testé

---

## Natif

### iOS

Une color set `LaunchBackground` dans `Images.xcassets`. Avec un dark mode, la variante sombre s'ajoute dans le même fichier :

```json
{
  "colors" : [
    {
      "color" : {
        "color-space" : "srgb",
        "components" : { "alpha" : "1.000", "red" : "0xFB", "green" : "0xFA", "blue" : "0xF8" }
      },
      "idiom" : "universal"
    },
    {
      "appearances" : [ { "appearance" : "luminosity", "value" : "dark" } ],
      "color" : {
        "color-space" : "srgb",
        "components" : { "alpha" : "1.000", "red" : "0x0F", "green" : "0x11", "blue" : "0x15" }
      },
      "idiom" : "universal"
    }
  ],
  "info" : { "author" : "xcode", "version" : 1 }
}
```

Le `LaunchScreen.storyboard` se réduit à une vue qui porte cette couleur — retirer les labels du template (« Powered by React Native ») :

```xml
<view key="view" contentMode="scaleToFill" id="Ze5-6b-2t3">
    <rect key="frame" x="0.0" y="0.0" width="375" height="667"/>
    <autoresizingMask key="autoresizingMask" widthSizable="YES" heightSizable="YES"/>
    <color key="backgroundColor" name="LaunchBackground"/>
    <viewLayoutGuide key="safeArea" id="Bcu-3y-fUS"/>
</view>
…
<resources>
    <namedColor name="LaunchBackground">
        <color red="…" green="…" blue="…" alpha="1" colorSpace="custom" customColorSpace="sRGB"/>
    </namedColor>
</resources>
```

Le bloc `<resources>` n'est que l'aperçu d'Interface Builder : à l'exécution, la couleur (et sa variante dark) vient de la color set.

Entre la fin du storyboard et le premier rendu JS, iOS affiche la root view, blanche par défaut. La peindre dans `SceneDelegate.swift` :

```swift
// Shown while the JS bundle loads: match the launch screen, not plain white.
override func customize(_ rootView: RCTRootView) {
  super.customize(rootView)
  rootView.backgroundColor = UIColor(named: "LaunchBackground")
}
```

### Android

La couleur dans `res/values/colors.xml`, sa variante dark dans `res/values-night/colors.xml` — Android choisit seul selon le mode du système :

```xml
<!-- values/colors.xml -->
<resources>
    <!-- theme.colors.background: the JS splash draws on the same colour. -->
    <color name="launch_background">#FBFAF8</color>
</resources>
```

```xml
<!-- values-night/colors.xml -->
<resources>
    <color name="launch_background">#0F1115</color>
</resources>
```

Le thème de l'app se scinde en `BaseAppTheme` (tout le thème, plus le fond de fenêtre) et `AppTheme`, que `values-v31/` surcharge pour le splash système d'Android 12+ :

```xml
<!-- values/styles.xml -->
<style name="BaseAppTheme" parent="Theme.Material3.DayNight.NoActionBar">
    <item name="android:windowBackground">@color/launch_background</item>
    …
</style>

<style name="AppTheme" parent="BaseAppTheme" />
```

```xml
<!-- values-v31/styles.xml -->
<style name="AppTheme" parent="BaseAppTheme">
    <item name="android:windowSplashScreenBackground">@color/launch_background</item>
</style>
```

### Icône du splash Android 12+

Android 12+ pose l'icône de lancement au centre de son splash système. Deux choix, à trancher une fois par projet :

| Choix | Rendu | Quand |
|---|---|---|
| **Garder l'icône** (défaut) | Icône sur le fond, puis le logo JS prend la place | Comportement attendu de la plateforme ; l'icône doit être la vraie avant la première release |
| **La masquer** | Fond uni, comme sur iOS, puis le logo JS | Quand l'icône et le logo JS jurent l'un après l'autre |

Pour la masquer, une icône transparente dans `values-v31/styles.xml` :

```xml
<item name="android:windowSplashScreenAnimatedIcon">@drawable/splash_icon_transparent</item>
```

```xml
<!-- drawable/splash_icon_transparent.xml -->
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <solid android:color="@android:color/transparent" />
</shape>
```

### Barres système

Le splash ne montre aucune barre : le fond court sous la barre d'état et sous la barre de navigation. Ça tient à trois réglages :

- Edge-to-edge actif (`edgeToEdgeEnabled=true` dans `gradle.properties`, défaut des templates récents)
- `android:enforceNavigationBarContrast` à `false` dans `BaseAppTheme` : pas de voile système derrière les boutons
- Le splash **ne pose aucun scrim** : il n'utilise pas le layout d'écran qui en ajoute un (ou le désactive explicitement, cf. [`platform.md`](./platform.md))

Le style de la barre d'état est celui de la stack racine qui porte le splash (`themeScreen.statusBar`, cf. [`platform.md`](./platform.md#barres-système)) : rien à changer pour le splash.

Toute modif native (storyboard, color set, ressources Android) demande un **rebuild complet**.

---

## Splash JS

```
features/init/
├── constants/Splash.ts           # durée, configs entering
├── components/SplashLogo.tsx
├── hooks/useSplashVisibility.ts
├── hooks/useSplashVisibility.test.ts
├── screens/splash-screen.tsx
└── index.ts
```

```ts
// constants/Splash.ts
export const SPLASH_DURATION_MS = 1000;

export const SPLASH_ENTERING = {
  BADGE: ZoomIn.springify().damping(13).stiffness(220),
  WORDMARK: FadeInLeft.delay(180).duration(420).easing(Easing.out(Easing.cubic)),
};
```

```ts
// hooks/useSplashVisibility.ts
export const useSplashVisibility = () => {
  const [isSplashVisible, setIsSplashVisible] = useState(true);

  useEffect(() => {
    const timeout = setTimeout(() => {
      setIsSplashVisible(false);
    }, SPLASH_DURATION_MS);

    return () => {
      clearTimeout(timeout);
    };
  }, []);

  return { isSplashVisible };
};
```

```tsx
// screens/splash-screen.tsx
const SplashScreen = memo(() => {
  return (
    <View style={styles.screen}>
      <SplashLogo />
    </View>
  );
});

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    backgroundColor: theme.colors.background,
  },
});
```

`useSplashVisibility` s'exporte par l'`index.ts` de la feature : c'est la stack racine qui le lit. Avec un mode sombre, le fond du screen vient de `useTheme().colors.background` (cf. [`theming.md`](./theming.md)).

Le logo est un composant de `features/init/components/`, chaque morceau dans un `Animated.View` avec son `entering`. Il porte un `accessibilityLabel` (nom de l'app) et `accessible` sur le conteneur, pour être lu d'un bloc.

### Route

```tsx
// navigators/AppNavigator.tsx
const AppNavigator = memo(() => {
  const { isSplashVisible } = useSplashVisibility();

  return (
    <Stack.Navigator
      // A link opened during the splash targets a screen not declared yet: React Navigation
      // keeps it and opens it once the screens below replace the splash.
      UNSTABLE_routeNamesChangeBehavior="lastUnhandled"
      screenOptions={…}
    >
      {isSplashVisible ? (
        <Stack.Screen name={SCREEN_NAME.SPLASH} component={SplashScreen} />
      ) : (
        <>
          <Stack.Screen
            name={STACK_NAME.TAB_NAVIGATOR}
            component={TabNavigator}
            options={fadeOptions}
          />
          {/* modals, other root screens */}
        </>
      )}
    </Stack.Navigator>
  );
});

const fadeOptions = { animation: 'fade' } as const;
```

- Quand le splash disparaît, la stack ouvre son **premier écran déclaré** — ou le lien gardé, s'il y en a un. Pas de `initialRouteName`, pas de `reset`
- Le `fade` sur la stack d'arrivée fait fondre le splash dans le premier écran au lieu d'un push latéral
- Le jour où le premier écran dépend d'une session, le même booléen choisit les groupes d'écrans (connecté / invité) : c'est le pattern d'authentification de React Navigation

### Quand partir

Le splash part quand **deux conditions** sont remplies : le minimum d'affichage est écoulé, et ce dont dépend le premier écran est prêt.

- **Minimum d'affichage** :
  - l'animation finit avant la durée minimale (cas courant : le logo apparaît puis reste) → **un timer** de la durée minimale
  - l'animation définit la fin (elle doit se voir jusqu'à sa dernière frame) → **le callback de fin** de la dernière animation, via `scheduleOnRN` (cf. [`animations.md`](./animations.md)), jamais un timer parallèle calé à la main
- **Ce dont dépend le premier écran** (s'il y en a) : `Promise.all` avec le minimum d'affichage, dans `useSplashVisibility`
  - session / onboarding : lecture synchrone MMKV pour choisir les écrans déclarés ensuite (cf. [`storage.md`](./storage.md))
  - mise à jour forcée : la même promesse que `initRemoteConfig()`, bornée par son timeout (cf. [`environment.md`](./environment.md#remote-config))

**Reduced motion** : reanimated saute les animations et pose leur état final. Rien à faire si cet état est un écran de repos lisible (le logo affiché). S'il ne l'est pas (logo qui disparaît, explosion…), le hook lit `useReducedMotion()`, affiche une frame statique et part sur un timer.

### Lancement par un lien ou une notification

Le splash s'affiche aussi quand l'app est ouverte à froid par un lien profond. Rien dans le splash ne traite le lien : c'est React Navigation, grâce à `lastUnhandled` sur la stack racine.

- Le `linking` garde son `getInitialURL` par défaut : le container lit l'URL de lancement et en déduit un état
- Cet état vise des écrans **pas encore déclarés** (seul le splash l'est) : avec `lastUnhandled`, la stack le garde au lieu de le jeter
- Un lien reçu **pendant** le splash produit une action `NAVIGATE` vers un écran absent : gardée de la même façon
- Quand les écrans remplacent le splash, la stack ouvre l'état gardé ; sans lien, son premier écran
- Un lien vers un modal garde les onglets dessous grâce à l'`initialRouteName` de la config `linking` (cf. [`navigation.md`](./navigation.md#deep-links))

```ts
// navigators/linking.ts
export const linking: LinkingOptions<AppNavigatorParamList> = {
  prefixes: [`${URL_SCHEME[ENV.name]}://`],
  config: { initialRouteName: STACK_NAME.TAB_NAVIGATOR, screens: {} },
};
```

À ne pas refaire à la main : lire l'URL de lancement dans le splash puis `reset` vers un état calculé (`getStateFromPath`) duplique ce que fait le container et perd les liens reçus pendant le splash ; la rouvrir par `Linking.openURL` après le splash fait faire un aller-retour par l'OS pour la même perte.

`UNSTABLE_` : l'option est celle que documente React Navigation 7 pour les liens et le rendu conditionnel, mais son nom peut changer à une version majeure — un renommage d'une ligne.

Une notification qui ouvre l'app porte son lien dans ses `data` (`url`) : elle passe par le même chemin en surchargeant `getInitialURL` (URL de lancement, sinon `url` de la notification initiale) et `subscribe` (liens + notifications ouvertes app lancée), comme le montre la section « Third-party integrations » de la page « Configuring links » de React Navigation.

### Test

Le hook se teste avec des timers simulés (cf. [`testing.md`](./testing.md#hooks--renderhook)) : le splash reste visible avant la durée, disparaît ensuite.

```ts
describe('useSplashVisibility', () => {
  beforeEach(() => {
    jest.useFakeTimers();
  });

  afterEach(() => {
    jest.useRealTimers();
  });

  it('shows the splash until its duration has elapsed', async () => {
    const { result } = await renderHook(() => useSplashVisibility());

    await act(() => {
      jest.advanceTimersByTime(SPLASH_DURATION_MS - 1);
    });

    expect(result.current.isSplashVisible).toBe(true);
  });

  it('hides the splash once its duration has elapsed', async () => {
    const { result } = await renderHook(() => useSplashVisibility());

    await act(() => {
      jest.advanceTimersByTime(SPLASH_DURATION_MS);
    });

    expect(result.current.isSplashVisible).toBe(false);
  });
});
```

Avec une attente en promesse (session, mise à jour forcée), avancer les timers dans un `act` asynchrone (`await act(async () => { jest.advanceTimersByTime(…) })`) pour que le `Promise.all` se résolve avant l'assertion.

Le lien gardé pendant le splash est le comportement de React Navigation : pas de test unitaire, une vérification sur appareil (cf. [`navigation.md`](./navigation.md#deep-links), « Tester »).
