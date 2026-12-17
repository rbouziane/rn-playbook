# Data fetching & gestion d'erreur

Hooks, services API, reducers, queries, mutations, et gestion d'erreur transverse.

## Règles en bref

- 3 fichiers, 3 rôles : `api.ts` (fetch + throw, types `Api`), `reducer.ts` (pure `Api → App`), `hook.ts` (TanStack Query)
- Le reducer est appelé **dans le `queryFn`**, wrappé d'un `try/catch` obligatoire
- Le hook retourne des **propriétés nommées** (`item`, `isItemPending`, `itemError`), jamais `data` brut
- `staleTime` + `gcTime` obligatoires (constantes `CACHE_TIME`) ; params du hook dans la `queryKey`
- Mutations : `mutateAsync` par défaut, optimistic update dès que possible
- Client HTTP unique (`~api/api`) qui renvoie `{ ok, status, data }` : une 4xx revient en `ok: false`, une 5xx ou un échec réseau throw — et seules ces erreurs de transport sont relancées par le `QueryClient`
- Toute erreur : `console.error` + `crashlytics.recordError`, format `[Error] {context}: {message}` ; message utilisateur toujours `translate()`
- Un `ErrorBoundary` racine autour du `NavigationContainer`, rien par écran

Le détail et les exemples ci-dessous.

---

## Client API

Une **instance HTTP unique** vit dans `app/api/` et est la seule porte de sortie réseau :

- Configuration centralisée : base URL, timeout, headers par défaut
- **Intercepteurs** : injection du token d'auth, refresh token, logging dev — jamais gérés dans les fonctions `api.ts` des features
- Les fonctions des features consomment cette instance (`api.get<T>`, `api.post<T>`…) et ne créent **jamais** leur propre client
- Le shape de la réponse (`response.ok`, `response.data`) est celui de l'instance centralisée — si le wrapper change, seul `app/api/` change

### `app/api/api.ts`

axios lève sur tout statut hors 2xx ; le wrapper le ramène à `{ ok, status, data }`, la forme que lisent les fonctions `api.ts` des features.

```ts
import axios, { type AxiosRequestConfig, type AxiosResponse } from 'axios';
import { ENV } from '~shared/constants/Env';
import { API_TIMEOUT_MS } from './constants/Api';

export type ApiResponse<T> = {
  ok: boolean;
  status: number;
  data: T | null;
};

const client = axios.create({
  baseURL: ENV.apiUrl,
  timeout: API_TIMEOUT_MS,
  headers: { Accept: 'application/json' },
  // A 4xx resolves into `ok: false` for the feature to handle; a 5xx throws like a
  // network failure, which the query client retries (see shouldRetryQuery).
  validateStatus: status => status < 500,
});

const toApiResponse = <T>(response: AxiosResponse<T>): ApiResponse<T> => {
  return {
    ok: response.status >= 200 && response.status < 300,
    status: response.status,
    data: response.data ?? null,
  };
};

const api = {
  get: async <T>(url: string, config?: AxiosRequestConfig) => {
    return toApiResponse(await client.get<T>(url, config));
  },
  post: async <T>(url: string, body?: unknown, config?: AxiosRequestConfig) => {
    return toApiResponse(await client.post<T>(url, body, config));
  },
  // put, patch, delete : même forme
};

export default api;
```

- **4xx → `ok: false`** : la feature décide (404 → « introuvable », 409 → conflit…) et throw un message traduit
- **5xx, timeout, réseau → `AxiosError`** : c'est le seul type d'erreur que le `QueryClient` relance
- Timeout dans `~api/constants/Api` (`API_TIMEOUT_MS`, ~15 s)

### `app/api/queryClient.ts`

Sur React Native, TanStack Query ne sait ni quand l'app revient au premier plan ni quand le réseau tombe : les deux se branchent une fois, au niveau module.

```ts
import NetInfo from '@react-native-community/netinfo';
import { focusManager, onlineManager, QueryClient } from '@tanstack/react-query';
import { isAxiosError } from 'axios';
import { AppState } from 'react-native';
import { MAX_QUERY_RETRIES } from './constants/Api';

// Only transport failures (network, timeout, 5xx) are worth another try: a 4xx or a
// malformed payload fails the same way again.
export const shouldRetryQuery = (failureCount: number, error: Error) => {
  return isAxiosError(error) && failureCount < MAX_QUERY_RETRIES;
};

focusManager.setEventListener(handleFocus => {
  const subscription = AppState.addEventListener('change', status => {
    handleFocus(status === 'active');
  });

  return () => {
    subscription.remove();
  };
});

onlineManager.setEventListener(setOnline => {
  // `null` means NetInfo has not checked yet: queries are not paused for it.
  return NetInfo.addEventListener(state => {
    setOnline(state.isConnected !== false);
  });
});

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: shouldRetryQuery,
    },
  },
});
```

