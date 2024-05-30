# Inleiding tot Docker
![](https://axxius.nl/wp-content/uploads/2018/09/docker-logo.png)
## Wat is Docker
* Docker is een veelzijdig platform dat wordt gebruikt voor het ontwikkelen, verzenden en uitvoeren van applicaties. Het helpt je om je applicaties los te koppelen van je infrastructuur, wat resulteert in snellere softwarelevering. Met Docker beheer je je infrastructuur net zo eenvoudig als je applicaties. Door Docker-methoden toe te passen voor verzending, testen en implementatie van code, verkort je aanzienlijk de tijd tussen het schrijven van code en de inzet in productie. Docker maakt het mogelijk om een applicatie te verpakken en te draaien in een geïsoleerde omgeving, een container genaamd. Deze isolatie en beveiliging zorgen ervoor dat je meerdere containers tegelijkertijd op één host kunt draaien. Containers zijn lichtgewicht en bevatten alles wat nodig is om de applicatie te laten draaien, zodat je niet afhankelijk bent van de software die op de host is geïnstalleerd. Je kunt containers delen met anderen, met de garantie dat iedereen dezelfde container gebruikt die op dezelfde manier functioneert.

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




## Waarom wordt Docker gebruikt?

Docker wordt voornamelijk gebruikt om het tegengaan van problemen, problemen die veroorzaakt worden door een verschil tussen productieomgevingen. Daarom gebruikt men containers. Containers maken het makkelijker, licht, geïsoleerd en eenvoudig om code te ontwikkelen en te testen in een omgeving die lijkt op een live productieomgeving. 

## Wat werd er gebruikt voor de komst van Docker?

Voor de komst van Docker waren ontwikkelaars afhankelijk van fysieke en virtuele servers die werden beheerd met hypervisors zoals VMware of virtuele machines die werden geleverd door VirtualBox. Hoewel deze technologieën functioneel en nuttig waren, hadden ze ook beperkingen. Ze vereisten de simulatie van een complete hardwarestack en de inzet van aparte besturingssystemen voor elke toepassing, wat resulteerde in aanzienlijke vertraging en verminderde prestaties.

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/1aa10299-acbf-4292-9e88-892a1e064ba4)

[Klik op link voor bron van foto](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.ufsexplorer.com%2Farticles%2Fstorage-technologies%2Fvirtual-machines-data-organization%2F&psig=AOvVaw1ECP-h-xUFm3JDFlta75V5&ust=1717175017349000&source=images&cd=vfe&opi=89978449&ved=0CBIQjRxqFwoTCID0ncrttYYDFQAAAAAdAAAAABAE)

## Ontstaan van Docker

Docker werd bedacht door Soloman Hykes in 2013. Hij was de oprichter van dotCloud (later Docker Inc.).

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/dc55b3c7-98b6-4fda-82ca-57a79678956d)

[Klik op link voor bron van foto](https://www.google.com/url?sa=i&url=https%3A%2F%2Fthenewstack.io%2Fsolomon-hykes-changes-roles-docker%2F&psig=AOvVaw2SRe2l2yzt8tjwa0Ev3_0M&ust=1717174837193000&source=images&cd=vfe&opi=89978449&ved=0CBIQjRxqFwoTCMjio_TstYYDFQAAAAAdAAAAABAK)

De ontwikkeling van Docker werd geïnitieerd als een response op de nood voor een meer gestroomlijnde efficiënte manier om applicaties over verschillende omgevingen heen te deployen en te beheren. Het idee was om developers een tool in handen te geven die de uitrol van applicaties zou vereenvoudigen.




