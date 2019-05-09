2019-03-28

Vad har jag gjort? 
Jag har gjort ett ER diagram, där jag har designat min databas struktur. Jag har gjort mitt register system.

Vilka problem?
Inga såvitt jag vet.

Vad ska du göra nästa gång?
Göra klart inloggningssystemet. Designa startsidan kort.

2019-04-04

Vad har jag gjort? 
Jag har gjort klart login systemet, jag har börjat med MVC struktur i koden. Jag har gjort en validerings kod som kollar om man är inloggad eller inte.

Vilka problem?
Jag hade problem med valideringskoden, problemet var att jag hade en slim() i en funktion i stället för redirect().
Jag hade problem med designa hur layouten och koden för webbshopen ska se ut.

Vad ska du göra nästa gång?
Jag ska börja med själva webshoppen. Jag vill ha en inkasso funktion. En "lägg upp vara" funktion. Jag vill ha en "plus" och "minus" i kvantitet beställda varor funktion.

2019-04-11

Vad har jag gjort?
Hjälpt Dennis. Jag har börjat på webshop delen av sidan. Jag har lagt upp plus och minus bilder, de ska lägga till och ta bort produkten till en inkasso funktion. Jag har designat min sida med lite css.

Vilka problem?
Bara små problem. T.ex. img src istället för img href, och att css inte var länkat till min sida. 

Vad ska du göra nästa gång?
Göra en map loop som ska gå igenom min databas och lägga upp priser, bilder och id på annonser. Jag ska också göra en databas för dessa annonser. Om jag har tid så ska jag göra en funktion för att skapa en annons på sidan, på något sätt lägga upp bilder in i databasen och sidan.

2019-04-25

Vad har jag gjort? 
Each do loop funktionen som lägger ut artiklar som användare har laggt ut. Ett sätt att lägga upp posts.

Vilka problem?
Inga

Vad ska du göra nästa gång?
Något

2019-05-02

Vad har jag gjort?
Jag har gjort en delete funktion för posts. Jag visar nu titeln utav posten. Jag har strukturerat lite css. Jag har försökt att göra så bara användaren som lägger upp en post kan deleta den.

Vilka problem?
Fick inte bara användaren som lägger upp en post kan deleta den att fungera.

Vad ska du göra nästa gång?
Vill göra så bara användaren som lägger upp en post kan deleta den.
Sekvens diagram, ER diagram.

2019-05-03

Vad har jag gjort? 
Gjort så bara användaren som lägger upp en post kan deleta den.
Sekvens diagram, ER diagram.
Gjort klart projektet.

Vilka problem?
Jag hade problem med att jämföra vem som var inloggad med vem som hade lagt upp en post.
Det var inget problem att lista ut vem som lade upp posten, men jämförningen med den inloggade idn var svårare.
Programmet jämförde en string "1" med 1, detta gjorde så villkoret aldrig skulle stämma. 
Jag jämförde dessutom vem som hade lagt upp posten med vem som hade lagt upp posten, vilket skapade ett villkor som alltid skulle vara sann.

Jag löste problemet genom byebug och sätta .to_i på vem som lade upp posten.

Vad ska du göra nästa gång?
Är klar.

Förbättringar:
Faktiskt kunna mata in en discription, just nu har sql databasen bara en tabell vid namn discription som inte kan fyllas genom vanlig användning av sidan.

Mer visuell feedback i form av sessions kanske. Om ett fel uppstår ska det visas ett felmedelande som medelar till användaren vad som nyss hände.

Mer funktioner i framtiden, såsom en kasso funktion.

2019-05-09

Vad har jag gjort? 
Dokumentation.

Vilka problem?
Inga

Vad ska du göra nästa gång?
Fortsätta dokumentationen på model sidan med alla funktioner.