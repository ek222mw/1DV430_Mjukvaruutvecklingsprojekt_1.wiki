# TestSpecifikation
## Testplan
### Typer av tester
* Automatiska integrationstester 
* Automatiska och manuella enhetstester

### Länk till automatiska tester
* [Tests](https://github.com/ek222mw/1DV430_Mjukvaruutvecklingsprojekt_1/blob/master/test/index.js)

### Funktioner som kommer att testas
* Test: Registrering användare, Krav: AF 1.1, 2.1
* Test: Create/Read/Update/Delete(CRUD) genre, Krav: AF 1.3, 2.3  
* Test: Kontakta support genom kontaktformulär, Krav: AF 1.2, 2.2, 3.10  
* Test: Login funktion, Krav: AF 3.2  
* Test: Skapa funktionalitet för administrationsgränssnitt - Skapa genre med ny bild eller standardbild, Krav: AF 3.4  
* Test: Skapa funktionalitet för offline notifikationer - Avregistrera användare från Slack notifikationer, Krav: AF 3.6  
   
### Info 
Jag kommer att använda mig av test ramverket Mocha för att testa min applikation. Testfallen kommer att skrivas i kod och förklaras så tydligt som möjligt där i applikationens mapp Test. Min strategi är att skriva något test varje vecka så jag inte har en stor hög av tester att skriva i slutet av projektet. För att köra testerna körs kommandot npm test i Node kommandotolken, eventuellt kommandot Mocha om mocha har installerats globalt(npm install mocha -g). Tanken är att testerna ska köras en gång i veckan, testerna kommer att vara automatiska och manuella. Kommer att testa inloggningssystemet i första hand sedan kommer funktionen Create, Read, Update, Delete(CRUD) genre att testas. Allt kommer inte att bli testat i applikationen för det kommer att ta för mycket tid, därför kommer vissa funktioner att väljas ut.

## TF AF 1.1, 2.1 Registrera sig själva på webbsidan

Testar så att man kan skapa en användare.  
Refererar till: “TF AF 1.1, 2,1 Registrera sig själva på webbsidan” som finns i applikationens test mapp “test” och vidare i filen “index.js”. 

### Förkrav

Inget förkrav.
### Efterkrav

Användare skapas.
### Typ av test

Automatiskt

### Huvudscenario
1.Användaren besöker startsidan och klickar på länken “Register”.

2.Användaren matar in önskat användarnamn, lösenord och email och klickar på Create user knappen och får ett meddelande med att allt gick bra om uppgifterna var korrekt ifyllda.

### Alternativa scenarier
1.Besökaren kan ej skapa konto och får då kontakta admin på email.

## TF AF 1.2, 2.2, 3.10 Kontakta support genom kontaktformulär

Testar att en besökare kan kontakta support genom att använda kontaktformuläret på startsidan.
### Förkrav

Tillåt osäkra skript i adressfältet(Chrome) eller liknande för andra webbläsare.
### Efterkrav

Skall se ett meddelande om att mejlet har skickats.

### Typ av test

Manuellt

### Huvudscenario

1. Besökaren fyller i alla fält.

2. Besökaren bekräftar att denna ej är en robot genom att klicka på rätt bilder enligt beskrivningen.

3. Besökaren klickar på “Send message!”.

4. Besökaren får ett meddelande om att mejlet har skickats.
### Alternativa scenarier

1. Besökaren fyller i alla detaljer korrekt, men tredjepartstjänsten ligger nere och kan ej skicka ut mejlet till support.

2. Servern ligger nere och sidan kan ej nås för tillfället.
### Testfall
| `Testfall nummer`      | `Input`    |`Förväntad output` |`Motivering`|
|-------------|:------------:|:-------:|-----------:|  
|        1     |    Besökaren fyller i alla detaljer korrekt. |   Besökaren får ett meddelande om att mejlet har skickats.    |   Testar att besökaren kan kontakta support.          | 
|       2      |   Besökaren lämnar “Subject” fältet tomt.           |  Besökaren får ett felmeddelande att ämnet är tomt och behöver fyllas i.     |     Testar att formuläret kräver att alla fält måste fyllas i.     |  
|        3     |    Besökaren struntar i att bekräfta att denna ej är en robot. |    Besökaren får inget meddelande om att mejlet har skickats.           |    Testar att robotar ej kan skicka spam mejl till support.       | 



## TF AF 1.3,2.3 Create/Read/Update/Delete(CRUD) genre

Testar att man kan skapa, editera och ta bort en genre. I det här testerna har vi valt ut att testa specifikt på genre och bortsett ifrån CRUD band och album.

Refererar till: “AF 1.3,2.3 Create/Read/Update/Delete(CRUD) genre,band och album på sådant som de själva har skapat” som finns i applikationens test mapp “test” och vidare i filen “index.js”. 

### Förkrav
Inloggad användare.
### Efterkrav

Skall skapas, editeras eller tas bort en genre.

### Typ av test

Automatiskt

### Huvudscenario

1.Användaren loggar in.

2.Användaren klickar på knappen  “Create new genre” i menyn, användaren matar sedan in namnet på genren och klickar på knappen “Create genre”. Användaren får ett meddelande att genren har skapats.

2.1 Användaren klickar på länken  “Edit” vid vald genre, användaren ändrar sedan namnet på genren och klickar på knappen “Update genre”. Användaren får ett meddelande att genren har ändrats.

2.2Användaren klickar på länken  “Delete” vid vald genre, användaren får sedan konfirmera att radera genren genom att trycka på knappen “OK”. Användaren får ett meddelande att genren har raderats.

### Alternativa scenarier

1.Användaren får ett felmeddelande att inmatningen inte är korrekt eller att användaren inte har rättigheter att göra en viss ändring eftersom denna då inte är ägare av genren.

## TF AF 3.2 Login funktion

Testar att om en användare/medlem kan logga in på webbsidan.

### Förkrav

Skapat ett konto på webbsidan.

### Efterkrav

Få en plats i databasen.

### Typ av test

Manuellt

### Huvudscenario
1. Användaren skapar ett konto genom att trycka på “Register” länken i menyn och fylla i korrekta detaljer.  

2. Användaren testar att logga in.
### Alternativa scenarier
1. Systemet skickar tillbaka felmeddelande om användare ej matat in rätt uppgifter.  

2. Servern ligger nere och loginsidan kan ej användas för tillfället.
### Testfall
| `Testfall nummer`      | `Input`    |`Förväntad output` |`Motivering`|
|-------------|:------------:|:-------:|-----------:|  
|        1     |    Användarnamn: username , Lösenord: password |   Användaren skall lyckas logga in.    |   Testar att en användare med rätt uppgifter kan logga in.          | 
|       2      |   Användarnamn: username , Lösenord: asdasd           |  Användaren kommer att få felmeddelande att loginuppgifterna var felaktiga.     |     Testar att användaren får ett meddelande om lösenordet är felaktigt.     |  
|        3     |    Användarnamn: , Lösenord: password |    Användaren kommer att få felmeddelande att loginuppgifterna var felaktiga.           |    Testar att användaren får ett felmeddelande om användarnamnet är tomt.       |     
|         4    |    Inget          |    Användaren kommer att få felmeddelande att loginuppgifterna var felaktiga.           |     Testar att inte mata in någonting för att se att användaren får ett bra felmeddelande.       | 

## TF AF 3.4 Skapa funktionalitet för administrationsgränssnitt - Skapa genre med ny bild eller standardbild.

Testar att en administratören kan skapa en genre och lägga upp en ny bild samtidigt eller strunta i att ladda upp en ny bild och få en standardbild istället.

### Förkrav

Inloggad som administratör.
### Efterkrav

Skall se den nya genren med den nya bilden/standard bilden på en genre sidan.

### Typ av test

Manuellt

### Huvudscenario

1. Administratören trycker på “Create new genre”.  

2. Administratören matar in ett genre namn som ej redan finns.  

3. Administratören laddar upp en ny bild genom att trycka på knappen “Välj fil”.  

4. Admin trycker på knappen “Create genre”.   
### Alternativa scenarier

1. Admin försöker skapa ladda upp något annat än en bild och ska då få ett felmeddelande.  

2. Admin struntar i att ladda upp en ny bild och får därmed en standardbild tillhörande genren.  

3. Servern ligger nere och skapa genre sidan kan ej nås.  

### Testfall
| `Testfall nummer`      | `Input`    |`Förväntad output` |`Motivering`|
|-------------|:------------:|:-------:|-----------:|  
|        1     |    Admin trycker på länken “Create new genre” i menyn. |   Admin skall komma till “Create new genre”sidan.    |   Testar att admin kan komma åt skapa ny genre sidan.          | 
|       2      |   Admin matar in ett genre namn som ej redan finns och laddar upp en ny bild.            |  Admin får ett meddelande om att en ny genre har skapats och denna skall finnas på genre sidan.     |     Testar att admin kan skapa ny genre med en ny bild.     |  
|        3     |    Admin matar in ett genre namn som redan finns. |    Admin kommer att få felmeddelande att något gick fel.           |    Testar att admin ej kan skapa dubbletter av genrer.       |     
|         4    |    Admin matar in ett genre namn som ej redan finns och försöker ladda upp något annat än en bild.          |    Admin kommer att få felmeddelande att detta ej är en giltig bild.           |     Testar att admin ej kan ladda upp något annat än en bild tillhörande genren.       | 
|         5    |    Admin matar in ett genre namn som ej redan finns och laddar inte upp någon bild.          |    Admin får ett meddelande om att en ny genre har skapats och denna skall finnas på genre sidan med standardbild.           |     Testar att admin kan skapa en genre utan att behöva lägga till en ny bild varje gång.       |

## TF AF 3.6 Skapa funktionalitet för offline notifikationer - Avregistrera användare från Slack notifikationer 

Testar att en användare kan avregistrera sig från Slacks notifikationer

### Förkrav

Registrerat sig och gått med i teamet och verifierat sig på webbsidan.

### Efterkrav

Skall ej få några fler notifieringar.

### Typ av test

Manuellt

### Huvudscenario

1. Användaren trycker på länken “Unsubscribe from Slack”.
2. Användaren trycker på knappen “OK”.
3. Användaren får ett meddelande att denna har blivit avregistrerad från Slack notifieringar.

### Alternativa scenarier

1. Användaren har inte bjudit in sig själv och får ett meddelande att denna ej kan avregistrera sig.
2. Användare har inte verifierat sig och får ett meddelande att denna ej kan avregistrera sig själv.
3. Servern ligger nere och sidan för avregistrering kan ej nås för tillfället.
### Testfall
| `Testfall nummer`      | `Input`    |`Förväntad output` |`Motivering`|
|-------------|:------------:|:-------:|-----------:|  
|        1     |    Användaren trycker på länken “Unsubscribe from Slack” i menyn. |   Användaren skall komma till bekräftelse sidan.    |   Testar att en användare som är registrerad på Slack kan komma åt avregistreringssidan.          | 
|       2      |   Användaren trycker på “OK” på bekräftelse sidan.            |  Användaren får ett meddelande om avregistrering från Slack har lyckats.     |     Testar att användaren kan avregistrera sig.     |  
|        3     |    (Användaren har ej bjudit in sig själv till Slack teamet). Användaren trycker på länken “Unsubscribe from Slack” i menyn. |    Användaren kommer att få fel meddelande att denna ej har några Slack uppgifter.           |    Testar att användaren ej kan avregistrera sig om denna ej har några uppgifter att ta bort.       |     
|         4    |    (Användaren har ej verifierat sig). Användaren trycker på länken “Unsubscribe from Slack” i menyn.          |    Användaren kommer att få fel meddelande att denna ej har några Slack uppgifter.           |     Testar att användaren ej kan avregistrera sig om denna ej har några uppgifter att ta bort.       | 

 










