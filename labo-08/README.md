# Labo 8 - reflecties

Naam: Noa Metzemakers

Wat ik in 8.1 noteerde over de hover- en focusfeedback op mijn eigen site: ...

## 1. Maaklab Linkeroever: kaarten die reageren

- De transition verplaatst van `.kaart` naar `.kaart:hover`: wat zie je als de muis de kaart verlaat, en hoe heet dat?
    Wanneer we onze muis van de kaart weghalen glijdt de kaart niet meer terug maar komt de kaart direct op zijn basis positie in één oogopslag terug, de 'uit/terug animatie' is dan niet meer smooth, dat wordt als een halve overgang benoemd in F8.1.
- `translateY(-0.25rem)` vervangen door `margin-top: -0.25rem`: wat gebeurt er met de buren en met de voet?
    Met margin-top schuiven de buren en de footer 0.25rem mee naar boven, met translateY schuift enkel de kaart naar boven.
- Hoeveel transitions vuren er af in het Animations-paneel als je over één kaart gaat?
    1 wanneer je over de kaart gaat en 2 wanneer je over de kaart en de knop binnen kaart hovert.

## 2. Buurthuis Stuivenberg: prikbord

- `transform-origin: top left` ook op het eerste briefje: wat verandert er, en waarom?
    Het briefje draait rond zijn linkerhoek i.p.v. het midden van het briefje, transform-origin beschrijft de hoek of zijde waar het object gaat roteren.
- De volgorde omgekeerd bij de stempel (`rotate(12deg) translate(25%, -50%)`): waar staat hij nu?
    Ik zie geen verschil bij de stempel.
- Een briefje wordt bij hover 5% groter: waarom schuiven de buren niet op?
    ?

## 3. Scheldeveer: vertrekbord

- Waarom is de stip een animation en de kaart-lift van oefening 1 een transition?
    De stip moet om de seconde van opacity veranderen, het is dan makkelijker om een animatie te maken dat per % van de tijd verandert van opacity en dat oneindig lang doet, de kaart-lift gaat pas vanaf het hoveren bewegen en gaat niet oneindig lang blijven 'bewegen' na 1 hover en is dus meer gepast voor een transition.
- Welke curve heeft de stip en welke de ring, en waarom is `linear` hier juist en bij de kaart niet?
    De stip heeft eas-in-out en de ring heeft linear, de ring moet oneindig lang vloeiend kunnen roteren en gebruikt dus ease-in-out, als er linear gebruikt wordt gaat de animatie niet vloeiend verlopen maar meer statisch/mechanisch.
- Met de emulatie *prefers-reduced-motion* aan: wat staat er stil, en is er iets onleesbaar of onbereikbaar geworden?
    De draai en pulseer animaties staan stil alsof ze geen animatie gekregen hebben (in de css).

## 4. Rondje

- De curve op `linear`: wat verandert er in de hoeken, en op welk stuk van de animatie werkt een curve dus?
    Wanneer de blok met linear de hoek aanraakt gaat hij direct verder door met de animatie, terwijl er bij ease-in-out meer tijd/kleine pauze genomen wordt om vanuit die hoek verder in de animatie te gaan.  
- Met de emulatie *prefers-reduced-motion* aan: waar staat het blok, en in welke kleur?
    Inde linkerbovenhoek in het geel, dat is de basis(en eind)positie van de blok en animatie. 

## 5. Estafette

- Zonder `alternate`: wat doet een loper aan de rechterrand?
    Zonder alternate gaan de blokken enkel van links naar rechts, nadat ze 100vw rechts liggen worden ze direct zonder animatie teruggebracht naar hun basispositie.
- Waarom verplaats je de loper met `transform` en niet met `margin-left`?
    De transform zorgt ervoor dat het element en de layout/omgeving rond de blokken niet verandert/betrokken  worden, met margin-left wordt de omgeving rondom de blok ook aangepast.

## 6. Pijlen

- `100% 50%` en `0 50%` geschrapt uit `--vierkant`: wat gebeurt er met de overgang, en waarom?
    Als het uit het vierkant geschrapt wordt, krijgt de tegel minder punten/hoeken dan de pijlen, de browser vervomt de punten niet meer vloeiend.

## Thuis: B8.1 (met AI of zonder AI)

Welke route koos je? Ik heb voor de AI route gekozen
Welke ene animatie heeft een aanleiding, en welke? Bij de AI-route: prompt en onbewerkte output staan in `site/review/`, en dit corrigeerde ik (met verwijzing naar de sectie of het foutnummer):

1. Het LLM gaf in dit labo/site geen verkeerde codeblokken mee
2. 
3. 
