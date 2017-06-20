### Analys
I förra iterationen flöt det på bra, jag han med att implementera hela genre delen med tester inkluderade förutom testerna för “Delete” funktionen som jag ska fixa den här iterationen. Fick ändra tider i iterationsplanen då jag först inte tänkte på att veckan blev kortare den här veckan i och med påsken. Lade även till en 1 timme för att göra en ny release av applikationen på en produktionsserver. Tog lite extra tid på testerna för hittade en bugg med min test suite där det var svårigheter att köra dem genom https, löste det genom att bara köra http mellan nginx och node servern på produktionsservern istället för https.  
### Mål
Syftet med denna iteration är att fortsätta att implemenetera testfallen för genre delen “Delete” i mocha. Skall sedan påbörja implementation av band och offline notifikationer(Slack). Slutligen ska jag jobba vidare med övrig dokumentation, iterationsplanen för nästa vecka och göra en ny release av den nya funktionaliteten på en produktionsserver.  
### Tidsplan Iteration 3
| `Krav`      | `Uppgift`    |`Status` |`Skattad tid`| `Verklig tid`|
|-------------|:------------:|:-------:|:-----------:|-------------:|  
|        AF 3.6     |    Påbörja implementation med offline notifikationer |   Klar    |   3          | 3,5            |
|       AF 1.3,2.3      |   Implementera testfallen för genre del “Delete” i mocha           |  Klar     |     2,5       |     3         |
|      AF 1.3,2.3,3.8       |     Påbörja implementation av band arkitektur |    Klar    |       6      | 7            |
|             |    Kontinuerligt jobb med dokumentation |    Klar           |    3       |     1,5         |
|             |    Ta fram en plan för iteration 4          |    Klar           |     1,5       |   1           |
|             |    Gör en ny release för uppvisning kommande vecka          |    Klar          |     1       |   1           |
|             |              |      Summa         |    17       |         16,5     |
|             |              |    Tid sedan föregående iteration     |      82      |   80     | 
|             |              |      Tid totalt i projektet   |        99    |   96,5           |
