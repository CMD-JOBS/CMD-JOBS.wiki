# <img src="https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/banner_hashing.svg" width="100%" alt="banner">

## Wat is password-hashing
Vandaag de dag is er op iedere website wel een inlog-systeem te vinden. Hier kan de gebruiker een account aanmaken om later weer mee in te loggen. Vaak kiest de gebruiker een gebruikersnaam en wachtwoord. Deze worden vervolgens in een database opgeslagen. Maar wat als er iets mis gaat met deze database, en alle informatie vrij komt?

Dat is waar hashen van pas komt! Bij het aanmaken van een account wordt het wachtwoord niet in plain-text opgeslagen in de database, maar een gehashde versie hiervan. Hashes zijn vaak lange strings van cijfers en letters door elkaar heen. Als dit uitlekt, kan er nog steeds niemand bij jouw gegevens.

## Hoe hebben wij dit toegepast
Wij van CMD-Jobs vinden gebruikersveiligheid erg hoog staan. Daarom hebben wij ons verdiept in het hashen van onze wachtwoorden. Hiervoor gebruiken wij de package bcrypt. Met deze package kunnen wij hashes aanmaken en opslaan.

_installeren van bcrypt:_
```js
npm install bcryptjs
```

Door bcrypt boven te require in ons js-bestand kunnen wij dit nu gebruiken. Met de onderstaande code maken wij een functie die ervoor zorgt dat het wachtwoord van de gebruiker nu omgezet wordt naar een hash-code.

```js
bcrypt.hash(newUser.password,10, (err, hash)=>{
        newUser.password = hash;
```

![Hashed password in de database](https://github.com/CMD-JOBS/CMD-JOBS/blob/main/images/Hashedpassword.png)

## Salt
_If two users have the same password, they'll have the same password hashes._*

Dat is een probleem, want dit maakt het voor hackers toch weer makkelijk om achter onze wachtwoorden te komen. 

Met verder onderzoek kwamen wij op Salt. Door Salt aan te roepen in onze functie komt er bij ieder wachtwoord een unieke hash-code. Dit lost voor ons het eerdere probleem op! De uiteindelijke code die wij hebben gebruikt voor het hashen van onze wachtwoorden ziet er als volgt uit.

```js
bcrypt.genSalt(10, (err, salt) => {
      bcrypt.hash(newUser.password, salt,(err, hash)=>{
        newUser.password = hash;
   )};
)};
```

Wij raden iedereen aan om het hashen van wachtwoorden toe te passen in komende projecten. Dit zorgt ervoor dat het werken met je applicatie een stuk veiliger is voor jullie gebruiker. 

*[Bron_Hash/Salt](https://crackstation.net/hashing-security.htm#salt)