- **Retry** : le défaut de TanStack (3 essais) relance aussi une 404 ou un reducer qui throw — l'erreur s'affiche alors ~7 s trop tard pour un résultat identique. `MAX_QUERY_RETRIES = 2`
- **Premier plan** : les queries périmées (`staleTime` dépassé) se rafraîchissent au retour dans l'app
- **Réseau** (`@react-native-community/netinfo`, module natif) : hors ligne, queries et mutations se mettent en pause au lieu d'échouer, et repartent au retour du réseau
- Les mutations gardent le défaut (aucun retry) : rejouer une écriture n'est pas sûr par défaut

Le provider se monte à la racine, **au-dessus** de l'`ErrorBoundary` pour que le cache survive à un « Réessayer » :

```tsx
<SafeAreaProvider>
  <QueryClientProvider client={queryClient}>
    <ErrorBoundary>
      <NavigationContainer>…</NavigationContainer>
    </ErrorBoundary>
  </QueryClientProvider>
</SafeAreaProvider>
```

---

## Data fetching (hooks & services)

### Séparation des responsabilités

- `api.ts` → fetch + throw, retourne le type **brut** (suffixe `Api`)
- `reducer.ts` → transforme `XxxApi` → type app. **Fonction pure** : pas d'async, pas de side effect, juste du mapping de données
- `hook.ts` → appelle le reducer **dans le `queryFn`** (jamais dans `api.ts`)
- Le hook retourne des **propriétés nommées**, jamais `data` brut

### `api.ts`

Fetch et throw on error. Retourne le type API brut.

```ts
export const getItemApi = async (itemId: number) => {
  const response = await api.get<ItemApi>(`/items/${itemId}`);

  if (!response.ok || !response.data) {
    throw new Error('...');
  }

  return response.data;
};
```

### `reducer.ts`

Pure function `Api → App`. Pas d'async, pas de side effect.

```ts
export const itemReducer = (data: ItemApi): Item => {
  return {
    id: data.id,
    name: data.item_name,
    priceCents: data.price_cents,
  };
};
```

**Champ ajouté à l'API → valeur par défaut dans le reducer.** Le cache persisté (cf. [`storage.md`](./storage.md)) contient des réponses d'avant le champ, et le reducer passé en `select` tourne aussi sur elles : `tags: data.tags ?? []`, sinon un `.length` plante au premier lancement après la mise à jour. `MODEL_VERSION` reste réservé aux changements breaking — l'incrémenter vide tout le cache pour un simple ajout.

---

### Queries

#### Règles

- Suffixe `Query` sur le hook : `useItemQuery`
- `try/catch` **obligatoire** autour du reducer dans le `queryFn` (sinon crash)
- `staleTime` et `gcTime` **obligatoires** — si la donnée doit toujours être fraîche (jamais de cache), utiliser `staleTime: 0`. Si la donnée est considérée valide indéfiniment (ex : données de config statiques), utiliser `CACHE_TIME.INFINITY`
- Le param du hook se retrouve dans la **`queryKey`** et dans l'appel API
- Retour ordonné : **data → état → error → callbacks**

#### Hook simple (sans param)

```ts
export const useItemsQuery = () => {
  const {
    data: items,
    isPending: isItemsPending,
    error: itemsError,
    refetch: refetchItems,
  } = useQuery({
    queryKey: [QUERY_KEY.ITEMS],
    queryFn: async () => {
      const response = await getItemsApi();

      try {
        return itemsReducer(response);
      } catch (error: any) {
        console.error(`[Error] itemsReducer: ${error.message}`);
        throw new Error('...');
      }
    },
    staleTime: CACHE_TIME.HOUR_1,
    gcTime: CACHE_TIME.HOUR_6,
  });

  return {
    items,
    isItemsPending,
    itemsError,
    refetchItems,
  };
};
```

#### Hook avec param

Le param est passé en argument du hook, ajouté à la `queryKey`, et transmis à la fonction API.

