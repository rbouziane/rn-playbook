# Composants & code style

Règles d'écriture des composants React Native et style général du code. Skeletons de chargement : [`skeletons.md`](./skeletons.md).

## Règles en bref

- Toujours `memo()`, jamais de comparateur custom
- Props : jamais déstructurées (`props.xxx`), jamais de valeur par défaut, ordre données → état → callbacks
- `StyleSheet.create()` en bas du fichier ; inline uniquement pour les valeurs dynamiques (`[styles.foo, { dynamique }]`)
- Un fichier = un composant public ; sous-composants privés au-dessus, principal en bas juste avant `export default`
- Fonctions avant le `return` ; `useCallback` si prop d'un enfant `memo()`, dépendance de hook, ou passée à une liste
- Logique hors JSX (variables avant le `return`), pas de ternaires imbriqués
- Rendu conditionnel : booléen strict à gauche du `&&` (`count > 0 &&`, jamais `count &&`)
- Accolades obligatoires, early return, pas d'`else` après `return`
- Le code respire : lignes vides entre blocs, mais pas dans le bloc imports ni dans le JSX
- Tout élément pressable passe par le `Pressable` partagé (`~shared/ui/components/Pressable`) — jamais celui de `react-native`, jamais de style `({ pressed })` ni d'`android_ripple`
- Skeletons : cf. [`skeletons.md`](./skeletons.md)

Le détail et les exemples ci-dessous.

---

## Composants

### Règles obligatoires

- Toujours `memo()`, y compris pour les composants feuilles
- **Pas de comparateur custom dans `memo()`** — si les props ne sont pas stables, c'est au parent de les stabiliser (`useMemo`, `useCallback`)
- Props typées via un `type Props = { ... }` local
- **Jamais déstructurer les props** — toujours `props.xxx` pour la traçabilité
- **Pas de valeurs par défaut sur les props** — props optionnelles avec `?` uniquement
- `StyleSheet.create()` en bas du fichier — **jamais de styles inline statiques**
- Valeurs de thème uniquement via `theme.xxx` (import `{ theme }` depuis `~shared/theme`, cf. [`theming.md`](./theming.md))
- `export default` à la **toute fin** du fichier

### Styles inline pour valeurs dynamiques

La règle "pas de styles inline" cible les **objets de style entiers en dur**. Quand une valeur dépend d'une prop ou du state (couleur tirée de la palette, taille calculée, position…), il est attendu de la passer inline **sur un composant natif RN** (`<View>`, `<Text>`, `<Pressable>`, `<ScrollView>`…) ou sur un composant qui accepte `style: StyleProp<...>`.

Le pattern canonique est l'array `[styles.foo, { propDynamique }]` : la base statique reste dans `StyleSheet`, seule la valeur variable est inline.

```tsx
// ✅ Dynamique sur composant natif : autorisé
<View style={[styles.card, { backgroundColor: color.light }]} />
<Text style={[styles.title, { color: themedColor }]}>{props.label}</Text>

// ❌ Style entier en dur inline
<View style={{ padding: 16, borderRadius: 8, backgroundColor: '#FFF' }} />
```

Pour un composant **custom** (non-natif), n'expose un prop `style` que si nécessaire. Préférer typer un prop sémantique (`tone`, `variant`, `color`) plutôt que laisser passer un style brut.

### Ordre des props

Dans le `type Props` **et** dans l'utilisation du composant, les props sont ordonnées :

1. **Données** (id, index, label, items…)
2. **État** (isLoading, isDisabled, isVisible…)
3. **Callbacks** (onPress, onChange, onSubmit…) — **toujours en dernier**

```ts
// ✅ Définition
type Props = {
  index: number;
  label: string;
  isDisabled?: boolean;
  onPress: () => void;
};
```

```tsx
// ✅ Utilisation
<ExampleComponent
  index={1}
  label="Valider"
  isDisabled={false}
  onPress={handlePress}
/>
```

### Children

Typer explicitement avec `ReactNode` :

```ts
type Props = {
  title: string;
  children: ReactNode;
};
```

### Un fichier = un composant (et ses sous-composants privés)

Règle générale : **un fichier exporte un seul composant public**. Le `export default` à la fin du fichier est ce composant.

