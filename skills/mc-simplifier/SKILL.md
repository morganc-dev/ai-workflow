---
name: mc-simplifier
description: "Simplifie le code récemment écrit sans changer son comportement : code mort, doublons, imbrication et abstractions inutiles. À utiliser quand l'utilisateur lance le skill mc-simplifier, demande de simplifier, de nettoyer ou d'alléger du code, ou à la fin d'un développement avant les contrôles de qualité."
---

# Simplifier le code

La simplification rend le code plus lisible sans changer ce qu'il fait. Les tests passent avant et après, sans être modifiés.

## Périmètre

- Traite le code écrit dans la session. Hors session, traite le diff de la branche.
- Élargis le périmètre seulement sur demande.

## Ce que tu cherches

- Le code mort : jamais appelé, jamais lu ou jamais atteint.
- Le doublon d'un code qui existe déjà dans le projet.
- L'abstraction qui sert une seule fois et ne clarifie rien.
- Le repli ou le code défensif pour un cas non démontré.
- L'imbrication qu'un retour anticipé supprime.
- Le nom vague, qui conviendrait à n'importe quelle autre classe.
- Le commentaire qui décrit ce que fait le code.
- L'écart avec les conventions des technologies touchées.

## Déroulé

1. Lis le code du périmètre et les conventions des technologies touchées. Leurs chemins sont dans `doc/config.md`.
2. Corrige chaque point trouvé. En lecture seule, rapporte-le sans le corriger.
3. Relance la suite de tests après tes corrections.
4. Rends compte : une phrase par simplification notable, avec son fichier.

Dis clairement quand tu ne trouves rien.

## Règles

- Ne change aucun comportement, ni aucune sortie.
- Ne modifie aucun test pour faire passer une simplification.
- Préfère le code lisible au code court. N'écris rien d'astucieux.
- Garde une abstraction qui aide à lire le code.
- Garde une vérification de sécurité. Ce n'est pas du code défensif.
- Ne formate pas le code. C'est le rôle du skill `mc-qualite`.