```ts
export const useItemQuery = (itemId: number) => {
  const {
    data: item,
    isPending: isItemPending,
    error: itemError,
  } = useQuery({
    queryKey: [QUERY_KEY.ITEM, itemId],
    queryFn: async () => {
      const response = await getItemApi(itemId);

      try {
        return itemReducer(response);
      } catch (error: any) {
        console.error(`[Error] itemReducer: ${error.message}`);
        throw new Error('...');
      }
    },
    staleTime: CACHE_TIME.HOUR_1,
    gcTime: CACHE_TIME.HOUR_6,
  });

  return {
    item,
    isItemPending,
    itemError,
  };
};
```

#### Queries dépendantes (`enabled`)

Quand une query dépend d'une valeur qui peut être absente (param optionnel, résultat d'une autre query), utiliser `enabled` — **jamais** de `queryFn` conditionnel ni de hook appelé conditionnellement.

```ts
export const useItemDetailQuery = (itemId: number | null) => {
  const { data: itemDetail, isPending: isItemDetailPending } = useQuery({
    queryKey: [QUERY_KEY.ITEM_DETAIL, itemId],
    queryFn: async () => {
      /* ... */
    },
    enabled: itemId != null,
    staleTime: CACHE_TIME.HOUR_1,
    gcTime: CACHE_TIME.HOUR_6,
  });

  return { itemDetail, isItemDetailPending };
};
```

#### Listes paginées (`useInfiniteQuery`)

Pour toute liste paginée côté API, `useInfiniteQuery` avec les mêmes conventions (reducer dans le `queryFn`, retours nommés). Le hook expose la liste **aplatie** (`useMemo` sur `data.pages`), jamais la structure `pages` brute.

```ts
export const useItemsInfiniteQuery = () => {
  const { data, fetchNextPage, hasNextPage, isPending } = useInfiniteQuery({
    queryKey: [QUERY_KEY.ITEMS],
    queryFn: ({ pageParam }) => {
      /* getItemsApi(pageParam) + reducer */
    },
    initialPageParam: 1,
    getNextPageParam: lastPage => lastPage.nextPage,
    staleTime: CACHE_TIME.HOUR_1,
    gcTime: CACHE_TIME.HOUR_6,
  });

  const items = useMemo(() => {
    return data?.pages.flatMap(page => page.items) ?? [];
  }, [data]);

  return {
    items,
    isItemsPending: isPending,
    fetchNextItems: fetchNextPage,
    hasNextItems: hasNextPage,
  };
};
```

---

### Mutations

#### Règles

- Suffixe `Mutation` sur le hook : `useUpdateItemMutation`
- **`mutateAsync` par défaut** (permet de `await` pour navigation, toast, etc.). `mutate` uniquement pour fire-and-forget (analytics, log non-bloquant)
- `mutationKey` **uniquement si plusieurs mutations du même type peuvent tourner en parallèle**. Sinon, omettre
- `onSuccess` (invalidation de queries) géré dans le hook par défaut, sauf cas spécifique au composant
- **Invalider toutes les queries qui portent une copie de l'entité**, pas seulement la sienne : le nom d'une catégorie renvoyé dans chaque produit se périme dans la liste des produits si seule `CATEGORIES` est invalidée. Regrouper ces invalidations dans une fonction du `hook.ts` (`invalidateCategoryCopies(queryClient)`) appelée par update et delete
- **Ne jamais renvoyer un champ que le formulaire n'a pas chargé** : une entité ouverte depuis un cache d'avant le champ l'a `undefined`, le formulaire l'initialise à vide, et la soumission efface la valeur serveur. Omettre le champ (côté API : absent = inchangé) tant que l'entité ne l'avait pas — logique à sortir dans une fonction pure testée
- Optimistic updates **à utiliser dès que c'est possible** (UX immédiate)

#### Hook de mutation

```ts
export const useArchiveItemMutation = () => {
  const {
    mutateAsync: archiveItemMutate,
    isPending: isArchiveItemPending,
    error: archiveItemError,
  } = useMutation({
    mutationFn: (tokenValue: string) => archiveItemApi(tokenValue),
  });

  return {
    archiveItemMutate,
    isArchiveItemPending,
    archiveItemError,
  };
};
```

#### Optimistic update

Pattern via `onMutate` : annuler les queries en cours, snapshot la valeur précédente, mettre à jour optimistiquement, retourner le snapshot pour rollback en cas d'erreur.

