# <img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/banner_headlessCMS.svg" width="100%" alt="banner">

## About Strapi
Voor het onderhoud van websites is het gunstig om gebruik te maken van een content management systeem (CMS). De naam zegt het al, met een CMS kun je content managen. Een bekende CMS is bijvoorbeeld WordPress maar ook bij het maken van een Node.js applicatie kan je een CMS gebruiken. Dit doe je met behulp van een zogenaamde Headless CMS. Voor CMD-JOBS ben ik gaan expirementeren met de Headless CMS Strapi.io.

Strapi is een open-source project ([Github Strapi](https://github.com/strapi)). Met Strapi kan je de content van je webapplicatie managen. Je kan Mongo gebruiken in combinatie met mySQL maar ook met MongoDB. Op deze manier kan je data intuïtief wijzigen in je database.

## Installatie en gebruik
Strapi kan je als volgt installeren op webapplicatie:
```
npm create strapi-app my-project --quickstart
```

Let op: in deze installatie moet je niet gebruikmaken van de Quickstart maar van de Custom installatie.
Hierin geef je aan dat je gebruik wilt maken van MongoDB. Je levert vervolgens de gegevens van de Database aan en de connectie wordt succesvol gemaakt.

Om Strapi te starten moet je de volgende command gebruiken:
```
arjay@LAPTOP-SRF1LL8U:~/CMD-JOBS$ cd cmdjobs/
arjay@LAPTOP-SRF1LL8U:~/CMD-JOBS/cmdjobs$ npm run develop
```

Als dit allemaal is gelukt kan je in je webbrowser verbinden met de CMS door naar [http://localhost:1337/admin](http://localhost:1337/admin) te gaan.

Hier kan je een account aanmaken als administrator.

## Case en gebruik CMS
In het geval van CMD-JOBS zou het handig zijn als je met behulp van de CMS vacatures kan toevoegen en bewerken.
Om dit te kunnen doen heb ik binnen Strapi een nieuwe collectie aangemaakt met de Content-types-builder:

![strapi](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/strapi1.JPG)

Gezien het hier om een al bestaande data collectie ging was het zeer belangrijk dat de datatypes exact overeenkomen.
Wanneer je deze correct hebt overgenomen verschijnen gelijk al de bestaande vacatures in de collectie binnen Strapi:

![strapi](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/strapi2.JPG)
![strapi](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/strapi3.JPG)

Als je hier data invoert en deze opslaat worden deze automatisch verstuurd naar de desbetreffende collectie in MongoDB.

Mission accomplished! 

## Bronnen
Quick Start Guide. (n.d.). Strapi.Io. Retrieved March 26, 2021, from https://strapi.io/documentation/developer-docs/latest/getting-started/quick-start.html#_1-install-strapi-and-create-a-new-project

Setting up Strapi CMS with MongoDB Atlas. (2020, October 27). [Video]. YouTube. https://www.youtube.com/watch?v=fecd0C9dUp0&feature=youtu.be

Welcome to the Strapi developer documentation! (n.d.). Strapi.Io. Retrieved March 25, 2021, from https://strapi.io/documentation/developer-docs/latest/getting-started/introduction.html