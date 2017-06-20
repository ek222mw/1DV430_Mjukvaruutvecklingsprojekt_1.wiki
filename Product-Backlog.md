# Product backlog Metal/Rock Wiki

## Referenser

[Vision](https://github.com/ek222mw/1DV430_Mjukvaruutvecklingsprojekt_1/wiki/Projektvision) Metal/Rock Wiki  

Här beskrivs bakgrund, användargrupper och baskrav.  

## Krav

Kraven ordnade i prioritetsordning med status och referenser  

Aktörer

## Primära Aktörer

### 1 Medlemmar

Vill tryggt och enkelt kunna registrera sig. Logga in och sedan kunna sätta betyg på album eller skapa en genre och sedan lägga till ett nytt band exempelvis.

### 2 Produktiva företag, t.ex. skivbolag.

Ska enkelt kunna betygsätta ett album och få en offline notifikation om något nytt läggs upp.

### 3 Admin

Ska ha ett användargränssnitt så admin kan justera saker som blir felaktiga. Vara den som löser problem som inträffar. Ansvarig för support runt webbsidan.

## Stödjande Aktörer

### Admin

Vill kunna så fort som möjligt åtgärda fel vid inloggning eller andra problem med webbsidan.

## Offstage Aktörer

### Datorinspektionen(PUL)

Kontrollerar så personuppgiftslagen följs genom avtal med medlemmarna.

## Funktionella Krav

### F1 Inloggning via webbsidan

Medlemmarna måste registrera sig och logga in för att sätta ett betyg, skapa nya genrer,band och album m.m.

## Användningsfall

### 1 Medlemmarna
| `Id`      | `Namn`    |`Status` |`Beroende`|
|-------------|:------------:|:-------:|-----------:| 
|  AF 1.1|    Registrera sig själva på webbsidan       |   Klar      |   AF 3.2       |
|  AF 1.2|   Kontakta support gällande inloggningsfel        |   Klar      | AF 3.10   | 
|  AF 1.3|  Create/Read/Update/Delete(CRUD) genre,band och album på sådant som de själva har skapat |  Klar      |   AF 3.7, 3.8, 3.9       |
|  AF 1.4      |   Betygsätta album     |   Klar        |     AF 3.3        |  
### 2 Produktiva företag
| `Id`      | `Namn`    |`Status` |`Beroende`|
|-------------|:------------:|:-------:|-----------:|
| AF 2.1   |    Registrera sig själva på webbsidan  |  Klar      |     AF 3.2     |
|    AF 2.2       |   Kontakta Support gällande inloggningsfel        | Klar        |   AF 3.10       | 
|    AF 2.3       |   CRUD genre,band och album på sådant som de själva har skapat        |   Klar      |   AF 3.7, 3.8, 3.9       |  
|  AF 2.4      |   Betygsätta album     |   Klar        |     AF 3.3        |
### 3 Admin
| `Id`      | `Namn`    |`Status` |`Beroende`|
|-------------|:------------:|:-------:|-----------:|
|   AF 3.1        |   Hantera fel på webbsidan        |  Klar       |          |
|    AF 3.2       |   Skapa funktionalitet för inloggning        |  Klar       |          | 
|    AF 3.3       |     Skapa funktionalitet för betygsättning album      |  Klar      |          |
|    AF 3.4       |     Skapa funktionalitet för administrationsgränssnitt      |   Klar      |          |
|     AF 3.5      |    Skapa design för webbsidan       |  Klar       |          | 
|   AF 3.6        |   Skapa funktionalitet för offline notifikationer        |   Klar      |          |
|   AF 3.7        |   Skapa funktionalitet för CRUD genre        |   Klar      |          |
|   AF 3.8        |   Skapa funktionalitet för CRUD band        |  Klar       |          | 
|    AF 3.9       |    Skapa funktionalitet för CRUD album       |   Klar      |          |
|   AF 3.10        |   Implementera funktionalitet så användare kan kontakta support        |  Klar       |          |   

## Ickefunktionella Krav

* Projektkrav

* Begränsningar

* B1 Implementation

* Metal/Rock Genre skall implementeras med HTML 5, CSS3, och javascript och datan ska lagras i en MongoDB databas.

## Kvalitetskrav

### Användbarhet

### Anv 1 Grafisk Utformning

Metal/Rock Wiki skall grafiskt utformas som den befintliga webbsidan i fråga om färg och form. En medlem skall inte se eller känna någon skillnad jämfört med webbsidan när den loggar in.

## Referens till testfall
För att hitta testfallen till användningsfallen gå till testspecifikationen med följande [länk](https://github.com/ek222mw/1DV430_Mjukvaruutvecklingsprojekt_1/wiki/Testspecifikation)