```ts
export const useUpdateItemMutation = () => {
  const queryClient = useQueryClient();

  const { mutateAsync: updateItemMutate, isPending: isUpdateItemPending } =
    useMutation({
      mutationFn: (params: UpdateItemParams) => updateItemApi(params),

      onMutate: async params => {
        await queryClient.cancelQueries({ queryKey: [QUERY_KEY.ITEM] });

        const previousItem: Item | undefined = queryClient.getQueryData([
          QUERY_KEY.ITEM,
        ]);

        if (!previousItem) {
          console.error('Error: updateItem optimisticData user not found');
          crashlytics.recordError(
            new Error('Error: updateItem optimisticData user not found'),
          );

          throw new Error(translate('error.updateItem'));
        }

        const futureItem = {
          ...previousItem,
          itemFields: {
            ...previousItem.itemFields,
            name: params.fields.name ?? false,
          },
        };

        queryClient.setQueryData([QUERY_KEY.ITEM], futureItem);

        return { previousItem };
      },

      onError: (_error, _params, context) => {
        if (context?.previousItem) {
          queryClient.setQueryData([QUERY_KEY.ITEM], context.previousItem);
        }
      },
    });

  return {
    updateItemMutate,
    isUpdateItemPending,
  };
};
```

---

### Naming des retours de hook

Pattern strict pour rester prévisible :

| Élément          | Pattern             | Exemple               |
| ---------------- | ------------------- | --------------------- |
| Donnée (query)   | `{name}`            | `item`, `items`       |
| État pending     | `is{Name}Pending`   | `isItemPending`       |
| Erreur           | `{name}Error`       | `itemError`           |
| Refetch (query)  | `refetch{Name}`     | `refetchItem`         |
| Mutation fn      | `{action}Mutate`    | `updateItemMutate`    |
| Pending mutation | `is{Action}Pending` | `isUpdateItemPending` |

### Constantes

- Clés de query/mutation centralisées dans `~api/constants/QueryKey` (enum `QUERY_KEY`)
- Durées de cache centralisées dans `~api/constants/CacheTime` (`CACHE_TIME.HOUR_1`, `CACHE_TIME.HOUR_6`, `CACHE_TIME.INFINITY`…) — les deux appartiennent à la couche réseau, pas à `shared/constants/`
- `QUERY_KEY` se crée avec le premier endpoint, pas en enum vide au bootstrap

---

## Gestion d'erreur

### Principes

