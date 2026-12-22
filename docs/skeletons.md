# Skeletons

Comment écrire un skeleton de chargement : où le placer, avec quelles dimensions et quelles couleurs. **Quand** en mettre un (et quand préférer une apparition animée) : [`loading.md`](./loading.md).

## Règles en bref

- Préfixe `Skeleton` sur le fichier et le composant
- Skeleton métier dans `features/X/components/skeletons/` ; primitives dans le module `shared/skeleton/`
- Un skeleton métier compose les primitives maison `SkeletonBox`, `SkeletonText`, `SkeletonCircle` dans des `View` ordinaires. Pas de `react-native-skeleton-placeholder`
- `width` / `height` explicites, jamais `flex: 1` seul ; en nombre dans un bloc centré, où un pourcentage donne un os invisible
- Barre de texte : `SkeletonText` avec la variante typo du texte mimé, qui calcule hauteur et marges
- Ne mime que ce que la donnée attend, pas ce qui reste affiché pendant le chargement (footer fixe, en-tête statique)
- Couleurs via les tokens `skeletonBase` / `skeletonHighlight` du theme
- Règles composants habituelles (`memo()`, props non déstructurées, `StyleSheet` en bas)

---

## Localisation

Même règle que pour les composants (cf. [`architecture.md`](./architecture.md#règles-de-placement)) : le critère est l'**appartenance au domaine métier**.

- **Skeleton métier** (mirror d'un composant de feature) → sous-dossier **`components/skeletons/`** de la feature, même quand `components/` est subdivisé par écran
  - `features/item/components/ItemCard.tsx`
  - `features/item/components/skeletons/SkeletonItemCard.tsx`
- **Primitives** → module transverse `shared/skeleton/` (cf. [`architecture.md`](./architecture.md#module-transverse-dans-shared)) : composants, horloge, constantes et calcul des lignes ne servent qu'aux skeletons et vivent ensemble
  - `shared/skeleton/components/SkeletonBox.tsx`, `SkeletonText.tsx`, `SkeletonCircle.tsx`
  - `shared/skeleton/hooks/useSkeletonShimmer.ts`, `shared/skeleton/constants/Skeleton.ts`, `shared/skeleton/utils/skeleton.ts`

Avantage : les skeletons d'une feature se retrouvent d'un coup d'œil sans encombrer `components/`, et restent dans la feature qu'ils miment. Un skeleton métier ne va jamais dans `shared/skeleton/`, réservé aux primitives.

## Règles

- Préfixe **`Skeleton`** sur le fichier et le composant
- **Dimensions explicites** sur chaque os (`width` / `height`, nombre ou pourcentage), jamais `flex: 1` seul
- **Pourcentage dans un bloc centré** : un `width` en pourcentage se calcule sur la largeur du parent. Si ce parent prend la largeur de son contenu (enfant d'un conteneur `alignItems: 'center'`, ou la `View` qui enveloppe les lignes de `SkeletonText`), la largeur dépend du pourcentage qui dépend d'elle : l'os fait 0 et disparaît, sans erreur. Dans un bloc centré (profil, état vide), largeurs en nombre
- **Barre de texte** : `<SkeletonText variant="body" width="70%" />`. Elle a la hauteur de la police et une marge verticale de `(lineHeight - fontSize) / 2`. Une barre de la hauteur de ligne pleine colle à la ligne suivante, alors que le vrai texte laisse de l'air sous ses lettres ; la ligne garde ainsi sa hauteur réelle. Seules les variantes typo qui ont un `lineHeight` sont acceptées (vérifié au typage)
- **Paragraphe** : `lines={3} lastLineWidth="40%"`, la dernière ligne d'un paragraphe remplit rarement la largeur
- **Ne mime que la zone qui attend la donnée** : un élément rendu pendant le chargement (CTA dans un footer fixe, en-tête statique) n'a pas de double dans le skeleton, sinon il apparaît deux fois
- **Combien de lignes** : le cas le plus probable s'il est quasi systématique, sinon le minimum garanti (cf. [`loading.md`](./loading.md#règles))
- **Mise en page** : des `View` ordinaires avec `flexDirection`, `gap`, `padding`, les mêmes que le composant mimé. La primitive ne transforme pas ses enfants : on ne pose pas de `Text` ou d'`Image` dans un skeleton
- **Lecteur d'écran** : chaque os est masqué (`accessibilityElementsHidden`, `importantForAccessibility`). L'écran annonce le chargement s'il le faut, pas le skeleton
- Suit toutes les règles composants : `memo()`, pas de déstructuration, `StyleSheet` en bas, `export default` à la fin

## Pattern

```tsx
const SkeletonItemCard = memo(() => {
  return (
    <View style={styles.container}>
      <SkeletonCircle size={theme.size.avatar} />
      <View style={styles.texts}>
        <SkeletonText variant="bodyStrong" width="60%" />
        <SkeletonText variant="caption" width="90%" lines={2} lastLineWidth="50%" />
      </View>
    </View>
  );
});

const styles = StyleSheet.create({
  container: {
    flexDirection: 'row',
    gap: theme.spacing.md,
    padding: theme.spacing.lg,
  },
  texts: {
    flex: 1,
    gap: theme.spacing.xs,
  },
});

export default SkeletonItemCard;
```

## Le shimmer

Une bande plus claire balaie l'écran de gauche à droite, marque une pause, recommence. Tous les os de l'écran montrent **un seul passage continu**, comme s'ils étaient découpés dans une même surface.

| | `react-native-skeleton-placeholder` | Primitives maison |
|---|---|---|
| Dépendances | `MaskedView` + `LinearGradient` (natives) | aucune : `backgroundImage: linear-gradient(...)` natif de RN (New Architecture) et Reanimated |
| Rendu | `MaskedView` : rendu offscreen du groupe à chaque frame (coûteux sur Android) | une `View` par os, seul un `translateX` bouge |
| Animation | `Animated` legacy, une boucle par instance : deux skeletons montés à 200 ms d'écart sont désynchronisés | une horloge Reanimated partagée, démarrée au premier os, arrêtée au dernier |
| Mise en page | parcourt `children` avec `React.Children` et devine quoi peindre ; premier rendu vide pour mesurer (`onLayout`) | os explicites, mise en page en `View` ordinaires, pas de rendu de mesure |
| Largeur d'écran | `Dimensions` lu une fois au chargement du module (faux après rotation, pliable, split view) | `useWindowDimensions` |
| Couleurs | le parseur lève une exception sur un nom de couleur ou un `PlatformColor` | tokens opaques du theme, mode sombre compris |
| Mouvement réduit | ignoré | os statique, horloge non démarrée |

Comment les os restent alignés sans masque : la bande avance en **coordonnées fenêtre**, et chaque os la décale de sa propre position (`measureInWindow` à son `onLayout`). Dans une liste verticale, le x d'un os ne change pas au scroll, la mesure unique suffit. Dans un carrousel horizontal, chaque os garde son shimmer, mais le passage n'est plus continu d'une carte à l'autre (acceptable).

Les bords du dégradé sont **opaques** (`skeletonBase`) et se fondent dans le fond de l'os. Un arrêt transparent obligerait à réécrire la couleur claire avec un alpha à 0 : `transparent` vaut `rgba(0, 0, 0, 0)`, et un dégradé qui interpole vers du noir transparent passe par du gris.

## Code de référence

Tokens dans `shared/theme/colors.ts`, une valeur par palette :

```ts
// lightColors
skeletonBase: '#ECE8E1',
skeletonHighlight: '#F7F5F1',

// darkColors
skeletonBase: '#263137',
skeletonHighlight: '#303D44',
```

Presets dans `createStyle(colors)` de `shared/theme/style.ts` (cf. [`theming.md`](./theming.md)) :

```ts
skeleton: {
  backgroundColor: colors.skeletonBase,
},
// Opaque edges blend into the bone's own fill: a transparent stop would need the highlight's rgb at alpha 0.
skeletonShimmer: {
  backgroundImage: `linear-gradient(90deg, ${colors.skeletonBase}, ${colors.skeletonHighlight}, ${colors.skeletonBase})`,
},
```

`shared/skeleton/constants/Skeleton.ts` :

```ts
export const SKELETON_SHIMMER = {
  DURATION: 1600,
  // Share of the cycle spent sweeping; the rest is the pause before the next pass.
  SWEEP_END: 0.7,
  BAND_WIDTH_RATIO: 0.6,
};
```

`shared/skeleton/hooks/useSkeletonShimmer.ts` :

```ts
import { useEffect } from 'react';
import {
  cancelAnimation,
  Easing,
  makeMutable,
  withRepeat,
  withTiming,
} from 'react-native-reanimated';
import { SKELETON_SHIMMER } from '../constants/Skeleton';

// One clock for every bone on screen: a bone mounted mid-cycle joins the sweep in step.
const progress = makeMutable(0);
const clock = { subscriberCount: 0 };

const subscribe = () => {
  clock.subscriberCount += 1;

  if (clock.subscriberCount === 1) {
    progress.set(0);
    progress.set(
      withRepeat(
        withTiming(1, {
          duration: SKELETON_SHIMMER.DURATION,
          easing: Easing.linear,
        }),
        -1,
      ),
    );
  }

  return () => {
    clock.subscriberCount -= 1;

    if (clock.subscriberCount === 0) {
      cancelAnimation(progress);
    }
  };
};

export const useSkeletonShimmer = (isEnabled: boolean) => {
  useEffect(() => {
    if (!isEnabled) {
      return;
    }

    return subscribe();
  }, [isEnabled]);

  return progress;
};

export const getSkeletonSubscriberCount = () => clock.subscriberCount;
```

`getSkeletonSubscriberCount` sert aux tests : le compteur doit revenir à 0 quand le dernier os se démonte.

`shared/skeleton/components/SkeletonBox.tsx` :

```tsx
import { type ComponentRef, memo, useCallback, useRef } from 'react';
import {
  type DimensionValue,
  type StyleProp,
  StyleSheet,
  useWindowDimensions,
  View,
  type ViewStyle,
} from 'react-native';
import Animated, {
  Extrapolation,
  interpolate,
  useAnimatedStyle,
  useReducedMotion,
  useSharedValue,
} from 'react-native-reanimated';
import { theme, useTheme } from '~shared/theme';
import { SKELETON_SHIMMER } from '../constants/Skeleton';
import { useSkeletonShimmer } from '../hooks/useSkeletonShimmer';

type Props = {
  width: DimensionValue;
  height: DimensionValue;
  borderRadius?: number;
  style?: StyleProp<ViewStyle>;
};

// The band sweeps in window coordinates, offset by the bone's own x, so every bone on screen
// shows one continuous pass without a MaskedView over the whole group.
const SkeletonBox = memo((props: Props) => {
  const { style: themeStyle } = useTheme();
  const isReducedMotion = useReducedMotion();
  const progress = useSkeletonShimmer(!isReducedMotion);
  const windowWidth = useWindowDimensions().width;
  const boxRef = useRef<ComponentRef<typeof View>>(null);
  const windowX = useSharedValue(0);

  const bandWidth = windowWidth * SKELETON_SHIMMER.BAND_WIDTH_RATIO;

  const handleLayout = useCallback(() => {
    boxRef.current?.measureInWindow(x => {
      windowX.set(x);
    });
  }, [windowX]);

  const bandStyle = useAnimatedStyle(() => ({
    transform: [
      {
        translateX:
          interpolate(
            progress.get(),
            [0, SKELETON_SHIMMER.SWEEP_END],
            [-bandWidth, windowWidth],
            Extrapolation.CLAMP,
          ) - windowX.get(),
      },
    ],
  }));

  return (
    <View
      ref={boxRef}
      accessibilityElementsHidden
      importantForAccessibility="no-hide-descendants"
      onLayout={isReducedMotion ? undefined : handleLayout}
      style={[
        styles.box,
        themeStyle.skeleton,
        {
          width: props.width,
          height: props.height,
          borderRadius: props.borderRadius ?? theme.radius.xs,
        },
        props.style,
      ]}
    >
      {!isReducedMotion && (
        <Animated.View
          style={[
            styles.band,
            themeStyle.skeletonShimmer,
            { width: bandWidth },
            bandStyle,
          ]}
        />
      )}
    </View>
  );
});

const styles = StyleSheet.create({
  box: {
    overflow: 'hidden',
  },
  band: {
    position: 'absolute',
    top: 0,
    bottom: 0,
    left: 0,
  },
});

export default SkeletonBox;
```

`shared/skeleton/utils/skeleton.ts` :

```ts
import { theme, type TypographyVariant } from '~shared/theme';

type Typography = typeof theme.typography;

// A line skeleton needs the line height to keep the text's real footprint.
export type SkeletonTextVariant = {
  [K in TypographyVariant]: Typography[K] extends { lineHeight: number }
    ? K
    : never;
}[TypographyVariant];

// The bar is as tall as the glyphs and centred in the line, so it leaves the same air as the text.
export const getSkeletonLineMetrics = (variant: SkeletonTextVariant) => {
  const typography = theme.typography[variant];

  return {
    height: typography.fontSize,
    marginVertical: (typography.lineHeight - typography.fontSize) / 2,
  };
};

export const getSkeletonLineKeys = (lines: number) =>
  Array.from({ length: lines }, (_, index) => `line-${index}`);
```

`shared/skeleton/components/SkeletonText.tsx` :

```tsx
import { memo } from 'react';
import {
  type DimensionValue,
  type StyleProp,
  View,
  type ViewStyle,
} from 'react-native';
import {
  getSkeletonLineKeys,
  getSkeletonLineMetrics,
  type SkeletonTextVariant,
} from '../utils/skeleton';
import SkeletonBox from './SkeletonBox';

type Props = {
  variant: SkeletonTextVariant;
  width: DimensionValue;
  lines?: number;
  // A paragraph's last line rarely fills the width.
  lastLineWidth?: DimensionValue;
  style?: StyleProp<ViewStyle>;
};

const SkeletonText = memo((props: Props) => {
  const metrics = getSkeletonLineMetrics(props.variant);
  const keys = getSkeletonLineKeys(props.lines ?? 1);
  const lastIndex = keys.length - 1;

  return (
    <View style={props.style}>
      {keys.map((key, index) => (
        <SkeletonBox
          key={key}
          width={
            index === lastIndex && index > 0
              ? props.lastLineWidth ?? props.width
              : props.width
          }
          height={metrics.height}
          style={{ marginVertical: metrics.marginVertical }}
        />
      ))}
    </View>
  );
});

export default SkeletonText;
```

`shared/skeleton/components/SkeletonCircle.tsx` :

```tsx
import { memo } from 'react';
import type { StyleProp, ViewStyle } from 'react-native';
import SkeletonBox from './SkeletonBox';

type Props = {
  size: number;
  style?: StyleProp<ViewStyle>;
};

const SkeletonCircle = memo((props: Props) => {
  return (
    <SkeletonBox
      width={props.size}
      height={props.size}
      borderRadius={props.size / 2}
      style={props.style}
    />
  );
});

export default SkeletonCircle;
```

Tests à reprendre : `getSkeletonLineMetrics` (hauteur = police, marge centrée) et `useSkeletonShimmer` (une seule horloge partagée, compteur à 0 après le dernier démontage, pas d'abonnement en mouvement réduit). Le mock Reanimated de Jest couvre `makeMutable` et `cancelAnimation`.
