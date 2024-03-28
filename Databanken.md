# Relationele databanken

## Wat is het?
Een relationele database is een gegevensbestand, waarbij de data worden opgeslagen in tabellen, die met elkaar worden verbonden, zodat er een relatie kan worden gelegd tussen records uit verschillende tabellen. 

## Aantal voorbeelden 
1. Retail Industry - Inventory Management
Relationele databases spelen een cruciale rol bij het beheren en organiseren van grote hoeveelheden voorraadgegevens voor detailhandelsbedrijven.

Een database kan volgende tabellen bevatten:
* Producten
* Categorieën
* Leveranciers
* Voorraad
* Verkooptransacties


2. Health Care - Electronic Medical Records
Relationele databases vormen de basis voor EPD-systemen, waardoor zorgverleners enorme patiëntgegevens kunnen opslaan, beheren en analyseren.
* Patients
* Diagnoses
* Medications
* Lab Results
* Treatment plans

Bronnen:
https://appmaster.io/blog/real-world-examples-of-relational-databases

# NoSQL

## Key Value DB
een soort niet-relationele database, ook bekend als NoSQL-database, die een eenvoudige key-value-methode gebruikt om gegevens op te slaan

## In Memory Db
Een in-memory database (IMDB) slaat computergegevens op in het hoofdgeheugen van een computer in plaats van op een schijf, om snellere responstijden te produceren. Door toegang te krijgen tot gegevens die in het geheugen zijn opgeslagen, hoeft u geen tijd meer te besteden aan het opvragen van gegevens op een schijf.

## Document DB
Documentdatabases zijn een categorie van NoSQL-databases die gegevens opslaan als JSON- en andere gegevensserialisatiedocumenten in plaats van kolommen en rijen zoals in een relationele SQL-database. Ze zijn een subklasse van het NoSQL-databaseconcept met sleutelwaardeopslag. Documentdatabases bieden een betere ontwikkelaarservaring omdat ze nauw aansluiten bij moderne programmeertechnieken. Het is gemakkelijk om JSON te lezen, en het is vertaalbaar naar de talen die ontwikkelaars tegenwoordig het vaakst schrijven.

## Graph DB

* Grafische structuur 
* Relatiegericht 
* Flecibele datamodellering
* Cypher Query Language
* Gebruikersscenario's
* Schaalbaarheid


# Wat is consistentie
Consistentie verwijst, in de context van gedistribueerde systemen en databases, naar de eigenschap die ervoor zorgt dat alle replica's of knooppunten in het systeem dezelfde weergave van de gegevens behouden, waarbij ze zich houden aan een gespecificeerde reeks regels of beperkingen. Het zorgt ervoor dat de gegevens coherent en correct blijven in het hele systeem, ook al zijn de gegevens over meerdere locaties of knooppunten verspreid.

## Eventual 
* Updates verspreiden asynchroon
* Tijdelijke afwijkingen voor convergentie
* Prioriteit voor beschikbaarheid boven strikte consistentie.

## Strong
* Updates synchroniseren synchroon.
* Alle replica's tonen altijd dezelfde status.
* Prioriteit voor gegevensintegriteit boven beschikbaarheid.

# Normalisation vs denormalisation 

## Normalisation 

Het efficiënt organiseren van gegevens door redundantie te minimaliseren, anomalieën te verminderen en gegevensintegriteit te waarborgen via gestructureerde tabelrelaties.

## Denormalisation

Opzettelijk redundantie introduceren om de query-prestaties te verbeteren door het aantal joins en aggregaties te verminderen, vooral handig voor leesintensieve systemen.







https://medium.com/@abhirup.acharya009/strong-consistency-vs-eventual-consistency-19ce6f87c112


