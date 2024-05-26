# Docker Compose
## Introductie tot Docker Compose
Docker Compose is een tool die het mogelijk maakt om meerdere Docker-containers als één applicatie te definiëren en uit te voeren. Het wordt vaak gebruikt om de ontwikkeling, testen en implementatie van applicaties te vergemakkelijken, vooral wanneer een applicatie uit meerdere services bestaat.

## IT Landscape Docker Compose example
* In deze repository kun je een heel eenvoudig voorbeeld vinden van een NodeJS backend die luistert naar poort 3000 met behulp van Express. Op `GET` verzoeken zal het een waarde teruggeven van een verbonden mysql database (de 2de service in het yml bestand). Bij een `POST` verzoek wordt de waarde in de mysql bijgewerkt met iets anders.

## De inhoud van de yml file
```
services:
    app:
        image: node:18-alpine
        command: sh -c "yarn install && yarn run dev"
        ports:
            - 3000:3000
        working_dir: /app
        volumes:
            - ./:/app
        environment:
            MYSQL_HOST: mysql
            MYSQL_USER: root
            MYSQL_PASSWORD: secret
            MYSQL_DB: todos

    mysql:
        image: mysql:8.0
        volumes:
            - todo-mysql-data:/var/lib/mysql
        environment:
            MYSQL_ROOT_PASSWORD: secret
            MYSQL_DATABASE: todos

volumes:
    todo-mysql-data:
```
Je kan de 2 services opgelijst zien in bovenstaande file, de Node.js app (luisterend op poort 3000) en de mysql databank.

## Docker Compose
* Er is een `docker-compose.yml` opgenomen in de root van het project. Dit bestand zal een mysql databank en een NodeJS backend samen starten.
* Voer het volgende commando uit om de stack op te starten:

```
docker-compose up --build
```

* Voer het volgende commando uit om de stack te stoppen:
```
docker-compose down
```

# Interessante Video's
* [Docker in 100 Seconds](https://www.youtube.com/watch?v=Gjnup-PuquQ)
* [What is Docker in 5 minutes](https://www.youtube.com/watch?v=_dfLOzuIg2o)
* [Docker Crash Course for Absolute Beginners [NEW]](https://www.youtube.com/watch?v=pg19Z8LL06w)

## Docker Compose
* Er is een `docker-compose.yml` opgenomen in de root van het project. Dit bestand zal een MongoDB en een NodeJS backend samen starten.
* Voer het volgende commando uit om de stack op te starten:

```
docker-compose up --build
```

* Voer het volgende commando uit om de stack te stoppen:
```
docker-compose down
```

# Interessante Video's
* [Docker in 100 Seconds](https://www.youtube.com/watch?v=Gjnup-PuquQ)
* [What is Docker in 5 minutes](https://www.youtube.com/watch?v=_dfLOzuIg2o)
* [Docker Crash Course for Absolute Beginners [NEW]](https://www.youtube.com/watch?v=pg19Z8LL06w)