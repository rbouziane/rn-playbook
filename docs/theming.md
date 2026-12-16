# Theming & design tokens

Tokens centralisés (couleurs, spacing, typographie) consommés par tous les composants. **Aucune valeur en dur dans le code** : tout passe par les tokens.

---

## Localisation

Le theme vit dans **`shared/theme/`** et expose un objet `theme` unique.

```
shared/theme/
├── index.ts          # Export agrégé : { colors, spacing, radius, typography, style }
├── colors.ts         # Palette
├── spacing.ts        # Échelle d'espacement + radius
├── typography.ts     # Styles de texte
└── style.ts          # Styles transverses (shadows, presets…)
```

```ts
// shared/theme/index.ts
import { colors } from './colors';
import { spacing, radius } from './spacing';
import { typography } from './typography';
import { style } from './style';

export const theme = { colors, spacing, radius, typography, style } as const;
// Rien n'est réexporté directement — toujours via `theme.xxx`
```

---

## Règles d'usage

- **Toujours via `theme.xxx`**, jamais de valeur en dur (`#FFF`, `16`, `'700'`)
- Importer `theme` depuis `~shared/theme` — **ne pas importer les tokens directement** (`colors`, `spacing`, `typography`…)
- Si un token manque, **l'ajouter au theme**, pas faire d'exception locale
- Les noms de tokens sont **sémantiques**, pas descriptifs : `colors.primary` plutôt que `colors.purple`

---

## Dark mode & couleurs dynamiques

Si l'app supporte plusieurs thèmes (light/dark), certaines couleurs varient selon le thème (`textPrimary`, `surface`, `border`…), d'autres sont identiques (`primary`, `textOnPrimary`).

### Deux sources de couleurs — règle stricte

| Situation                                                    | Source          | Syntaxe                              |
| ------------------------------------------------------------ | --------------- | ------------------------------------ |
| Composant **avec** hook de thème                             | Hook dynamique  | `const { colors } = useTheme()`      |
| Composant **sans** hook de thème (couleurs toutes statiques) | Import statique | `theme.colors.xxx` dans `StyleSheet` |

