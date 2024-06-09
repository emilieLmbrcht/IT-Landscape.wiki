# Het beheer van MongoDB

## Connectie met MongoDB

Zoals eerder besproken, kan er geconnecteerd worden met de docker database op 2 manieren;

1. via het openen van de MongoDB container en het openen van een mongodb-shell;

```mongosh got_db -u "jon_snow" -p```

en het bevragen van de databank
```db.got_seasons_collection.find({}, { season : 1, year : 1 })```

2. via het gebruik van een Visual Studio Code plugin "MongoDB", die toelaat via "point and click" de inhoud van de collecties te navigeren;

<img width="956" alt="image" src="https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/25b531fb-e154-4ad0-83d5-12bef76ee45f">

## Gelijktijdig connecteren met MongoDB via meerdere connecties

Je kan via ```[db.useDb()](https://www.mongodb.com/developer/products/atlas/multiple-mongodb-connections-in-a-single-application/)``` een nieuwe database connectie-object openen binnen dezelfde "connectiepool". Het is ook mogelijk verschillende connecties tegelijk te openen om een applicatie op te schalen naar het gebruik door heel veel gebruikers.

