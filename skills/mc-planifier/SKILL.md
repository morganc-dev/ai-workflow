---
name: mc-planifier
description: "Produit un plan d'implémentation à partir du besoin ou de la spec, après une collecte de contexte, sans écrire de code. À utiliser quand l'utilisateur lance le skill mc-planifier, ou demande de planifier ou de préparer une fonctionnalité ou une modification avant de la coder."
---

# Planifier une implémentation

Le plan dit quoi construire et dans quel ordre. Il reste dans la conversation et n'est écrit dans aucun fichier.

## Contexte

1. Relis la spec de chaque fonctionnalité touchée et le glossaire, s'ils ne sont pas déjà dans la conversation. Leurs chemins sont dans `doc/config.md`.
2. Lis les conventions des technologies touchées. Leurs chemins sont aussi dans `doc/config.md`.
3. Relève la version des dépendances touchées et le schéma réel des tables touchées. Utilise les outils déclarés dans le fichier d'infrastructure. Son chemin est dans `doc/config.md`.
4. Cherche dans le code ce qui se réutilise ou s'adapte proprement.

## Plan

1. **Résumé** : le besoin, en une ou deux phrases.
2. **Fichiers** : chaque fichier à créer ou à modifier, avec son rôle.
3. **Base de données** : les changements de schéma.
4. **Étapes** : ordonnées par dépendance. Chaque étape cite les règles qu'elle réalise, par leur référence.
5. **Tests** : un test par ligne d'exemple de la spec, avec sa référence, puis les tests de ce que la spec ne décrit pas.
6. **Points d'attention** : une phrase par risque.
7. **Questions** : ce qui reste ambigu.
8. **Commentaire du ticket** : les décisions prises, résumées pour le demandeur, sans détail technique. Seulement quand la demande vient d'un ticket.

Conclus : « Le plan est prêt. Dis-moi ce que tu veux ajuster, sinon lance le skill `mc-coder`. »

## Règles

- Ne code rien.
- Décris quoi faire, pas comment : ni pseudo-code, ni signature, ni extrait.
- Signale un pattern absent du projet, et justifie-le.
- Fais apparaître chaque règle touchée dans au moins une étape et un test.
- Sans spec, planifie à partir de la conversation.
- Poste le commentaire du ticket seulement sur le feu vert de l'utilisateur. Propose-le à nouveau quand le plan change.
- Signale une demande qui change une règle déjà écrite dans une spec. Recommande alors le skill `mc-specs`.