`useTheme()` est un hook du module theme (`~shared/theme`), sans context : cf. [Source du thème](#source-du-thème--appearance-pas-de-context).

**Ne jamais mélanger les deux dans le même fichier.** Si un composant a déjà le hook de thème, toutes ses couleurs viennent du hook.

```ts
// ✅
const MyCard = memo(() => {
  const { colors } = useTheme();

  return (
    <View
      style={[
        styles.card,
        { backgroundColor: colors.surface, borderColor: colors.border },
      ]}
    >
      <Text style={[styles.title, { color: colors.textPrimary }]}>Titre</Text>
    </View>
  );
});

const styles = StyleSheet.create({
  card: { borderRadius: theme.radius.lg, borderWidth: 1 },
  title: { ...theme.typography.body },
});

// ❌ import direct + hook de thème dans le même fichier
import { colors } from '~shared/theme';
const { colors } = useTheme(); // conflit de nom
```

Pour savoir si une couleur est statique : vérifier dans `colors.ts` si la valeur est identique dans tous les thèmes.

### Source du thème : `Appearance`, pas de context

Le thème actif est celui de l'OS, lu via `Appearance.getColorScheme()`. Forcer clair ou sombre passe par `Appearance.setColorScheme()` : le changement atteint aussi les vues **natives** (tab bar, header, clavier, alertes). Un `ThemeContext` maison ne changerait que le JS — la tab bar native resterait dans l'autre thème. Aucun état React à partager : `useTheme()` est un hook simple, sans Provider.

Pas de `useColorScheme()` : `Appearance.setColorScheme()` met à jour `getColorScheme()` tout de suite, mais `useColorScheme()` ne re-rend qu'à l'événement natif `appearanceChanged`. Sur Android, cet événement suit un changement de configuration `uiMode` : le JS se repeint en retard, et un `Switch` contrôlé branché sur le thème revient en arrière puis rebascule. `useTheme()` s'abonne donc via `subscribeToColorScheme`, qui notifie dès `setColorScheme()` **et** relaie l'événement natif (changement de thème système).

```
shared/theme/
├── constants/ColorScheme.ts        # enum COLOR_SCHEME { LIGHT = 'light', DARK = 'dark' }
├── hooks/useTheme.ts
├── hooks/useColorSchemeRestore.ts
└── utils/colorScheme.ts            # setColorScheme, restoreColorScheme, subscribeToColorScheme
```

```ts
// shared/theme/hooks/useTheme.ts
export const useTheme = () => {
  const colorScheme =
    useSyncExternalStore(subscribeToColorScheme, Appearance.getColorScheme) ===
    COLOR_SCHEME.DARK
      ? COLOR_SCHEME.DARK
      : COLOR_SCHEME.LIGHT;

  return {
    colorScheme,
    colors: themeColors[colorScheme],
    style: themeStyle[colorScheme],
  };
};
```

En plus de `theme`, `~shared/theme` exporte `useTheme`, `useColorSchemeRestore`, `setColorScheme`, `COLOR_SCHEME` et le type `ThemeColors`. Les palettes (`themeColors`, `themeStyle`) restent internes au module.

### Palettes

```ts
// shared/theme/colors.ts
export const colors = {
  primary: '#FFAA00',
  textOnPrimary: '#182126',
  // … identiques dans les deux thèmes
} as const;

const lightColors = {
  background: '#FBFAF8',
  textPrimary: '#182126',
  // …
};

const darkColors: Record<keyof typeof lightColors, string> = {
  background: '#0E1417',
  textPrimary: '#F2F0EB',
  // …
};

export const themeColors = {
  [COLOR_SCHEME.LIGHT]: { ...colors, ...lightColors },
  [COLOR_SCHEME.DARK]: { ...colors, ...darkColors },
};

export type ThemeColors = (typeof themeColors)[COLOR_SCHEME];
```

- `theme.colors` ne contient **que** les couleurs fixes : lire une couleur variable via `theme.colors` ne compile pas
- `useTheme().colors` contient fixes **et** variables : un fichier qui a le hook prend toutes ses couleurs au même endroit
- `darkColors` est typé sur les clés de `lightColors` : un token oublié dans une palette ne compile pas
- Un preset de `style.ts` qui porte des couleurs (ombre, verre) devient une fonction `createStyle(colors)` évaluée une fois par palette, lue via `useTheme().style` et retirée de `theme`

### Choix de l'utilisateur, persisté

- **Premier lancement** (rien d'enregistré) : l'app suit le thème du système, et continue de le suivre
- **Choix fait** : `setColorScheme()` l'applique via `Appearance` et l'enregistre dans MMKV
- **Lancements suivants** : le choix est réappliqué **avant le premier rendu**. MMKV chiffré n'est lisible qu'après la réponse du Keychain (cf. [`storage.md`](./storage.md#usage-côté-composant)) : `App` ne rend rien d'ici là, et le fond de lancement natif reste affiché — pas de flash de l'autre thème

```ts
// shared/theme/utils/colorScheme.ts
const listeners = new Set<() => void>();

const isColorScheme = (value: string | undefined): value is COLOR_SCHEME =>
  Object.values(COLOR_SCHEME).some(colorScheme => colorScheme === value);

// Appearance.setColorScheme() updates getColorScheme() synchronously but only notifies on the native event,
// which Android sends after a uiMode configuration change: the JS theme would repaint late.
const applyColorScheme = (colorScheme: COLOR_SCHEME) => {
  Appearance.setColorScheme(colorScheme);
  listeners.forEach(listener => listener());
  NativeAppTheme?.setMode(colorScheme);
};

export const subscribeToColorScheme = (listener: () => void) => {
  listeners.add(listener);
  const subscription = Appearance.addChangeListener(listener);

  return () => {
    listeners.delete(listener);
    subscription.remove();
  };
};

export const setColorScheme = (colorScheme: COLOR_SCHEME) => {
  applyColorScheme(colorScheme);
  getMMKV().set(STORAGE_KEY.COLOR_SCHEME, colorScheme);
};

export const restoreColorScheme = () => {
  const colorScheme = getMMKV().getString(STORAGE_KEY.COLOR_SCHEME);

  if (isColorScheme(colorScheme)) {
    // Also replays a choice stored before the native side knew about it.
    applyColorScheme(colorScheme);
  }
};
```

```ts
// shared/theme/hooks/useColorSchemeRestore.ts
export const useColorSchemeRestore = () => {
  const [isColorSchemeRestored, setIsColorSchemeRestored] = useState(false);

  useEffect(() => {
    isMMKVSecureReadyPromise.then(() => {
      restoreColorScheme();
      setIsColorSchemeRestored(true);
    });
  }, []);

  return { isColorSchemeRestored };
};
```

```tsx
// App.tsx — après tous les hooks
if (!isColorSchemeRestored) {
  return null;
}
```

`Appearance.setColorScheme()` met à jour `getColorScheme()` de façon synchrone : le premier rendu est déjà dans le bon thème. Reste le fond de lancement natif, dessiné **avant** le JS : il suit le thème du système, donc un choix différent se voit en flash au passage fond natif → splash JS.

### Miroir natif du choix (Android)

Android sait appliquer le choix dès la première image, à condition de le lui confier côté natif. Un TurboModule `AppTheme` (spec dans `shared/native/NativeAppTheme.ts`, `codegenConfig` dans `package.json`) reçoit le mode à chaque `setColorScheme()` **et** au `restoreColorScheme()` du démarrage (rattrape un choix enregistré avant l'arrivée du module) :

- **Android 12+** : `UiModeManager.setApplicationNightMode()` — persisté par le système, qui l'applique aussi au splash système
- **Avant 12** : SharedPreferences + `AppCompatDelegate.setDefaultNightMode()`, rejoué dans `MainApplication.onCreate()` avant la création de l'activité

L'activité démarre alors dans le bon mode : `values-night` (fond de lancement, booléen des boutons de navigation) est résolu correctement dès la première image.

```ts
// shared/native/NativeAppTheme.ts
// eslint-disable-next-line @typescript-eslint/consistent-type-definitions -- codegen only parses interfaces
export interface Spec extends TurboModule {
  // 'light' | 'dark'
  setMode(mode: string): void;
}

// Android only: lets the native launch window follow the in-app theme.
export default TurboModuleRegistry.get<Spec>('AppTheme');
```

```kotlin
// android/.../theme/AppTheme.kt
object AppTheme {
  private const val PREFS = "app_theme"
  private const val KEY_MODE = "mode"

  fun apply(context: Context, mode: String) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
      // Persisted by the system, which also uses it for the launch splash.
      context
          .getSystemService(UiModeManager::class.java)
          .setApplicationNightMode(
              when (mode) {
                "light" -> UiModeManager.MODE_NIGHT_NO
                "dark" -> UiModeManager.MODE_NIGHT_YES
                else -> UiModeManager.MODE_NIGHT_AUTO
              })
      return
    }
    context.getSharedPreferences(PREFS, Context.MODE_PRIVATE).edit().putString(KEY_MODE, mode).apply()
    applyCompat(mode)
  }

  // Pre-Android 12 nothing persists the mode: replay it before the activity starts.
  fun restore(context: Context) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
      return
    }
    context.getSharedPreferences(PREFS, Context.MODE_PRIVATE).getString(KEY_MODE, null)?.let {
      applyCompat(it)
    }
  }

  private fun applyCompat(mode: String) {
    AppCompatDelegate.setDefaultNightMode(
        when (mode) {
          "light" -> AppCompatDelegate.MODE_NIGHT_NO
          "dark" -> AppCompatDelegate.MODE_NIGHT_YES
          else -> AppCompatDelegate.MODE_NIGHT_FOLLOW_SYSTEM
        })
  }
}
```

Le module (`AppThemeModule` qui étend `NativeAppThemeSpec` et délègue à `AppTheme.apply`) s'enregistre via un `BaseReactPackage` ajouté à la `PackageList` de `MainApplication`, qui appelle aussi `AppTheme.restore(this)` avant `loadReactNative(this)`. Ajouter un `codegenConfig` demande un `pod install` (le codegen iOS tourne aussi, sans implémentation iOS) et un rebuild complet.

**iOS : pas d'équivalent.** L'écran de lancement est affiché par le système avant tout code de l'app et ne suit que le thème du système (`overrideUserInterfaceStyle` n'y change rien). Un choix différent du système garde un bref flash au lancement — accepté tant qu'il n'y a pas de retour utilisateur. La seule parade serait un splash de couleur fixe, indépendante du thème, suivi d'un fondu vers l'app.

### Ce qui suit le thème hors des composants

| Élément | Comment | Détail |
| --- | --- | --- |
| Header, tab bar, fond des écrans | Thème React Navigation construit depuis `useTheme()` (`DarkTheme` ou `DefaultTheme` + tokens) ; `themeScreen` ne porte **aucune** couleur | ci-dessous |
| Barre d'état | `statusBarStyle` déduit de `colorScheme`, dans les `screenOptions` de **chaque** stack — jamais le composant `StatusBar` | [`platform.md`](./platform.md#barres-système) |
| Boutons de navigation Android | `values-night` au lancement + `onConfigurationChanged` ensuite | [`platform.md`](./platform.md#barre-de-navigation-android-3-boutons) |
| Fond de lancement | Variante dark de la color set iOS et de `values-night/colors.xml` ; Android : miroir natif du choix (ci-dessus) | [`splash.md`](./splash.md) |
| Ripple Android | Encre choisie selon le **fond pressé**, pas selon le thème | [`components.md`](./components.md) |

```ts
// navigators/hooks/useNavigationTheme.ts
export const useNavigationTheme = () => {
  const { colorScheme, colors } = useTheme();

  return useMemo(() => {
    const base = colorScheme === COLOR_SCHEME.DARK ? DarkTheme : DefaultTheme;

    return {
      ...base,
      colors: {
        ...base.colors,
        primary: colors.textPrimary,
        background: colors.background,
        card: colors.background,
        text: colors.textPrimary,
        border: colors.border,
      },
    } satisfies Theme;
  }, [colorScheme, colors]);
};
```

Le header natif lit `card` (fond), `primary` (teinte iOS) et `text` ; la tab bar native lit `card` et `text` ; le contenu des écrans lit `background`. Une couleur posée en dur dans `themeScreen` les figerait dans un seul thème.

---

## Spacing

Échelle multiplicateur basée sur **4** (multiples de 4 uniquement). Permet une grille cohérente sur toute l'app.

```ts
// shared/theme/spacing.ts
export const spacing = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
  xl: 32,
  xxl: 48,
} as const;

export const radius = {
  sm: 4,
  md: 8,
  lg: 16,
  pill: 999,
} as const;
```

---

## Typography

Styles de texte **complets** (taille, poids, line-height, letter-spacing) regroupés par rôle sémantique. Le composant `Text` consomme un style entier, jamais des valeurs séparées.

```ts
// shared/theme/typography.ts
import { TextStyle } from 'react-native';

export const typography: Record<string, TextStyle> = {
  h1: { fontSize: 32, fontWeight: '700', lineHeight: 42 },
  h2: { fontSize: 22, fontWeight: '600', lineHeight: 30 },
  body: { fontSize: 16, fontWeight: '400', lineHeight: 26 },
  caption: { fontSize: 13, fontWeight: '400', lineHeight: 20 },
  label: {
    fontSize: 12,
    fontWeight: '600',
    lineHeight: 16,
    letterSpacing: 0.5,
  },
};
```

```ts
// ✅ Style entier
<Text style={theme.typography.h1}>Titre</Text>

// ❌ Valeurs éclatées
<Text style={{ fontSize: 32, fontWeight: '700' }}>Titre</Text>
```

`fontWeight` ne vaut que pour la police système. Dès qu'une **font custom** est posée, la graisse est portée par la famille — une par graisse, jamais les deux propriétés ensemble (cf. [`assets.md`](./assets.md#fonts)) :

```ts
h1: { fontSize: 32, fontFamily: fonts.bold, lineHeight: 42 },
```

---

## Colors

Tokens **sémantiques**, pas descriptifs. Permet de changer la palette sans casser le code.

```ts
// ✅
export const colors = {
  background: '#FFFFFF',
  surface: '#F5F5F7',
  primary: '#7B50B8',
  textPrimary: '#1A1A1A',
  textSecondary: '#6B6B6B',
  border: '#E5E5E5',
  error: '#D93025',
} as const;

// ❌
export const colors = {
  white: '#FFFFFF',
  lightGray: '#F5F5F7',
  purple: '#7B50B8',
};
```

Si plusieurs nuances d'une même couleur sont nécessaires, suffixer numériquement (`gray100`, `gray200`, `gray500`).

---

## Ombres

Les ombres vivent dans `shared/theme/style.ts` (presets `glass`, `card`…) et s'écrivent avec **`boxShadow`**, jamais `elevation` ni `shadowColor`/`shadowOffset`/`shadowOpacity`/`shadowRadius` :

- `elevation` dessine l'ombre **sous** la vue : sur un fond semi-transparent (verre, `rgba`), elle transparaît à travers et forme un anneau gris polygonal sur Android
- `boxShadow` (New Architecture, iOS et Android) ne dessine une ombre externe qu'**à l'extérieur** de la boîte, accepte plusieurs couches et l'`inset` : une ombre CSS de maquette se reprend telle quelle

```ts
// shared/theme/style.ts — avec un mode sombre, dans createStyle(colors) (cf. Palettes)
// boxShadow draws outset shadows outside the border box only: elevation would show through translucent fills on Android.
glass: {
  backgroundColor: colors.glass,
  borderWidth: size.hairline,
  borderColor: colors.glassBorder,
  boxShadow: [
    { offsetX: 0, offsetY: 1, color: colors.glassBorder, inset: true },
    { offsetX: 0, offsetY: 2, blurRadius: 10, color: colors.glassShadow },
    { offsetX: 0, offsetY: 0, spreadDistance: 0.5, color: colors.glassOutline },
  ],
},
```

Couleurs des couches = tokens de `colors.ts`, comme toute couleur.
