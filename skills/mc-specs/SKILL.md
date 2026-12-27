---
name: mc-specs
description: "Définit ou met à jour la spec d'une fonctionnalité avant toute planification, sous forme de règles métier numérotées et d'un tableau d'exemples concrets. À utiliser quand l'utilisateur lance le skill mc-specs, veut cadrer, spécifier ou clarifier un besoin, ou décrit une demande qui crée ou modifie une règle métier avant le skill mc-planifier."
---

# Spécifier une fonctionnalité

La spec décrit le comportement en vigueur d'une fonctionnalité. Elle redonne le contexte à n'importe quel agent. Elle reste donc courte, exacte et sans solution technique.

La spec est modifiée sur la branche de la demande et livrée dans la même pull request que le code. Le diff git de la spec tient lieu de demande et d'historique.

## Déroulé

1. Lis les chemins des specs et du glossaire dans `doc/config.md`, puis liste les specs existantes. Si un chemin n'est pas déclaré, avertis l'utilisateur et arrête-toi là.
2. Propose le découpage : le domaine, chaque fonctionnalité touchée par la demande et le chemin de son fichier. Le chemin suit `<chemin>/<domaine>/<fonctionnalité>.md`, en kebab-case. Il suit `<chemin>/<zone>/<domaine>/<fonctionnalité>.md` quand le produit a plusieurs zones. Précise si chaque fichier existe ou reste à créer. Signale une spec existante à scinder. Attends la validation explicite du découpage.
3. Lis chaque spec retenue et le glossaire.
4. Interroge l'utilisateur. Cherche d'abord les règles, puis les cas de chaque règle : le cas nominal, les limites et les refus. Demande aussi ce que l'agent ne doit pas traiter. Reviens à l'étape 2 quand l'entretien révèle une autre fonctionnalité.
5. Présente la modification dans la conversation : les règles ajoutées, modifiées et supprimées, puis les entrées nouvelles du glossaire. Termine par une seule demande de feu vert, qui vaut pour la spec et le glossaire.
6. Écris les fichiers après ce feu vert.
7. Conclus par la liste des points restés sans réponse, puis par : « La spec est à jour. Lance le skill `mc-planifier` quand tu es prêt. »

## Découpage

- Une fonctionnalité est une capacité métier, pas une opération technique. Un CRUD tient dans une seule spec : `utilisateur/gestion.md`, et non `create.md` et `update.md`.
- Scinde une spec quand une partie de ses règles forme une capacité que l'utilisateur nommerait à part : `utilisateur/invitation.md`.
- Écris une règle dans une seule spec. Une règle partagée entre deux fichiers finit par diverger.
- Range les domaines par zone quand le produit en a plusieurs : `site/contact/message.md` et `admin/contact/gestion.md`. Un produit à une seule zone n'a pas cet étage.
- Une zone est une surface du produit, comme le site, l'application ou l'administration. Ce n'est jamais une technologie.
- Range une fonctionnalité qui touche deux zones dans celle de son acteur principal.

## Glossaire

Le glossaire relie chaque mot métier à ce qu'il désigne dans le code. La spec emploie le mot, et le glossaire lève l'ambiguïté.

- Nomme un objet métier par son terme du glossaire, et par aucun autre.
- Prépare une entrée pour tout terme métier de la spec qui manque au glossaire ou qui désigne deux choses. Elle est validée à l'étape 5, avec la spec.
- Écris une entrée par puce, sur ce modèle : « - **Utilisateur** : personne qui se connecte au back-office. Modèle `User`, table `users`. »
- Lis le modèle et la table dans le code. Ne les devine jamais.
- Écris seulement la définition d'un objet qui n'existe pas encore dans le code.

## Gabarit

```markdown
# <Fonctionnalité>

## Rôle

Deux ou trois phrases.

## Données

### <Objet métier>

- <Attribut>
- <Attribut> : <valeur possible> ou <valeur possible>

## Règles

- **R1** — <la règle, en une phrase> _<La raison de la règle, en une phrase, quand elle n'est pas évidente.>_
- **R2** — <la règle, en une phrase>

## Comportements

| Règle | Contexte | Action | Résultat |
|---|---|---|---|
| R1 | <situation de départ> | <ce qui se produit> | <ce qui est observé> |

## Hors périmètre

- <Ce que l'agent ne traite pas dans cette fonctionnalité.>
```

## Règles d'écriture

### Style

- Écris des phrases entières et brèves : un sujet, un verbe conjugué, un complément. Une phrase porte une seule idée.
- Les attributs et les cellules d'un tableau échappent à cette règle. Garde-les courts.
- N'écris aucune solution technique : ni classe, ni table, ni fichier. C'est le rôle du plan. Seul le glossaire nomme un modèle et sa table.

### Données

- Écris un titre par objet métier et une puce par attribut manipulé par la fonctionnalité.
- Écris les valeurs possibles d'un attribut à sa suite : « Rôle : administrateur ou éditeur ».
- Décris un attribut en vocabulaire métier, sans type ni colonne.

### Règles

- Une règle tient en une phrase et porte un identifiant, `R1`, `R2`. La numérotation est propre à chaque fichier.
- Écris une règle par puce, avec son identifiant en gras.
- Écris la raison d'une règle à sa suite, sur la même ligne et en italique.
- Cite une règle hors de sa spec par sa référence complète, tirée du chemin : `utilisateur-gestion-R3`, ou `admin-utilisateur-gestion-R3` avec une zone. Le plan l'emploie. Les tests la portent en deux parts : le groupe nomme la spec, et le test commence par l'identifiant.
- Ne renumérote jamais, et ne réutilise jamais l'identifiant d'une règle supprimée. Une ancienne référence désignerait une autre règle.
- Écris une règle dès que son énoncé est tranché. Un cas indécis n'a pas de ligne dans le tableau, et il figure dans la conclusion.
- N'écris une règle existante qu'après l'avoir lue dans le code. Ne la déduis jamais.

### Exemples

- Écris les exemples de toutes les règles dans le seul tableau de « Comportements », une ligne par cas.
- Commence chaque ligne par l'identifiant de sa règle, et range les lignes dans l'ordre des règles.
- Emploie des valeurs concrètes, surtout aux limites. Écris « 47 heures avant le début », pas « trop tard ».
- Décris la règle, pas l'interface. Écris « la réservation est annulée », pas « clic sur Annuler ».
- Limite-toi à trois lignes par règle. Une règle sans cas particulier n'a pas de ligne.

### Périmètre

- Documente seulement ce que la demande touche.
- Réserve « Hors périmètre » à ce que l'agent ne doit pas traiter. N'y écris jamais une question sans réponse.
- Retire du fichier une section restée vide.
- Ne tiens pas de changelog. La spec décrit le présent, et git garde le passé.
