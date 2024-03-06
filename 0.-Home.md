# Wat is Docker?
Docker is een platform waarmee je via **containers** applicaties kan bouwen en kan gebruiken. Dit platform zorgt ervoor dat je via je computer containers kan bekijken, maar ook opstarten, aanpassen, stoppen en verwijderen. Maar wat is nu een container? Hieronder volgen een paar begrippen die je moet weten om Docker onder de knie te hebben.
## Container
In het algemeen zorgt een container ervoor dat de containerinhoud geïsoleerd wordt van de andere containers. Een container op Docker doet precies hetzelfde. Maar in de plaats van goederen bevat een container in Docker een applicatie. Die applicatie is ontstaan door een **container image**.
### Container image
Een container image bevat alle bestanden die nodig zijn om de applicatie in de container te kunnen runnen. Dit kunnen scripts zijn, maar ook binaire teksten en andere type bestanden.
## Dockerfile
Een Dockerfile heb je nodig om images te creëren. In dit tekstbestand zitten allerlei commando's die een container image vormgeven. Als je je Dockerfile wilt laten uitvoeren, dan ga via je terminal naar de map van je app en gebruik je volgend commando:

`docker build -t <imageNaam> .`

* `-t` zorgt ervoor dat je je image een naam kan geven zodat je later je container makkelijker terug kan vinden.

* Je hebt misschien al opgemerkt dat `.` op het einde van het commando is. Die punt dient niet om een zin af te sluiten, maar die geeft aan dat je Docker moet zoeken naar een Dockerfile in de map waarin je bezig bent.

Je kan een overzicht van je containers terugvinden op **DockerHub**. Hier kan je containers eenvoudig laten runnen, stoppen en zelfs verwijderen. De containernaam wordt altijd willekeurig gekozen.

De volgende pagina zal instructies tonen om Docker te installeren.
