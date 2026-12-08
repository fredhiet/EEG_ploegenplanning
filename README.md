# EEG Werfplanning – ploegenplanning

Interactieve werfplanning (Gantt-principe) in EEG-huisstijl: één zelfstandig HTML-bestand, `werfplanning.html`. Open het in Chrome of Edge.

## Wat zit erin (basisontwerp)
- Ploegen per techniek: **VEN**, **ELEK**, **CVSAN** (standaard 10 per techniek; ploegen toevoegen/verwijderen; optionele naam per ploeg; technieken inklapbaar).
- Tijdlijn van *start werf* tot *einde werf*, zoom **dag / week / maand**, weeknummers, lijn "vandaag".
- Taken per ploeg (meerdere per ploeg mogelijk): naam, start, einde, status (gepland / bezig / klaar), notitie.
- Mijlpalen, afhankelijkheden (voorgangers, met waarschuwing bij conflict).
- Weekends en verlofperiodes uitgegrijsd; Belgische feestdagen met één klik toe te voegen.
- Slepen: balk verplaatsen (ook naar een andere ploeg), rand slepen = duur wijzigen, slepen in lege rij = nieuwe taak, dubbelklik = nieuwe taak.
- Ongedaan maken (Ctrl+Z).
- Afdrukken / PDF op **A3 liggend**, volledige werf op één pagina.

## Bewaren
- Automatisch in de browser (per bestand).
- **Opslaan** → `.json`-bestand, bv. op de netwerkschijf (Chrome/Edge schrijven daarna rechtstreeks terug naar hetzelfde bestand).
- **Als HTML** → kopie van de pagina mét de planning erin, om te delen.
- **Openen** → `.json` of zo'n HTML-kopie terug inladen.

## Nog aan te vullen
- EEG-logo (plaatshouder linksboven).
- Lettertype (nu neutraal schreefloos: Segoe UI / Arial).
