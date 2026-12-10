# KwikTalk Docs

> Documentation officielle de **KwikTalk**, site bilingue **fr/en** construit avec
> [Docus](https://docus.dev) (Nuxt 4 + `@nuxt/content`).

Parcours complet de l'utilisateur : création de compte, connexion WhatsApp,
campagnes, boîte de réception, chatbot, facturation, API et webhooks —
50 pages (25 par langue), publiques + rôle `user`.

## ✨ Fonctionnalités

- 🌍 **Bilingue** — français et anglais, mêmes slugs dans les deux langues
- 🔍 **Recherche plein texte** par langue (`Ctrl+K`)
- 🌙 **Mode sombre / clair** intégré
- 📱 **Responsive** — mobile first
- ⚡ **Statique** — toutes les pages sont prerendered au build, servi par nginx
- 🖼️ **Captures d'écran** dans `public/images/` (anonymisées)

## 🚀 Démarrage

```bash
npm install
npm run dev
```

Le site tourne sur `http://localhost:3000` :

| Route | Contenu |
|---|---|
| `/` | redirection i18n |
| `/fr` | accueil français |
| `/en` | accueil anglais |

## 📁 Structure du projet

```
kwiktalk-docs/
├── content/
│   ├── fr/                     # Contenu français
│   │   ├── index.md            # Accueil
│   │   ├── 1.start/            # Démarrage
│   │   │   ├── .navigation.yml # Titre de section dans la sidebar
│   │   │   └── 1.presentation.md
│   │   ├── 2.daily/            # Au quotidien
│   │   ├── 3.billing/          # Compte et facturation
│   │   ├── 4.help/             # Aide
│   │   └── 5.developers/       # Développeurs (API, webhooks)
│   └── en/                     # Mêmes chemins, slugs identiques
├── public/
│   └── images/                 # Captures utilisées dans le contenu
├── docker/                     # Configuration nginx
├── app.config.ts               # En-tête « KwikTalk »
├── nuxt.config.ts              # i18n, prerender, site.url
├── Dockerfile                  # Build statique + nginx (déploiement Dokploy)
└── package.json
```

### Règles de contenu

- **Les deux locales partagent exactement les mêmes chemins** : un slug divergent
  en `fr` ou `en` donne un 404 au clic sur le sélecteur de langue.
- Les fichiers sont numérotés (`1.presentation.md`) ; le préfixe n'apparaît pas
  dans l'URL (`1.start/4.connect-whatsapp.md` → `/fr/start/connect-whatsapp`).
- Chaque dossier de section contient un `.navigation.yml` (`title:`), sinon la
  sidebar affiche le nom de dossier brut.
- **Jamais de `index.md`** dans un sous-dossier de `content/<locale>/` : Docus le
  réserve à la racine et renvoie un 404 pour `<section>/index.md`.
- Guillemeter toute valeur de frontmatter contenant ` : `, sinon le prerender
  échoue en 500 et la page manque au build.

## 🛠 Commandes

| Tâche | Commande |
|---|---|
| Développement | `npm run dev` |
| Build de production | `npm run build` |
| Image Docker | `docker build --pull=false --provenance=false --sbom=false -t devmaster2023/kwiktalk-docs:vN -f Dockerfile .` |

Pas de linter, ni typecheck, ni test runner : la preuve qu'un changement marche,
c'est un build vert puis le site qui répond (voir [`.ai-memory/tests.md`](.ai-memory/tests.md)).

## 🚀 Déploiement

Le build se fait **dans le `Dockerfile`** (étage `build` → prerender, puis
`nginx:alpine`). Un `git push` sur `main` déclenche le déploiement automatique
sur **Dokploy**.

⚠️ Le prerender demande ~2 Go de RAM : **ne jamais builder sur le VPS** (le build
reste `running` indéfiniment sans erreur). Voir [`.ai-memory/`](.ai-memory/index.md).

## 📖 Documentation

- [Docus](https://docus.dev) — le thème utilisé
- [Nuxt Content](https://content.nuxt.com) — le moteur de contenu
- Mémoire du projet : [`.ai-memory/`](.ai-memory/index.md)

## 📄 Licence

[MIT License](https://opensource.org/licenses/MIT)