**Exception autorisée** : des sous-composants `memo()` peuvent vivre dans le même fichier **uniquement** s'ils sont :

1. Utilisés exclusivement par le composant exporté (jamais consommés ailleurs).
2. Suffisamment petits pour ne pas mériter un fichier à part.
3. Au service de la lisibilité du composant principal (ex : décomposer une cellule de liste, isoler un sous-bloc visuel qui se répète localement).

Dès qu'un sous-composant est consommé ailleurs ou grossit (> ~50 lignes, plusieurs hooks, logique propre), il sort dans son propre fichier.

#### Ordre dans le fichier quand il y a des sous-composants

Quand le fichier contient des sous-composants, **le composant principal est en bas, juste avant `export default`**. Les sous-composants sont déclarés au-dessus, dans leur ordre d'utilisation. Raison : on lit le fichier de haut en bas, et le composant principal compose les briques définies au-dessus — on n'a pas besoin de "remonter" pour comprendre une référence.

```tsx
// ✅
type RowProps = { /* … */ };

const Row = memo((props: RowProps) => {
  return <View />;
});

type Props = { /* … */ };

const MyList = memo((props: Props) => {
  return (
    <View>
      <Row {...} />
    </View>
  );
});

const styles = StyleSheet.create({ /* … */ });

export default MyList;
```

```tsx
// ❌ parent en haut, sous-composant en bas
const MyList = memo((props: Props) => {
  return <Row />;
});

const Row = memo(() => <View />);

export default MyList;
```

#### StyleSheets quand il y a des sous-composants

Chaque composant a son propre `StyleSheet`, placé juste après lui.

```tsx
const FAQItem = memo((props: FAQItemProps) => {
  /* … */
});

const itemStyles = StyleSheet.create({
  /* … */
});

const FAQList = memo(() => {
  /* … */
});

const listStyles = StyleSheet.create({
  /* … */
});

export default FAQList;
```

### Pattern type

```ts
type Props = {
  userId: number;
  label: string;
  isDisabled?: boolean;
  onPress: () => void;
};

const ExampleComponent = memo((props: Props) => {
  const handlePress = useCallback(() => {
    props.onPress();
  }, [props.onPress]);

  const formattedLabel = props.label.toUpperCase();

  return (
    <View style={styles.container}>
      <Text>{formattedLabel}</Text>
    </View>
  );
});

const styles = StyleSheet.create({
  container: {
    padding: theme.spacing.md,
    backgroundColor: theme.colors.surface,
  },
});

export default ExampleComponent;
```

### Fonctions dans le composant

