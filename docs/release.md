# Release & distribution

Fastlane, signature iOS et Android, Firebase App Distribution, TestFlight, Play Store, version et build number.

## Règles en bref

- **Fastlane, lancé en local** (`bundle exec fastlane …`) — pas de `match`, pas d'EAS, pas de CI de livraison imposée
- Modèle de départ : [`templates/fastlane/`](../templates/fastlane/) — `Fastfile` + `Pluginfile`, à adapter, jamais réécrit de zéro
- **iOS signé par le compte Apple connecté dans Xcode** (signature automatique + `-allowProvisioningUpdates`) ; la clé API App Store Connect ne sert qu'à l'upload
- **Android signé par le keystore d'upload**, lu dans l'environnement ; sans lui le build release retombe sur le keystore debug, **avec avertissement** — jamais livré sur un store
- Secrets **hors du repo** : `.p8`, JSON du service account Play, mots de passe du keystore → `fastlane/.env` (ignoré) et chemins vers `~/…`
- Chaque lane **vérifie avant de builder** : fichier `.env.<env>`, accès Firebase, clés, keystore, numéro de build au-dessus du dernier envoyé
- Version et build number **uniquement via `bump_version`** : aligne `package.json`, `build.gradle`, projet Xcode, puis commite `🚀 Upgrades to vx.y.z - build N`
- Les stores reçoivent un **brouillon sans soumission** : la mise en review reste un geste humain dans la console

---

## Installation

Dans le `Gemfile` du template (celui de CocoaPods), avec une **borne basse** :

```ruby
gem 'fastlane', '>= 2.230'

plugins_path = File.join(File.dirname(__FILE__), 'fastlane', 'Pluginfile')
eval_gemfile(plugins_path) if File.exist?(plugins_path)
```

Sans la borne, Bundler concilie `fastlane` avec les pins CocoaPods du template (`xcodeproj < 1.26.0`, `activesupport`…) en remontant jusqu'à un `fastlane_core` 0.6 de 2014, qui échoue à compiler `nokogiri` 1.6 — `bundle install` casse sur une erreur d'extension native sans rapport apparent.

Les gems s'installent dans `vendor/bundle` (`.bundle/config` du template), et celles de Fastlane embarquent du JS : ajouter `ignorePatterns: ['vendor/']` au `.eslintrc.js` du projet, sinon `yarn lint` remonte des centaines d'erreurs sur ces fichiers.

Puis copier `templates/fastlane/` dans `fastlane/`, remplacer `MonProjet` / `com.monprojet` / `monprojet`, retirer les environnements absents, `bundle install`, et vérifier que le `Fastfile` se charge :

```sh
bundle exec fastlane lanes
```

Fichiers :

| Fichier | Versionné | Rôle |
| --- | --- | --- |
| `fastlane/Fastfile` | oui | Lanes |
| `fastlane/Pluginfile` | oui | `fastlane-plugin-firebase_app_distribution` |
| `fastlane/README.md` | oui | Écrit à la main (commandes, mise en place, pièges) — `skip_docs` dans `before_all` empêche Fastlane de l'écraser |
| `fastlane/.env.example` | oui | Noms des variables, sans valeurs |
| `fastlane/.env` | **non** | Valeurs locales, chargé seul par Fastlane |
| `fastlane/*-service-account.json` | **non** | À ranger hors du repo de toute façon |

`.gitignore` : `fastlane/*-service-account.json` en plus des lignes Fastlane du template. Le motif `.env*` / `!.env.example` d'[`environment.md`](./environment.md#fichiers-env) couvre déjà `fastlane/.env` et laisse passer `fastlane/.env.example`.

## Lanes

| Commande | Effet |
| --- | --- |
| `fastlane bump_version [version:x.y.z]` | Build +1 sur les deux plateformes (et version), commit de bump |
| `fastlane android deploy env:<env>` | APK release arm64 → Firebase App Distribution |
| `fastlane ios deploy env:<env>` | IPA ad hoc → Firebase App Distribution |
| `fastlane android build_bundle` | AAB prod signé, sans upload |
| `fastlane android deploy_play_store` | AAB prod → Play Store, test interne, brouillon |
| `fastlane ios deploy_testflight` | Build prod → TestFlight, sans attendre le traitement |

L'argument s'appelle `env:` sur les deux plateformes : c'est l'environnement d'[`environment.md`](./environment.md), pas un flavor Android. Le `Fastfile` ne connaît les environnements que par une table unique (`ENVIRONMENTS` : bundle id, scheme) — ajouter un environnement = une ligne.

Fiches des stores (textes, captures) : lanes `download_metadata` / `upload_metadata` à ajouter quand la fiche vit dans le repo, sur le modèle de La Bombinette. Pas avant : une lane d'upload pointée sur un dossier vide **efface** la fiche en ligne.

### Vérifier avant de builder

Un build release prend plusieurs minutes ; un upload qui échoue derrière pour une clé manquante est le pire cas. Chaque lane échoue **avant** `gradle` / `build_app` :

- `.env.<env>` présent à la racine — `react-native-config` retombe sinon sur `.env` sans un mot
- Accès Firebase : `firebase_app_distribution_get_latest_release(app:)` échoue sur une session expirée ou un compte sans accès
- Numéro de build : `latest_testflight_build_number` / `google_play_track_version_codes` (tous les tracks), comparés au build local
- Keystore : présent, mots de passe et alias valides, vérifiés par `keytool -certreq` (qui a besoin de la clé privée) sans rien écrire

### Pièges du `Fastfile`

