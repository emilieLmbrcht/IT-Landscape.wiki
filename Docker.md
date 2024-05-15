# Inleiding tot Docker
![](https://axxius.nl/wp-content/uploads/2018/09/docker-logo.png)
## Korte uitleg over wat Docker is en waarom het wordt gebruikt
* Docker helpt ontwikkelaars om applicaties overal te bouwen, te delen, uit te voeren en te verifiëren - zonder vervelende configuratie of beheer van de omgeving.

![Docker](https://media.licdn.com/dms/image/D5612AQGeEHapUptoxw/article-cover_image-shrink_600_2000/0/1684079864237?e=2147483647&v=beta&t=UUUAS5PPyisf3YVxC_VFidjxwFeTZwfpb1y4dH0G5xs)
## Belangrijkste concepten van Docker, zoals containers, images, Dockerfile en Docker Hub.

### Containers
* Een Docker-container is als een digitale lunchbox voor software. Het biedt een geïsoleerde ruimte waarin een stukje software kan draaien zonder andere programma’s te beïnvloeden. Je kunt alle benodigde code en hulpmiddelen in één pakketje stoppen en het gemakkelijk van de ene computer naar de andere verplaatsen.

### Image
* Een Docker-image is een zelfstandig softwarepakket dat alle benodigde broncode, afhankelijkheden en tools bevat om een applicatie uit te voeren. Deze images fungeren als alleen-lezen sjablonen die de instructies bevatten voor het creëren van een container.

### Dockerfile
* Een Dockerfile is als een recept waarin je stap voor stap beschrijft hoe je een Docker-image moet samenstellen. Het is een tekstbestand dat instructies bevat om Docker te vertellen hoe het de omgeving voor een specifieke applicatie moet opzetten.
* Vergelijkbaar met blauwdrukken geven Docker-images een overzicht van wat een container zal bevatten wanneer deze actief is.

### Docker Hub
* Docker Hub is een containerregister gebouwd voor ontwikkelaars en open source medewerkers om hun container images te vinden, te gebruiken en te delen.



# Installatie-instructies
## Windows
1. Ga naar de website https://docs.docker.com/docker-for-windows/install/ en download het dockerbestand.
2. Dubbelklik vervolgens op Docker Desktop Installer.exe om het installatieprogramma uit te voeren.
3. Zodra u het installatieproces start, schakelt u altijd Hyper-V Windows Feature in op de configuratiepagina.
4. Volg dan het installatieproces om het installatieprogramma toe te staan en wacht tot het proces klaar is.
5. Klik na voltooiing van het installatieproces op Sluiten en start opnieuw op.

[Set up Docker on your Windows: Install Docker on Windows and configure it as a Docker host.](https://medium.com/@prasadaniroodh/set-up-docker-on-your-windows-install-docker-on-windows-and-configure-it-as-a-docker-host-a70f6179067f)




## macOS
https://docs.docker.com/desktop/install/mac-install/
https://www.cprime.com/resources/blog/docker-for-mac-with-homebrew-a-step-by-step-tutorial/

## Linux
https://docs.docker.com/desktop/install/linux-install/

## Problemen bij het installatieproces? Hier zijn enkele bronnen:
* [Docker Documentatie](https://docs.docker.com/)
* [Docker Forums](https://docs.docker.com/)
* [Stack Overflow](https://stackoverflow.com/questions/tagged/docker)
* [SubReddit](https://www.reddit.com/r/docker/)




# Basiscommando's
`docker run`
Dit commando wordt gebruikt om een nieuwe Docker-container te starten vanaf een image.

`docker ps`
Dit commando wordt gebruikt om een lijst te maken van alle draaiende Docker-containers.

`docker build`
Dit commando bouwt Docker-images van een Dockerfile en een "context".

`docker build`
Dit commando haalt een image van Docker Hub.

`docker stop`
Dit commando stopt een draaiende container.

`docker rm`
Dit commando verwijdert een gestopte container.

`docker images`
Dit commando wordt gebruikt om een lijst te maken van alle Docker-images die momenteel beschikbaar zijn op je systeem.

`docker volume`
Een Docker volume is een onafhankelijk bestandssysteem dat volledig wordt beheerd door Docker en bestaat als een normaal bestand of map op de host, waar gegevens worden bewaard.

`docker exec`
Dit commando wordt gebruikt om een commando uit te voeren in een draaiende container.

`docker-compose`
Deze opdracht wordt gebruikt om Docker-toepassingen met meerdere containers te beheren.

Meerdere commando's: [Docker](https://docs.docker.com/reference/cli/docker/)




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


# Docker Compose
## Introductie tot Docker Compose
Docker Compose is een tool die het mogelijk maakt om meerdere Docker-containers als één applicatie te definiëren en uit te voeren. Het wordt vaak gebruikt om de ontwikkeling, testen en implementatie van applicaties te vergemakkelijken, vooral wanneer een applicatie uit meerdere services bestaat.

## IT Landscape Docker Compose example
* In deze repository kun je een heel eenvoudig voorbeeld vinden van een NodeJS backend die luistert naar poort 3000 met behulp van Express. Op `GET` verzoeken zal het een waarde teruggeven van een verbonden MongoDB. Bij een `POST` verzoek wordt de waarde in de MongoDB bijgewerkt met iets anders.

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






