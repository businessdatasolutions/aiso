# Wijzigingslog — LRD AISO26009 Lesdagen

Elke versie van de [LRD](LRD-AISO26009-lesdagen.html), met de besluiten die erbij horen ([ADR's](docs/adr/README.md)). Nieuwste versie bovenaan. Het versienummer in de kop van de LRD is gelijk aan de bovenste regel hier.

## 0.56 — 2026-12-09

**Gewijzigd**
- De PDF van het casusdeck is A4 liggend: elke dia vult het hele vel, zonder marge. Op het scherm blijft de dia 16:9.
  De letter schaalt mee met de breedte, dus een dia die op het scherm past, past ook op papier (ADR-070).
- In de PDF vult de risicotabel op dia 9 de hele hoogte.
- De schrijflijnen op de vragenkaart zijn een tegel die zich herhaalt. Met het herhalende kleurverloop ontbraken in
  de PDF lijnen.
- NFR-10 en stap 7 van het voordoen in het draaiboek noemen A4 liggend. ADR-035 is deels vervangen.

Nog niet gedaan: de PDF is alleen in Chrome getest. Een deck dat een deelnemer al heeft ingevuld, houdt de oude
printregels. De artifact staat nog op 0.53.

## 0.55 — 2026-11-24

**Gewijzigd**
- Het overzicht van de vier vragen op de startpagina (`?weergave=overzicht`) linkt in de kop naar de strip. Tot nu
  toe was de strip alleen bereikbaar via de link die de trainer verstuurt (ADR-069).
- De strip verwijst onderaan terug naar het overzicht.
- FR-43 noemt beide links.

De artifact staat nog op 0.53.

## 0.54 — 2026-11-24

**Nieuw**
- De strip "Het plan dat werd ingehaald" (`materiaal/strip/`): twaalf plaatjes die vóór dag 1 laten zien hoe de drie
  lesdagen werken, in de volgorde waarom, hoe en wat. Onder de strip staat wat de deelnemer meeneemt en waarmee die
  naar huis gaat. De figuren en de casus zijn verzonnen (ADR-068).
- FR-43: de trainer stuurt de link naar de strip vóór dag 1.

**Gewijzigd**
- De site neemt de leesversie van de strip en de lichte beelden mee (`scripts/bouw-pages.py`). Het script, de
  schetsen en de prompts blijven in de repo.

Nog niet gedaan: de strip is niet door een buitenstaander proefgelezen. De artifact staat nog op 0.53.

## 0.53 — 2026-11-24

**Nieuw**
- Lespagina Sinds dag 1 (`materiaal/sinds-dag-1.html`): het werk van de trainer in de twee weken na dag 1, per
  project en per dag, met één zin over wat het opleverde. De bron is git (ADR-067).

**Gewijzigd**
- Dag 2, 9:30: de trainer vraagt wat ieder sinds dag 1 met AI deed, één zin per persoon, en toont daarna de nieuwe
  lespagina. De vragenkaart krijgt twee minuten in plaats van vijf; de opening blijft tien minuten (ADR-067).

**Gepubliceerd** op dezelfde link, samen met 0.52: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.52 — 2026-11-24

**Gewijzigd**
- Het lege casusdeck staat als materiaal in elk deckblok, ook op dag 2 en dag 3. De linktekst zegt wat het is: tien
  dia's, met de vragenkaart voorop. Eerder stond de link alleen op dag 1 en zei hij dat dia 1 de vragenkaart is
  (ADR-066).
- Volwassenheidsscan: een leeg profiel krijgt een melding direct onder de kop. De antwoorden staan in de browser van
  het invullen en zijn niet weg; de melding zegt wat de deelnemer dan doet (ADR-066).

Beide volgen uit een gebruikerstest met vier gesimuleerde deelnemers (`onderzoek/ui-toets/2026-11-24-gebruikerstest/`).

## 0.51 — 2026-11-22

**Nieuw**
- De skill ai-wiki-query voor deelnemers: de AI beantwoordt een vraag alleen met de AI-wiki van de trainer, met bij
  elke bewering een URL van de wiki en apart wat de wiki niet zegt. Het is een versie zonder script, die losse
  pagina's ophaalt (ADR-065).
- Lespagina Je presentatie voor het investeringscomité, stap 7: de skill als zip en als tekst, met een testvraag. De
  deelnemer zet hem thuis in de eigen AI, vóór dag 2 (FR-41).

**Gewijzigd**
- Werkplaats 2: de prompt voor het voorstel gebruikt de skill als die er is. Zonder skill begint de AI bij de
  syntheses, de concepten of de sitemap van de wiki, en niet bij de startpagina, die te groot is. In het paper staat
  de oorspronkelijke bron die de wikipagina noemt (FR-38).
- De werkkaart van 14:00 noemt de skill. De trainer laat hem niet in de werkplaats installeren.
- Vraag 3 noemt de skill bij de tools. Fase 2 en de opleverlijst van de trainer vragen een test in Claude, ChatGPT en
  Gemini vóór 26 november.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.50 — 2026-11-22

**Gewijzigd**
- Het tweede vermogen van Warner en Wäger heet "kansen grijpen", in de tekening, op de lespagina Wat je organisatie
  moet kunnen, in de voorbeeldcasus en in het draaiboek. "Benutten" betekent alleen nog de huidige business, zoals op
  de portfoliokaart (ADR-064).
- Dag 2 om 11:00: in plaats van "twee portfolio's" pakt de deelnemer de zin over benutten en verkennen bij vraag 2
  van dag 1 erbij.
- Wat een experiment meet, heet overal "maat": op de lespagina Je experiment als paper, in de prompts, op de werkkaart
  van 14:00, in de opdracht van werkplaats 2, en in FR-20 en AC-15. "Criteria" zijn alleen nog de criteria van het
  comité.
- Het verloop van kosten en baten heet "eerst een dip, dan de winst", zoals op dia 4 van het casusdeck (FR-14, FR-35).
- Werkkaarten in de taal van de deelnemer: "Je maakt" zonder "Per deelnemer" (dag 2 en 3), je laagste score in de
  volwassenheidsscan, het einde van het casusdeck, en het actieplan in de leeromgeving (dag 2 en 3).
- Werkplaats 2: het duo zoekt één bron uit de businesscase op, en de deelnemer zelf één bron uit het voorstel (FR-20,
  AC-14). De werkkaart heeft een verdieping voor wie eerder klaar is (FR-07).
- De lespagina Je experiment als paper laat zien hoe eerste prioriteit, probleemstelling, kleine inzet en experiment
  samenhangen. Ze noemt geen bibliotheken en geen schrijfnorm meer; de prompts doen dat wel.
- FR-33 volgt FR-18: alleen op dag 1 vergelijkt het duo de antwoorden in de afsluiting.
- Het profiel van de volwassenheidsscan hoort op dag 2 alleen bij 11:45. Om 11:00 vervallen de tegel en de regel bij
  "Je gebruikt". Om 11:45 begint het plan bij de sterkste rem. Eén actie pakt de laagste score op mensen, data of
  richting aan (FR-24, werkkaart, draaiboek en de tip in de scan).
- Opgeruimd na ADR-063:
  - de businesscase om 14:00 in plaats van 11:30;
  - de kansenkaart en de eerste proef als huiswerk;
  - de eerste prioriteit in plaats van alle kansen op de portfoliokaart;
  - de rem en de aanjager op dag 2 in deel 2;
  - FR-06, een KISS-keuze, een risico, de rolkaarten en het draaiboek.

**Vervallen**
- De voorzitter van het comité die afsluit met een besluit (rolkaarten). Het comité neemt geen besluit (ADR-063).
- De eerste snelle proef in werkplaats 2 (FR-06, lespagina Je experiment als paper).

**Gepubliceerd** op dezelfde link, samen met 0.42 tot en met 0.49: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.49 — 2026-11-13

**Nieuw**
- Dag 3 begint met presentaties (FR-42, AC-25): elke deelnemer presenteert het experiment in hooguit vijf minuten,
  met vijf minuten vragen van de groep. Thuis voert de deelnemer het experiment uit en legt het vast in het paper
  (ADR-063).

**Gewijzigd**
- Dag 2 heeft twee helften: de ochtend voor transformeren, de middag voor investeren. Om 11:00 het model van Warner en
  Wäger, om 11:45 het transformatieplan met 7S. Om 13:30 klein inzetten en de probleemformulering, om 14:00 werkplaats
  2 met de businesscase en het experiment, in een uur (ADR-063).
- Het model van Warner en Wäger en het transformatieplan verhuizen van dag 3 naar dag 2. De acties per stakeholder
  blijven op dag 3, in werkplaats 3 (FR-24, AC-16).
- De kansenkaart en de eerste proef van het experiment zijn huiswerk voor dag 3 (FR-27, AC-04).
- Dag 3: de roadmap begint om 11:00 en governance om 11:45.
- De lespagina's Wat je organisatie moet kunnen, Probleemformulering, Experimentpaper, Volwassenheidsscan en Je
  presentatie voor het investeringscomité, de voorbeeldcasus en het draaiboek noemen de nieuwe tijden.

**Vervallen**
- De tien fiches van het investeringscomité: het comité verdeelt geen budget meer (FR-09, AC-05, ADR-063).

## 0.48 — 2026-11-13

**Gewijzigd**
- De presentatie voor het investeringscomité heeft een tijdslimiet: hooguit vijf minuten presenteren en vijf minuten
  vragen, met een timer in beeld (FR-09, FR-41, ADR-062). Dat was vier en drie minuten.
- Dag 2: het comité loopt daardoor tot 10:45. De pauze schuift naar 10:45 en het blok Klein inzetten naar 11:00; dat
  blok duurt 30 minuten in plaats van 45. Het blok van 11:30 blijft staan.
- De lespagina's Je presentatie voor het investeringscomité, Probleemformulering en Experimentpaper noemen de nieuwe
  tijden.

## 0.47 — 2026-11-13

**Nieuw**
- Een opdracht vóór dag 2 (FR-41, AC-24): elke deelnemer bereidt thuis met AI een presentatie van vier minuten voor,
  voor het investeringscomité van de eigen organisatie, en schrijft drie toetsbare kwaliteitscriteria voor de
  presentaties van de anderen. Startpunt zijn vier YouTube-kanalen; de deelnemer zoekt zelf tekst, data en video erbij
  (ADR-061).
- Lespagina "Je presentatie voor het investeringscomité" (`materiaal/presentatie-dag2.html`) met de opdracht.
- De deelnemers krijgen bij de opdracht de skill `ontwerp-dia` mee, als zip en als tekst op de lespagina: een versie
  voor deelnemers van de skill waarmee de trainer zijn dia's maakt (ADR-061).

**Gewijzigd**
- Vraag 2, transformeren, is hoofdvraag op dag 2 en op dag 3. De deelnemers vroegen daar na dag 1 om. Het overzicht
  van de vier vragen toont dat (ADR-061).
- Dag 2 om 9:30 is twee blokken: de opening met de vier vragen en de criteria (9:30), en het investeringscomité bij
  vraag 2 en 3 (9:40). Een presentatie duurt vier minuten, de vragen drie, en de oordelen langs de criteria gaan op
  schrift naar de presentator (FR-09, AC-05).
- Dag 3 om 9:45 begint bij de oordelen van het comité over wat de investering van de organisatie vraagt.
- Deel 9: de rolkaarten blijven van de trainer, de kwaliteitscriteria zijn van de deelnemers.
- Risico's: het risico van de ontbrekende pitchvideo gaat nu over de presentatie en de criteria, en er is een risico
  bij voor vage of milde criteria.

## 0.46 — 2026-11-12

**Gewijzigd**
- Casusdeck, dia 5 (Adoptie): drie delen in plaats van vier modellen naast elkaar. Eerst de sterkste rem en de zwakste
  aanjager, dan één actie voor processen, structuur, cultuur en vaardigheden, dan de top 3 stakeholders. De modellen
  staan alleen in een voetregel. De dia gaat van 22 naar 12 vakken (ADR-060).
- Casusdeck, dia 8 (Randvoorwaarden): de rem en de aanjager staan nu op dia 5, en het vak Vaardigheden vervalt.
- Casusdeck, dia 4 (Eerste prioriteit): het vak voor de kosten vraagt ook naar de baten.
- Dag 3 om 15:00 en 15:15, de lespagina Transformeren, de voorbeeldcasus en het draaiboek noemen de dia Adoptie als
  plek voor de rem en de aanjager.

## 0.45 — 2026-11-11

**Gewijzigd**
- Deel 4: de ontwikkeldoelen van Deelnemer A zijn bekend en staan op de deelnemerskaart. Van vijf van de zes deelnemers
  is het profiel nu bekend.

## 0.44 — 2026-11-11

**Nieuw**
- Deel 4 heeft een paragraaf over de duo's: waarvoor het duo dient, hoe de trainer de duo's samenstelt en in welke elf
  blokken het duo samenwerkt, met per blok wat het daar doet. De tabel komt uit het nieuwe veld `duo` in `DATA.days`
  (ADR-059).

**Gewijzigd**
- Zijn er geen buddy's uit de leeromgeving, dan koppelt de trainer twee deelnemers met een verschillende rol of sector.
  Het draaiboek volgt.

## 0.43 — 2026-11-11

**Gewijzigd**
- Deel 4: het profiel van Deelnemer D is bekend en staat op de deelnemerskaart. Van vier van de zes deelnemers is het
  profiel nu bekend. De omschrijving van de AI-transformatieregisseur noemt ook de toezichthouder.
- Dag 1 om 9:30, instructie voor de trainer: wie uit meer dan één organisatie kan kiezen, kiest één casus en houdt die
  drie dagen vast.
- Dag 1 om 11:40, instructie voor de trainer: "minder fte" of "lagere kosten" is een middel. Het doel erboven komt op
  de kaart.

## 0.42 — 2026-11-09

**Nieuw**
- Lespagina "Even voorstellen" (`materiaal/voorstellen.html`): de trainer stelt zich voor in drie stappen. Een
  metrokaart van de loopbaan (D3), één blokje per repo op GitHub met de echte aanmaakdatums (Three.js), en de vier eigen
  apps op de portfoliokaart met T (D3), met het logo van Plinkie (ADR-058).

**Gewijzigd**
- Dag 1 om 9:30: na het overzicht stelt de trainer zich voor met stap 1 en 2, en dan volgt de kennismaking. Stap 3, de
  portfoliokaart, hoort niet vóór de nulmeting en komt om 11:15, als tweede voorbeeld na Voorbeeld BV. Het draaiboek
  volgt.
- Dag 1, de rest van het blok van 9:30 schuift op: casus om 9:37, nulmeting om 9:42 (nog steeds tien minuten),
  filmpje 1 om 9:52 en werkregel 1 om 9:56.

## 0.41 — 2026-11-08

**Nieuw**
- Het overzicht van de vier vragen over de drie dagen, als weergave van de startpagina
  (`materiaal/index.html?weergave=overzicht`). Per vraag en per lesdag staan de blokken die eraan werken, met de
  hoofdvraag van elke dag en het blok van nu. Het komt uit `DATA`. Een klik op een blok opent dat blok, met het
  materiaal. In de navigatie staat de pil Overzicht voor de dagen (ADR-057).
- NFR-13 voor het overzicht. De UX-test krijgt de werkingscontrole W3: een tegel bij elke opening, alle blokken, het
  blok van nu, past op de beamer, de klik naar het blok, en niet opzij scrollen op een telefoon.

**Gewijzigd**
- De opening van dag 1, 2 en 3 begint met het overzicht. Het is de eerste tegel van die blokken en de eerste stap van
  het verloop van de trainer. FR-33 noemt het ook (ADR-057).
- De opening van dag 2 dient alle vier de vragen, net als de andere openingen: ze begint met de vragenkaart. In het
  overzicht staat ze in de rij "Alle vier", en om 9:30 lichten op de startpagina alle vier de vragen op (ADR-057).
- Deel 5 (KISS · Begeleider) en deel 10 (wat de trainer oplevert) noemen het overzicht.
- Draaiboek, dag 1 om 9:30: het overzicht staat op de beamer bij het welkom.
- Het punt van de overdracht op de portfoliokaart heet T, van transfer, en niet meer 5. Het nummer kwam uit de
  oorspronkelijke kaart en zei hier niets. Dat geldt voor de figuren in "Waarom geen plan volstaat" (stap 3) en "Wat je
  organisatie moet kunnen", het draaiboek en `voorbeeldcasus.md`. ADR-055 en ADR-056 noemen nog punt 5.

**Gepubliceerd** op dezelfde link, samen met 0.32 tot en met 0.40: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.40 — 2026-11-08

**Nieuw**
- Lespagina "Wat je organisatie moet kunnen" (`materiaal/transformeren.html`) voor dag 3 om 9:45: het model van
  Warner en Wäger (2019) in het Nederlands. Drie vermogens (waarnemen, kansen benutten, transformeren), drie
  aanjagers en drie remmen. Daarna Voorbeeld BV ingevuld, en de eigen sterkste rem en zwakste aanjager (ADR-056).
- Casusdeck, dia 8 (Randvoorwaarden): een middelste kolom "Wat remt, wat helpt", voor de sterkste rem en de zwakste
  aanjager. Dia 5 zegt bij 7S: "begin bij je sterkste rem". Het lege deck op de downloadpagina is bijgewerkt.

**Gewijzigd**
- Dag 3 om 9:45: na de twee portfolio's het model, dan de keuze, en het 7S-plan begint bij die rem. FR-24, de
  werkkaart en het verloop volgen. De AI-taak van 15:00 en het deckblok van 15:15 nemen de rem en de aanjager mee.
- V2 noemt het model bij de gereedschappen. Het ontwerpaxioma spreekt vier talen, en de KISS-keuze "één verklaring
  en één patroon" noemt het model als de kant van de organisatie.
- `voorbeeldcasus.md`: een sectie "Wat Voorbeeld BV moet kunnen". Het draaiboek heeft een script voor dag 3 om 9:50.

## 0.39 — 2026-11-08

**Gewijzigd**
- Stap 3 van "Waarom geen plan volstaat": de portfoliokaart volgt de bron. Verkennen staat linksonder, benutten
  rechtsboven, en ze raken elkaar op 5, de overdracht. In beide loopt de risico-as van veel naar weinig risico, en
  alle assen hebben hun labels. Punt 5 is uitvergroot: over de muur, of als pijplijn met een norm en een deur die
  terug kan voor elke stap. Met een knop toont de figuur zich schermvullend (ADR-055).
- Deel 2 en FR-34 noemen de overdracht, met CI/CD en DevOps als voorbeeld. Bij de bronnen staat Forsgren e.a. (2018).
- `voorbeeldcasus.md`: de pijplijn van het meesorteren vervangt de vier plekken op de portfoliokaart. Het draaiboek
  volgt.

## 0.38 — 2026-11-08

**Nieuw**
- Advisory board: een kaart voor v_Ilves, over het bouwen van een digitale overheid: digitale identiteit, gegevens
  één keer uitvragen, en vertrouwen (Toomas Hendrik Ilves, oud-president van Estland).

**Gewijzigd**
- De definitie van een strategische AI-vraag eindigt met "en welk aantrekkelijk alternatief ze daarvoor bewust
  afwijst", in plaats van "en wat ze daarvoor laat". Dat geldt ook voor het criterium Keuze, de lezing voor publieke
  organisaties, "het meest veranderd" in de afsluitingen, de AI-taak van 15:00 en de prompt van de supervisory board.
  "Aantrekkelijk" sluit een schijnalternatief uit (ADR-054).
- Dia 3 van het casusdeck: het vak heet "Wat we bewust afwijzen". Het lege deck op de downloadpagina is bijgewerkt.
- Vraagtoets: wie het eerdere voorstel van de trainer bewaard had, krijgt vanzelf het nieuwe.

## 0.37 — 2026-11-08

Na de tweede proefrun van dag 1, met een fictieve deelnemer uit een gemeente (issues #3 tot en met #7). Eerder die
dag, buiten een versie om: beide boards hebben een woordgrens van 1200 woorden, in plaats van 600 en 800.

**Nieuw**
- Vraagtoets: onder niveau 2 van Positie en Keuze staat hoe je dat leest bij een publieke organisatie. Oefenvraag D
  komt van de verzonnen gemeente Voorbeeldstad en is voor wie bij een publieke organisatie werkt. De ijkset heeft
  elf vragen, met de norm tien van de elf. De skilltekst van de supervisory board volgt (ADR-052).
- Advisory board: een kaart voor v_Prins, over AI bij de overheid: publieke waarden, de rechtsstaat en de inwoner.

**Gewijzigd**
- Afsluiting van elke lesdag: "het meest veranderd" is het antwoord waarin je nu iets anders kiest of laat. Op dag 1
  krijgt het duo drie minuten om te kiezen, en de board begint om 16:14 (ADR-053).
- AI-taken met de onderzoeksfunctie (dag 1 om 10:45, dag 2 om 10:30): vraag om een samenvatting van hooguit één A4.
- Volwassenheidsscan: weet je later iets nieuws, pas je antwoord dan aan. Dat staat bij het profiel, in de AI-taak
  van 10:45 en in het verloop van de trainer om 11:53.

## 0.36 — 2026-11-08

Na een proefrun van dag 1 met een gesimuleerde deelnemer. Eerder die dag, buiten een versie om: de advisory
board op de boardspagina was niet te downloaden, en `meet-ux.py` controleert nu ook of de lespagina's werken
(tabbladen en de zips van de boards).

**Nieuw**
- Dia 3 van het casusdeck heeft een vak "Wat we daarvoor laten". De definitie van een strategische vraag draait
  erom, maar het deck had er geen plek voor. De pauzetaak van 15:00 vraagt erom, en Voorbeeld BV heeft een
  voorbeeld (ADR-050).
- In de afsluiting van dag 1 kiest het duo per persoon het antwoord dat het meest veranderde. Dat gaat naar de
  board (ADR-051).

**Gewijzigd**
- Werkkaarten van dag 1:
  - 9:30: "Je maakt" noemt alleen wat de deelnemer maakt.
  - 11:40: de doelen komen in een notitie, waar de AI om 15:00 de dia van maakt. Er is een stap voor de
    risicobereidheid, die de trainer om 12:05 bespreekt.
  - 12:15: de hulp noemt de terugvaloptie: de tekst uit stap 4 in een nieuw gesprek plakken.
  - 13:30: "je visie en je doelen" zijn samen het antwoord op vraag 1, ook in de opdracht van de werkplaats.
  - 16:00: wat de board zei, gaat op de achterkant van de kaart, en de geprinte kaart is leidend.
- AI-taken van dag 1: 10:45 noemt een terugvaloptie als er niets openbaars is; de lunch verwijst naar de
  lespagina Je boards als skill; 15:00 vraagt ook de stukken van het bestuur mee te geven.
- Deckblok van dag 2: een eerste stap om dia 1 bij te werken met de geprinte kaart.
- Startpagina: vijf minuten vóór een pauze staat de AI-taak in de kop bij "Daarna". Op een laptop viel de
  band met de taak onder de vouw. `meet-ux.py` meet dat nu (T4-A).
- Boardspagina: beide boards beginnen met de twee regels voor de vragenkaart en hebben een woordgrens (600
  woorden voor de supervisory board, 800 voor de advisory board). De naam van de schakelaar in de nieuwe
  instellingen van Claude staat erbij.
- Vraagtoets: de deelnemer kan de eigen scores verbergen, zodat het duo los scoort. Een operationele vraag
  bewaar je op de achterkant van de kaart.
- Lespagina Waarom geen plan volstaat: de vier zinnen gaan op de achterkant van de kaart, niet in de kantlijn.
- Volwassenheidsscan: de pagina bewaart het profiel als `.txt`-bestand, dat ook op Windows met een dubbelklik opent.
- Casusdeck: de strategische vraag mag één of twee zinnen zijn, net als in de vraagtoets.

## 0.35 — 2026-11-08

**Gewijzigd**
- Het deckblok van dag 1 (15:15) heeft nu één tegel voor het lege casusdeck, naar de downloadpagina. Er stonden er twee, naar de downloadpagina en naar de kopie in deze repo, met hetzelfde bestand. De deelnemer moest kiezen terwijl er niets te kiezen viel. De tegel noemt de vragenkaart, want het blok werkt ermee (ADR-049).
- De lespagina `vier-vragen.html` heet nu "Waarom geen plan volstaat": op de tegel, de werkkaart, in de instructie voor de trainer, in de LRD en in de titel van de pagina. Naast de tegel "Vragenkaart" leek "Vier vragen" hetzelfde stuk, maar alleen stap 1 van de pagina staat ook op de kaart (ADR-049).
- Op dag 2 om 10:45 heet de tegel "De deur die terug kan" en opent hij stap 5 van die pagina. Eerst opende hij stap 1. De stappen kregen een id, zodat de link ook zonder JavaScript op stap 5 landt (ADR-049).
- Een lang woord in een tegel op de startpagina breekt nu af. De tegel met het webadres liep buiten zijn vak, en de pijl viel weg.

## 0.34 — 2026-11-08

**Nieuw**
- De volwassenheidsscan (`materiaal/volwassenheidsscan.html`, FR-40). De deelnemer meet de eigen organisatie op zes dimensies, elk met vier niveaus:
  - richting en eigenaarschap;
  - gebruik en schaal;
  - mensen en werk;
  - data en technologie;
  - governance en risico;
  - waarde meten en leren.
- Bij elk niveau hoort een voorbeeld uit de laatste drie maanden, of "weet ik niet" met wie het wel weet. De uitkomst is een profiel, geen totaalscore.
- De dimensies komen uit een onderzoek in de AI-wiki naar het meten van AI-volwassenheid (ADR-048).

**Gewijzigd**
- Het blok "Breed gebruikt, zelden volwassen" (dag 1, 10:00) bestaat nu uit drie delen: de cijfers, de maquette van een ziekenhuis en de volwassenheidsscan. Daarna vergelijkt het duo de profielen. FR-26, de werkkaart, de instructie voor de trainer en het draaiboek volgen (ADR-048).
- Het profiel komt terug bij de doelen (dag 1, 11:40), het transformatieplan (dag 3, 9:45) en de roadmap (dag 3, 10:45). Die blokken noemen het in "Je gebruikt", hebben een tegel naar de scan en verwijzen ernaar op de werkkaart.
- Uit het blok gingen "Mens tegen agent", de vier faalwijzen van een agent, de grillige grens, gevoel is geen meting en de soorten AI. Ze hoorden bij de oude titel "Wat AI nu kan en niet kan" en kwamen niet meer aan bod. Ze staan in de reserve van het draaiboek. De meting van Allen en McDonald staat al op de lespagina Vier vragen: de trainer noemt haar nu om 11:15.
- Ook deze plekken in de LRD volgen:
  - de terugvaloptie in deel 6 en een verlichting bij de pijnpunten;
  - twee KISS-keuzes;
  - de opleveringen van de trainer en fase 0 van de roadmap;
  - het risico over een voorbeeld uit een andere sector.

## 0.33 — 2026-11-08

**Nieuw**
- Elk blok heeft een werkkaart voor de deelnemer, met zeven vaste vragen: van wat je nodig hebt tot waarvoor je de trainer vraagt. De startpagina toont de werkkaart van het blok van nu in de kop, en per blok uit te klappen in de lijst. De tekst staat in `DATA.days`, veld `deelnemer`, en volgt NFR-11 (ADR-047).
- Elk blok heeft een instructie voor de trainer: klaarzetten, het verloop met tijden, en let op. De startpagina toont haar alleen met `?rol=trainer`, met de stap van nu gemarkeerd. Zonder die parameter staat er niets voor de trainer in de pagina, ook niet verborgen. De tekst staat in `DATA.days`, veld `trainer`, en volgt NFR-12 (ADR-047).
- Een KISS-keuze in deel 5.1: alle cognitieve energie van de deelnemer hoort naar het leren te gaan. De pagina en het materiaal mogen daar niet van afleiden. Ook de skill `aiso-beoordeel-onderwijsontwerp` toetst dit nu.

**Gewijzigd**
- "Zo loopt dit blok" staat niet meer op de startpagina. De looptekst was geschreven voor de ontwerper. Ze blijft in deel 8, waar het detailpaneel nu ook de werkkaart en de instructie toont. De links naar het draaiboek en de LRD staan alleen nog in de trainersweergave. NFR-09 verwijst naar NFR-11 en NFR-12. ADR-046 is daarmee deels vervangen.
- In deel 5.2 noemen KISS · Deelnemer en KISS · Begeleider de werkkaart en de trainersweergave. Als zwak punt staat erbij dat de instructies voor dag 2 en 3 een eerste versie zijn.
- `scripts/meet-ux.py` meet de werkkaart, de instructie voor de trainer en de scheiding tussen beide weergaven. Acht KPI's zijn aangepast. De nieuwe nulmeting: 25 van de 32. Na de wijzigingen: 32 van de 32.
- De simulator in `materiaal/bo-demo/` heeft een icoon. Zonder icoon gaf hij een 404 voor `/favicon.ico` in de console.

## 0.32 — 2026-11-08

**Gewijzigd**
- De startpagina toont bij het blok van nu de vragen van dat blok voluit, en zegt dat ze op de geprinte vragenkaart staan. Tot nu toe stond de vraag alleen voluit als een blok precies één vraag had. In de opening van dag 1 zag je dus alleen vier korte woorden (ADR-046).
- Het materiaal van het blok van nu staat ook bovenaan. Per blok is uit te klappen hoe het loopt; bij het blok van nu staat dat open. De voet linkt naar het draaiboek voor de trainer. NFR-09 beschrijft dit.
- De vragenkaart staat als materiaal bij elk blok dat de vragenkaart, de nulmeting of de vier vragen noemt: acht blokken over de drie dagen. Het deckblok van dag 2 krijgt de prompt voor de businesscase en het experimentpaper. De labels "Probleemformulering" en "Kansenkaart" zeggen nu wat er achter zit.
- Vier lespagina's hebben bovenaan een link terug naar de startpagina. Uit de vraagtoets is de code FR-37 weg. `boards.html` past nu ook op een telefoon.

**Nieuw**
- `scripts/meet-ux.py` meet de site met 32 KPI's, voor een trainer die de lesdagen voor het eerst geeft en voor een deelnemer. De nulmeting: 18 van de 32 haalden de norm. Na de wijzigingen: 32 van de 32. Het verslag staat in `onderzoek/2026-11-08-ux-startpagina.md`.

## 0.31 — 2026-11-08

**Gewijzigd**
- Het blok van 10:00 op dag 1 heet nu "Breed gebruikt, zelden volwassen", en niet meer "Wat AI nu kan en niet kan". De titel noemt de kernboodschap van het blok. De inhoud blijft gelijk. Ook FR-26, de kop in het draaiboek en de opmerkingen in `materiaal/ziekenhuis.html` hebben de nieuwe titel (ADR-044).

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

**Gepubliceerd** ook op GitHub Pages, met de lespagina's: https://businessdatasolutions.github.io/aiso/. De startpagina werkt daar zonder lokale server. Elke push naar `main` publiceert opnieuw, na de lekcheck (ADR-045). De inhoud van de LRD verandert niet.

## 0.30 — 2026-11-08

**Gewijzigd**
- Dag 1, "Wat AI nu kan en niet kan": het materiaal heet nu "Voorbeeld uit de zorg: AI in het ziekenhuis". Zo heet ook de kop van `materiaal/ziekenhuis.html`. "Als maquette" viel weg: dat is een woord uit het ontwerp, niet de titel van de pagina.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.29 — 2026-11-08

**Gewijzigd**
- Elke visualisatie in het experimentpaper is een genummerde figuur, met een verwijzing in de tekst. Het bijschrift heeft drie delen: het nummer en een titel, een korte uitleg, en een zin met "Let op:". Die zin zegt waar de lezer op moet letten. Dat staat in FR-38 en in de drie prompts op `materiaal/experimentpaper.html`. De uitwerking nummert de figuren door. Dit vult het besluit over de vorm uit ADR-042 aan.
- In werkplaats 2 kijkt het duo ook naar de figuren: nummer, verwijzing en bijschrift. Dat staat op de lespagina en in het draaiboek.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.28 — 2026-11-08

**Toegevoegd**
- FR-39: het blok om 11:30 op dag 2 begint met de probleemformulering, naar de play Problem framing van Atlassian. De deelnemer vult vier vakken: wie, wat, waar en wanneer, en waarom. Daaruit schrijft de deelnemer één probleemstelling zonder oplossing en zonder AI, en het duo toetst haar (ADR-043).
- `materiaal/probleemformulering.html`: de lespagina met het kader van Voorbeeld BV, het lege kader en twee prompts, voor het onderzoek van 10:30 en voor de businesscase. De tekst van het voorbeeld staat in `materiaal/voorbeeldcasus.md` (ADR-043).
- Een kaart "Eerst het probleem" in deel 6.5, en de play van Atlassian bij de bronnen. De lespagina staat in de lijst met lesmateriaal en op de opleverlijst voor de trainer (ADR-043).
- Twee risico's: de probleemstelling is een oplossing in vermomming, en het blok van 11:30 loopt uit (ADR-043).

**Gewijzigd**
- Het blok om 11:30 op dag 2 heet "Eerst het probleem, dan de businesscase". De verdeling is 15 minuten probleemformulering, 20 minuten kansenkaart en 25 minuten businesscase (ADR-043).
- De AI-taak van 10:30 op dag 2 is onderzoek naar het knelpunt langs de vier vragen, nog zonder oplossing, met de prompt als materiaal (ADR-043).
- FR-14: de businesscase opent met de probleemstelling, en een van de twee aannames is de oorzaak achter "omdat". FR-27 en AC-04 noemen de probleemformulering (ADR-043).
- De opening van dag 3 vraagt ook of de probleemstelling na het experiment nog klopt. De pijn over de businesscase en fase 2 noemen de probleemformulering (ADR-043).
- Het draaiboek van dag 2 heeft een tijdschema voor het blok van 11:30, en een punt bij de pauze van 10:30 (ADR-043).

**Gepubliceerd** op dezelfde link, samen met 0.27: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.27 — 2026-11-08

**Toegevoegd**
- Het experimentpaper is één interactieve HTML-pagina met drie tot vijf visualisaties: schema's, grafieken, een demo of een simulatie. De AI bouwt ze met D3, Three.js of Motion, in een vaste versie (FR-38, ADR-042).
- De AI schrijft het paper in zakelijk Nederlands volgens de schrijfregels van ASD-STE100, zonder het Engelse woordenboek. ASD-STE100 staat in de bronnen (ADR-042).
- Een risico: de visualisaties worden een doel op zich, of maken een fout getal overtuigend (ADR-042).

**Gewijzigd**
- `materiaal/experimentpaper.html`: de opbouw noemt per deel een visualisatie. De drie prompts vragen de HTML-pagina en de schrijfregels. De stappen zeggen wat je doet als je AI een rapport geeft, en hoe je het bestand bewaart. In werkplaats 2 controleert het duo ook één getal uit een visualisatie (ADR-042).
- De voorstel-prompt begint de aanleiding bij de probleemstelling uit de businesscase. Daarom vroeg de sessie die de probleemformulering bouwt (0.28).
- De HTML-pagina staat ook in de AI-taak van de lunch op dag 2 en in het product bij AC-14. Ook de kaart in deel 6.5, fase 2 en het draaiboek noemen haar (ADR-042).

## 0.26 — 2026-11-08

**Toegevoegd**
- FR-38: het experiment staat in een paper met de opbouw van een wetenschappelijk artikel, en dat schrijft de AI. In de lunch van dag 2 schrijft de AI het voorstel. Het heeft vier delen:
  - de aanleiding, met onderzoeksvraag en toetsbare hypotheses;
  - wat onderzoek, koplopers en experts zeggen, ook in de AI-wiki van de trainer;
  - minstens drie ontwerpen;
  - bronnen in APA 7.

  Na het experiment komt de uitwerking erbij (ADR-041).
- `materiaal/experimentpaper.html`: de lespagina met drie prompts (voorstel, keuze, uitwerking) en een voorbeeld van Voorbeeld BV met drie echte bronnen. De tekst van het voorbeeld staat in `materiaal/voorbeeldcasus.md` (ADR-041).
- Een kaart "Het experiment als paper" in deel 6.5, en de lespagina in de lijst met lesmateriaal en op de opleverlijst voor de trainer (ADR-041).

**Gewijzigd**
- De AI-taak van de lunch op dag 2 is het voorstel als paper, met de prompt als materiaal. Werkplaats 2 begint met dat voorstel: één bron in het origineel, een ontwerp kiezen en de normen vastleggen. De afsluiting van dag 2, de opening van dag 3 en de AI-taak van 10:30 op dag 3 noemen het paper (ADR-041).
- FR-06, FR-20, FR-21, AC-14 en AC-15 noemen het paper. AC-14 vraagt ook dat het duo één bron uit het paper opzocht (ADR-041).
- De KISS-keuze "één product" noemt de businesscase en het experimentpaper als de stukken achter de dia Eerste prioriteit. In het risico over een vastgelopen experiment staat niet meer "één dia, geen verslag". Het risico over verzonnen bronnen geldt ook voor het paper. Fase 2 test de prompts in drie AI-omgevingen (ADR-041).
- De startpagina toont het materiaal van een pauze als link achter de AI-taak, ook in de band van werkregel 1.
- ADR-034 is deels vervangen door ADR-041.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.25 — 2026-11-08

**Gewijzigd**
- De KISS-keuze voor één voorbeeldcasus noemt de maquette van een ziekenhuis als uitzondering, met de reden. Deel 5.2 zegt niet meer "alle lespagina's" (ADR-040).

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.24 — 2026-11-08

**Toegevoegd**
- `materiaal/ziekenhuis.html`: de maquette van een ziekenhuis uit de presentatie over AI in de zorg. Twaalf stappen tonen de cijfers van de AI Monitor Ziekenhuizen 2026. Het is één bestand met de bibliotheken van jsDelivr, en zonder de verwijzingen naar het programma van die sessie (ADR-040).
- De AI Monitor Ziekenhuizen 2026 (M&I/Partners) in de bronnen. Een punt over de maquette in het draaiboek, bij het blok van 10:00 (ADR-040).

**Gewijzigd**
- Dag 1, "Wat AI nu kan en niet kan": het materiaal is de maquette, niet meer de pagina over de harness. De opleverlijst, het risico over een voorbeeld uit een andere sector en fase 0 noemen de maquette (ADR-040).
- ADR-018 is deels vervangen door ADR-040.

**Verwijderd**
- Hoe een agent technisch is opgebouwd, met de termen harness en contextvenster, staat niet meer op dag 1. Het is geparkeerd in het draaiboek onder "Achtergrond en reserve", mogelijk voor dag 2 (ADR-040).

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.23 — 2026-11-08

**Gewijzigd**
- Overal "de board" in plaats van "het board", met "elke board" en "de board die …". De deelnemers komen uit het bedrijfsleven, en daar is "de board" gangbaar. Het geldt voor de LRD, `boards.html` (ook de skillteksten), het draaiboek, `vraagtoets.html`, ADR-036 en ADR-039. Oudere ADR's en changelogregels blijven zoals ze waren.
- De BO-simulator in `materiaal/bo-demo/` test bij Run One Step eerst de plek van de rode bol en werkt daarna het model bij. In het origineel liep het vlak een test achter. Een nieuwe beste plek lag dan onder het vlak, en de rode bol stond op de plek die net getest was. Twee schermafbeeldingen zijn opnieuw gemaakt, en `vier-vragen.html` volgt. De LRD verandert niet.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.22 — 2026-11-08

**Toegevoegd**
- De vier vragen als ruggengraat (`DATA.vragen`, V1–V4): richting, transformeren, investeren en roadmap. Elke vraag heeft een methode, een vaardigheid en tools. Programmablokken en deckonderdelen verwijzen ernaar met `v`. Deel 6.1 toont ze als kaarten (ADR-033).
- Deel 2: wicked problems (Rittel & Webber, 1973) en verkennen en benutten (March, 1991). Daarbij de portfoliokaart, de bandiet, Bayesiaans optimaliseren, reële opties en de two-way door (ADR-033).
- Het ritueel met de vragenkaart: elke dag openen en sluiten met de vier vragen. Op dag 1 om 9:30 is er een nulmeting (FR-33, AC-21, AC-22; ADR-033).
- Twee nieuwe blokken: "Waarom geen plan volstaat" op dag 1 (FR-34) en "Klein inzetten: de deur die terug kan" op dag 2 (FR-35; ADR-033, ADR-037).
- Het casusdeck als lokaal HTML-bestand met een PDF-knop: `materiaal/casusdeck.html`, met tien dia's en een openbare downloadpagina (FR-02, NFR-10; ADR-035). Een tweede knop bewaart het HTML-bestand met de datum in de naam, een derde toont de instructie voor de AI.
- `materiaal/vier-vragen.html` en `materiaal/bo-demo/`: de lespagina voor 11:00 en een kopie van de simulator, met een reparatie zodat de schuif β werkt (ADR-033). De simulator is in de huisstijl: paneel, legenda en 3D-scène, met nieuwe schermafbeeldingen. De tekst is Engels gebleven.
- Deel 1 krijgt "Waarvoor de deelnemer komt": de definitie van een strategische AI-vraag, de waardepropositie en de klus waarvoor de deelnemer komt. Ook pijnpunten en winst (`DATA.value`) en twee gebruikersverhalen. Daarbij een nieuwe lead (ADR-039).
- De vraagtoets om 11:40 op dag 1 en de ijking ervan, met `materiaal/vraagtoets.html` en `materiaal/vraagtoets-ijkset.md` (FR-36, FR-37, AC-23; ADR-039).
- Startpagina: een band met de vier vragen, waarin de vragen van het blok van nu oplichten (NFR-09; ADR-033).
- Vier risico's erbij: een ritueel zonder inhoud, een afgekapt casusdeck, een AI die anders oordeelt over de strategische vraag, en een vraagtoets die uitloopt. De KISS-lijst is opnieuw geschreven en telt 14 paren (ADR-033 tot en met ADR-039).

**Gewijzigd**
- Het programma: elke dag opent en sluit met de vier vragen. Dag 1 verdiept vraag 1, dag 2 vraag 3, en dag 3 vraag 2 en 4. Het deckblok duurt elke dag 45 minuten (ADR-033, ADR-036).
- Het deck telt tien dia's: de vragenkaart en de negen onderdelen van de integrale opdracht. Randvoorwaarden en risicoanalyse zijn weer apart, en de Conclusie is op dag 3 een concept (ADR-034).
- De board toetst in de afsluiting het antwoord dat het meest veranderde. `boards.html` vraagt geen ADR meer (FR-18; ADR-036).
- Het nabespreken heeft twee vragen (FR-05). Het comité verdeelt tien fiches over de pitches (FR-09). Het buildplan heet roadmap voor jaar 1 en heeft uitwijkroutes (FR-15). Het experiment komt op een dia (FR-21). FR-01 spreekt van een voorlopige strategische vraag (ADR-033, ADR-034, ADR-037, ADR-039).
- Herschreven: FR-02, 03, 06, 14, 17, 20, 24, 26, 28, 30, 31 en 32, en NFR-09. Ook AC-01, 02, 04, 05, 06, 12, 14 en 20. Verder de werkplaatsopdrachten, de trainerslijst, de risico's en fase 0 tot en met 2.

**Verwijderd**
- De bouwstraat: deel 6.4, `DATA.pipeline`, `DATA.examples`, FR-22, FR-23, FR-25 en AC-17, en de bronnen bij de AI-bedrijven, Nygard en Lacan (ADR-034).
- De boardmomenten: het bloktype `board`, `DATA.boardMoments` en FR-19 (ADR-036).
- Werkregels 2 tot en met 4 (FR-29, AC-19), de rondgang (FR-13, AC-08), het stakeholderblok op dag 1 en "Zo bouwen AI-bedrijven" (ADR-037).
- Kolb en COM-B als ontwerpkader in deel 2, het werkplaatslog en `kennisvormen.html` uit het programma (ADR-033, ADR-034).

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7. Het lege casusdeck staat openbaar op https://businessdatasolutions.github.io/aiso-casusdeck/ (repo `businessdatasolutions/aiso-casusdeck`, alleen het lege template; ADR-035).

## 0.21 — 2026-11-08

**Toegevoegd** (ADR-032)
- Een nieuw veld `uses` per programmablok: het eigen werk dat een blok gebruikt, uit een eerder blok, uit de AI-taak van een pauze of van thuis. Bij elk stuk staat waar het vandaan komt. Negentien blokken hebben het.
- Startpagina: de regel "Je gebruikt:" boven "Je maakt:", in de lijst en bij het blok van nu.
- Deel 8: het detailpaneel en de printtabel hebben een regel en een kolom "Eigen werk als invoer".

**Gewijzigd** (ADR-032)
- `input` bevat alleen nog werk uit de online omgeving, zoals de kolomnaam in deel 8 zegt. Het eigen werk uit dertien blokken staat nu in `uses`, waaronder de top 3 stakeholders uit ADR-030.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.20 — 2026-11-08

**Gewijzigd** (ADR-031)
- NFR-06: geen timer meer. Tijdblokken blijven veelvouden van 5 minuten, en de tijdlijn op de startpagina laat zien waar de dag staat.
- NFR-09: de startpagina toont het blok van nu bovenaan, een tijdlijn met een streep op de tijd van nu, en per blok het materiaal. Scrolt de trainer naar beneden, dan blijft alleen de tijdlijn staan. Werkregel 1 staat onder de tijdlijn.
- Deel 5, KISS · Begeleider: een startpagina met een tijdlijn en zonder afteller.
- Risico "Een boardmoment loopt uit": de maatregel steunt op één beslispunt per moment en de tijdlijn. Verwijst nu naar NFR-09 in plaats van NFR-06.
- Startpagina `materiaal/index.html`: de kop rolt mee met de pagina, de tijdlijn blijft boven in beeld staan. Een klik op een blok in de tijdlijn brengt dat blok in de lijst in beeld. Bij een nieuw blok scrolt de pagina alleen mee als de kop al uit beeld is.
- ADR-021 is deels vervangen door ADR-031.

**Verwijderd**
- Startpagina: de afteller, de standen "Volg de klok" en "Handmatig", de knoppen Pauze en Opnieuw, de klok rechtsboven en de opslag in de browser.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.19 — 2026-11-07

**Gewijzigd** (ADR-030)
- Dag 1, opening: na het vastleggen van de casus legt de trainer met het eerste filmpje uit wat visie, missie en strategie zijn, zonder vooruit te wijzen. De deelnemers krijgen de opdracht op te zoeken wat hun bestuur daarover zegt.
- Dag 1, pauze van 10:45: de AI zoekt openbare stukken van het bestuur over visie, missie, strategie en AI. De AI-taak over de sector vervalt.
- Dag 1, Van visie naar doelen: het blok begint met de omslag (tweede filmpje, gecompliceerd tegenover complex, de lus) en gebruikt de stukken van het bestuur bij de doelen.
- Dag 1, 12:15: alleen nog het supervisory board samenstellen. Het blok heet "Je supervisory board".
- FR-30 en FR-32 volgen de nieuwe volgorde. Het materiaal op de startpagina heeft neutrale namen ("Filmpje 1", "Filmpje 2", "Tutorial over strategie"), zodat de omslag niet vooraf te zien is.
- Startsjabloon: de lunchtaak verwijst naar de stukken uit de pauze. Bouwstenen voor het draaiboek: een nieuwe bouwsteen voor de opening, en "De omslag" om 11:00.
- De top 3 stakeholders van 11:45 staat nu als invoer bij het supervisory board (12:15), bij Transformatieplan en draagvlak (dag 3) en bij werkplaats 3. Het blok van 11:45 noemt die drie plekken in plaats van "later". In werkplaats 3 speelt de AI de stakeholder met de meeste weerstand uit de top 3, niet meer die uit de online opdracht. Het draaiboek laat de trainer zeggen dat iedereen de top 3 bewaart.
- ADR-026 en ADR-028 zijn deels vervangen door ADR-030.

**Toegevoegd**
- Startsjabloon: v_Drucker en v_Wennink bij de strategen van het supervisory board. Drucker staat er voor "Wat is ons bedrijf, wie is de klant?", Wennink (oud-topman van ASML) voor de lange termijn en het ecosysteem. Bij de experts van het advisory board staat v_Deming, voor kwaliteit en het systeem, als harde scepticus. Daar staat ook v_Damodaran, voor het verhaal van een bedrijf vertaald in getallen: zijn toets is of een verhaal mogelijk, aannemelijk en waarschijnlijk is. Twee van zijn citaten komen uit zijn talk bij Google ("The Value of Stories in Business", 2017), de derde uit zijn blog over AI. Alle vier met gecontroleerde citaten volgens ADR-029. Damodaran werkt die blogpost (augustus 2026) nog bij: lees dat citaat vóór dag 2 nog één keer na. Het sjabloon biedt nu drieëntwintig helden (zeven vrouwen) en negentien experts.

**Verwijderd**
- Startsjabloon: v_Ardern staat niet meer bij de strategen van het supervisory board, en haar citaten zijn weg. De lijst in ADR-028 noemt haar nog; die legt de keuze van toen vast.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.18 — 2026-11-07

**Gewijzigd** (ADR-028)
- Startsjabloon `materiaal/boards.html`: twee strategen erbij in het supervisory board. v_Godin staat er voor verhalen die zich verspreiden, v_Sinek voor het waarom en het oneindige spel. Dat is een blik in het board, geen lesstof (ADR-026). Het sjabloon biedt nu tweeëntwintig helden.
- Startsjabloon: twee experts erbij in het advisory board. v_Woodward (Josh Woodward, Google Labs) staat er voor innovatie met snelle prototypes, v_Karpathy voor hoe taalmodellen werken en hun grillige intelligentie. Het sjabloon biedt nu zeventien experts.

**Toegevoegd** (ADR-029)
- Startsjabloon: elke kaart heeft "Wie is dit?" met twee echte citaten, hun bron en een link naar Wikipedia. Dat zijn 78 gecontroleerde citaten voor 39 personen. De citaten staan alleen op de pagina, niet in de skills.
- Startsjabloon: de typische vraag heet "Vraagt: …" en staat niet meer tussen aanhalingstekens, zodat hij niet als citaat leest.
- 6.3: de eerlijkheidsregels noemen de echte citaten op de kaarten.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.17 — 2026-11-07

**Gewijzigd** (ADR-028)
- Het supervisory board bestaat uit drie tot vijf strategen die de deelnemer zelf kiest, om inspiratie, met minstens één tegenspreker. Het bespreekt visie, missie en strategie, helpt het verhaal voor de stakeholders scherp te krijgen en komt tot een gezamenlijke conclusie en advies. De commissarissen vervallen.
- Het advisory board bestaat uit vijf tot zeven experts, elk met een eigen vakgebied, met minstens één harde scepticus.
- `materiaal/boards.html` is herschreven. Het supervisory board is stap 2, met twintig helden (acht vrouwen) en eigen helden. Het advisory board is stap 3, met vijftien experts (vijf vrouwen) en eigen experts. De lunchtaak staat bij stap 2.
- Dag 1: Stakeholders duurt van 11:45 tot 12:15. De lunchtaak gaat over de stukken van het bestuur in plaats van over de stakeholders. Werkplaats 1 begint met het advies van het supervisory board en bouwt het advisory board.
- FR-06, FR-17 en FR-19, deel 6.3, deel 9, de spanning "twee boards", de opdracht van werkplaats 1, de boardmomenten en twee risico's volgen de nieuwe rollen.
- Bouwstenen voor het draaiboek: het nieuwe blok om 12:15 en werkplaats 1.
- ADR-006 en ADR-027 zijn deels vervangen door ADR-028.

**Toegevoegd** (ADR-028)
- FR-32: vóór de lunch op dag 1 stelt elke deelnemer het supervisory board samen. Daarna legt de deelnemer het openbare stukken van het eigen bestuur over visie, missie en strategie voor. Het board komt tot een gezamenlijke conclusie en advies. AC-12 meet dat advies.
- Programma dag 1, 12:15–12:30: "Je supervisory board en de stukken van je bestuur".
- Boardmomenten: de lunch op dag 1.
- Risico: het bestuur zegt openbaar weinig, of de stukken zijn vertrouwelijk.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7. Versie 0.16 is niet apart gepubliceerd.

## 0.16 — 2026-11-07

**Toegevoegd** (ADR-027)
- `materiaal/boards.html`: het startsjabloon voor de twee boards als skill. De deelnemer vult de organisatie, de leden en de commissarissen in, ziet of de eisen kloppen en downloadt elk board als zip. Met een korte instructie voor Claude, ChatGPT en Gemini, een terugvaloptie en een werkwijze voor het boardmoment.
- Materiaal op de startpagina: het sjabloon bij werkplaats 1, en "Zo gebruik je je boards" bij de drie boardmomenten.
- Risico's: geen skills in de eigen omgeving, en een menu dat verandert.
- Bronnen: de helppagina's over skills van Anthropic, OpenAI en Google.
- Bouwstenen voor het draaiboek: voordoen en begeleiden in werkplaats 1.

**Gewijzigd** (ADR-027)
- FR-17: twee skills in het open SKILL.md-formaat, met een harde scepticus in elk board, in plaats van instructieteksten voor een project of Gem.
- 6.3, de KISS-keuze over twee boards, AC-12, de opdracht van werkplaats 1 en de opleverlijst van de trainer volgen FR-17.
- Fase 0: beide zips testen in de drie omgevingen en in een reserve-account.

## 0.15 — 2026-11-07

**Toegevoegd** (ADR-026)
- FR-30: tien minuten strategie aan het begin van "Van visie naar doelen" op dag 1. Het blok geeft de drie vaste definities van visie, missie en strategie. Daarna volgen twee filmpjes uit de tutorial "Van klassieke naar organische strategie", gecompliceerd tegenover complex, en de lus keuzes → dynamiek → opties → inzichten. Bij elk doel staat een signaal om het los te laten.
- FR-31: in de afsluiting van dag 3 schrijft elke deelnemer de missie in één zin, uit de drie ADR's van de boardmomenten. De zin komt bovenaan het deckonderdeel Conclusie.
- AC-20 meet het signaal bij elk doel en de missie.
- Materiaal bij dag 1, 11:00: de twee filmpjes en de tutorial.
- Bronnen: Mintzberg en Waters (1985), Werner en Le-Brun (2025) en de tutorial (ten Hove, 2026).

**Gewijzigd** (ADR-026)
- De KISS-keuze over modellen noemt de bril en de kosten ervan: tien minuten.
- 6.3: elk boardmoment is één ronde van de lus.
- Dag 2, "Zo bouwen AI-bedrijven": de voorbeelden laten de lus in het groot zien.
- Dag 3, buildplan: bij de fase opschaling de vraag "verspreiden of opleggen?".
- Dag 3, afsluiting: heet nu "missie, eigen rol en volgende stap" en dient SN2.
- Bouwstenen voor het draaiboek: de tien minuten strategie, de vraag over verspreiden en de missie.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.14 — 2026-11-07

**Gewijzigd** (ADR-025, na de [KISS-scan](onderzoek/2026-11-07-kiss-scan.md))
- Acceptatiecriteria: AC-03 gaat op in AC-02, AC-13 in AC-05 en AC-18 in AC-04. AC-04, AC-06, AC-07, AC-14 en AC-16 verwijzen naar de elementen van hun FR.
- NFR-04 gaat op in NFR-09. FR-12 gaat op in FR-18: de ADR van het boardmoment noemt de volgende stap voor het actieplan, en AC-12 meet die.
- Risico's van 23 naar 15: toegang, thuiswerk en boards elk samengevoegd tot één risico.
- KISS-keuzes van 18 naar 14 paren. De keuze over modellen telt al het gereedschap. De keuzes over fouten online zijn er nu één. Drie keuzes staan apart als "Spanningen".
- De vier kennisvormen gaan van dag 1 (FR-26) naar de PRD in werkplaats 2 (FR-20). Dit staat ook zo in het materiaal per blok en in de draaiboek-bouwstenen.
- Deel 10 voor de deelnemer komt uit het veld `deliverable` op de AC's. Het ritme in 6.2 komt uit `DATA.rhythm`.
- FR-21 noemt de verwachting bij de vraagstelling. "Businesscase op één pagina" is "hooguit twee pagina's", zoals in FR-14.

**Toegevoegd**
- Toetsrapport van de KISS-scan in `onderzoek/`, met per voorstel de keuze van de trainer.

**Verwijderd**
- FR-12, NFR-04, AC-03, AC-13 en AC-18, acht risico's en vier KISS-paren.
- De getypte lijsten met de opbouw van het verslag (6.4) en het ritme (6.2). Ook de dubbele beschrijving van een ADR in 6.3 en 6.4, en de takenlijst van de begeleider in 5.2.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7. Versie 0.12 en 0.13 zijn niet apart gepubliceerd.

## 0.13 — 2026-11-07

**Gewijzigd** (ADR-024)
- Deel 3 heet "Doelen": de zeven resultaten van S&N zijn de enige doelen, met per resultaat de lesdagen, berekend uit het programma.
- Alle eisen, programmablokken, werkplaatsen en deelnemerskaarten verwijzen met `sn` rechtstreeks naar de resultaten van S&N.
- De herleidbaarheid in deel 7 heeft drie kolommen (S&N, eis, acceptatiecriterium). De dekkingsregel toetst per resultaat een eis en een acceptatiecriterium.
- Deel 2 heeft drie kaders: Pink (2.1), Kolb (2.2) en COM-B (2.3).
- De koptekst telt de resultaten van S&N. Deel 1, deel 4, FR-11, AC-09, de opleverlijst van de trainer en twee KISS-keuzes zijn aangepast.
- Hersteld na de KISS-scan: de verwijzing naar axioma 2.4 in het programma van dag 3 is 2.3, en ADR-024 telt vijf programmablokken zonder resultaat. De laatste verwijzingen naar leeruitkomsten in de draaiboek-bouwstenen zijn omgezet.

**Toegevoegd**
- Een KISS-keuze: één laag doelen, in plaats van eigen leeruitkomsten tussen de resultaten van S&N en de eisen.

**Verwijderd**
- De leeruitkomsten LU1–9 (`DATA.lu`).
- De taxonomie van Bloom: kader 2.1, de matrix in deel 3, `bloomP` en `bloomK`, en de bron Anderson & Krathwohl (2001).
- De getypte verwijzingen naar leeruitkomsten tussen haakjes in 13 AC-teksten.

## 0.12 — 2026-11-07

**Toegevoegd** (ADR-023)
- FR-28: werkregel 1 vanaf de opening van dag 1: "Voordat je pauze neemt, zet je altijd AI aan het werk." Elke pauze heeft een AI-taak (`aiTask`) die het blok erna voorbereidt.
- FR-29 en AC-19: in het nabespreken van elke werkplaats kiest de groep een nieuwe werkregel. Na dag 3 telt het regelboek vier werkregels.
- `DATA.rules` en de kaart "Het regelboek" in deel 6.2. De AI-taak staat bij elke pauze in het detailpaneel van deel 8.
- Een KISS-keuze: vier werkregels die de groep zelf schrijft, in plaats van zes regels bij de start.
- Twee risico's: werkregel 1 blijft een grap, en de groep komt niet tot een werkregel.
- Startpagina: werkregel 1 met de AI-taak in de laatste vijf minuten vóór en tijdens elke pauze. De lijst toont de taak bij elke pauze.
- Draaiboek-bouwstenen: het regelboek voor alle dagen, met reserveregels uit de minor, en werkregels voor het eigen team bij cultuur op dag 3.

**Gewijzigd**
- FR-24 en AC-16: bij cultuur in het transformatieplan staan één of twee werkregels voor het eigen team.
- NFR-09: de startpagina toont werkregel 1 vóór elke pauze.
- Axioma 2.3 en 2.4, de PAMS-tabel, het nabespreken in 6.2, zes programmablokken, de opleverlijsten en fase 0.

## 0.11 — 2026-11-07

**Toegevoegd** (ADR-018 t/m ADR-022, uit de [hergebruiknotitie](onderzoek/2026-11-07-hergebruik-santeon-presentatie.md))
- FR-26: "Mens tegen agent" en de nieuwe inhoud van "Wat AI nu kan en niet kan" op dag 1.
- FR-27 en AC-18: een kansenkaart van de eigen procesketen vóór het onderzoek voor de businesscase.
- NFR-09: een startpagina per lesdag met tijdlijn en afteller, en alle lesmateriaal in `materiaal/`.
- Lesmateriaal: de voorbeeldcasus Voorbeeld BV, de startpagina, drie lespagina's (groeimodel, kennisvormen, kansenkaart), kritiekpunten voor de rolkaarten en bouwstenen voor het draaiboek.
- Bronnen: het onderzoek naar AI-volwassenheid en de kritiektrace in `background-docs/`, en acht nieuwe bronnen in APA 7.
- KISS-keuzes: de atlas blijft achtergrond; één voorbeeldcasus. Twee risico's: een voorbeeld uit een andere sector leidt af, en een lespagina laadt niet.
- Kader "Zelfstandigheid per fase" in deel 6.4. Veld `materials` per blok in het programma, met links in het detailpaneel.
- Gereedschap: `scripts/controleer-publicatie.py` (lekcheck), `scripts/excalidraw-huisstijl.py` en de skills `aiso-ste100-writer`, `aiso-taalredactie-publicatie` en `aiso-ontwerp-dia`.

**Gewijzigd**
- KISS-keuze over modellen: drie toevoegingen, met Ask → Assist → Automate (ADR-019). Zelftoets 5.2 en het risico "Te veel modellen" aangepast.
- FR-15 en AC-06: per fase een niveau van zelfstandigheid en een steekproef in de gate voor gebruik.
- FR-16 en AC-07: vijf governancevragen, met de vorm "Weet je …?" en een vuistregel voor toezicht (ADR-020).
- FR-06, FR-09, FR-20, FR-22, FR-24: scepticus met bewijs en tegenbewijs, kritiekpunten op de rolkaarten, eerst zelf scoren, regels als aanleiding, controle en handhaving, en wie het vak nog leert.
- Programma: details van negen blokken, de opleverlijsten en de fasen 0 en 2.
- Lekcheck: vindt nu ook links die in JavaScript staan (`href:` in `DATA`), zoals het materiaal per blok. Nieuw: `scripts/bouw-artifact.py` bouwt de kopie voor het artifact.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7. De links naar `materiaal/` zijn daar platte tekst, ook in het detailpaneel van het programma.

## 0.10 — 2026-11-07

**Gewijzigd** (ADR-017)
- Deelnemers heten Deelnemer A t/m F; de sleutel staat alleen in `temp/pseudoniemen.md`.
- Links naar inzendingen van afzonderlijke deelnemers vervangen door één link naar de map `temp/`.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.9 — 2026-11-07

**Verwijderd** (ADR-016)
- Werkgever, eigen bedrijf en herkenbaar werkdomein van deelnemers in deel 4 en in een risico. Ook uit de context van ADR-004.

**Toegevoegd**
- Privacyregel voor deelnemers in `CLAUDE.md` en in de skill `aiso-building-lrds`.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.8 — 2026-11-05

**Toegevoegd** (ADR-014, ADR-015)
- ADR's in `docs/adr/` en dit wijzigingslog voor de LRD; versienummer in de kop.
- Deelnemers houden een ADR-register en een wijzigingslog bij hun stack bij (FR-25, AC-17); vijfde sjabloon: ADR met wijzigingslog; kader in deel 6.4; bronnen Nygard (2011) en Keep a Changelog.
- KISS-keuze: het boardlog is het ADR-register.

**Gewijzigd**
- Het boardlog is vervangen door ADR's: FR-18, AC-12, de stroom in deel 6.3, de boardmomenten in het programma, de opleverlijst en een risico.
- FR-23: vijf sjablonen in plaats van vier. LU8: besluiten vastleggen in ADR's.

**Gepubliceerd** op dezelfde link: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7.

## 0.7 — 2026-11-05

**Gepubliceerd** als privé artifact: https://claude.ai/artifact/P9qt4SHNze6mtWmEfnywP7 (ADR-013). De kop van de pagina toonde toen nog versie 0.1.

**Gewijzigd** (ADR-012, na de toets aan de AI-wiki)
- LU4, FR-14, FR-20: herontwerp van het werkproces in businesscase en PRD; uitkomstmaat; verloop van kosten en baten.
- LU5, FR-15, AC-06: elke gate toetst werking, integratie en gebruik; senior sponsor uit de business.
- FR-20, AC-04, AC-15: elke norm heeft een referentiewaarde zonder AI; voorbeeldnormen aangepast.

**Toegevoegd**
- Risico 'pilot purgatory'. Bronnen Dutt et al. (2026) en Brynjolfsson et al. (2021). Link naar het toetsrapport.
- Titel 'LRD AISO26009 Lesdagen'.

## 0.6 — 2026-11-04

**Toegevoegd** (ADR-011)
- De zeven resultaten van S&N (SN1–SN7) met dekkingstabel en als eerste kolom in het herleidbaarheidsdiagram.
- FR-24 (transformatieplan met 7S), AC-16.

**Gewijzigd**
- LU7 verbreed tot transformatieplan en draagvlak; dag 3 begint met 'Transformatieplan en draagvlak'.
- 'Cursuspagina' heet nu 'webpagina van de training'.

**Verwijderd**
- Open punt en risico over ontbrekende leeruitkomsten van S&N.

## 0.5 — 2026-11-04

**Toegevoegd** (ADR-007, ADR-009, ADR-010)
- Deel 6.4 'De bouwstraat': businesscase, PRD, experiment, blueprint, buildplan; voorbeelden van AI-bedrijven; experimentvormen.
- LU9, FR-20 t/m FR-23, AC-14, AC-15, risico's over verzonnen bronnen, thuiswerk, meetbaarheid, technisch project en workshop-agenda.

**Gewijzigd**
- Werkplaats 2 wordt 'PRD en experiment'; FR-14, FR-15 en het roadmapblok op dag 3 ('Van experiment naar buildplan').
- Experimentverslag: eerst kort paper (ADR-008), daarna interactieve webpagina (ADR-009).
- Detailpanelen bij de Bloom-matrix en het herleidbaarheidsdiagram blijven in beeld.

## 0.4 — 2026-11-04

**Toegevoegd** (ADR-006)
- Deel 6.3 'De boards', FR-17 t/m FR-19, AC-12, AC-13, boardmomenten in het programma, drie risico's.

**Gewijzigd**
- Werkplaats 1 wordt 'Bouw je boards'; LU8 omvat het toetsen van eigen besluiten; deckblokken 45/45/30 minuten.

## 0.3 — 2026-11-04

**Gewijzigd** (ADR-004, ADR-005)
- AI-omgeving: eerst Gemini voor iedereen, daarna eigen frontieraccount met Gemini als reserve. NFR-01 t/m NFR-03, AC-10, KISS-keuze, twee risico's.

## 0.2 — 2026-11-04

**Gewijzigd** (ADR-003)
- De LRD is een interactieve HTML-pagina in de huisstijl van Business Data Solutions, met één databron, D3, Three.js en Motion. De Markdown-versie is vervangen.
- FR-03: duur van het deckblok op dag 3 gecorrigeerd.

## 0.1 — 2026-11-04

**Eerste concept** (ADR-001, ADR-002), als Markdown.
- Scope: de drie lesdagen. Kernmechanisme: eigen casus met casusdeck en AI-werkplaats.
- Leeruitkomsten LU1 t/m LU8, FR-01 t/m FR-16, NFR-01 t/m NFR-08, AC-01 t/m AC-11, programma, risico's en roadmap.
