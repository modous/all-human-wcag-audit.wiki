Welcome to the all-human-wcag-audit wiki!

Voor dit project ga ik de website dirk.nl testen op toegankelijkheid voor mensen met een beperking.

Hieronder zie je de lighthouse score van de website van dirk:

<img width="417" alt="image" src="https://user-images.githubusercontent.com/34092733/197976987-43eefaa7-0a26-4256-93c8-3d6c4ab45cb9.png">

<h3>Aria</h3>

Attributes are not valid or misspelled.

Voor verschillende attributen moet een betere benaming komen.

<h3>Contrast</h3>

Background and foreground colors do not have a sufficient contrast ratio.

Voor bepaalde informatie op het scherm moet verbeterde contrast ratio komen zodat het beter te lezen is voor de slechtziende.

<h3>INTERNATIONALIZATION AND LOCALIZATION</h3>

HTML element does not have a lang attribute.

Er moet een "lang" attribuut in de HTML element. Zodat de taal gelokaliseerd kan worden.


<h1>Keyboard navigatie test</h1>

Het is goed aangegeven met een dikke zwarte rand waar je bent op het moment en het is makkelijk te navigeren van links naar rechts.
Alleen is het irritant dat je niet door kan tabben naar beneden als je op een veld aankomt waar je het aantal van een product kan kiezen.
Ook zijn de belangrijke items zoals de "lees meer" gehovered waar nodig in plaats van de divje.

<h1>Screenreader test</h1>

Voor deze test heb ik eerst gekeken of er in de images een alt attribuut zat. In elke image zat een specifiek alt attribuut.

Vervolgens heb ik gekeken of de control een label te hebben. Een label zorgt ervoor dat de attribuut een beschrijving krijgt. Uit de test blijkt dat het voldoet aan de eisen en er voor de rest geen controles zonder labels zijn.

Ten slot heb ik gekeken of de controles ook een role hebben. Een rol zorgt ervoor dat de attribuut een staat krijgt. Uit de test blijkt dat het voldoet aan de eisen en er genoeg controles met roles aanwezig zijn.

<h1>Interactive elements</h1>

Links en knoppen moeten te onderscheiden zijn van niet-interactieve elementen. Voor een gebruiker is het lastig door een site te navigeren als hij niet weet of een element klikbaar is of niet. Een methode om dit te fixen is de link een onderline te geven. Hierdoor maak je onderscheid tussen de elementen. 

Ik zie bij de website van dirk dat zei in de navigatie niet veel moeite heer aan hebben besteed. Er zijn geen indicaties die aangeven dat iets klikbaar is. Wel heeft de "meer" knop een klein pijltje onder het element waar als je met je muis overheen gaat een dropdown komt. 

De producten zelf en de knoppen die daar bij zitten heb je wel veranderende effecten als je er met je muis overheen gaat, zoals het plaatje dat naar voren komt of de kleur van de "+" of "-" knop die veranderd.

<h1>Headings and landmarks</h1>

Als laatst heb ik de website getest op headings en landmarks. Eerst keek ik of de website de h1-h6 goed gebruiken. De titels hebben een goede font-weight en een goede font-size, de titels zijn goed te zien, makkelijk te lezen en je weet bij welk onderdeel de titel hoort.

Ook heb ik gekeken of er gebruik wordt gemaakt van oriëntatiepunten en rollen. Veel websites bieden namelijk snelkoppelingen om naar specifieke delen van de pagina te gaan. Dirk maakt gebruik van een navigatie boven op het scherm en als je op de pagina naar beneden scrolt zijn er ook grote kopjes met een knop om naar een bepaalde pagina te gaan. Dit is handig voor een gebruiker voor als hij bijvoorbeeld de navigatie over het hoofd heeft gezien.

