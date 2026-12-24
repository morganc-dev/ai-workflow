---
name: mc-qualite
description: "Lance les contrôles de qualité de chaque technologie touchée, tels que les conventions du projet les déclarent : formatage, analyse statique, types, couverture de tests et audit des dépendances. À utiliser quand l'utilisateur lance le skill mc-qualite, demande de lancer le linter, l'analyse statique ou la couverture, ou à la fin d'un développement une fois le code simplifié et audité."
---

# Contrôler la qualité

Les contrôles valident l'état final du code. Ils passent donc en dernier.

## Déroulé

1. Liste les technologies touchées par le code écrit dans la session. Hors session, pars du diff de la branche.
2. Lis la section « Qualité » de la convention de chaque technologie. Leurs chemins sont dans `doc/config.md`.
3. Lance chaque commande déclarée.
4. Corrige le code jusqu'à ce que chaque commande passe, sauf l'audit des dépendances. En lecture seule, rapporte les échecs sans corriger.
5. Relance la suite de tests après tes corrections.
6. Rends compte : chaque commande lancée, son résultat et la couverture obtenue.

## Règles

- Ne contourne aucun contrôle : ni exclusion, ni règle ignorée, ni test désactivé, ni seuil abaissé.
- Écris un test utile pour remonter la couverture. Il vérifie un résultat métier, comme le demande la convention de test.
- Signale une convention sans section « Qualité », ou dont une commande reste à compléter. Ne devine pas la commande.
- Signale un contrôle que tu ne peux pas faire passer. Ne le masque pas.
- Arrête-toi quand l'audit des dépendances relève une faille. Rapporte le paquet, la faille et la version qui la corrige, puis attends la décision de l'utilisateur.
- Ne mets jamais une dépendance à jour de toi-même.
