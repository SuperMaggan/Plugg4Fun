# Engelskaläxa vecka 50 – Bionic Body

Övningar för glosorna och läsfrågorna som syntes i den delade läxbilden. Innehåller även ett multiplayerläge som ansluter till den självhostade tjänsten i `server/`.

## Kom igång

Öppna [index.html](./index.html) i en webbläsare. Sidan har flerval, skrivövning, Attack of the Words, vändkort, ordmaraton, läsfrågor och lokal resultatspårning. Multiplayer kräver att spelservern körs och att dess WSS-adress anges första gången.

## Innehåll

Glosor: everyone else, go ahead, comfortable, gadget, device, impossible, fall apart, human, feeling och lean over.

Läsfrågorna visas som övningsprompter. Själva texten och facit till frågorna fanns inte med i bilden, så svaren rättas inte automatiskt.

Resultaten sparas i webbläsarens localStorage separat från spanskaprovet.

## Attack of the Words

Den stora spelplanen visar asteroider med de svenska glosorna, som kommer in från slumpmässiga vinklar. Skriv motsvarande engelska ord innan asteroiden träffar byn. Vid fel skjuter kanonen men missar och asteroiden fortsätter sin färd. Om spelaren har köpt stavningsledtråden och svaret är nästan rätt, visas "NÄSTAN RÄTT" och asteroiden flyger tillbaka till sin startposition för ett nytt försök. En träff ger en poäng och ett mynt; klaras alla tio ord i omgången utan att någon asteroid kraschar får spelaren dessutom 30 bonusmynt. En krasch visar rätt svar och återstående liv. När alla liv är slut återgår spelet till förberedelseskärmen där uppgraderingar kan köpas och ett nytt försvar startas. Tempot ökar under spelets gång.

Mynt, köpta hus, fabriker, uppgraderingar och bästa poäng sparas i webbläsarens localStorage. Uppgraderingsbutiken finns inne i Attack of the Words på förberedelseskärmen, innan försvaret startar. Där kan man köpa upp till två extra startliv (15 mynt styck), tre nivåer med en extra sekund per asteroid (20 mynt styck), permanent visning av ordlängden (25 mynt), en stavningsledtråd som visar "NÄSTAN RÄTT" (25 mynt), tre unika hus (10, 25 respektive 50 mynt) och tre unika fabriker (30, 60 respektive 100 mynt). Fabriker syns i rymdbyn och ger ytterligare 1, 2 eller 3 mynt per lyckad träff. Med stavningsledtråden behöver eleven rätta små stavfel innan asteroiden skjuts ner. Varje hus ger en invånare; invånarna kan ibland ropa ut ordets första bokstäver. Sparningen gäller bara samma webbläsare och enhet.
