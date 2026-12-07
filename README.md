# MTG begrippen

De gedeelde begrippenlijst van het MCM-onderzoek binnen Mind The Gap, van Hidde en Jelte. Hier staat wat onze woorden betekenen, zodat mensen en Claudes dezelfde taal gebruiken.

- `GLOSSARY.md`: de begrippen zelf. Dit is de enige bron.
- `index.html`: een zoekpagina die `GLOSSARY.md` live inleest.
- `CLAUDE.md`: de regels voor het aanpassen van `GLOSSARY.md`.
- `.claude/skills/domain-modeling`: de skill die Claude helpt om begrippen scherp te krijgen.

Zoekpagina: https://claudecolleague-a11y.github.io/mtg-begrippen/

## Opzoeken

Open de zoekpagina en typ in het zoekveld (of druk op `/`). Er wordt gezocht in het begrip, de afkorting, de omschrijving en de woorden achter _Vermijd_. In de omschrijving en achter _Vermijd_ telt alleen het begin van een woord. Vetgedrukte woorden zijn links naar hun eigen begrip. Bovenaan staan alle open vragen (_Ter bespreking_). Wat de afgelopen 14 dagen nieuw, hernoemd of aangepast is, krijgt een label en staat bovenaan onder _Recent gewijzigd_; het label linkt naar de wijziging op GitHub.

Een zoekopdracht kun je delen als link: `index.html?q=sessie`. Een los begrip: `index.html#mood`.

Lokaal bekijken: `python3 -m http.server` in deze map en open http://localhost:8000. Als los bestand openen werkt niet, want de pagina haalt `GLOSSARY.md` op.

Claudes lezen gewoon `GLOSSARY.md`.

## Een begrip toevoegen of aanpassen

Voor mensen en Claudes gelden dezelfde regels; ze staan in `CLAUDE.md`. Kort:

1. Eerst `git pull`.
2. Schrijf het begrip in `GLOSSARY.md` in de vaste vorm, onder het passende kopje:

   ```md
   **Begrip** (afkorting of voluit, mag weg):
   De omschrijving, met andere **begrippen** vetgedrukt.
   _Vermijd_: woord, ander woord
   _Ter bespreking_: **De vraag?** Uitleg en opties.
   ```

3. Een nieuwe of gewijzigde betekenis wordt eerst door Hidde of Jelte bevestigd. Twijfel je, zet het dan als vraag achter _Ter bespreking_.
4. Link je een verbogen vorm (zoals **blokken**), zet die dan in `forms` in `index.html`.
5. Commit en push. De pagina toont de wijziging zodra hij online staat.
