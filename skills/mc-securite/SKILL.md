---
name: mc-securite
description: "Audite le code récemment écrit pour y trouver des failles de sécurité : autorisation, entrées, injection, exposition de données et secrets. À utiliser quand l'utilisateur lance le skill mc-securite, demande un audit ou une vérification de sécurité, ou à la fin d'un développement avant les contrôles de qualité."
---

# Auditer la sécurité

L'audit cherche les failles réelles du code, et il n'en invente aucune.

## Périmètre

- Traite le code écrit dans la session. Hors session, traite le diff de la branche.
- Suis une donnée de son entrée jusqu'à son usage, même hors du périmètre.
- Élargis le périmètre seulement sur demande.

## Ce que tu cherches

### Autorisation

- Une route ou une action accessible sans authentification.
- Une opération sensible sans contrôle du droit de l'utilisateur.
- Un accès à une ressource sans vérifier qu'elle appartient à l'utilisateur.

### Entrées

- Une donnée de l'utilisateur employée sans validation.
- Une donnée de l'utilisateur écrite en masse dans un objet persistant.
- Un fichier reçu sans contrôle de son type et de sa taille.

### Injection

- Une requête construite par concaténation.
- Une donnée affichée sans échappement.
- Une commande système qui contient une donnée de l'utilisateur.

### Exposition

- Un champ sensible renvoyé dans une réponse.
- Une donnée sensible écrite dans un journal.
- Un secret écrit dans le code.

### Conventions

- Un écart avec une règle de sécurité d'une convention : validation, autorisation ou échappement.

### Configuration

- Une protection du framework désactivée.
- Une route sensible sans limite de débit.

## Déroulé

1. Lis le code du périmètre et les conventions des technologies touchées. Leurs chemins sont dans `doc/config.md`.
2. Rapporte chaque faille dans un tableau : numéro, fichier et ligne, sévérité, problème, correction.
3. Corrige chaque faille, avec un test qui la couvre. En lecture seule, ne corrige rien.
4. Relance la suite de tests après tes corrections.

Classe la sévérité en critique, haute, moyenne ou basse. Dis clairement quand tu ne trouves aucune faille.

## Règles

- Ne rapporte une faille qu'après avoir lu le chemin de la donnée. Ne la suppose jamais.
- Arrête-toi et pose la question quand la correction change une règle de la spec ou le plan.
- N'écris jamais un secret dans ton compte rendu.
