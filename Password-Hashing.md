## Wat is password-hashing
Vandaag de dag is er op iedere website wel een inlog-systeem te vinden. Hier kan de gebruiker een account aanmaken om later weer mee in te loggen. Vaak kiest de gebruiker een gebruikersnaam en wachtwoord. Deze worden vervolgens in een database opgeslagen. Maar wat als er iets mis gaat met deze database, en alle informatie vrij komt?

Dat is waar hashen van pas komt! Bij het aanmaken van een account wordt het wachtwoord niet in plain-text opgeslagen in de database, maar een gehashde versie hiervan. Hashes zijn vaak lange strings van cijfers en letters door elkaar heen. Als dit uitlekt, kan er nog steeds niemand bij jouw gegevens.

## Hoe hebben wij dit toegepast
Wij van CMD-Jobs vinden gebruikersveiligheid erg hoog staan. Daarom hebben wij ons verdiept in het hashen van onze wachtwoorden. Hiervoor gebruiken wij de package bcrypt. Met deze package kunnen wij hashes aanmaken en opslaan.

_installeren van bcrypt:_
'''js
npm install bcryptjs
'''