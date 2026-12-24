# Conventions TypeScript

- Utilise les types fournis par les bibliothèques avant d'en définir de nouveaux.
- Dérive un type existant plutôt que de dupliquer une structure.
- Type explicitement toute donnée externe : réponses d'API, paramètres de route, données stockées.
- Garde un seul type pour un payload d'API et son modèle interne tant que leurs structures coïncident.
- Remplace `any` par `unknown`, puis affine le type.
- Justifie chaque assertion de type (`as`, `!`) par le code qui l'entoure.
- Fie-toi à l'inférence plutôt que de créer une interface par objet.
- Ne relâche jamais les options du compilateur.

## Tests

- Écris les tests avec `<à compléter>`.

## Qualité

- Formate le code avec `<à compléter>` : `<à compléter>`.
- Analyse le code avec `<à compléter>` : `<à compléter>`.
- Vérifie les types : `<à compléter>`.
- Maintiens la couverture de code au-dessus de `<à compléter>` % : `<à compléter>`.
- Audite les dépendances : `<à compléter>`.
