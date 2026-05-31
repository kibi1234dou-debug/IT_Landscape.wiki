## Intro

Komt de zin "het werkt op mijn computer, maar niet op die van de anderen" u bekend voor? Wel, u bent niet de enige. De meeste programmeurs moeten hier helaas mee omgaan, puur omdat ze ontbreken aan de nodige files of softwares om het te kunnen gebruiken. Gelukkig hebben we de ideale app daarvoor. Docker is een open-source platform dat pakketjes maakt die al het nodige materiaal aannemen en makkelijk doorgestuurd worden naar mensen die de app soepel op hun pc willen gebruiken. Nu, hoe doe je dit precies? En waarom zou ik voor een complexe manier kiezen als ik gewoon een virtuele machine kan opstarten? Wel, deze pagina zal dat alles in detail uitleggen.

## Wat?
Nu we in de basis al een beetje weten wat Docker is, laten we wat dieper gaan. Zoals jullie weten is het een open-source platform dat de dienst levert om apps en codes makkelijker te kunnen distribueren. Tegenwoordig zijn de meeste applicaties heel groot geworden, waardoor het bewerken en doorsturen wat moeilijker kan zijn. Niet elke pc heeft hetzelfde OS (operating system) en dezelfde softwares om de codes te kunnen runnen.

Hiermee heeft Docker een unieke manier gevonden om delen van de bestanden (zoals het OS en softwares) virtueel te maken en de codes zelf op de pc te draaien, zodat het proces niet alleen handiger maar ook sneller is. Oorspronkelijk maakten we alleen gebruik van virtuele machines (wat ook handig is), maar dit kan wat trager zijn voor een zwaardere werkvloer, aangezien de servers niet altijd ideaal zijn om te hosten.

Docker heeft een breed assortiment van plugins en extensies, maar alles heeft nood aan deze 2 basismaterialen:

## 1. Containers
Dit is het bestand dat al het nodige materiaal levert om uw code effectief te kunnen runnen. Het helpt het transporteren van nodige bestanden soepeler te laten verlopen, zonder de nood aan een externe virtual machine. Maar om ze effectief te kunnen lezen, zullen we hier het tweede stuk voor nodig hebben.

## 2. Docker images
Images zijn de lezers die Docker eigenlijk wat interessant maken. Ze begrijpen de dependencies om de codes effectief te kunnen runnen. Omdat images immutable zijn (dus je kan geen aanpassingen of veranderingen toepassen aan de image), maken images gebruik van een layering systeem. U kunt het dus bekijken als een bestand dat meerdere bestanden op elkaar heeft. U kunt ook images gebruiken van de officiële site, waar Docker gestructureerde image templates heeft geplaatst die je kan gebruiken.

## Installatie

Nu dat we ongeveer weten wat Docker is, laten we beginnen met het installeren.
1. Installeer Docker via hun site
2. Kies uw operatiesysteem
3. Run de installatie
Om te zien of het gelukt is, ga op de terminal en schrijf deze prompt: docker --version

## Image Pullen
1. Ga naar terminal en typ : docker pull nginx

## Container maken
1. typ docker run -d -p 8080:80 --name my-web -server nginx
2. check uw localhost: https://localhost:8080

## Tricks en Tips
### 1. .dockerignore : Ideaal om bepaalde files te negeren als u iets wilt sturen.
### 2. Alpine Linux : Is een lichte base voor uw images.

## Conclusie
Docker is een handig programma, ideaal om grote bestanden te sturen naar uw collega. Met behulp van images en containers kan je gerust zijn en met overtuiging zeggen dat de code werkt.


BRON: (https://docs.docker.com/build/building/multi-stage/) (https://www.youtube.com/watch?v=DQdB7wFEygo&t=48s) (https://www.youtube.com/watch?v=rIrNIzy6U_g) (https://www.docker.com/resources/what-container/) (https://www.youtube.com/watch?v=NyvT9REqLe4&t=24s) (https://gemini.google.com/app)
