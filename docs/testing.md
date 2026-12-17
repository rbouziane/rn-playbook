# Testing

Quoi tester, où, comment. Lancer avec `yarn test` (Jest, preset React Native).

## Règles en bref

- Priorité aux **fonctions pures** : reducers et utils sont testés systématiquement
- Hooks métier à logique non triviale : `renderHook` (`@testing-library/react-native`)
- Testing Library ≥ 14 : `render`, `renderHook`, `fireEvent` et `act` sont **asynchrones**, toujours awaités
- Pas de snapshots massifs de composants — un composant se vérifie par ses règles + l'app qui tourne
- Test colocalisé : `xxx.test.ts` à côté du fichier testé
- Un `it` = un comportement ; libellés en anglais, descriptifs (`it('maps null description to null')`)
- **Un test doit pouvoir échouer** : casser volontairement le code visé (retirer le garde, inverser la condition) et vérifier que le test rougit avant de le garder

---

## Quoi tester — par ordre de priorité

| Cible                                   | Attendu                                                    |
| --------------------------------------- | ---------------------------------------------------------- |
| `services/reducer.ts`                   | **Systématique** — cas nominal, champs `null`, payload malformé (throw) |
| `shared/utils/` et utils de feature     | **Systématique** — fonctions pures, cas limites            |
| Hooks métier à logique (timer, calculs) | Si la logique n'est pas triviale — `renderHook`            |
| Hooks de query/mutation                 | Non testés unitairement (TanStack est déjà testé) — leur logique vit dans le reducer, qui lui est testé |
| Composants                              | Pas de snapshot par défaut. Test de comportement uniquement si logique conditionnelle complexe |
| Écrans / navigation                     | Non testés unitairement — vérification fonctionnelle (app lancée) |

Le ratio visé : beaucoup de tests rapides sur le pur, peu de tests d'intégration lents. Si une logique est difficile à tester, c'est souvent qu'elle est au mauvais endroit (la sortir dans une fonction pure).

## Localisation & naming

- Fichier de test **à côté** du fichier testé : `reducer.ts` → `reducer.test.ts`
- Pas de dossier `__tests__/` global
- `describe` = nom de la fonction/du hook ; `it` = comportement observable

```ts
// features/item/services/reducer.test.ts
describe('itemReducer', () => {
  it('maps API fields to app fields', () => {
    const result = itemReducer(makeItemApi());

    expect(result.priceCents).toBe(1200);
  });

  it('throws on missing id', () => {
    expect(() => itemReducer(makeItemApi({ id: null }))).toThrow();
  });
});
```

## Fixtures & mocks

- **Factories** plutôt que des objets dupliqués : `makeItemApi(overrides?)` dans le fichier de test (ou un `fixtures.ts` local si partagé)
- Modules natifs mockés **une fois** dans `jest.setup.js` (MMKV, keychain, crashlytics, reanimated…) — jamais de mock natif copié-collé par fichier
- Ne pas mocker ce qu'on teste ; mocker uniquement les frontières (natif, réseau, temps)
- Temps : `jest.useFakeTimers()` pour les timers, jamais de `setTimeout` réel dans un test
- Comportement par plateforme : `jest.replaceProperty(Platform, 'OS', 'android')` dans un `beforeEach` (restauré automatiquement) — jamais de mock du module `Platform` entier
- Mocker un seul export d'une lib : `{ ...jest.requireActual('lib'), useX: … }`, pour que les autres exports restent réels
- Test de perf (re-render, layout) : **compter ce qui coûte**, par exemple les appels au setter de `useLayoutState` via un mock de FlashList. Compter les renders d'un enfant `memo()` ne prouve rien : le memo les absorbe même quand le parent refait le travail

## Hooks — `renderHook`

Dépendances dev : `@testing-library/react-native` + `test-renderer` (son peer
depuis la v14). Depuis la **v14**, l'API est **asynchrone** : `renderHook`
retourne une promesse et chaque `act` doit être awaité — un `act` non awaité
produit des erreurs « overlapping act() calls » et des états jamais flushés.

```ts
import { renderHook, act } from '@testing-library/react-native';

it('decrements the timer each second', async () => {
  jest.useFakeTimers();

  const { result } = await renderHook(() => useGameTimer(10));

  await act(() => {
    jest.advanceTimersByTime(3000);
  });

  expect(result.current.secondsLeft).toBe(7);
});
```

Si le hook dépend d'un provider (query client, context), créer un `wrapper` de test réutilisable dans `shared/utils/test/` .

## Composants — `render`

Même règle depuis la v14 : `render` et `fireEvent` retournent une promesse, à awaiter. Un `render` non awaité laisse `screen` vide, et la première requête lève `` `render` function has not been called ``.

```tsx
import { fireEvent, render, screen } from '@testing-library/react-native';

it('renders its children again on retry', async () => {
  await render(
    <ErrorBoundary>
      <Child />
    </ErrorBoundary>,
  );

  await fireEvent.press(screen.getByText(translate('common.retry')));

  expect(screen.getByText('Recovered')).toBeTruthy();
});
```

Les textes se cherchent via `translate()` plutôt qu'en dur : le test suit la locale du mock (cf. [`new-project.md`](./new-project.md#jestsetupjs)) et survit à un changement de libellé.