- **Deux répertoires courants** : le Ruby du `Fastfile` (`File.read`, `sh`) tourne dans `fastlane/`, les actions (`gradle`, `build_app`, `git_commit`, `get_info_plist_value`) à la racine du projet. Passer par un helper `project_path` pour le Ruby, des chemins relatifs à la racine pour les actions
- **App ID Firebase lus dans les fichiers de config**, jamais recopiés dans `.env` : `google-services.json` (client dont le `package_name` est le bundle id de l'environnement) et `GoogleService-Info.plist` (`GOOGLE_APP_ID`)
- `fastlane deliver download_*` ne prend pas de clé API depuis un `.p8` : la lane `download_metadata` passe par `Deliver::Setup` (cf. La Bombinette)
- `deliver` avec une clé API : `run_precheck_before_submit: false`, precheck refuse les clés API sur une app avec achats intégrés

## Signature iOS

Signature **automatique** sur la target app, *Team* renseigné sur **toutes** les configurations (`Debug-*` et `Release-*`). Les lanes passent `xcargs: '-allowProvisioningUpdates'` : Xcode crée ou met à jour certificat et profils avec le compte connecté dans **Xcode → Settings → Accounts**.

- Ce compte doit pouvoir obtenir un **certificat de distribution** (rôle Admin, ou accès aux certificats gérés dans le cloud). La clé API, en rôle **Gestionnaire d'apps**, n'y a pas accès : elle ne signe rien
- **Ad hoc** (`ios deploy`) : seuls les appareils enregistrés sur le compte Developer installent l'IPA. Un nouvel appareil = l'enregistrer, puis relancer la lane : Xcode régénère le profil
- **TestFlight** : `upload_to_testflight` avec la clé API (`app_store_connect_api_key`, `.p8` dans `~/.appstoreconnect/private_keys/`), `skip_waiting_for_build_processing: true`
- L'app doit exister dans App Store Connect avant le premier upload

Pas de `match` : il sert à partager des certificats entre machines et CI. En local avec un compte Admin, Xcode le fait seul, sans repo de certificats à maintenir.

## Signature Android

Le keystore d'upload est lu dans l'environnement par `android/app/build.gradle` — Fastlane y propage `fastlane/.env` :

```groovy
def releaseKeystorePath = System.getenv('ANDROID_UPLOAD_STORE_FILE')
def releaseKeystore = releaseKeystorePath
    ? rootDir.parentFile.toPath().resolve(releaseKeystorePath).toFile()
    : file('release-monprojet.keystore')
def hasReleaseSigning = releaseKeystore.exists() && System.getenv('ANDROID_UPLOAD_STORE_PASSWORD') != null

android {
    signingConfigs {
        debug { /* template */ }
        if (hasReleaseSigning) {
            release {
                storeFile releaseKeystore
                storePassword System.getenv('ANDROID_UPLOAD_STORE_PASSWORD')
                keyAlias 'monprojet'
                keyPassword System.getenv('ANDROID_UPLOAD_KEY_PASSWORD')
            }
        }
    }
    buildTypes {
        release {
            if (hasReleaseSigning) {
                signingConfig signingConfigs.release
            } else {
                logger.warn('WARNING: release build signed with the DEBUG keystore — do not distribute this build.')
                signingConfig signingConfigs.debug
            }
            // minify / shrink : cf. build-release.md
        }
    }
}
```

- Le repli sur le keystore debug garde `yarn android:prod --mode=prodRelease` utilisable sur une machine sans keystore ; un APK Firebase de test peut en sortir. Les lanes store (`build_bundle`, `deploy_play_store`) refusent de builder sans keystore valide
- Mots de passe **jamais** dans `build.gradle` ni `gradle.properties` du repo
- Keystore PKCS12 (`keytool -genkeypair -storetype PKCS12 … -alias monprojet`) : mot de passe de clé = mot de passe du store. **Sauvegardé hors du repo** : le perdre oblige à demander à Google une réinitialisation de la clé d'upload
- Service account Play (JSON) : Google Cloud → IAM → Service accounts → Keys, puis invité dans la Play Console en **Release manager** (et « Gérer la présence sur le Play Store » pour les fiches)
- **Première release** : Google refuse les uploads par API tant qu'aucune version n'est publiée — premier AAB (`build_bundle`) uploadé à la main

## Firebase App Distribution

- Authentification : la session `npx firebase-tools login` du développeur, rien à configurer dans `fastlane/.env`
- Un groupe de testeurs par projet (`FIREBASE_TESTERS_GROUP`), créé dans la console avant le premier envoi
- APK Android limité à `arm64-v8a` (`-PreactNativeArchitectures=arm64-v8a`) : build plus court, et couvre les appareils de test actuels
- Notes de version générées : `v1.2.0 - build 42 (preprod)`

## Version et build number

`bump_version` est la seule façon de changer version ou build :

- Même **version `x.y.z`** sur `package.json`, `versionName` et `MARKETING_VERSION` — semver imposé par `package.json`. La version du template (`1.0`) ne l'est pas : le premier passage exige `version:x.y.z`
- Même **build number** sur `versionCode` et `CURRENT_PROJECT_VERSION` : le plus haut des deux + 1, jamais remis à zéro entre versions
- Refuse de tourner si ces fichiers ont des modifications non commitées (le commit prend les fichiers entiers)
- Commit au format de [`git-workflow.md`](./git-workflow.md#commits-de-release-bump-de-version), sur la `release/*` ou le `hotfix/*` ; un build refusé par un store se re-bumpe par un nouveau passage
