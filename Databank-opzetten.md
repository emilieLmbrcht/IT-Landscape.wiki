### Introductie

We installeren twee applicaties die worden opgezet door een docker compose file;
* een MongoDB instantie
* een mongo-express app die toelaat van via een webinterface MongoDB administratie uit te voeren##

We werken met een .env bestand die de systeemvariabelen zal bijhouden.

### Gedetailleerde stappen

1. Opzetten yml en .env files

Voor de mongodb-single.yml file voegen we de volgende inhoud toe:

```
version: "3.9"

services:
  mongodb:
    image: mongo:latest
    container_name: mongodb
    hostname: mongodb
    volumes:
      - ./mongodb/initdb.d/mongo-init.js:/docker-entrypoint-initdb.d/mongo-init.js:ro
      - mongodb-data:/data/db/
      - mongodb-log:/var/log/mongodb/
    env_file:
      - .env
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_INITDB_ROOT_USERNAME}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_INITDB_ROOT_PASSWORD}
    ports:
      - "27017:27017"
    networks:
      - mongodb_network

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    restart: always
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: ${MONGO_INITDB_ROOT_USERNAME}
      ME_CONFIG_MONGODB_ADMINPASSWORD: ${MONGO_INITDB_ROOT_PASSWORD}
      ME_CONFIG_MONGODB_PORT: 27017
      ME_CONFIG_MONGODB_SERVER: "mongodb"
      ME_CONFIG_BASICAUTH_USERNAME: ${MONGO_EXPRESS_USERNAME}
      ME_CONFIG_BASICAUTH_PASSWORD: ${MONGO_EXPRESS_PASSWORD}
    ports:
      - 8081:8081
    networks:
      - mongodb_network
    depends_on:
      - mongodb

volumes:
  mongodb-data:
    driver: local
    name: mongo-data
  mongodb-log:
    driver: local
    name: mongo-log

networks:
  mongodb_network:
    driver: bridge
    name: mongo-network
```
Twee services worden gedefinieerd in de bovenstaande yml file. Een netwerk en 2 volumes worden gedefinieerd; dit is niet strict noodzakelijk maar wel een goede gewoonte. 

De mongo-init.js instructie is gemapped met een specifiek bestand binnen in de container. De `:ro` instructie betekent dat het volume readonly is. Deze file maakt een databank aan, een user met read/write permissies en voegt reeds een testcollectie aan de databank toe.

2. Nu kunnen de containers en de geassocieerde MongDB instantie met `docker-compose` worden opgestart via een shell, met het volgende command;

```
docker compose -f mongodb-single.yml up -d
```
Je zal in de command prompt het volgende scherm zien;

<img width="875" alt="image" src="https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/827db353-91b3-4e33-8202-285c7740431c">

Je zal nu in Docker Desktop de 2 containers zien draaien. Door een terminal in de MongoDB container te openen, kan je het volgende shell command uitvoeren om te zien of MongoDB werkt (hier maak je gebruik van de MongoDB shell die ingebouwd is);

```
mongosh -port 27017 -authenticationDatabase "admin" -u "root" -p
```

<img width="786" alt="image" src="https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/254b8fbb-1eae-4287-a29a-f4ab5e18c7d7">

Je kan je ook connecteren met de gebruiker zoals die in de mongo-init.js file staat;

```
mongosh got_db -u "jon_snow" -p
```



