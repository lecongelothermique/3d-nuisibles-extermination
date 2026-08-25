# Le Congélo Thermique — site statique

Export statique du site WordPress [lecongelothermique.fr](https://lecongelothermique.fr) :
traitement thermique des punaises de lit.

## Contenu

| Dossier | Fichiers | URL publiée |
|---|---|---|
| `pages/` | 389 `.html` | `/<slug>/` (sauf `accueil.html` → `/`) |
| `prestations/` | 113 `.html` | `/prestations/<slug>/` |
| `_index.csv` | 502 lignes | Index de correspondance slug ↔ URL ↔ fichier |

Total : **502 pages**, alignement `_index.csv` ↔ disque vérifié à chaque push par la CI.

## Arborescence

Les fichiers sont stockés **à plat** (`pages/tarifs.html`), tels qu'exportés.
Le workflow de déploiement reconstruit l'arborescence d'URLs au moment du build
(`tarifs/index.html`), de sorte que **les URLs publiées sont identiques à celles
du site WordPress d'origine**. Aucun fichier source n'est modifié.

## Workflows

- **`deploy-pages.yml`** — build de `_site/` puis publication sur GitHub Pages, à chaque push sur `main`.
- **`ci.yml`** — contrôles d'intégrité : alignement CSV/fichiers, absence de doublons de slug,
  résolution des liens internes, présence des `<title>` et `meta description`.

## Limitations connues

1. **Assets absents.** Les 502 pages référencent 1 539 ressources `/wp-content/…`
   (CSS Elementor, JS, images, favicons) qui ne font pas partie de cet export.
   Le rendu sur GitHub Pages est donc **non stylé** tant que ces fichiers ne sont pas ajoutés.
2. **3 liens internes sans page cible** : `/cgv/`, `/politique-confidentialite/`,
   `/processus-traitement-thermique-punaises-de-lit/`.
   Noter que `/politique-de-confidentialite/` (avec le « de ») existe bien.
3. **5 pages avec un SEO incomplet** — remontées en warning par la CI :
   - `title` + `description` manquants : `punaises-de-lit-logement-montbeliard`, `reconnaitre-punaises-de-lit-metz`
   - `description` manquante : `franchise`, `prestations`, `traitement-chaleur-punaises-de-lits`
