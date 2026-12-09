# ADR-070: De PDF van het casusdeck is A4 liggend, op het scherm blijft de dia 16:9

| | |
|---|---|
| **Status** | Aanvaard |
| **Datum** | 2026-12-09 |
| **Besloten door** | Witek ten Hove (trainer en ontwerper) |
| **Document** | [LRD AISO26009 Lesdagen](../../LRD-AISO26009-lesdagen.html) |

## Context

ADR-035 legde het casusdeck vast als tien dia's in 16:9. De printregel gaf daarom een pagina van 338,7 × 190,5 mm.
Op een A4-printer verkleint de browser die pagina tot 297 × 167 mm. Boven en onder blijft dan een witte rand van
ongeveer 2 cm. De gebruiker vroeg: "Het moet op A4 zoveel mogelijk de ruimte benutten. Kun je geen verschil maken
tussen de view in HTML en PDF?"

Bij de controle bleek ook dat de PDF niet alle schrijflijnen van de vragenkaart toont. De lijnen kwamen uit een
herhalend kleurverloop (`repeating-linear-gradient`). Chrome laat daarvan in een PDF soms een lijn van 1 px weg. In de
eerste kolom van dia 1 ontbraken op A4 drie lijnen.

## Besluit

- **Scherm en PDF krijgen elk een eigen formaat.** Op het scherm blijft een dia 16:9. In de PDF vult een dia het hele
  A4-vel liggend (297 × 210 mm), zonder marge.
- **De letter schaalt mee met de breedte van de dia**, zoals in ADR-035. De regels lopen in de PDF daardoor net als
  op het scherm. Het A4-vel is naar verhouding 26 % hoger, dus de vakken worden hoger. Een dia die op het scherm past,
  past ook op papier. De rode rand voor een te volle dia blijft daarom op het scherm.
- **De risicotabel op dia 9 vult in de PDF de hele hoogte.** De vijf rijen groeien mee.
- **Elke schrijflijn is een tegel met één lijn, en die tegel herhaalt zich.** Het herhalende kleurverloop vervalt.
  Op het scherm verandert er niets.

## Overwogen alternatieven

- **Alleen het papier op A4, met de dia in 16:9 en witte randen.** Verworpen: dan blijft een vijfde van het vel leeg.
- **Ook op het scherm een dia in de verhouding van A4.** Verworpen: het deck staat op een laptop of op de beamer.
  Die zijn 16:9.
- **In de PDF een grotere letter, om de extra hoogte te vullen.** Verworpen: de regels breken dan anders dan op het
  scherm. Een dia die op het scherm past, kan dan op papier overlopen.

## Gevolgen

- **Alleen een nieuw gedownload deck krijgt A4.** Een deck dat een deelnemer al heeft ingevuld, heeft de oude
  printregels. De PDF daarvan blijft 16:9, tot de AI het stijlblok uit het nieuwe lege deck overneemt.
- **De geprinte vragenkaart vult een heel A4-vel**, met meer schrijflijnen per vak.
- **Getest in Chrome**, met het lege deck en twee ingevulde decks uit de testrun. Elk deck gaf tien pagina's van A4
  liggend, zonder overloop. Edge gebruikt dezelfde motor. Safari en Firefox zijn nog niet getest.
- **De openbare downloadpagina moet het nieuwe bestand krijgen**, na de lekcheck.

## Raakt

- LRD: NFR-10 (tekst).
- ADR-035: deels vervangen.
- `materiaal/casusdeck.html`: de printregels en de schrijflijnen.
- `materiaal/draaiboek-bouwstenen.md`: stap 7 van het voordoen in het deckblok van dag 1.
- De openbare downloadpagina (`businessdatasolutions/aiso-casusdeck`).
