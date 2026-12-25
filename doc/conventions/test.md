# Conventions de test

- Écris un test par ligne d'exemple de la spec.
- Teste aussi ce que la spec ne décrit pas : erreurs techniques et logique interne.
- Écris un test fonctionnel pour un comportement visible par l'utilisateur, et un test unitaire pour une logique métier isolée.
- Teste les comportements et les contrats observables, pas ce que le framework garantit déjà.
- Vérifie un résultat métier dans chaque test, pas seulement l'absence d'erreur.
- Ne vérifie jamais un libellé exact de l'interface.
- Nomme un test d'après le comportement observé, pas d'après l'implémentation.
- Range les tests issus d'une spec dans un groupe nommé d'après elle : `utilisateur-gestion`.
- Commence le nom d'un test issu de la spec par l'identifiant de sa règle : `R7`.
- Valide un changement d'interface dans le navigateur, et signale ce qui n'a pas été testé.