- Toujours définies **avant le `return`**
- Wrappées dans `useCallback` **si** la fonction est prop d'un enfant `memo()`, dépendance d'un hook, ou passée à une liste (`renderItem`, `keyExtractor`). Pas de `useCallback` sur les fonctions utilisées uniquement en local. Voir [`docs/performance.md`](./performance.md#usecallback) pour les règles complètes.

```ts
// ✅
const handlePress = useCallback(() => {
  props.onPress(props.userId);
}, [props.onPress, props.userId]);

return <Pressable onPress={handlePress} />;
```

### Conditions dans le JSX : booléens stricts

Un `&&` avec une valeur non-booléenne à gauche **rend la valeur** quand elle est falsy : `{count && <Badge />}` affiche `0`, et une string vide fait crasher RN (« Text strings must be rendered within a <Text> »). La condition d'un rendu conditionnel est toujours un **booléen strict**.

```tsx
// ❌ count vaut 0 → "0" est rendu ; name vaut '' → crash potentiel
{props.count && <Badge count={props.count} />}
{props.name && <Text>{props.name}</Text>}

// ✅ comparaison explicite (de préférence extraite avant le return)
const hasItems = props.count > 0;

{hasItems && <Badge count={props.count} />}
{props.name !== '' && <Text>{props.name}</Text>}
```

Même règle pour les props optionnelles : `props.icon != null && ...`, jamais `props.icon && ...` si le type n'est pas booléen.

### Logique hors JSX

Extraire la logique dans des variables ou des fonctions **avant le `return`**. Le JSX doit rester déclaratif. Éviter les ternaires imbriqués et les calculs inline.

```tsx
// ✅
const isHighlighted = props.isSelected && !props.isDisabled;
const displayLabel = props.label || translate('common.noLabel');

return (
  <View style={isHighlighted ? styles.highlighted : styles.container}>
    <Text>{displayLabel}</Text>
  </View>
);

// ❌
return (
  <View
    style={
      props.isSelected && !props.isDisabled
        ? styles.highlighted
        : styles.container
    }
  >
    <Text>{props.label || translate('common.noLabel')}</Text>
  </View>
);
```

### Anti-patterns

```ts
// ❌ Déstructuration
const ExampleComponent = memo(({ title }: Props) => <Text>{title}</Text>);

// ✅
const ExampleComponent = memo((props: Props) => <Text>{props.title}</Text>);
```

```ts
// ❌ Valeur par défaut
const ExampleComponent = memo((props: Props) => {
  const label = props.label ?? 'Default';
  // ...
});

// ✅ Prop optionnelle, le composant gère l'absence
type Props = {
  label?: string;
};
```

```ts
// ❌ Fonction inline dans le JSX
return <Pressable onPress={() => props.onPress(props.id)} />;

// ✅ useCallback avant le return
const handlePress = useCallback(() => {
  props.onPress(props.id);
}, [props.onPress, props.id]);

return <Pressable onPress={handlePress} />;
```

### Pressable partagé

Un seul composant pressable dans l'app : `shared/ui/components/Pressable`, avec une implémentation par plateforme. Le retour visuel est natif et uniforme — aucun écran ne le réinvente.

| Plateforme | Fichier | Retour au toucher |
|---|---|---|
| iOS | `Pressable.tsx` | Scale 0.96 + fondu 0.7 en worklet, délai de 140 ms (`unstable_pressDelay`) pour qu'un scroll réclame le geste avant que la ligne ne s'allume |
| Android | `Pressable.android.tsx` | `Touchable` de react-native-gesture-handler 3 : le touch est confié à `View.onTouchEvent`, ripple natif sous le doigt, couleur déduite du fond |

Règles :

- **`accessibilityRole` obligatoire**, choisi selon ce que fait l'élément : `button`, `link` (ouvre une URL), `radio` + `isChecked` (choix exclusif), `checkbox` / `switch` + `isChecked` (bascule)
- **Pas de style `({ pressed })`** ni de couleur « pressed » : le retour est porté par le composant. Une `opacity` ou un `transform` posés dans `style` sont écrasés sur iOS par l'animation
- **Pas d'opacité « disabled » maison** : passer `disabled`, le composant atténue
- `isBorderless` pour une icône sans forme propre (ripple sans bord sur Android)
- Sur Android, l'encre du ripple est déduite du `backgroundColor` du `style` : sombre sur un fond clair, claire sur un fond foncé. Un pressable **sans fond propre** posé sur une surface foncée (ligne dans une carte sombre) passe `rippleColor={theme.colors.rippleOnDark}`, sinon son ripple sombre est invisible
- Exception : un fond de modale qui ferme au tap (`backdrop`) et un déclencheur caché gardent le `Pressable` de `react-native` (alias `RNPressable`) — un retour visuel y serait faux (la modale entière rétrécirait)

Le ripple Android est dessiné au-dessus des enfants (`foreground`) et découpé aux coins arrondis par un patch de gesture-handler : sans lui, le ripple de premier plan devient le `foreground` de la View, qui échappe au clip du `borderRadius` et déborde des coins. Le patch est livré dans [`templates/patches/react-native-gesture-handler-ripple-clip.patch`](../templates/patches/react-native-gesture-handler-ripple-clip.patch) (écrit sur la 3.4, s'applique tel quel sur la 3.5.1). À poser à l'installation et à reporter à chaque montée de version de la lib :

```sh
yarn patch react-native-gesture-handler          # affiche un dossier de travail
patch -p1 -d <dossier> < node_modules/rn-playbook/templates/patches/react-native-gesture-handler-ripple-clip.patch
yarn patch-commit -s <dossier>                   # écrit .yarn/patches/… et la résolution dans package.json
yarn install
```

Vérifier que le patch généré ne touche qu'un fichier (`grep -c '^diff --git' .yarn/patches/react-native-gesture-handler-*.patch` → `1`) : un `patch` qui a dû décaler un hunk laisse un `.orig` dans le dossier de travail, et `patch-commit` l'embarque dans le patch. Rebuild Android ensuite : c'est du code natif.

#### Code de référence

Tokens attendus dans `shared/theme/colors.ts` (une valeur par palette si l'app a un mode sombre) :

```ts
// Ripple inks (Android): dark on light surfaces, light on dark ones.
ripple: 'rgba(15, 17, 21, 0.1)',
rippleOnDark: 'rgba(255, 255, 255, 0.12)',
```

```ts
// shared/ui/constants/Animation.ts
import { Easing } from 'react-native-reanimated';

// Quick to acknowledge the touch, slower to settle back at rest.
export const TIMING_CONFIG = {
  PRESS_IN: { duration: 90, easing: Easing.out(Easing.quad) },
  PRESS_OUT: { duration: 220, easing: Easing.out(Easing.quad) },
};

export const SPRING_CONFIG = {
  PRESS_RELEASE: { damping: 14, stiffness: 260, mass: 0.6 },
};
```

```tsx
// shared/ui/components/Pressable.tsx
import { memo, type ReactNode, useCallback, useEffect, useMemo } from 'react';
import {
  type AccessibilityRole,
  type ColorValue,
  type Insets,
  type LayoutChangeEvent,
  Pressable as RNPressable,
  type StyleProp,
  type ViewStyle,
} from 'react-native';
import Animated, {
  useAnimatedStyle,
  useSharedValue,
  withSpring,
  withTiming,
} from 'react-native-reanimated';
import { SPRING_CONFIG, TIMING_CONFIG } from '../constants/Animation';

const AnimatedPressable = Animated.createAnimatedComponent(RNPressable);

const PRESSED_SCALE = 0.96;

// Carries the feedback where the scale is invisible, on a small icon.
const PRESSED_OPACITY = 0.7;

const OPACITY_DISABLED = 0.5;

// Pressable fires onPressIn on touch down but a ScrollView claims the gesture
// only once the finger moves: without this delay every row flashes on scroll.
const PRESS_IN_DELAY_MS = 140;

export type PressableProps = {
  // Required: a button, a link and a switch are not announced the same way.
  accessibilityRole: AccessibilityRole;
  accessibilityLabel?: string;
  isChecked?: boolean;
  isSelected?: boolean;
  disabled?: boolean;
  isLoading?: boolean;
  hitSlop?: number | Insets;
  // Android only. Derived from the background by default.
  rippleColor?: ColorValue;
  // Android only. For an icon without a shape of its own.
  isBorderless?: boolean;
  style?: StyleProp<ViewStyle>;
  testID?: string;
  children: ReactNode;
  onPressIn?: () => void;
  onPressOut?: () => void;
  // No event: Android's native button reports none of React Native's.
  onPress?: () => void;
  onLongPress?: () => void;
  onLayout?: (event: LayoutChangeEvent) => void;
};

// iOS answers a press with a scale and a fade. Android uses the platform's
// own ripple (Pressable.android.tsx).
const Pressable = memo((props: PressableProps) => {
  const scale = useSharedValue(1);
  const opacity = useSharedValue(1);
  const isDisabled = useSharedValue(props.disabled === true ? 1 : 0);

  useEffect(() => {
    isDisabled.set(props.disabled === true ? 1 : 0);

    if (props.disabled === true) {
      scale.set(withTiming(1, TIMING_CONFIG.PRESS_OUT));
      opacity.set(withTiming(1, TIMING_CONFIG.PRESS_OUT));
    }
  }, [props.disabled, isDisabled, scale, opacity]);

  const animatedStyle = useAnimatedStyle(() => {
    if (isDisabled.get() === 1) {
      return { opacity: OPACITY_DISABLED, transform: [{ scale: 1 }] };
    }

    return { transform: [{ scale: scale.get() }], opacity: opacity.get() };
  });

  const accessibilityState = useMemo(
    () => ({
      disabled: props.disabled === true || props.isLoading === true,
      busy: props.isLoading,
      checked: props.isChecked,
      selected: props.isSelected,
    }),
    [props.disabled, props.isLoading, props.isChecked, props.isSelected],
  );

  // Calling props.onX() inside a callback makes the compiler depend on the
  // whole props object; a local binding keeps the memoization precise.
  const onPressIn = props.onPressIn;
  const onPressOut = props.onPressOut;

  const handlePressIn = useCallback(() => {
    scale.set(withTiming(PRESSED_SCALE, TIMING_CONFIG.PRESS_IN));
    opacity.set(withTiming(PRESSED_OPACITY, TIMING_CONFIG.PRESS_IN));
    onPressIn?.();
  }, [onPressIn, scale, opacity]);

  const handlePressOut = useCallback(() => {
    scale.set(withSpring(1, SPRING_CONFIG.PRESS_RELEASE));
    opacity.set(withTiming(1, TIMING_CONFIG.PRESS_OUT));
    onPressOut?.();
  }, [onPressOut, scale, opacity]);

  return (
    <AnimatedPressable
      accessibilityRole={props.accessibilityRole}
      accessibilityLabel={props.accessibilityLabel}
      accessibilityState={accessibilityState}
      testID={props.testID}
      disabled={props.disabled === true || props.isLoading === true}
      hitSlop={props.hitSlop}
      unstable_pressDelay={PRESS_IN_DELAY_MS}
      onPressIn={handlePressIn}
      onPressOut={handlePressOut}
      onPress={props.onPress}
      onLongPress={props.onLongPress}
      onLayout={props.onLayout}
      style={[props.style, animatedStyle]}
    >
      {props.children}
    </AnimatedPressable>
  );
});

export default Pressable;
```

Avec un mode sombre, le composant prend ses couleurs dans `useTheme().colors` (cf. [`theming.md`](./theming.md#palettes)) et les passe à `inkFor`. L'encre dépend du **fond pressé**, pas du thème : deux encres fixes `rippleOnLight` / `rippleOnDark`, et l'encre `ripple` de la palette seulement quand il n'y a pas de fond. Un bouton ambre garde ainsi une encre sombre en thème sombre.

```tsx
// shared/ui/components/Pressable.android.tsx
import { memo, useMemo } from 'react';
import { type ColorValue, processColor, StyleSheet } from 'react-native';
import { Touchable } from 'react-native-gesture-handler';
import { theme } from '~shared/theme';
// Resolves to Pressable.tsx, for the types only.
import type { PressableProps } from './Pressable';

const OPACITY_DISABLED = 0.5;

// React Native Pressable's default, which iOS keeps.
const LONG_PRESS_DELAY_MS = 500;

// Perceived brightness, out of 255, above which a colour reads as light.
const LIGHT_LUMA = 150;

// An opaque background takes the ink that contrasts with it; a translucent one
// already shows the surface beneath, so it takes that surface's ink.
/* eslint-disable no-bitwise -- reads the ARGB channels of processColor's int */
const inkFor = (backgroundColor: ColorValue): string => {
  const color = processColor(backgroundColor);

  if (typeof color !== 'number') {
    return theme.colors.ripple;
  }

  const argb = color >>> 0;
  const luma =
    0.299 * ((argb >>> 16) & 255) +
    0.587 * ((argb >>> 8) & 255) +
    0.114 * (argb & 255);
  const isLight = luma > LIGHT_LUMA;
  const isTranslucent = argb >>> 24 < 128;

  return isLight !== isTranslucent
    ? theme.colors.ripple
    : theme.colors.rippleOnDark;
};
/* eslint-enable no-bitwise */

// Gesture-handler's button hands the touch to Android's View.onTouchEvent: the
// press is the platform's own (no delay outside a scroll, ripple under the
// finger). Drawn over the children and cut to the rounded corners by the patch
// in .yarn/patches.
const Pressable = memo((props: PressableProps) => {
  const androidRipple = useMemo(() => {
    const backgroundColor = StyleSheet.flatten(props.style)?.backgroundColor;

    return {
      color:
        props.rippleColor ??
        (backgroundColor != null
          ? inkFor(backgroundColor)
          : theme.colors.ripple),
      borderless: props.isBorderless,
      foreground: props.isBorderless !== true,
    };
  }, [props.rippleColor, props.isBorderless, props.style]);

  const accessibilityState = useMemo(
    () => ({
      disabled: props.disabled === true || props.isLoading === true,
      busy: props.isLoading,
      checked: props.isChecked,
      selected: props.isSelected,
    }),
    [props.disabled, props.isLoading, props.isChecked, props.isSelected],
  );

  return (
    <Touchable
      accessibilityRole={props.accessibilityRole}
      accessibilityLabel={props.accessibilityLabel}
      accessibilityState={accessibilityState}
      testID={props.testID}
      disabled={props.disabled === true || props.isLoading === true}
      hitSlop={props.hitSlop}
      androidRipple={androidRipple}
      delayLongPress={LONG_PRESS_DELAY_MS}
      onPressIn={props.onPressIn}
      onPressOut={props.onPressOut}
      onPress={props.onPress}
      onLongPress={props.onLongPress}
      onLayout={props.onLayout}
      style={[props.style, props.disabled === true && styles.disabled]}
    >
      {props.children}
    </Touchable>
  );
});

const styles = StyleSheet.create({
  disabled: {
    opacity: OPACITY_DISABLED,
  },
});

export default Pressable;
```

---

## Code style

### Accolades obligatoires

Toujours des accolades sur `if`, `else`, `for`, `while`. **Pas de single-line**.

```ts
// ✅
if (value == null) {
  return null;
}

// ❌
if (value == null) return null;
```

### Early return

Préférer les early returns aux `if/else` imbriqués. **Pas de `else` après un `return`**.

```ts
// ✅
if (!item) {
  return null;
}

return <Profile item={item} />;

// ❌
if (user) {
  return <Profile item={item} />;
} else {
  return null;
}
```

### Déclarations

- `const` par défaut
- `let` uniquement si réassignation
- **Jamais `var`**

### Égalité

- `===` et `!==` par défaut
- `== null` autorisé pour check `null` + `undefined` simultanément

```ts
// ✅
if (value === 0) { ... }
if (value == null) { ... }   // null OR undefined

// ❌
if (value == 0) { ... }
```

### Espacement horizontal

- Espace après les mots-clés (`if`, `for`, `while`, `return` suivis d'une parenthèse)
- Espace autour des opérateurs (`=`, `===`, `+`, `&&`, etc.)
- Espace après chaque virgule

```ts
// ✅
if (value) { ... }
const x = 1 + 2;
foo(a, b, c);

// ❌
if(value){ ... }
const x=1+2;
foo(a,b,c);
```

### Espacement vertical

Le code doit **respirer**. Lignes vides obligatoires aux endroits suivants :

1. **Après les imports**, avant le premier `type` / `const`
2. **Après `type Props`**, avant le composant
3. **Entre des hooks non liés** dans un composant (regrouper les hooks liés, séparer le reste)
4. **Avant `return`**
5. **Entre les blocs logiques** d'une fonction (déclarations / transformations / retour)
6. **Avant et après `StyleSheet.create()`**

**Pas de ligne vide entre les imports.** Tous les `import` sont collés les uns aux autres, peu importe leur origine (externe, alias `~`, relatif). Le bloc imports est compact, suivi d'une seule ligne vide avant le code.

**Pas de ligne vide à l'intérieur du JSX.** Les éléments frères dans un `return (...)` sont collés. Pas de saut de ligne entre deux `<View>`, entre une condition `{cond && (...)}` et le bloc suivant, etc. La structure visuelle vient de l'indentation, pas des blancs.

```ts
import { memo, useCallback } from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { theme } from '~shared/theme';

type Props = {
  userId: number;
  onPress: () => void;
};

const ExampleComponent = memo((props: Props) => {
  const { data } = useQuery(...);
  const { mutate } = useMutation(...);

  const [isOpen, setIsOpen] = useState(false);

  const handlePress = useCallback(() => {
    props.onPress();
  }, [props.onPress]);

  return (
    <View style={styles.container}>
      <Text>{data?.name}</Text>
    </View>
  );
});

const styles = StyleSheet.create({
  container: {
    padding: theme.spacing.md,
    backgroundColor: theme.colors.surface,
  },
});

export default ExampleComponent;
```
