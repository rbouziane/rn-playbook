# Assets — SVG, images, fonts, sons

Conventions pour tous les assets. Placement : `features/X/assets/` si propre à une feature, `shared/assets/` sinon (cf. [`placement.md`](./placement.md)).

## Règles en bref

- Icône/illustration vectorielle = **fichier `.svg`** importé comme composant — **jamais de SVG inline en JSX** (`<Svg><Path …>`)
- Couleurs des SVG en **`currentColor`** dans le fichier ; la couleur vient du composant via la prop `color`, tirée du theme — jamais de hex en dur
- Nom d'import suffixé `Svg` : `import BombSvg from '~shared/assets/svg/bomb.svg'`
- Images bitmap : PNG avec variantes `@2x`/`@3x`, consommées via le composant image du projet (caching)
- Fichiers en kebab-case : `bomb-glow.svg`, `card-back.png`

---

## SVG

Le projet utilise `react-native-svg` + `react-native-svg-transformer` : un fichier `.svg` s'importe directement comme composant React.

### Le fichier `.svg`

- Nettoyé (pas de metadata d'export Figma/Illustrator, pas de `width`/`height` figés inutiles — garder le `viewBox`)
- **Toutes les couleurs monochromes en `currentColor`** — c'est ce qui permet de théming l'icône depuis le code
- Les SVG multicolores (illustrations) gardent leurs couleurs internes, mais toute couleur devant suivre le theme passe en `currentColor`

```xml
<!-- ✅ bomb.svg -->
<svg viewBox="0 0 24 24" fill="none">
  <path d="..." fill="currentColor" />
</svg>
```

### Usage

```tsx
import BombSvg from '~shared/assets/svg/bomb.svg';

<BombSvg width={84} height={84} color={colors.textPrimary} />
```

- `width` / `height` explicites (le viewBox gère le ratio)
- `color` depuis le theme (`useTheme()` ou `theme.colors.xxx`) — **jamais** un hex dans le composant

### Anti-patterns

```tsx
// ❌ SVG inline en JSX
<Svg viewBox="0 0 24 24"><Path d="..." fill="#7B50B8" /></Svg>

// ❌ Hex en dur sur un SVG importé
<BombSvg color="#1A1A1A" />

// ✅
<BombSvg color={colors.textPrimary} />
```

---

## Images bitmap

- PNG/WebP dans `assets/images/`, avec `@2x` / `@3x` (`card-back.png`, `card-back@2x.png`, `card-back@3x.png`)
- `require()` statique (jamais de chemin dynamique construit à la volée — Metro ne peut pas les résoudre)
- Images distantes : **`@d11/react-native-fast-image`** pour le cache (`import FastImage from '@d11/react-native-fast-image'`) — dimensions explicites pour éviter les layout shifts (cf. [`performance.md`](./performance.md))

## Fonts

- Fichiers dans `shared/assets/fonts/`, déclarés côté natif (`react-native.config.js` + `npx react-native-asset` ou link manuel)
- Jamais consommées directement : les `fontFamily` vivent dans `shared/theme/fonts.ts` et sont exposées via les styles de `theme.typography`
- **Un fichier par graisse**, nommé comme son nom PostScript — et **jamais de `fontWeight` à côté** d'une `fontFamily` custom

### Un fichier par graisse

React Native ne sait pas piocher une graisse dans une famille custom : sur les deux plateformes, une police custom se résout **par son nom**. Chaque graisse est donc son propre fichier, et ce nom est la valeur de `fontFamily`.

Le nom du fichier doit être **le nom PostScript de la police** (`Inter-SemiBold.ttf` → `Inter-SemiBold`) : Android résout par nom de fichier, iOS par nom PostScript, et seul ce nommage satisfait les deux. Ne poser que les graisses réellement consommées par `theme.typography` — chaque fichier pèse quelques centaines de Ko dans le bundle.

```ts
// shared/theme/fonts.ts
export const fonts = {
  regular: 'Inter-Regular',
  medium: 'Inter-Medium',
  semiBold: 'Inter-SemiBold',
  bold: 'Inter-Bold',
} as const;
```

### Jamais de `fontWeight` ni de `fontStyle`

La graisse est portée par la **famille**. Un `fontWeight` posé à côté d'une `fontFamily` custom est un piège **silencieux et Android-only** — la même ligne rend parfaitement sur iOS.

`ReactFontManager` cherche le fichier sous `fonts/<fontFamily><extension>.ttf`, où l'extension vaut `_bold` dès que le poids demandé atteint 700 (et `_italic` sur un `fontStyle: 'italic'`). Avec `fontFamily: 'Inter-Bold'` + `fontWeight: '700'`, il cherche donc `fonts/Inter-Bold_bold.ttf`, ne le trouve pas — et ne retombe **pas** sur `Inter-Bold.ttf` mais sur la police **système**. Tout le gras de l'app perd la font custom, sans le moindre warning.

```ts
// ❌ Android : rendu en police système
bold: { fontSize: 24, fontFamily: fonts.bold, fontWeight: '700' },

// ✅
bold: { fontSize: 24, fontFamily: fonts.bold },
```

Le lint attrape les deux propriétés dans le même objet ; il ne voit pas la surcharge posée sur un token étalé, qui tombe dans le même piège :

```ts
// ❌ un token dédié, pas une surcharge
message: { ...theme.typography.body, fontWeight: '500' },
```

Seule exception : le `theme.fonts` de React Navigation, dont le type `FontStyle` **exige** un `fontWeight`. Mettre `'normal'` partout — sous le seuil de 700, Android ne cherche pas de fichier `_bold` et garde la famille — et désactiver la règle sur ce seul bloc, commentaire à l'appui :

```ts
// React Navigation's FontStyle requires fontWeight; 'normal' stays below
// Android's _bold lookup threshold, so the custom family is kept.
/* eslint-disable no-restricted-syntax */
fonts: {
  regular: { fontFamily: fonts.regular, fontWeight: 'normal' },
  bold: { fontFamily: fonts.bold, fontWeight: 'normal' },
  // …
},
/* eslint-enable no-restricted-syntax */
```

### Après `npx react-native-asset` : nettoyer derrière lui

L'outil lie les fichiers côté iOS (projet Xcode + `UIAppFonts`) et Android (`android/app/src/main/assets/fonts/`), mais abîme deux fichiers iOS. Relire son diff avant de commiter :

- **`project.pbxproj`** : chaque police y entre avec la chaîne JavaScript `undefined` en valeur (`fileEncoding = undefined; lastKnownFileType = unknown; explicitFileType = undefined; includeInIndex = 0;`). `plutil -lint` passe, mais Xcode n'arrive plus à initialiser le build (`invalid reuse after initialization failure`). Remplacer par ce qu'Xcode écrit lui-même :

  ```sh
  sed -i '' 's/ fileEncoding = undefined; lastKnownFileType = unknown; explicitFileType = undefined; includeInIndex = 0; };/ lastKnownFileType = file; };/' ios/<App>.xcodeproj/project.pbxproj
  grep -c undefined ios/<App>.xcodeproj/project.pbxproj   # → 0
  ```

  Le groupe `Resources` qu'il crée porte aussi un `path = "";` inutile, à supprimer.

- **`Info.plist`** : réécrit en entier — le commentaire du template sur `NSAllowsArbitraryLoads` disparaît et `<string></string>` devient `<string/>`. Seul l'ajout de `UIAppFonts` doit rester dans le diff : remettre le reste à l'identique.

Après ce nettoyage : quitter Xcode (⌘Q) et vider `~/Library/Developer/Xcode/DerivedData/<App>-*` si Xcode avait le projet ouvert pendant la modification.

## Sons

- Fichiers dans `shared/assets/sounds/` (ou `features/X/assets/` si propres à une feature)
- Chargement/lecture encapsulés dans un service ou hook dédié — jamais d'instance de player créée dans un composant
