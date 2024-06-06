# Wat is CI/CD

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/5f9c7d2d-e2fb-44f7-a9d7-dc62d9570fc4)


**CI (continuous integration)** en **CD (continuous delivery/continuous deployment)** zijn essentiële onderdelen van moderne softwareontwikkeling.

Bij CI voegen ontwikkelaars regelmatig kleine wijzigingen samen met de hoofdcodelijn. Geautomatiseerde tests en builds zorgen ervoor dat deze wijzigingen betrouwbaar zijn voordat ze worden geïntegreerd. Dit maakt het mogelijk om snel en efficiënt kwaliteitsproblemen te identificeren en op te lossen.

CD gaat een stap verder door de nieuwe code snel en zonder onderbreking naar de productieomgeving te brengen. Hierdoor kan software voortdurend worden bijgewerkt en verbeterd.

De CI/CD-pipeline verwijst naar de geautomatiseerde processen die deze continue integratie en levering mogelijk maken. Dit zorgt ervoor dat codewijzigingen snel en betrouwbaar van de ontwikkelaars naar de productieomgeving gaan.

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/f5d7de75-5480-4ceb-9e53-910792fb5c96)


# Kopiëren van de app

Eerst clonen we een app van github, die we later gebruiken om een CI/CD workflow te bouwen
![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/4b2e76a9-774d-49e8-a220-74c053320671)

Dit is de inhoud van de gekloonde repository

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/40915279-6b3b-41b1-bfe1-241b5311a177)

# We maken het image van de app

Hiervoor hebben we een Dockerfile nodig

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/df7bba05-b4ff-45a6-8684-329bf7bd82d0)

De volgende code wordt nu gekopieerd in de Dockerfile met een text editor

```
# syntax=docker/dockerfile:1

FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```

Dan zorg je dat in de `getting-started-app` zit en van daaruit bouwen we het image

```
docker build -t getting-started .
```

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/e7c56a85-cd6f-49ee-ba0e-426baf25ec14)

Hierbij valt op in de Dockerfile dat we yarn gebruiken om alle dependencies (afhankelijkheden) van alle packages te installeren.

# Starten van de app container

We gebruiken `docker run` om dit image nu op te starten

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/9a972878-d3c0-4bae-87bd-547f8256db43)

Nu kunnen we de app openen op http://localhost:3000

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/a6d0ae27-abd7-48d2-b856-b36f31dd4894)

We kunnen verifiëren dat de container draait met het `docker ps` command

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/92d7f2c1-1b5e-4e1c-be07-f0d0c06e9bdd)

# Publiceren van images naar de github repository met een CI/CD workflow

Indien je nu wijzigingen lokaal aan de applicatie maakt, kunnen we een CI/CD workflow opzetten die automatisch het image zal bouwen en publiceren naar een github repository.

CI staat voor Continuous Integration ga je frequent veranderingen aan je code in een shared repository mergen en automatisch de app builden en testen.
CD staat voor Continuous Deployment waarbij de geteste en gevalideerde code afgeleverd wordt in de productiesystemen.
De YAML file laat toe van een human-readable instructie te koppelen aan CI/CD tools zodat alles automatisch verloopt.
Wij gebruiken GitHub Actions, die CI/CD workflows integreert met Github repositories.



Hiervoor gebruiken we de `login-action`, `metadata-action`, en `build-push-action` om de Docker image te bouwen, en als de build succesvol is, om deze te pushen naar de Github Packages.





