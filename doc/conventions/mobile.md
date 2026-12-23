# Conventions mobile

- Ne présume pas qu'une API navigateur se comporte de la même façon sur Android et sur iOS. Vérifie le plugin du shell avant de l'utiliser.
- Encapsule chaque fonctionnalité native dans un wrapper. N'appelle jamais un plugin directement.
- Ne place aucun secret dans le bundle frontend ni dans la configuration du shell. Le backend les stocke.
- Signale toute modification à valider sur un appareil ou un émulateur, et précise si la validation a été faite.
