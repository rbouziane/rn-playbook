# Splash screen

Écran de lancement natif, splash JS, passage vers la première vraie stack.

## Règles en bref

- **Deux temps** : l'écran de lancement natif montre **la couleur de fond, rien d'autre** ; le splash JS (`features/init`) pose le logo, l'anime, puis part
- **Une seule couleur partout** : storyboard iOS, root view iOS, `windowBackground` Android, splash Android 12+ et fond du splash JS = `theme.colors.background` (et sa variante dark). Aucun saut visuel d'une étape à l'autre
- **Thème choisi dans l'app** : Android l'applique dès le fond de lancement grâce au miroir natif ; iOS montre toujours le thème du système au lancement (cf. [`theming.md`](./theming.md#miroir-natif-du-choix-android))
- **Pas de logo dans le natif** : un logo typographique ne se dessine pas fiablement dans un storyboard (fonts custom) ni dans un drawable, et un logo natif décalé d'un pixel de celui du JS se voit. Le logo vit dans le splash JS
- **Pas de paquet de splash** (`react-native-bootsplash`…) : quand les fonds coïncident, la bascule natif → JS est déjà invisible
- **Aucune barre visible** : le fond passe sous la barre d'état et sous la barre de navigation Android, sans bande derrière les boutons
- Le splash est une **route** : `initialRouteName` de la stack racine, il part par un `CommonActions.reset` — on ne revient jamais dessus au back
- **Le splash s'affiche à chaque lancement à froid**, lien profond ou notification compris : c'est lui qui lit l'intention de lancement et ouvre l'écran visé en partant
- **Durée fixe et courte** (~1 s) ; il n'attend que ce qui conditionne le premier écran (session, intention de lancement, mise à jour forcée), jamais un fetch de contenu
- Animation : layout animations `entering` de reanimated, configs dans `features/init/constants/`
- Logique (attente, choix de la destination) dans `useSplashScreenLogic`, jamais dans le screen ; le hook est testé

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
<style name="BaseAppTheme" parent="Theme.AppCompat.DayNight.NoActionBar">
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
├── hooks/useSplashScreenLogic.ts
├── hooks/useSplashScreenLogic.test.ts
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
// hooks/useSplashScreenLogic.ts
export const useSplashScreenLogic = () => {
  const navigation =
    useNavigation<NativeStackNavigationProp<AppNavigatorParamList>>();

  useEffect(() => {
    const timeout = setTimeout(() => {
      navigation.dispatch(
        CommonActions.reset({
          index: 0,
          routes: [{ name: STACK_NAME.TAB_NAVIGATOR }],
        }),
      );
    }, SPLASH_DURATION_MS);

    return () => clearTimeout(timeout);
  }, [navigation]);
};
```

```tsx
// screens/splash-screen.tsx
const SplashScreen = memo(() => {
  useSplashScreenLogic();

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

Le logo est un composant de `features/init/components/`, chaque morceau dans un `Animated.View` avec son `entering`. Il porte un `accessibilityLabel` (nom de l'app) et `accessible` sur le conteneur, pour être lu d'un bloc.

### Route

```tsx
<Stack.Navigator initialRouteName={SCREEN_NAME.SPLASH} screenOptions={…}>
  <Stack.Screen name={SCREEN_NAME.SPLASH} component={SplashScreen} />
  <Stack.Screen
    name={STACK_NAME.TAB_NAVIGATOR}
    component={TabNavigator}
    options={fadeOptions}
  />
</Stack.Navigator>

const fadeOptions = { animation: 'fade' } as const;
```

Le `fade` sur la stack d'arrivée fait fondre le splash dans le premier écran au lieu d'un push latéral.

### Quand partir

Le splash part quand **deux conditions** sont remplies : le minimum d'affichage est écoulé, et ce dont dépend le premier écran est prêt.

- **Minimum d'affichage** :
  - l'animation finit avant la durée minimale (cas courant : le logo apparaît puis reste) → **un timer** de la durée minimale
  - l'animation définit la fin (elle doit se voir jusqu'à sa dernière frame) → **le callback de fin** de la dernière animation, via `scheduleOnRN` (cf. [`animations.md`](./animations.md)), jamais un timer parallèle calé à la main
- **Ce dont dépend le premier écran** (s'il y en a) : `Promise.all` avec le minimum d'affichage
  - session / onboarding : lecture synchrone MMKV pour choisir la stack suivante (cf. [`storage.md`](./storage.md))
  - intention de lancement : cf. section suivante
  - mise à jour forcée : la même promesse que `initRemoteConfig()`, bornée par son timeout (cf. [`environment.md`](./environment.md#remote-config))

**Reduced motion** : reanimated saute les animations et pose leur état final. Rien à faire si cet état est un écran de repos lisible (le logo affiché). S'il ne l'est pas (logo qui disparaît, explosion…), le hook lit `useReducedMotion()`, affiche une frame statique et part sur un timer.

### Lancement par un lien ou une notification

Le splash s'affiche aussi quand l'app est ouverte à froid par un lien profond ou une notification. Le container de navigation démarre donc **toujours** sur le splash, et c'est le splash qui ouvre l'écran visé en partant.

Le `linking` ne lit pas l'URL de lancement — `getInitialURL` renvoie `null` ; `subscribe` (par défaut) continue de traiter les liens reçus app ouverte. Config complète (scheme par environnement, chemins, typage) : [`navigation.md`](./navigation.md#deep-links).

```ts
// navigators/linking.ts
export const linking: LinkingOptions<AppNavigatorParamList> = {
  prefixes: [`${URL_SCHEME[ENV.name]}://`],
  config: { initialRouteName: STACK_NAME.TAB_NAVIGATOR, screens: {} },
  // The splash opens the launch URL itself, so a cold start always shows it.
  getInitialURL: () => null,
};
```

Le splash résout l'état de départ depuis l'URL de lancement, avec la même config que le `linking` :

```ts
// features/init/services/launchState.ts
const toPath = (url: string) => {
  const prefix = linking.prefixes.find(candidate => url.startsWith(candidate));

  return prefix === undefined ? null : url.slice(prefix.length);
};

export const resolveLaunchState = async () => {
  const url = await Linking.getInitialURL();
  const path = typeof url === 'string' ? toPath(url) : null;
  const state =
    path === null ? undefined : getStateFromPath(path, linking.config);

  return state ?? { index: 0, routes: [{ name: STACK_NAME.TAB_NAVIGATOR }] };
};
```

```ts
// hooks/useSplashScreenLogic.ts
const wait = (ms: number) =>
  new Promise<void>(resolve => setTimeout(resolve, ms));

useEffect(() => {
  let isActive = true;

  Promise.all([resolveLaunchState(), wait(SPLASH_DURATION_MS)]).then(
    ([state]) => {
      if (isActive) {
        navigation.dispatch(CommonActions.reset(state));
      }
    },
  );

  return () => {
    isActive = false;
  };
}, [navigation]);
```

Une notification qui ouvre l'app porte son lien dans ses `data` (`url`) : `resolveLaunchState` lit aussi la notification initiale (`getInitialNotification`) et la traite comme une URL. Un seul chemin pour les deux sources, testé comme le reste du hook.

### Test

Le hook se teste avec des timers simulés et `useNavigation` mocké (cf. [`testing.md`](./testing.md#hooks--renderhook)) : il ne part pas avant la durée, part vers la bonne destination ensuite, et ne part plus une fois démonté.

```ts
const mockDispatch = jest.fn();

jest.mock('@react-navigation/native', () => ({
  ...jest.requireActual('@react-navigation/native'),
  useNavigation: () => ({ dispatch: mockDispatch }),
}));

describe('useSplashScreenLogic', () => {
  beforeEach(() => {
    jest.useFakeTimers();
    mockDispatch.mockClear();
  });

  afterEach(() => {
    jest.useRealTimers();
  });

  it('stays on the splash until its duration has elapsed', async () => {
    await renderHook(() => useSplashScreenLogic());

    await act(() => {
      jest.advanceTimersByTime(SPLASH_DURATION_MS - 1);
    });

    expect(mockDispatch).not.toHaveBeenCalled();
  });

  it('resets the stack to the tab navigator once its duration has elapsed', async () => {
    await renderHook(() => useSplashScreenLogic());

    await act(() => {
      jest.advanceTimersByTime(SPLASH_DURATION_MS);
    });

    expect(mockDispatch).toHaveBeenCalledWith(
      CommonActions.reset({
        index: 0,
        routes: [{ name: STACK_NAME.TAB_NAVIGATOR }],
      }),
    );
  });

  it('does not leave once unmounted', async () => {
    const { unmount } = await renderHook(() => useSplashScreenLogic());

    await act(() => {
      unmount();
    });
    await act(() => {
      jest.advanceTimersByTime(SPLASH_DURATION_MS);
    });

    expect(mockDispatch).not.toHaveBeenCalled();
  });
});
```

Avec une intention de lancement, l'attente du minimum se fait dans une promesse : avancer les timers dans un `act` asynchrone (`await act(async () => { jest.advanceTimersByTime(…) })`) pour que le `Promise.all` se résolve avant l'assertion.

`resolveLaunchState` se teste à part, `Linking.getInitialURL` mocké, avec une config `linking` **de test** : les chemins réels sont un contrat public qui démarre vide (cf. [`navigation.md`](./navigation.md#deep-links)), le test vérifie le mécanisme sans en dépendre. Cas : pas d'URL → stack par défaut ; chemin d'onglet → état imbriqué ; écran modal → onglets en dessous ; chemin inconnu → stack par défaut ; scheme d'un autre environnement → stack par défaut.

```ts
jest.mock('~navigators/linking', () => {
  const screen = jest.requireActual('~navigators/constants/Screen');

  return {
    linking: {
      prefixes: ['monprojet-dev://'],
      config: {
        initialRouteName: screen.STACK_NAME.TAB_NAVIGATOR,
        screens: { [screen.SCREEN_NAME.SCAN]: 'scan' },
      },
    },
  };
});

const launchWith = (url: string | null) => {
  jest.spyOn(Linking, 'getInitialURL').mockResolvedValue(url);
};
```
