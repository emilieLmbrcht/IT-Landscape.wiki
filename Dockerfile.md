# Dockerfile

Dockerfiles zijn eigenlijk gewoon tekstbestanden waarin staat wat de Docker-software moet doen om een 'container image' te maken. Wanneer je het commando "docker build" gebruikt, worden de stappen in de Dockerfile één voor één uitgevoerd, en uiteindelijk krijg je dan de afbeelding (image) die je wilt hebben.

## Het containerafbeelding van de app bouwen
* Om de applicatie te bouwen, moeten we een Dockerfile gebruiken. Een Dockerfile is eenvoudigweg een tekstgebaseerd script met instructies dat wordt gebruikt om een container image te maken. Als je al eerder Dockerfiles hebt gemaakt, zie je misschien een paar foutjes in de Dockerfile hieronder. Maar maak je geen zorgen! We zullen ze bespreken.

1. Maak een bestand aan met de naam Dockerfile in dezelfde map als het bestand package.json met de volgende inhoud.
```
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
```
* Controleer of het bestand Dockerfile geen bestandsextensie heeft zoals .txt. Sommige editors voegen deze bestandsextensie automatisch toe en dit zou resulteren in een fout bij de volgende stap.

2. Als je dat nog niet hebt gedaan, open dan een terminal en ga naar de app directory met het Dockerfile. Bouw nu de container image met het docker build commando.

```
docker build -t getting-started .
```
* Dit commando gebruikte de Dockerfile om een nieuw container image te bouwen. Het is je misschien opgevallen dat er veel "lagen" werden gedownload. Dit komt omdat we de builder geïnstrueerd hebben dat we wilden starten vanaf de `node:18-alpine` image. Maar omdat we dat niet op onze machine hadden, moest dat image worden gedownload.

* Nadat het image was gedownload, kopieerden we onze applicatie en gebruikten we `yarn` om de afhankelijkheden van onze applicatie te installeren. De `CMD` -richtlijn specificeert het standaard commando dat moet worden uitgevoerd wanneer een container vanuit deze image wordt gestart.

* Tenslotte geeft de vlag `-t` onze afbeelding een label. Zie dit gewoon als een menselijk leesbare naam voor de uiteindelijke image. Omdat we de image `getting-started` hebben genoemd, kunnen we naar die image verwijzen als we een container draaien.

* De `.` aan het einde van het `docker build` commando vertelt Docker dat het moet zoeken naar het `Dockerfile` in de huidige map.

## Een App-container starten

* Nu we een image hebben, kunnen we de applicatie starten! Hiervoor gebruiken we het commando docker run (herinner je je dat nog van eerder?).

1. Start je container met het commando `docker run` en geef de naam op van het image dat we zojuist hebben aangemaakt:
```docker run -dp 3000:3000 getting-started```

* Herinner je je de `-d` en `-p` vlaggen? We draaien de nieuwe container in "detached" modus (op de achtergrond) en maken een mapping tussen poort 3000 van de host en poort 3000 van de container. Zonder de poort mapping zouden we de applicatie niet kunnen benaderen.

2. Open na een paar seconden je webbrowser op http://localhost:3000. Je zou onze app moeten zien!

3. Ga je gang en voeg een of twee items toe en kijk of het werkt zoals je verwacht. Je kunt items als compleet markeren en verwijderen. Je frontend slaat succesvol items op in de backend! Best snel en gemakkelijk, hè?

* Op dit punt zou je een werkende todo lijst manager moeten hebben met een paar items, allemaal door jou gebouwd! Laten we nu een paar wijzigingen maken en leren over het beheren van onze containers.

* Als je even naar het Docker Dashboard kijkt, zou je nu je twee containers moeten zien draaien (deze tutorial en je vers gelanceerde app container)!

## Recap
* In deze korte sectie leerden we de basis over het bouwen van een container image en maakten we een Dockerfile om dit te doen. Zodra we een image bouwden, startten we de container en zagen we de draaiende app!

* Vervolgens gaan we onze app aanpassen en leren we hoe we onze draaiende applicatie kunnen updaten met een nieuwe image. Onderweg leren we nog een paar handige commando's.