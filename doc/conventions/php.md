# Conventions PHP et Laravel

## Nommage

- Nomme en anglais, selon les conventions de Laravel : `getActiveReservations()`, `ReservationFactory`, `StoreOrderRequest`.
- Nomme une classe par sa responsabilité métier et une méthode par ce qu'elle fait.
- Préfixe les méthodes privées par `_`. C'est une exception voulue à PSR-12.

## Structure

- Privilégie les early return et évite `else`.
- N'imbrique jamais de ternaires. Utilise `match`, `if`/`elseif` ou un early return.
- Valide les entrées HTTP dans un Form Request.
- Utilise un contrôleur invocable quand il n'a qu'une responsabilité.
- N'écris jamais de SQL dans un contrôleur.

## Actions

- Place chaque opération métier dans une Action, avec une seule méthode publique `handle()`.
- Appelle les Actions depuis les contrôleurs web et API. Un contrôleur ne contient aucune logique métier.
- Ne passe jamais la requête HTTP à une Action. Les données de la requête lui arrivent dans un objet Data.
- Range les Actions par domaine métier : `app/Actions/Reservation/CreateReservation.php`.

## Data

- Transporte les données d'une requête avec `spatie/laravel-data`, jamais dans un tableau.
- Construis un objet Data à partir des données validées du Form Request : `ReservationData::from($request->validated())`.
- N'écris ni règle de validation ni logique métier dans un objet Data.
- Range les objets Data par domaine métier : `app/Data/Reservation/ReservationData.php`.

## Tests

- Écris les tests avec Pest. Range les tests issus d'une spec dans un bloc `describe` nommé d'après elle : `describe('utilisateur-gestion', …)`.
- N'écris aucun autre bloc `describe`, et n'en imbrique jamais.

## Qualité

- Formate le code avec Pint : `vendor/bin/pint`.
- Analyse le code avec PHPStan, au niveau `<à compléter>` : `vendor/bin/phpstan analyse`.
- Maintiens la couverture de code au-dessus de 90 % : `vendor/bin/pest --coverage --min=90`.
- Audite les dépendances : `composer audit`.
