# Inleiding tot Docker
![](https://axxius.nl/wp-content/uploads/2018/09/docker-logo.png)
## Korte uitleg over wat Docker is en waarom het wordt gebruikt
* Docker helpt ontwikkelaars om applicaties overal te bouwen, te delen, uit te voeren en te verifiëren - zonder vervelende configuratie of beheer van de omgeving.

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
[SubReddit](https://www.reddit.com/r/docker/)



# Basiscommando's
`docker run`
Dit commando wordt gebruikt om een nieuwe Docker-container te starten vanaf een image.

`docker ps`
Dit commando wordt gebruikt om een lijst te maken van alle draaiende Docker-containers.

`docker build`
Dit commando bouwt Docker-images van een Dockerfile en een "context".

`docker images`
Dit commando wordt gebruikt om een lijst te maken van alle Docker-images die momenteel beschikbaar zijn op je systeem.

`docker build`
Dit commando wordt gebruikt om een Docker image te downloaden van een register.

`docker exec`
Dit commando wordt gebruikt om een commando uit te voeren in een draaiende container.

`docker-compose`
Deze opdracht wordt gebruikt om Docker-toepassingen met meerdere containers te beheren.

Meerdere commando's: [Docker](https://docs.docker.com/reference/cli/docker/)




# Dockerfile

# Docker Compose