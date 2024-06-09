# Basiscommando's

## Algemene commando's

Start de docker-daemon

    docker -d

***

Krijg hulp met Docker. Kan ook -help gebruiken voor alle subopdrachten

    docker --help

<img width="488" alt="image" src="https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/c6d1062c-5b7c-4108-b817-3499b4a45afa">


***

Systeembrede informatie weergeven

    docker info

<img width="488" alt ="image" src="https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/70be8e41-54e4-4268-af1a-df45d322c80e">


## Images

Een image bouwen van een Dockerfile

    docker build -t <image_name>


***
Een image bouwen van een Dockerfile zonder de cache

    docker build -t <image_name> . –no-cache

***
Lijst lokale images
    
    docker images


***
Verwijder een image

    docker rmi <image_name>


***
Alle ongebruikte images verwijderen

    docker image prune 


***

## Docker Hub

Inloggen in Docker

    docker login -u <username>


***

Publiceer een image naar Docker Hub

    docker push <username>/<image_name>

***

Hub zoeken naar een image

    docker search <image_name>

***

Een image ophalen van een Docker Hub

    docker pull <image_name>

***

## Containers

Een container maken en uitvoeren vanuit een image, met een aangepaste naam

    docker run --name <container_name> <image_name>

***

Voer een container uit met en publiceer de poort(en) van een container naar de host

    docker run -p <host_port>:<container_port> <image_name>

***

Een container op de achtergrond uitvoeren

    docker run -d <image_name>


***

Een bestaande container starten of stoppen:

    docker start|stop <container_name> (or <container-id>)


***


Verwijder een gestopte container:

    docker rm <container_name>


***

Open een shell in een draaiende container:

    docker exec -it <container_name> sh


***

De logs van een container ophalen en volgen:

    docker logs -f <container_name>


***

Een draaiende container inspecteren:

    docker inspect <container_name> (or <container_id>)


***

Een lijst maken van de containers die op dit moment draaien:

    docker ps


***

Een lijst van alle docker-containers (draaiend en gestopt):

    docker ps --all


***

Statistieken over resourcegebruik bekijken

    docker container stats
## Docker Cheatsheet

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/21dc353c-4e6e-4342-a404-9d53408aa976)


## Meerdere commando's: 

[Docker](https://docs.docker.com/reference/cli/docker/)