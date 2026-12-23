# Conventions Git

- Écris les commits et les pull requests en français.
- Emploie les types de Conventional Commits : `feat`, `fix`, `refactor`, `test`, `docs` et `chore`.
- Ne mentionne jamais l'agent IA dans un commit ou une pull request.

## Branche

- La branche principale est `<à compléter>`.
- Crée une branche depuis la branche principale, et ouvre sa pull request vers elle.
- Ne pousse jamais directement sur la branche principale.
- Nomme une branche `<type>/<description>`, en kebab-case et sans accent : `feat/invitation-utilisateur`.
- Ne réécris jamais l'historique d'une branche déjà poussée.

## Commit

- Écris un message de commit sous la forme `<type>: <description>` : `feat: ajoute l'invitation d'un utilisateur`.
- Écris la description à l'impératif, sans majuscule initiale ni point final, en moins de 72 caractères.
- Explique le pourquoi dans le corps du message, en deux ou trois phrases, quand le titre ne suffit pas.
- Limite un commit à un seul changement cohérent, dont les tests passent.
- Cible les fichiers d'un commit. N'utilise jamais `git add .`.

## Pull request

- Titre une pull request comme un commit.
- Décris dans une pull request ce qui change, puis pourquoi, puis ce qui reste à vérifier à la main. Reste bref.
- Écris dans la description chaque décision prise pendant la session qui explique un choix du code.
- Cite les règles de spec touchées par leur référence : `utilisateur-gestion-R3`.
- Rattache le ticket en fin de description : `<à compléter>`.
