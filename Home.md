Welcome to the browser-technologies-2021 wiki!

# 3. Kleur uitzetten & kleurenblindheid instellen
## Welke soorten kleurenblindheid zijn er?
De 3 soorten kegels in je ogen zijn verantwoordelijk voor het zien van kleuren. Deze soorten zijn elk gevoelig voor een andere soort golflengte. Wanneer deze kegels missen of niet goed werken is er sprake van kleurenblindheid. De volgende soorten kleurenblindheid bestaan er:
* **Monochromatism** - Geen/1 soort kegels aanwezig
* **Dichromatism** - 2 soorten kegels aanwezig
* **Anomalous trichromatism** - 3 soorten kegels aanwezig met een "storing" in 1 van de kegels

Dichromatism en anomalous trichromatism zijn verdeeld onder meerdere soorten kleurenblindheid aan de hand van welke regel mist (dichromatism) of niet goed werkt (anomalous trichromatism). Deze soorten zijn:

|                 | Mist         | Defect        |
|-----------------|--------------|---------------|
| S-kegel (blauw) | Tritanopia   | Tritanomaly   |
| M-kegel (groen) | Deuteranopia | Deuteranomaly |
| L-kegel (red)   | Protanopia   | Protanomaly   |

[Deze bron](https://www.color-blindness.com/types-of-color-blindness/) biedt een overzicht van hoevaak deze soorten kleurenblindheid voorkomen:
![Tabel kleurenblindheid](https://i.gyazo.com/2759ed27668948932a34d4b1274be9af.png)

Het totaalaantal van deze nummers houdt in 8% van mannen en 0.5% van vrouwen kleurenblindheid ondervinden. Ervan uitgaande dat je doelgroep 50/50 man/vrouw is betekent dit dat 4.25% van je bezoekers een vorm van kleurenblindheid hebben.

## Welke tools kun je gebruiken om deze problemen inzichtelijk te maken?
Via de Chrome developer console kan je een Rendering modus aanzetten die kleurenblindheid simuleert:
![Rendering vision deficiencies](https://i.gyazo.com/69f5b2ae01d1e7fb19c5a62b1e60ff68.png)

Hier heb je de keuze tussen een aantal soorten kleurenblindheid en een optie voor wazigheid. Wazigheid kan ook handig zijn om erachter te komen welke kleuren duidelijk naar voren komen in je ontwerp. Ook achromatische filters kunnen hiervoor handig zijn. De opties zijn als volgt:

### Geen filter
![Voorbeeld Geen filter](https://i.gyazo.com/a2ab61670cbe6808766388efa191becc.png)


### Wazigheid
![Voorbeeld Wazigheid](https://i.gyazo.com/1019b0be46ceb70bec2947c32f2850d8.png)


### Protanopia
![Voorbeeld Protanopia](https://i.gyazo.com/0273cb10fa7c40a7d84000611a155291.png)


### Deuteranopia
![Voorbeeld Deuteranopia](https://i.gyazo.com/04fd5eafcce2e1f4c280681496a0802a.png)


### Tritanopia
![Voorbeeld Tritanopia](https://i.gyazo.com/6ad35290da81eb5b699516a5063fcb7d.png)


### Achromatopsia
![Voorbeeld Achromatopsia](https://i.gyazo.com/9f4c52e59c1b6efdf5b9b98c13457048.png)

De Accessibility tab van Firefox heeft een soortgelijke optie:  
![Accessibility tab Firefox](https://developer.mozilla.org/en-US/docs/Tools/Accessibility_inspector/Simulation/accessibily_color_simulation_menu.jpg)  
_van: https://developer.mozilla.org/en-US/docs/Tools/Accessibility_inspector/Simulation_
Deze tool heeft ook een contrast loss optie die het contrast van de pagina verlaagt.

## Waar ligt de verantwoordelijkheid?
Omdat wat mij betreft een duidelijk ontwerp goed te gebruiken is in zwart-wit, waardoor kleurenblindheid geen rol speelt, ligt de grootste verantwoordelijkheid bij de ontwerper van de website of app. Er zijn echter ook een aantal trucjes die front-end developers kunnen implenteren om de accessibility van het kleurenschema te verhogen. Zo is er bijvoorbeeld een (experimental) media query waarmee gebruikers kunnen aangeven dat ze graag een kleurenschema met hoog contrast willen gebruiken.

## Welke andere rollen kunnen kleur spelen?
Een ander groot voorbeeld van accessibility wat betreft kleur is de night mode die je tegenwoordig overal ziet. De night mode of night shift zorgt ervoor dat het kleurenschema donkerder is en daardoor minder belastend is voor de ogen.

# 8. LocalStorage doet het niet
## Wat zijn de voor- en nadelen van localStorage?


## Wat voor invloed heeft de gebruiker op de localStorage?