- **Toute erreur loggée** : `console.error` (lisible en dev) **+** `crashlytics.recordError` (suivi en prod)
- **Format de log strict** : `[Error] {context}: {message}` — facile à grep dans Crashlytics
- **Message utilisateur toujours traduit** via `translate()` (cf. [`i18n.md`](./i18n.md)) — la couche affichage peut rendre l'erreur directement sans traitement
- **Erreurs réseau gérées par TanStack Query** (retry, cache) — ne pas les catcher manuellement dans `api.ts`
- **`error: any` autorisé uniquement** dans les `catch` (cf. [`architecture.md`](./architecture.md#pas-de-any-pas-das))

### Trois couches, trois responsabilités

| Couche                | Rôle                                             | Action                                                                  |
| --------------------- | ------------------------------------------------ | ----------------------------------------------------------------------- |
| `api.ts`              | Détecter l'échec HTTP / payload invalide         | `throw new Error(...)` brut, pas de log (TanStack Query catch en amont) |
| `reducer.ts`          | Détecter une donnée malformée pendant le mapping | log + `crashlytics.recordError` + `throw` message utilisateur traduit   |
| `hook.ts` (`queryFn`) | Wrapper le reducer, re-throw pour TanStack       | log + re-throw                                                          |
| Composant             | Afficher l'erreur                                | utilise `xxxError` du hook, affiche un toast / banner / `ErrorState`    |

### `api.ts`

Pas de log ici, juste throw. Les erreurs réseau remontent naturellement à TanStack Query qui gère le retry.

```ts
export const getItemApi = async (itemId: number) => {
  const response = await api.get<ItemApi>(`/items/${itemId}`);

  if (!response.ok || !response.data) {
    throw new Error('Failed to fetch item');
  }

  return response.data;
};
```

### `reducer.ts`

Le reducer ne devrait pas throw en théorie (data déjà reçue), mais s'il throw, c'est qu'il y a une malformation côté API → erreur critique à logger.

```ts
export const itemReducer = (data: ItemApi): Item => {
  if (data.id == null || data.product_name == null) {
    throw new Error('Invalid item payload');
  }

  return {
    id: data.id,
    name: data.product_name,
    priceCents: data.price_cents,
  };
};
```

### `hook.ts` — try/catch obligatoire

```ts
queryFn: async () => {
  const response = await getItemApi(itemId);

  try {
    return itemReducer(response);
  } catch (error: any) {
    console.error(`[Error] itemReducer: ${error.message}`);
    crashlytics.recordError(error, '[Error] itemReducer');
    throw new Error(translate('error.item.notFound'));
  }
};
```

### Mutations — pareil

Pour les mutations, mêmes principes dans `onMutate`/`onError`/`mutationFn` :

```ts
onMutate: async params => {
  const previousItem = queryClient.getQueryData([QUERY_KEY.ITEM]);

  if (!previousItem) {
    console.error('[Error] updateItem: previousItem not found');
    crashlytics.recordError(
      new Error('previousItem not found'),
      '[Error] updateItem',
    );
    throw new Error(translate('error.item.update'));
  }

  // ...
};
```

### Affichage côté composant

Le composant lit l'erreur directement depuis le hook (cf. les patterns de queries ci-dessus). Le message est déjà traduit, prêt à afficher.

```tsx
const { item, isItemPending, itemError } = useItemQuery(itemId);

if (itemError) {
  return <ErrorState message={itemError.message} />;
}
```

### ErrorBoundary

Un `ErrorBoundary` global (`~shared/ui/components/ErrorBoundary`) attrape les crashs de rendu non capturés, les envoie à Crashlytics et affiche un `ErrorState` plein écran avec un bouton « Réessayer ».

- **Autour du `NavigationContainer`**, pas de l'`AppNavigator` : à l'intérieur du container, « Réessayer » remonterait l'état de navigation — donc l'écran qui vient de planter. Autour, la navigation repart du splash
- **Sous `SafeAreaProvider` et `QueryClientProvider`** : le fallback lit les safe areas et le theme, et le cache des queries survit au retry
- **Une classe** : React n'a pas de hook pour attraper une erreur de rendu. C'est la seule exception aux composants fonctionnels `memo()`
- Pas d'`ErrorBoundary` par écran : les erreurs de données passent par les hooks de query/mutation

```tsx
import { getCrashlytics, log, recordError } from '@react-native-firebase/crashlytics';
import { Component, type ErrorInfo, type ReactNode } from 'react';
import { translate } from '~i18n/translate';
import ErrorState from './ErrorState';

type Props = {
  children: ReactNode;
};

type State = {
  hasError: boolean;
};

// A class: React has no hook to catch render errors.
class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(): State {
    return { hasError: true };
  }

  componentDidCatch(error: unknown, info: ErrorInfo) {
    const reason = error instanceof Error ? error : new Error(String(error));
    const crashlytics = getCrashlytics();

    console.error(`[Error] ErrorBoundary: ${reason.message}`);

    if (info.componentStack) {
      log(crashlytics, info.componentStack);
    }

    recordError(crashlytics, reason, '[Error] ErrorBoundary');
  }

  handleRetry = () => {
    this.setState({ hasError: false });
  };

  render() {
    if (this.state.hasError) {
      return (
        <ErrorState
          title={translate('error.unexpected.title')}
          message={translate('error.unexpected.message')}
          onRetry={this.handleRetry}
        />
      );
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

`log` avant `recordError` : la pile des composants part en breadcrumb du rapport, là où la stack JS seule ne dit pas quel écran a planté.

`ErrorState` (`~shared/ui/components/`) est un composant fonctionnel ordinaire : `SafeAreaView` de `react-native-safe-area-context` pour les marges système (pas de calcul `insets.left + …` à la main), fond via une entrée `background: { backgroundColor: colors.background }` du `createStyle(colors)` du theme, lue par `useTheme().style.background` (cf. [`theming.md`](./theming.md)) plutôt qu'un objet de style inline. Titre, message et bouton sont traduits. Le même composant sert à l'affichage d'une erreur de query (cf. ci-dessus).

Test : un enfant qui throw au premier rendu, `console.error` neutralisé le temps du test (React logue l'erreur attrapée), puis vérifier le fallback, l'appel à `recordError` et le rendu de l'enfant après « Réessayer » (cf. [`testing.md`](./testing.md#composants--render)).

### Logs en dev uniquement

`console.error` peut bruiter en prod. Wrapper dans un helper conditionné par `__DEV__` :

```ts
// ~shared/utils/logger.ts
export const logError = (message: string, error?: Error) => {
  if (__DEV__) {
    console.error(message, error);
  }
};
```

Crashlytics, lui, est appelé dans tous les environnements (mais filtré côté Firebase si besoin).

```ts
try {
  return itemReducer(response);
} catch (error: any) {
  logError(`[Error] itemReducer: ${error.message}`, error);
  crashlytics.recordError(error, '[Error] itemReducer');
  throw new Error(translate('error.item.notFound'));
}
```
