Deze features zijn door Robbin en Ashley samen gedaan omdat deze functionaliteiten nauw met elkaar zijn verweven.

De Job Story die deze features oplossen zijn:

> 4. Wanneer ik de app gebruik, wil ik duidelijk zien wat de vacatures precies inhoudt, zodat ik weet of het echt iets voor mij.

> 6. Wanneer ik een vacatures heb gevonden, wil ik makkelijk in contact kunnen komen met de opdrachtgever, zodat ik mijn interesse en motivatie kan toelichten.

> 8. Wanneer ik een toepasselijke vacature heb gevonden, wil ik deze opslaan, zodat ik deze later makkelijk kan terugvinden.


## Resultaten
Op basis van het profiel worden er met behulp van deze feature verschillende resultaten getoond die passen bij de gebruiker.

```
await vacaturesCollection.find({})
    //  Filteren op profiel van ingelogde gebruiker
    .where('opleidingsNiveau').equals(req.session.user.opleidingsNiveau)
    .where('functie').equals(req.session.user.functie)
    .where('dienstVerband').equals(req.session.user.dienstverband)
    .where('bedrijfsGrootte').equals(req.session.user.bedrijfsGrootte)
```
Flow: 
![resultatenpagina](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/resultatenpagina.png)
Zoals je ziet kan de gebruiker door de verschillende vacatures heen scrollen. Wanneer de gebruiker een vacature heeft gevonden die past bij zijn/haar vereisten kan er op de contact button geklikt worden. Via deze button wordt je doorverwezen naar de website van het bedrijf.



