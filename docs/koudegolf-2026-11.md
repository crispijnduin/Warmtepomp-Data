# Wat de koudegolf van eind november kostte

Tussen 22 november en 3 december 2026 ging het gasverbruik van 0,5 naar 5,5 en
weer terug naar 2,3 m³ per dag. Dit is de uitzoekerij achter die uitslag. Alle
cijfers komen uit `warmtepomp.sqlite`, opgevraagd via de logboek-brug.

## Per dag

| dag | warmte kWh | stroom kWh | COP | aanvoer °C | doel °C | buiten min °C | ontdooi u | ontdooi kWh |
|---|---|---|---|---|---|---|---|---|
| 22 nov | 65,6 | 20,6 | 3,18 | 37,7 | 37,1 | 1,1 | 1,1 | |
| 23 nov | 78,1 | 25,6 | 3,05 | 39,1 | 37,7 | 0,1 | 1,9 | |
| 24 nov | 68,1 | 25,7 | 2,65 | 41,6 | 45,9 | −1,7 | 2,4 | −2,6 |
| 25 nov | 62,5 | 26,8 | **2,33** | 42,1 | 46,9 | −1,7 | **6,0** | **−9,2** |
| 26 nov | 74,7 | 30,4 | 2,46 | 44,2 | 49,6 | −2,4 | 3,7 | −6,5 |
| 27 nov | 73,8 | 29,9 | 2,47 | 45,8 | 49,4 | −3,5 | 3,1 | −3,5 |
| 28 nov | 71,0 | 26,5 | 2,68 | 41,9 | 46,8 | −3,1 | 4,5 | −2,7 |
| 29 nov | 72,8 | 23,6 | 3,08 | 40,5 | 35,9 | 1,8 | 1,2 | −1,2 |
| 30 nov | 64,9 | 19,2 | 3,38 | 38,5 | 34,2 | 3,4 | 0,4 | −0,3 |
| 1 dec | 67,2 | 20,1 | 3,34 | 39,6 | 34,9 | 5,2 | 0,6 | −0,5 |
| 2 dec | 54,3 | 14,9 | 3,64 | 36,7 | 34,9 | 6,4 | 0,3 | −0,2 |
| 3 dec | 37,0 | 9,8 | 3,78 | 35,7 | 35,3 | 8,0 | 0,0 | |

De kolom *doel* is `water_target_temperature`, wat de regeling vraagt. Die
volgt de COP op de voet en omgekeerd: hoe hoger het doel, hoe slechter de COP.

## Er is niets aan de instellingen veranderd

Dat was de eerste verdenking, want de COP sprong op 29 november van 2,47 naar
3,08 terwijl het buiten nauwelijks warmer was. De stooklijn is daarom getoetst
op nachtelijke uren (00:00–08:00, zodat zon op de buitenunit niet meetelt), voor
en na die datum:

| buiten °C | doel vóór 29 nov | doel vanaf 29 nov |
|---|---|---|
| 2 | 36,8 | 35,0 |
| 3 | 42,7 | 40,4 |

Bij dezelfde buitentemperatuur vraagt de regeling hetzelfde. De stooklijn is
dus niet verzet; de pomp zat simpelweg op een ander deel van dezelfde lijn.

## De stooklijn is wel steil

Uit diezelfde nachtelijke uren, over de hele periode:

| buiten °C | −3 | −2 | −1 | 0 | 1 | 2 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|---|---|
| doel °C | 50,5 | 48,5 | 43,0 | 44,7 | 42,2 | 36,8 | 35,7 | 34,1 | 31,8 | 31,0 |

Van +7 naar −3 °C klimt het doel van 31 naar 50 °C: bijna twee graden aanvoer
per graad buiten. Dat is een helling die bij radiatoren hoort, niet bij een
warmtepomp, en hij valt precies samen met het moment dat de warmtevraag piekt.

## Wat het kostte

Drie dingen vielen tegelijk samen in de koudste dagen:

1. **De aanvoertemperatuur.** Van 35 naar 46–50 °C. Vuistregel is twee procent
   COP per graad; de gemeten val van 3,3 naar 2,4 klopt daarmee.
2. **Het ontdooien.** Op 25 november zes uur lang, en 9,2 kWh warmte die weer
   uit het water werd getrokken: dertien procent van wat de pomp die dag maakte.
3. **De gasketel.** Die kreeg 20,5 van de 124 uur toestemming om bij te stoken,
   tegen een half uur in de week ervoor. Daar zit het gros van die 28,6 m³ gas.

## De ruimte die er is

De woonkamer bleef al die tijd tussen 17,4 en 18,3 °C, bij een instelling van
18 (overdag 19). In de koudste dagen zakte hij een halve graad: de installatie
hield het huis op temperatuur, maar niet met gemak.

De pomp draaide toen 16 tot 18 uur per etmaal. Daar zit de speelruimte. Een
lagere stooklijn aan het koude eind, gecompenseerd met langere draaitijd, is
voor een warmtepomp vrijwel altijd gunstiger dan kort en heet stoken — en een
lager doel betekent bovendien dat de pomp het doel vaker zelf haalt, waarmee de
ketel minder vaak wordt vrijgegeven.

Dit is een voorstel, geen conclusie: het vergt een proef in een volgende
koudeperiode, met de woonkamer als controle.
