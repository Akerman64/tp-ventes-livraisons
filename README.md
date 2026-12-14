# TP ventes et livraisons

Réponses aux exercices dans `notebooks/solution_livraisons.ipynb`.
L'énoncé original est conservé dans `notebooks/exercice_livraisons.ipynb`.

## Lancer le TP

Avec Docker Desktop démarré, depuis ce dossier :

```bash
docker compose build
docker compose pull mongo
docker compose up -d --no-build --pull never
```

Ouvrir http://localhost:28888 et choisir `notebooks/solution_livraisons.ipynb`.
Les cellules se lancent dans l'ordre. Les réponses et graphiques sont affichés dans le notebook.
Les données ne sont pas incluses dans le dépôt. Copier le dossier `data/` de l’archive du TP `Commandes.rar` à la racine du projet avant de lancer les calculs.

Le calcul utilise le cluster Spark fourni. Son interface est sur http://localhost:28080 après le démarrage de Docker. Cette adresse est locale : chaque personne doit lancer le projet sur son ordinateur pour accéder à son Spark Master.
La dernière question contient la proposition de collections MongoDB demandée.

Pour arrêter :

```bash
docker compose down
```
