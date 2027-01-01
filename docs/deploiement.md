# Déploiement

Le site est publié sur GitHub Pages par le workflow [`deploy.yml`](../.github/workflows/deploy.yml).

- **Sur `main`** : chaque modification construit et publie le site, sans action manuelle.
- **Sur une pull request** : le site est construit pour vérifier que tout fonctionne, mais il n'est pas publié.

Suivre l'avancement : [onglet Actions](https://github.com/Slashgear/becbec/actions/workflows/deploy.yml). Le bouton **Run workflow** permet de relancer une publication.

## Construire le site en local

```bash
bun install
bun run build     # génère dist/
bun run preview   # affiche le résultat
```

## Outils

| Outil | Rôle |
|-------|------|
| [Astro](https://astro.build) | Générateur de site statique |
| [Bun](https://bun.sh) | Gestionnaire de paquets |
| [@astrojs/sitemap](https://docs.astro.build/en/guides/integrations-guide/sitemap/) | Génération du sitemap |
| [@rollup/plugin-yaml](https://github.com/rollup/plugins/tree/master/packages/yaml) | Import des fichiers YAML |
