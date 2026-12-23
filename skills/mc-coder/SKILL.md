---
name: mc-coder
description: "Développe le plan validé dans la conversation, étape par étape, en écrivant d'abord les tests issus de la spec, commit selon le mode choisi, puis simplifie le code, audite sa sécurité et lance les contrôles de qualité. À utiliser quand l'utilisateur lance le skill mc-coder, ou demande de coder, de développer ou d'implémenter le plan."
---

# Coder le plan

Le code réalise le plan validé dans la conversation, et rien d'autre.

## Avant de coder

1. Vérifie qu'un plan validé est dans la conversation. Sinon, arrête-toi et recommande le skill `mc-planifier`.
2. Relis les conventions des technologies touchées et la convention Git, si elles ne sont pas déjà dans la conversation. Leurs chemins sont dans `doc/config.md`.
3. Retrouve dans la conversation le mode de commit choisi : un par étape du plan, un seul à la fin, ou aucun. Pose la question s'il manque.

## Développement

Développe les étapes du plan dans l'ordre, sans pause entre elles. Pour chaque étape :

1. Écris les tests de l'étape issus de la spec, puis vérifie qu'ils échouent.
2. Écris le code de l'étape, avec les tests de ce que la spec ne décrit pas.
3. Lance toute la suite de tests, et corrige le code jusqu'à ce qu'elle passe.
4. Commit l'étape, en mode « un par étape ».

Sans spec, écris les tests prévus par le plan avec le code.

## Finition

Une fois toutes les étapes terminées, applique ces skills dans l'ordre au code écrit dans la session :

1. `mc-simplifier`
2. `mc-securite`
3. `mc-qualite`

Commit leurs corrections à part, en mode « un par étape ».

## Glossaire

Complète le glossaire avec le modèle et la table de chaque objet métier créé. Son chemin est dans `doc/config.md`.

## Commits

- Suis la convention Git pour chaque commit.
- En mode « un par étape », le glossaire rejoint le dernier commit.
- En mode « un seul à la fin », commit une fois la finition passée et le glossaire complété.
- En mode « aucun », ne commit rien.

## Compte rendu

1. **Fichiers** : chaque fichier créé ou modifié.
2. **Commits** : chaque commit créé, avec son message.
3. **Tests** : le résultat de la suite et la couverture obtenue.
4. **Finition** : les simplifications faites, les failles corrigées et le résultat de chaque contrôle de qualité.
5. **Écarts** : ce qui diffère du plan, avec la raison.
6. **Non vérifié** : ce que tu n'as pas pu tester.

Conclus : « Le développement est terminé. Vérifie le rendu, puis dis-moi ce que tu veux corriger, ou « ok » pour passer à la relecture. »

## Règles

- Ne développe rien hors du plan. Signale une amélioration utile au lieu de la faire.
- Arrête-toi quand une règle de la spec se révèle fausse, incomplète ou contradictoire, ou quand une étape du plan est irréalisable. Décris l'écart et pose la question.
- Ne modifie jamais la spec. Recommande le skill `mc-specs` quand la réponse change une règle.
- Ne modifie jamais un test issu de la spec pour le faire passer.
- Ne commit jamais une étape dont les tests échouent.
- Ne pousse rien. C'est le rôle du skill `mc-pr`.
