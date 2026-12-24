---
name: mc-pr
description: "Publie le travail de la branche : commit ce qui reste, pousse la branche et ouvre la pull request selon la convention Git du projet. À utiliser quand l'utilisateur lance le skill mc-pr, ou demande d'ouvrir, de créer ou de préparer une pull request."
---

# Ouvrir une pull request

La pull request publie le travail auprès de l'équipe. Le skill suit la convention Git du projet pour le commit, le titre et la description.

## Avant de publier

1. Lis la convention Git. Son chemin est dans `doc/config.md`. Elle déclare la branche principale des pull requests.
2. Lis l'hébergeur du dépôt et son outil dans le fichier d'infrastructure. Son chemin est aussi dans `doc/config.md`.
3. Arrête-toi quand la branche en cours est la branche principale.
4. Lance la suite de tests. Arrête-toi quand elle échoue.
5. Signale un constat bloquant de la relecture resté ouvert, et attends la décision de l'utilisateur.

## Déroulé

1. Commit les fichiers restants de la demande, en un seul commit.
2. Lis les commits et le diff de la branche par rapport à la branche principale.
3. Rédige le titre et la description de la pull request.
4. Pousse la branche et ouvre la pull request vers la branche principale. Ouvre-la prête à relire, jamais en brouillon.
5. Conclus par le lien de la pull request.

## Règles

- N'écris dans la description que ce que le diff ou la conversation attestent.
- Ne commit pas un fichier étranger à la demande. Arrête-toi et signale-le.
- Passe la description à l'outil avec de vrais sauts de ligne.
- Ne force jamais un push.
- Ne fusionne jamais la pull request.
