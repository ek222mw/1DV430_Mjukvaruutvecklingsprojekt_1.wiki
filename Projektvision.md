
# Vision
## Bakgrund och Problembeskrivning
Det finns ibland vissa feltolkningar inom musikgenrerna och jag tänkte ta ut vilka mina favoritband är i varje genre och sedan presentera dessa på en webbsida. Det finns för lite bra musik sidor med kvalitativt innehåll och oftast med för mycket kvantitet på sina sidor. Jag tycker det finns för få musikkategori webbsidor där användaren har en roll att kunna utöka innehållet istället för att bara administratörer gör detta. Därför kommer jag att bygga en webbsida som kommer att bestå av kategorisering av genrer innehållandes band som i sin tur har album kopplade till sig, tanken är sedan att dessa album skall betygsättas. Användaren kan oftast inte påverka mycket av innehållet, tanken är att på min webbsida skall användaren ha Create, Read, Update och Delete(CRUD) funktionalitet på sådant som användaren själv har skapat. CRUD funktionalitet skall finnas i alla fall på genre, band till genre och troligtvis på album till band och betygsättning album. Liknande webbsidor är oftast dåliga på att offline notifiera när något nytt händer även om service workers har kommit mer och mer de senaste åren. Min webbsida ska innehålla offline notifikationer till Slack när en ny genre skapas. Sidan ska eventuellt ha bilduppladdning för genres,album och band fast i sådana fall bara för administratören. 

### Problemlista
* De flesta webbsidor med musikinnehåll har för mycket onödigt på sina webbsidor, blir ointressant och svårt att hitta på.  
* De flesta sidor är väldigt dåligt utformade i sina menyer, informationen man söker blir svårhittad.  
* Kategoriseringen av musiken kan ibland bli svårdefinierad och ett band kan bli med i flera genrer av musik när bandet egentligen bara skall ha varit med på ett ställe.  
* Konkurrerande sidor saknar oftast en funktion för att kommunicera med administratören angående innehållet på webbsidan.  
* Liknande sidor har sällan login system där användaren får vara med påverka saker, exempelvis betygsättning av ett album eller addera nya band till en genre osv.  
* Sidorna saknar oftast också någon form av offline notifieringar till användaren.

## Användargrupper/Aktörer (End Users)
* Jag
* Produktiva företag inom musiken som t.ex. skivbolag.
* Musikintresserade som vill hjälpa till att kategorisera musik. 
### Intressenter (Stakeholders)
* Alla sorters personer.
* Främst musikintresserade inom genren.
* Produktiva företag inom musiken som t.ex. skivbolag.

## Liknande/Konkurrerande System
Loudwire - Utländsk musiktidning som även är nyhets distributör inom metal/rock/punk musiken. 
RockNytt - Svensk nyhetssida med samma målgrupp som Loudwire. Har många likheter med Loudwire fast marknaden är riktad mot svenska läsare istället för hela världen. 
Wikipedia - En allsidig webbsida som har fakta om det mesta i världen, framför allt kategorisering av musik. 
Map of Metal(http://mapofmetal.com/) - Webbsidan kategoriserar metal musik i genrer på en karta.
## Marknad
Loudwire utländsk musiktidning som även är nyhets distributör inom metal/rock/punk. Styrkor är att webbsidan är känd och har många läsare. Svagheter är att användaren inte kan påverka innehållet. Det vill säga saknar en login funktion och betygsättning av album. Dessutom får användaren hem nyhetsbrev på sin definierade e-mail, istället för att logga in och sedan läsa nyhetsbrev på deras egna mail på sidan som tycker hade varit en bättre approach. De betygsätter genom olika cage matches mellan olika band, dvs. vilket band som ska gå vidare i matchen. Rocknytt har ungefär samma styrkor och svagheter som Loudwire kommer inte att ta upp dem av den orsaken.    

Wikipedias styrkor är att användarna ges möjligheter att påverka innehållet. Svagheter är att innehållet kanske inte alltid stämmer till 100% eftersom informationen oftast kommer från användare.    

Det som gör Map of Metal unik är att den kategoriserar på en karta vart varje metal genre startade geografiskt samt historiskt. Styrkorna är att webbsidan ger ut mycket information visuellt och det är lätt att förstå vad sidan vill förmedla. Svagheter är väl att användaren inte kan påverka eftersom sidan redan är färdigbyggd troligtvis, för nu iaf.     




## Baskrav (Features)
* BK 1: Skapa en webbsida där en rock/metal musik genre kan kategoriserar på ett kvalitativt sätt.

* BK 2: Webbsidan ska innehålla användarsystem, CRUD-system för exempelvis genre m.fl. 

* BK 3: Webbsidan ska innehålla ett administrationsgränssnitt.

* BK 4: Webbsidan skall kunna skicka ut offline notifikationer till en användare när något specifikt händer på webbsidan.

* BK 5: En användare skall endast kunna hantera sin egna data.

* BK 6: Användare ska kunna betygsätta på webbsidan.
  

## Tekniker
### Server
* Programmeringsspråk - Javascript(Node.js)  
* Webbserver - Node.js  
* Server ramverk - Express   
* Databas - MongoDB  
* ODM - Mongoose  
* Reverse proxy - Nginx  
* Test ramverket Mocha  
### Klient
* CSS ramverk - Bootstrap  
* HTML5  
* Javascript   

Emil Karlsson		ek222mw	UD13.

