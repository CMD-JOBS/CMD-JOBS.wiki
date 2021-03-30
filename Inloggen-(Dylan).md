# <img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/banner_inloggen.svg" width="100%" alt="banner">

Jobstory

> Wanneer ik een account heb, wil ik kunnen inloggen, zodat ik gebruik kan maken van de applicatie.

## Inloggen

Wanneer de gebruiker zich heeft geregistreerd (wat ook gelijk in de *database komt te staan), kan de gebruiker inloggen door zijn/haar email en wachtwoord in te voeren, en daarna op de knop `inloggen` te klikken. Wanneer de gebruiker geen account heeft kan de gebruiker een account aanmaken dit kan door op `registreer hier` te klikken onder de inlog knop. 

_*Het wachtwoord wordt gehasht, meer informatie hierover kun je lezen in de volgende topic: [Hashing](https://github.com/CMD-JOBS/CMD-JOBS/wiki/Password-Hashing)_

![Inloggen](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/inlog-scherm.png)

## Errors

Omdat de velden required zijn, geeft de browser zelf errors, maar wij hebben ook gewerkt aan errorhandeling en hierbij aangepaste errors gemaakt.

### Email bestaat nog niet

Wanneer de gebruiker een email probeert in te vullen die niet bekend bij ons is, krijgt de gebruiker een error.

### Verkeerd wachtwoord ingevoerd

Wanneer de gebruiker een verkeerd wachtwoord invoert, krijgt de gebruiker een error.

![Inloggen errors](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/inlog-errors.png)

> Bijhorende topics: [Sass](https://github.com/CMD-JOBS/CMD-JOBS/wiki/sass), [helmet](https://github.com/CMD-JOBS/CMD-JOBS/wiki/Helmet), [hashing](https://github.com/CMD-JOBS/CMD-JOBS/wiki/Password-Hashing) ,[error handeling](https://github.com/CMD-JOBS/CMD-JOBS/wiki/Topic:-Error-handeling---Ashley-Keuning)


