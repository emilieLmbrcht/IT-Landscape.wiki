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

Je kan via [db.useDb()](https://www.mongodb.com/developer/products/atlas/multiple-mongodb-connections-in-a-single-application/) een nieuwe database connectie-object openen binnen dezelfde "connectiepool". Het is ook mogelijk verschillende connectie-pools tegelijk te openen om een applicatie op te schalen naar het gebruik door heel veel gebruikers, of om binnen een applicatie 2 verschillende databankschema's te gebruiken.

## Usernaam en paswoordcombinatie

De combinatie van de usernaam en paswoord geeft een gebruiker toegang tot bepaalde tabellen en databanken.

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/25230cfd-cf07-46a5-8828-281226be8453)

## Nieuwe usernaam toevoegen

We voegen een nieuwe user met bepaalde permissies toe aan onze MongoDb databank als root user met de volgende instructie;

```
db.createUser(
    {
      user: "reportsUser",
      pwd: "test",
      roles: [
         { role: "read", db: "got_db" },
      ]
    }
)
```
Resultaat;
![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/fd9ef75e-e6bb-481e-a267-f8ccd1bfa261)

<img width="932" alt="image" src="https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/3cb7b535-60a6-4ffd-af4b-57708146f247">

[Bron](https://www.mongodb.com/docs/v2.6/tutorial/add-user-to-database/)

## Backups

Er zijn diverse mogelijkheden om een backup van de MongoDB databank te bekomen;
### 1. De databankfiles zelf kopiëren;

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/18da8883-fd7f-4adf-9821-f91a83d3a301)

### 2. Backup met mongodump en herstellen naar een andere databank met mongorestore

MongoDB kan met het mongodump command BSON files maken die in combinatie met het mongorestore command terug in een andere databank kunnen geladen worden.

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/f1a9ed53-35f3-4160-bb32-8f2766243209)



