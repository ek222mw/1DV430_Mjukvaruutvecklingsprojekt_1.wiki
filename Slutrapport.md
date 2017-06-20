## Titel
Metal/Rock Wiki
## Datum
2017-06-02
## Abstrakt
Rapporten handlar om utvecklingen av min applikation i kursen 1DV430 Individuellt mjukvaruutvecklingsprojekt som har har pågått under våren 2017. Denna rapport tar upp hur applikationen Metal/Rock Wiki som främst riktar sig till Metal/Rock musikintresserade och hur dessa kan bygga upp en Metal och Rock baserad genre community. Användarna kan skapa genre, band, album och betyg för album och redigera och ta bort sådant som de själva har skapat. Applikationen är uppbyggd av Node.js och ramverket Express, utöver är det CSS ramverket bootstrap, dokument databasen MongoDB med tillhörande ramverket Mongoose.
## Inledning och bakgrund

### Mål
Målet för projektet var att skapa en webbapplikation för Metal- och Rock musikintresserade som i sin tur kan bygga upp en Wikipedialiknande sida genom att kategorisera band och album i genrer och dessutom sätta betyg på albumen. Tanken är att användarna bygger upp sidan med innehållet och administratören sköter så att ingen felaktig information dyker på sidan.

### Teknik
I applikationen användes Node.js och ramverket Express. Express är det största ramverket till Node.js just nu och hjälpen att få vid problem är stor och i tidigare kurser har jag använt av mig ramverket. Det kändes därför naturligt att valet föll på Express. För att lägga ut applikationen publikt använde jag mig av kommandotolken Git shell för att “pusha” upp kod till en konfigurerad site.git fil. Denna fil ligger på en Droplet(Server) hos Digital Ocean och dropleten har stöd för Node.js, Express och dokument databasen MongoDB. För rendera vyer på webbsidan har jag använt mig Express-Handlebars som är ett verktyg för att underlätta rendering av data och kategoriseringen av vyer i applikationen. Utöver detta har jag använt mig av bootstrap för att designa webbapplikationen. 

### Arbetssätt
I projektets början gjorde jag en vision och kort därefter en kravspecifikation(Product backlog). När dessa var gjorda har jag använt mig av ett iterativt arbetssätt som innebär veckolånga iterationer där jag i första skedet av projektet gav mig på de största riskerna i projektet. Varje vecka utom de första och den sista har vi haft veckomöten där man presenterar sin planering för veckan och hur föregående iteration(vecka) gick. När veckan har gått ska man redovisa en tidrapport hur mycket tid varje moment har tagit i planen och skapa en ny plan för nästa iteration. 
## Positiva erfarenheter
Det positiva i det här projektet var att jag fick fördjupa mig ytterligare i Node.js och Express. Fördelen Node.js är att man kan installera plugins som sedan kan användas på ett smidigt sätt, det är en stor fördel jämfört med många andra språk där det oftast behövs skrivas funktioner från grunden. Jag har haft PHP som favoritspråk innan, men nu ligger Node.js på delad första plats med PHP tack vare fördjupningen i den här kursen. En annan positiv erfarenhet är att jag har fått testa på det automatiska test ramverket Mocha som jag inte har jobbat med tidigare och det har gett mig bra kunskaper för framtiden, även om jag inte skrev testerna på det bästa tekniska sättet(finns säkert smidigare sätt att skriva på).    

Det är bra att kursen ställer krav mot att arbeta mot publika webbhotell och allt vad det innebär för det har man som utvecklare stor fördel av kunna när man ska jobba på ett företag i framtiden. Även om jag hållit på mot webbhotell förut så är det alltid positivt att få fräscha upp minnet och bygga på kunskaperna. Jag gjorde de automatiska testerna mot både lokal och publik version och mot Digital Oceans droplet, har jag aldrig utfört automatiska tester och det tar jag med mig som en nyttig och bra erfarenhet.    

Kursen i sig är en bra erfarenhet eftersom jag får fördjupa mig ganska fritt inom vad som helst och inom valfritt språk och det gör att jag kan bygga på mina kunskaper inom ett visst område inför framtiden. Det är också bra att det är strikt planering angående vad som ska göras hela tiden för det gör det lättare att få perspektiv vad som ska göras och hur lång tid det tar.

## Negativa erfarenheter
Negativa erfarenhet i projektet är att det är svårt att uppskatta hur lång tid allt tar, men tycker jag har blivit bättre på det med projektets gång. Det har även varit svårt att skriva tester och att hitta en struktur som funkat för de automatiska testerna och vad som skulle testas. Jag hade relativt svårt att hitta felet efter att jag hade implementerat CSRF(info https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)_Prevention_Cheat_Sheet) skyddet för vy formulären då de automatiska testerna slutade att fungera. Jag försökte först skicka med csrf strängen med testerna, men det var komplicerat att verifiera den, det slutade med att sätta en bit i programmet när jag gjorde testerna så var problemet löst.    

Vissa plugins som används som exempelvis “express-session” kan vara svåra att få att fungera då det räcker med att en inställning är fel så funkar den inte överhuvudtaget och den buggen löste jag efter mycket felsökning och genomgångar. Dokumentationen till alla npm plugins är oftast väldigt liten i synnerhet till om problem uppstår.  

## Sammanfattning
Applikationen är inte unik, men det finns inte allt för många som är baserade på just detta så är alltid intressant att se vart det leder. Det viktigaste för mig är inte själva applikationen, utan att jag har fått fördjupat mig ytterligare i språk och ramverk som jag är intresserad av. Att följa det iterativa arbetssättet kan vara väldigt tidskrävande kan jag tycka, men det ger en god översikt och planering för vad som ska göras och det är något som jag kommer att ha nytta av i framtiden.
