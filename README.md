# Toon Tracker

Pour suivre les films que tu as vus : Disney, Pixar, Marvel, Star Wars, DreamWorks, Ghibli et d'autres.
Le site marche sur ordinateur et sur téléphone, et peut s'installer comme une application, utilisable hors-ligne (PWA).

👉 **https://toon-tracker.pages.dev**

Au menu : plus de 700 films avec leur affiche et leur fiche, les sagas, les Grands Classiques Disney, des filtres, des statistiques, des badges,
un tirage au hasard, et la synchro entre appareils avec un simple code, sans compte.
Ta progression reste dans le navigateur, sauf si tu actives la synchro.

## En local

Il te faut Node.js 20 ou plus.

```bash
npm install
npm run dev
```

## Ajouter des films

- **Un film** : mets son affiche dans `public/posters/` et ajoute le film à la fin de `src/data/movies.json`.
  Lance ensuite `npm run optimize-images`, puis `npm run fetch-details`.
- **Tout un studio** : lance `node scripts/import-studio.mjs <id TMDB> <catégorie>` pour voir l'aperçu.
  Ajoute `--apply <dossier>` pour ajouter vraiment les films.

Les fiches des films viennent de TMDB. Pour les récupérer, il faut une clé d'API à mettre dans `.env.local` (`TMDB_API_KEY=...`).
Si un film est mal reconnu, corrige-le dans `scripts/tmdb-overrides.json`.

## Mise à jour automatique

Tous les lundis, une tâche GitHub ouvre une pull request avec les nouveaux films et les dates mises à jour.
Pour mettre le site à jour, il suffit de la fusionner.
Pour qu'un film ne soit plus jamais ajouté, mets-le dans le `exclude` de `scripts/studios.json`.

À faire une seule fois sur GitHub :
- ajouter le secret `TMDB_API_KEY` ;
- autoriser GitHub Actions à créer des pull requests.

## Hébergement

Le site est sur Cloudflare Pages : chaque push sur `main` le redéploie.
La synchro passe par `functions/api/sync/` et une base D1 reliée sous le nom `DB`.

*Ce site utilise l'API TMDB sans être approuvé ni certifié par TMDB.*
