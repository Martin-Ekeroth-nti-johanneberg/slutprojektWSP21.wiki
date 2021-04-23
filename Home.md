# Welcome to the slutprojektWSP21 wiki!

## Lektion 1.

Idag har jag mest läst på om sql för att försöka komma på ett bra sätt hur informationen om hur användarnas matcher ska lagras för att allting ska bli så smidigt som möjligt, också börjat småfila lite på matches och leaderboards sidorna.

## Lektion 2.
Jag började med att strukturera om min mappstruktur och mina routes en del.
Sedan ändrade jag i min databas och gjorde en många till många relations-tabell samt började implementera funktionen för användare att skapa matcher.

## Lektion 3.
**Har gjort:** Denna lektionen har jag fortsatt jobba på matches sidan och nu färdigställt så att man kan skapa matcher m,ed olika användare och gjort felhantering så man inte kan skapa: redan befintliga matcher, matcher med användare som inte existerar, matcher mot sig själv. 

**Kämpat med:** Att få ut rätt data från match-databaserna och att förstå hur jag ska få denna datan till slim och html sidorna.

**Nästa lektion:** Så ska jag försöka implementera matchfunktioner, altså att man faktiskt ska kunna spela dessa matcher man nu skapar.

## Lektion 4
**Har gjort:** Fixade playknappen i amtches och gjorde så att den nu redirectar in till en in_game sida där själva "spelandet" ska ske.

**Kämpat med:** Fixa så att playknappen blir "disabled" när den ska vara det och "klickbar" när den ska vara det.

**Nästa lektion:** Fixa catgories och frågor samt en databas för dessa. Försöka få till så att spelaren kan välja en kategori i spelandet och eventuellt även börja med fråge-spelet.

## Lektion 5
**Har gjort:** Gjort en category databas och integrerat den i ingame sidan.

**Kämpat med:** Att få formuläret att funka med "radio buttons" så att endast ett alternativ kan väljas

**Nästa lektion:** Lägga till frågor som man kan svara på och börja med själva fråge-svarandet

## Lektion 6 
**Har gjort:** Matat in template-questions under questions databasen startat på själva "svara på questions" delen av spelet.

**Kämpat med:** Att få matches databasen att uppdateras så att användarens valda kategorier och de slumpade frågorna matas in där. @match_id verkar ej funka?

**Nästa lektion:** Se till att få match_id att funka eller hitta en annan metod. Komma en bra bit med fråge-svara delen

## Lektion 7 + lite hemarbete
**Har gjort:** 
Nästan fixat klart med själva spelet, man kan nu välja kategori, svara på frågorna - score uppdateras och frågorna sparas så motståndaren kan spela.

**Kämpat med:** 
Denna processen gick faktiskt väldigt smidigt, de enda errors jag fick var ett par stavfel som därmed var väldigt lätta att lösa.

**Nästa lektion:** 
Se till att matcherna kan ta slut - sedan uppdatera ranking och fixa en leaderboard.

## Lektion 8
**Har gjort:** 
Fixat "klart" spelet, finns lite att finslipa förstås, men prioriterar andra funktioner och sidor just nu. Startar leaderboard sidan

**Kämpat med:** 
Att sortera användarna i hashen så att de kommer i rätt ordning till leaderboards sidan.

**Nästa lektion/ göra hemma:** 
Fixa leaderboards och profile-sidan, dokumentera och bugghantering

## Template
**Har gjort:** 

**Kämpat med:** 

**Nästa lektion:** 
