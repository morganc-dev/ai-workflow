# Conventions Vue 3

## Composants

- Écris des composants en fichier unique, avec `<script setup>` et la Composition API.
- Nomme les composants en PascalCase et les composables avec le préfixe `use`.
- Déclare chaque prop et chaque événement émis.
- Gère les états de chargement, d'erreur et de contenu vide dans tout composant qui reçoit des données.
- Étends un composant de bibliothèque par ses variantes et ses jetons de thème, sans réécrire ses classes.

## Logique

- Place la logique métier et les appels API dans un service ou un composable, jamais dans un template ni un router guard.
- Extrais un composable pour une logique réutilisée par plusieurs composants.

## Tests

- Écris les tests des composants et des composables avec `<à compléter>`.

## Qualité

- Vérifie les types des composants : `<à compléter>`.
- Maintiens la couverture des composants et des composables au-dessus de `<à compléter>` % : `<à compléter>`.
