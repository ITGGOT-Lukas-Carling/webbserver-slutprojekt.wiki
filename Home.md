### datum
## Vad har jag gjort?
## Vad var svårt? / Vad hade jag problem med?
## Vad ska jag göra nästa gång?

### 2018-05-03
## Vad har jag gjort?
Idag har jag färdigställt hela webbserverprojektet. Vad detta innebär är att jag skapat en många till många relation där användare kan lägga till andra användare. Fixat med XSS samt SQL-injection så att personer ej kommer ha möjligheten att förstöra för webbsidan. Fixat så att koden skall vara mer lättläst.

## Vad var svårt? / Vad hade jag problem med?
Det svåraste var att fixa med XSS då jag inte var riktigt insatt i hur jag på bästa sätt skulle lösa problemet då websocketen använder sig av många funktioner jag ej har möjlighet att komma åt. För att lösa problemet skapade jag ett filter som skall förhindra vissa saker att användas.

## Vad ska jag göra nästa gång?
Finns ingen nästa gång :(

### 2018-04-26
## Vad har jag gjort?
Dagens lektion har mestadels gått åt till att försöka lösa ett problem som uppstod när jag försökte skicka en variabel som jag fick via params[:variabel]. Det som hände var att när man försökte skicka variabeln till en funktion hade den en ASCII encoding istället för en UTF-8. Detta tog större delen av lektionen vilket inte var så bra eftersom jag vill färdigställa projektet. Dock är det en nödvändig del i mitt arbete och var tvungen att lösas.

## Vad var svårt? / Vad hade jag problem med?
Problem nämnt ovan var i stort sett det enda problem jag hade.

## Vad ska jag göra nästa gång?
Nästa gång skall jag färdigställa min många till många relation så att jag kan kontrollera alla delar av projektet för att då kunna avsluta.

### 2018-04-19
## Vad har jag gjort?
Idag har jag färdigställt login, register samt chattfunktionen. Vi hade även en kort genomgång över vad arbetet innebär och eventuella steg som krävs för att man skall hinna bli klar innan deadline.

## Vad var svårt? / Vad hade jag problem med?
Chatten hade några problem då jag inte ville att rutan man skriver i skall befinna sig i samma ruta som den där all text finns i. Sedan glömde jag även att stänga mina länkar vilket gjorde hela sidan till en länk.

## Vad ska jag göra nästa gång?
Fortsätta koda och förbättra de routes som finns...

### 2018-04-12
## Vad har jag gjort?
Idag har jag fixat register samt funktioner i modulo. Inte så stor framgång idag på grund av många fel. 

## Vad var svårt? / Vad hade jag problem med?
Problem som uppstod var att det uppkom många problem vid modulo-hantering samt var det svårt att hantera databasen. För att lösa problemen började jag med felsökning vilket tog tid.

## Vad ska jag göra nästa gång?
Nästa lektion vill jag färdigställa login samt se till så att chatten fungerar som den skall.

### 2018-03-29
## Vad har jag gjort?
Det jag gjort idag var att färdigställa min projektbeskrivning. Nu är all information med dock finns det saker som kan förbättras. Efter projektbeskrivningen påbörjade jag arbetet med kodningen där jag efter att skapat en bra filstruktur började med att skapa en bra simpel layout för alla vyer.

## Vad var svårt? / Vad hade jag problem med?
Det jag hade svårt med var att grundligt skapa en projektbeskrivning då jag i många fall påbörjar arbetet direkt utan en direkt plan om vad som skall hända. Sedan uppstod det också problem med att css-filen ej kunde hittas och det var på grund av att jag gjort en filstruktur och sedan glömt att byta namn i layout-filen till den lokalisering den befann sig i nu.

## Vad ska jag göra nästa gång?
Nästa gång har jag som mål att sätta upp mitt login system samt möjligtvis även få upp chatten. Forumet med vän-vän är något jag kommer lägga mot slutet då det förmodligen kommer skapa problem och behöver tid. Därför vill jag få klart det enkla först så jag kan lägga mer tid på det svåra.

### 2018-03-22
## Vad har jag gjort?
Idag fixade jag min filstruktur samt påbörjade / avslutade skissen för hur vyerna skulle se ut. Det blev inte riktigt som jag hade tänkt mig då jag först hade trott att jag skulle påbörja arbetet idag men istället var jag tvungen att fortsätta med grunden / förberedelserna.

## Vad var svårt? / Vad hade jag problem med?
Det jag hade svårt med var att veta hur jag skulle göra för att mitt script inte skulle kunnas nås av allmänheten vilket visade sig inte vara ett problem. Istället ligger problemet i vad jag låter scriptet göra. Det var även svårt att implementera ett sekvensdiagram samt ER-diagram då jag inte riktigt är säker på vad min databas skall användas till utöver möjligtvis en friend-friend databas.

## Vad ska jag göra nästa gång?
Nästa gång vill jag färdigställa alla förberedelser så att jag snabbt kan komma igång med arbetet och skapa optimeringar.

### 2018-03-15
## Vad har jag gjort?
Idag har jag påbörjat arbetet genom att skapa en projektbeskrivning. Denna innehåller information om vad arbetet handlar om. Funktionalitet, produktbeskrivning samt information om varje funktionalitet. Idén till arbetet var redan påbörjad och därför behövdes inte någon "brainstorming". Vagrant sattes även upp för att nästa lektion enkelt kunna komma igång med arbetet.

## Vad var svårt? / Vad hade jag problem med?
Det som var svårt var nog att skapa en detaljerad beskrivning av arbetet då idén var enklare i teorin än i praktiken. Sedan var det även svårt att hitta på en bra idé för att ha en många till många relation.

## Vad ska jag göra nästa gång?
Nästa gång skall jag påbörja arbetet / skissa mer samt finna en bra många till många relation. Viktigast är att få en bra arbetsplanering som jag kan följa genom projektets gång.
