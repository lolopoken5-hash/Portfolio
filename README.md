# Portfolio

Portfolio statique construit avec `index.html`.

## Déploiement Netlify

Importer ce dépôt dans Netlify. Le fichier `netlify.toml` configure la génération du dossier `dist` et son publication. Chaque push sur la branche principale déclenchera une nouvelle publication.

## Déploiement GitHub Pages

Le workflow `.github/workflows/deploy-pages.yml` publie `index.html` sur GitHub Pages à chaque push sur `main`.

Dans les paramètres du dépôt, choisir **Settings > Pages > Build and deployment > Source > GitHub Actions**. L'adresse du site sera disponible dans cette page après la première exécution réussie du workflow.

Le projet Persona 3 de référence est exclu du dépôt et du site publié ; seuls les fichiers du portfolio sont déployés.
