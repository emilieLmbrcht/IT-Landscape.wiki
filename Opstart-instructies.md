# 2. Opstart instructies

## Start
#### We willen we exact bereiken?
Een container voor Wordpress gebruiken via Docker

## Stap 1: Installeer Compose
Voordat je met Docker aan de slag gaat, moet je er zeker van zijn dat je Compose hebt geïnstalleerd. Als je Docker Desktop voor Mac of Windows gebruikt, is Compose vooraf geïnstalleerd.

Als je met Linux werkt, moet je Terminal gebruiken om [de installatieopdrachten uit te voeren](https://docs.docker.com/compose/install/) . Houd er rekening mee dat Compose afhankelijk is van de Docker Engine. Je moet beide geïnstalleerd hebben om deel te kunnen nemen aan de ontwikkeling van WordPress.

[Compose](https://docs.docker.com/compose/) gebruikt een [YAML Ain't Markup Language](https://yaml.org/) -bestand (YAML) om alle services van uw toepassing te configureren. Dit is een mensvriendelijke manier om dataserialisatie te presenteren, en het werkt met alle programmeertalen. In dit geval zal het YAML-bestand de benodigde database-informatie voor WordPress instellen.

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/a51a1759-913d-4d39-9a69-35eda140d18d)

## Stap 2: Definieer het project

Kies een locatie ergens op je computer en maak een projectmap door gebruik te maken van de terminal met het commando:

    mkdir <projectnaam>

Hier zie je hoe ik het gedaan/uitgevoerd heb in Windows PowerShell:

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/9f1d2479-0048-4f2b-9b6f-5377644dec08)


Vervolgens navigeer je naar de nieuwe map:

    cd <projectnaam>

## Stap 3: Maak een Docker-bestand voor YAML

Nu moet je een nieuw docker-compose.yaml-bestand maken. Hiermee wordt jouw nieuwe WordPress-installatie en de benodigde MySQL-database gemaakt. Jouw bestand bevat alle informatie voor zowel WordPress als jouw database, inclusief de benodigde poorten, databases, hostnamen en wachtwoorden.

Je YAML-file ziet er ongeveer zo uit: 

<img width="575" alt="image" src="https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/4806a7c3-0927-4fa0-aaeb-a0bdae804bb7">



## Bouw het project 
* Open Visual Studio Code
* Kopieer de file naar Visual Studio Code en noem deze docker-compose.yml

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/0b944877-9ac4-4407-a51e-c5ba39bc87b1)

* Vervolgens gebruik je het volgende commando in PowerShell:

`docker compose up`

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/a80cce4d-3905-478d-b239-5569e504ede2)


Nu gaan beide containers opgestart zijn. Dit kan gecontroleerd worden met

`docker ps`

![image](https://github.com/emilieLmbrcht/IT-Landscape/assets/160499164/f31a1895-53a3-403b-bddd-31265ba7087e)


## WordPress is geïnstalleerd

Open de admin pagina van wordpress nu op http://localhost:8080

Vanaf hier kan verder gegaan worden met het aanmaken van accounts en configuratie van het systeem.

## Bronnen

[![Watch the video](https://img.youtube.com/vi/gEceSAJI_3s/0.jpg)](https://youtu.be/gEceSAJI_3s)

* https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose