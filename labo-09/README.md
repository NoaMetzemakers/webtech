# Labo 9 - reflecties

Naam: Noa Metzemakers

## 1. Strepen

- De hoek van de tweede kolom op 45deg in plaats van 135deg: wat verandert er?
    Bij 45deg draait de richting van de gradient van linksonder naar rechtsboven (135deg) naar  linksboven naar rechtsonder (45deg)
- `repeating-linear-gradient` vervangen door `linear-gradient` in de derde kolom: wat zie je, en waarom?
    Met linear-gradient wordt het patroon (0tot3.5rem -> zwart, 3.5rem tot 7rem wit) niet herhaald, wit vult de rest van de ruimte binnen de kolom.

## 2. Naar Camille Walala

- Hoeveel elementen staan er in de HTML voor de twaalf rode blokjes, en hoeveel voor de twaalf ruiten?
    Er staat 1 element (div class=blokjes) voor de twaalf rode blokken en ook 1 element (div class=ruiten) na de twaalf ruiten
- De volgorde omgekeerd bij één snipper (`rotate(15deg) translateY(-1rem)`): waar staat hij nu, en waarom?
    ?

## 3. Maaklab Linkeroever: inschrijven

- De query string na het verzenden (alles achter het vraagteken): ?
- Welke namen herken je erin?
    ?
- Zonder `name` op één veld: wat ontbreekt er?
    Er wordt dan geen name gestuurd na het verzenden
- Zonder `required` op Naam, met een leeg veld: wat doet de browser, en wat zegt dat over validatie in de browser?
    ?

## 4. Filmhuis Dok: aanmelden

- `:invalid` in plaats van `:user-invalid`: wat zie je nog vóór je iets typte, en hoe heet dat?
    Er verschijnt een foutmelding met een rode rand wanneer de pagina geladen wordt omdat de pagina eerst leeg wordt getoond en denkt de browser met :invalid dat de het veld niet werd ingevuld terwijl de gebruiker niet begonnen was met het aanmelden.
- Een fout veld krijgt een kleur, een dikkere rand en een zin: waarom drie signalen?
    Omdat die drie signalen een foutmelding duidelijk, in één oogopslag en leesbaar maakt voor de gebruiker.
- `outline: none` op de velden: wat ben je kwijt als je door het formulier tabt?
    De zichtbare lijn/rand van het veld waar je in 'tabt' verdwijnt.

## 5. Dierenasiel Zonnehoek: vragen en menu

- Escape en een klik naast het menu sluiten het: wie doet dat, en waar staat die code?
    De browser sluit de pagina vanzelf, het komt doordat het in de HTML een popover element is.
- Je opent een tweede vraag: wat gebeurt er met de eerste, en welk attribuut regelt dat?
    De eerste geopende vraag gaat terug dicht a.d.h.v. het details-element in de HTML, het element laat enkel één vraag/sectie open met de details van het element, zodat er telkens maar één 'detail' wordt getoond.
- Met het toetsenbord: bereik je de knop, de links en de vragen, en wat doen Enter en de spatiebalk op een vraag?
    Met Tab navigeer je naar elke knop in HTML-volgorde, Met Enter en/of de spatiebalk kan je een vraag open en dicht klappen.

## Thuis: B8.1 (platform-element) en B9.1 (met AI of zonder AI)

Welke route koos je? 
    Ik heb voor de AI-route gekozen.
Welk platform-element gebruikt je site? 
    Een FAQ gedeelte met <details> en een <summary> in hobby.html
Wat gebeurt er nog niet met je formulier? De verzending van het formulier kan momenteel niet verwerkt worden er kunnen geen GET,POST,... requests gedaan worden met enkel HTML en CSS.
Bij de AI-route: prompt en onbewerkte output staan in `site/review/`, en dit corrigeerde ik (met verwijzing naar de sectie of het foutnummer):

1. 9.8: Het LLM maakt een tabel aan met verzonne waardes in de onderste tabel in contact.html
2. ?
3. ?
