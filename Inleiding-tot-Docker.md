# Inleiding tot Docker
![](https://axxius.nl/wp-content/uploads/2018/09/docker-logo.png)
## Wat is Docker
Docker is een veelzijdig platform dat wordt gebruikt voor het ontwikkelen, verzenden en uitvoeren van applicaties. Het helpt je om je applicaties los te koppelen van je infrastructuur, wat resulteert in snellere softwarelevering. Met Docker beheer je je infrastructuur net zo eenvoudig als je applicaties. Door Docker-methoden toe te passen voor verzending, testen en implementatie van code, verkort je aanzienlijk de tijd tussen het schrijven van code en de inzet in productie. Docker maakt het mogelijk om een applicatie te verpakken en te draaien in een geïsoleerde omgeving, een container genaamd. Deze isolatie en beveiliging zorgen ervoor dat je meerdere containers tegelijkertijd op één host kunt draaien. Containers zijn lichtgewicht en bevatten alles wat nodig is om de applicatie te laten draaien, zodat je niet afhankelijk bent van de software die op de host is geïnstalleerd. Je kunt containers delen met anderen, met de garantie dat iedereen dezelfde container gebruikt die op dezelfde manier functioneert.

![Docker](https://media.licdn.com/dms/image/D5612AQGeEHapUptoxw/article-cover_image-shrink_600_2000/0/1684079864237?e=2147483647&v=beta&t=UUUAS5PPyisf3YVxC_VFidjxwFeTZwfpb1y4dH0G5xs)
## Belangrijkste concepten van Docker, zoals containers, images, Dockerfile en Docker Hub.

> ### Containers
> * Een Docker-container is als een digitale lunchbox voor software. Het biedt een geïsoleerde ruimte waarin een stukje software kan draaien zonder andere programma’s te beïnvloeden. Je kunt alle benodigde code en hulpmiddelen in één pakketje stoppen en het gemakkelijk van de ene computer naar de andere verplaatsen.

> ### Image
> * Een Docker-image is een zelfstandig softwarepakket dat alle benodigde broncode, afhankelijkheden en tools bevat om een applicatie uit te voeren. Deze images fungeren als alleen-lezen sjablonen die de instructies bevatten voor het creëren van een container.

> ### Dockerfile
> * Een Dockerfile is als een recept waarin je stap voor stap beschrijft hoe je een Docker-image moet samenstellen. Het is een tekstbestand dat instructies bevat om Docker te vertellen hoe het de omgeving voor een specifieke applicatie moet opzetten.
> * Vergelijkbaar met blauwdrukken geven Docker-images een overzicht van wat een container zal bevatten wanneer deze actief is.

> ### Docker Hub
> * Docker Hub is een containerregister gebouwd voor ontwikkelaars en open source medewerkers om hun container images te vinden, te gebruiken en te delen.




## Waarom wordt Docker gebruikt?
![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/84b1a8d5-116f-41ef-9226-2b6804d6d1b8)

[Bron van de foto](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.geeksforgeeks.org%2Fwhy-should-you-use-docker-7-major-reasons%2F&psig=AOvVaw2-SkFE07GuEwPybioErytc&ust=1717175153080000&source=images&cd=vfe&opi=89978449&ved=0CBIQjRxqFwoTCLjD74rutYYDFQAAAAAdAAAAABAI)

#### 1. Consistentie en Geïsoleerde omgeving

Docker biedt een consistente en geïsoleerde omgeving voor je apps en resources. Elke container heeft toegang tot de benodigde resources zonder andere containers te verstoren. Dit vermindert de kans op problemen zoals downtime en maakt het eenvoudig om apps te verwijderen zonder tijdelijke bestanden achter te laten.

#### 2. Snelle Applicatie-Implementatie

Docker versnelt het proces van applicatie-implementatie aanzienlijk. Het organiseert de gehele ontwikkelingscyclus door een gestandaardiseerde werkomgeving te bieden en bespaart tijd doordat containers niet in een besturingssysteem hoeven op te starten. Bovendien hebben Docker-containers minimale runtime-vereisten, wat zorgt voor snellere implementatie.

#### 3. Zorgt voor Schaalbaarheid en Flexibiliteit

Docker biedt hoge schaalbaarheid en flexibiliteit doordat Docker-images eenvoudig over meerdere servers kunnen worden verdeeld. Aanpassingen kunnen eenvoudig in containers worden doorgevoerd, getest en uitgerold zonder de applicatie volledig offline te halen. Docker kan snel replicaties creëren voor redundantie en stelt je in staat applicaties snel te starten en te beëindigen.

#### 4. Betere Draagbaarheid
Docker-containers zijn zeer draagbaar en kunnen op elk platform draaien dat Docker ondersteunt, zoals Amazon EC2, Google Cloud Platform en VirtualBox. De applicatie en alle afhankelijkheden zijn verpakt in een container, wat zorgt voor consistente prestaties op elk systeem. Dit bespaart tijd en middelen bij het opzetten van omgevingen en het oplossen van problemen.

#### 5. Kostenbesparend

Docker helpt organisaties kosten te besparen door de behoefte aan extra infrastructuur te verminderen en efficiënter gebruik te maken van resources. Meerdere containers kunnen op één server draaien, wat resulteert in efficiënter gebruik van middelen. Dit leidt ook tot lagere personeelskosten, omdat een kleiner team nodig is in vergelijking met traditionele workflows.

#### 6. Ingebouwde Versiebeheersysteem

Docker heeft een ingebouwd versiebeheersysteem waarmee je wijzigingen aan Docker-images kunt bijhouden en eenvoudig kunt terugrollen naar eerdere versies. Containers kunnen alle configuraties en afhankelijkheden intern bewaren en componenten uit eerdere lagen hergebruiken voor betere efficiëntie. Dit maakt het gemakkelijk om stabiele versies te beheren en te herstellen.

#### 7. Beveiliging

Docker zorgt voor betere beveiliging door volledige isolatie en segregatie van applicaties binnen containers. Elke container heeft een eigen set resources en kan geen toegang krijgen tot gegevens van andere containers zonder toestemming. Hoewel Docker bijdraagt aan de beveiliging, moet je ook andere beveiligingsmaatregelen overwegen voor algehele bescherming.



## Wat werd er gebruikt voor de komst van Docker?

Voor de komst van Docker waren ontwikkelaars afhankelijk van fysieke en virtuele servers die werden beheerd met hypervisors zoals VMware of virtuele machines die werden geleverd door VirtualBox. Hoewel deze technologieën functioneel en nuttig waren, hadden ze ook beperkingen. Ze vereisten de simulatie van een complete hardwarestack en de inzet van aparte besturingssystemen voor elke toepassing, wat resulteerde in aanzienlijke vertraging en verminderde prestaties.

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/1aa10299-acbf-4292-9e88-892a1e064ba4)

[Klik op link voor bron van foto](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.ufsexplorer.com%2Farticles%2Fstorage-technologies%2Fvirtual-machines-data-organization%2F&psig=AOvVaw1ECP-h-xUFm3JDFlta75V5&ust=1717175017349000&source=images&cd=vfe&opi=89978449&ved=0CBIQjRxqFwoTCID0ncrttYYDFQAAAAAdAAAAABAE)

## Ontstaan van Docker

Docker werd bedacht door **Soloman Hykes** in 2013. Hij was de oprichter van dotCloud (later Docker Inc.).

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/dc55b3c7-98b6-4fda-82ca-57a79678956d)

[Klik op link voor bron van foto](https://www.google.com/url?sa=i&url=https%3A%2F%2Fthenewstack.io%2Fsolomon-hykes-changes-roles-docker%2F&psig=AOvVaw2SRe2l2yzt8tjwa0Ev3_0M&ust=1717174837193000&source=images&cd=vfe&opi=89978449&ved=0CBIQjRxqFwoTCMjio_TstYYDFQAAAAAdAAAAABAK)

De ontwikkeling van Docker werd geïnitieerd als een response op de nood voor een meer gestroomlijnde efficiënte manier om applicaties over verschillende omgevingen heen te deployen en te beheren. Het idee was om developers een tool in handen te geven die de uitrol van applicaties zou vereenvoudigen.




