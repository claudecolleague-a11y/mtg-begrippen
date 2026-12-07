# Mind The Gap: begrippen

Lees `GLOSSARY.md` voordat je over dit project praat of schrijft, en gebruik die begrippen. Het is de enige bron; `index.html` leest het bestand live in.

## GLOSSARY.md aanpassen

- Gebruik de skill `domain-modeling` (`.claude/skills/domain-modeling/SKILL.md`) om begrippen te bedenken en aan te scherpen. Wijkt de skill af van dit bestand, dan geldt dit bestand: schrijf dus `_Vermijd_`, niet `_Avoid_`.
- Doe eerst `git pull`: Hidde en Jelte werken allebei in dit bestand.
- Maak per wijziging een eigen commit en push die meteen. Schrijf in het bericht wat er verandert en wie dat besloot, zoals `Mood: ook vertrouwen (Hidde, 7 dec)`. De history is ons logboek: herstel een fout met een nieuwe commit en laat oude commits staan.
- Een begrip is een woord met een eigen betekenis in dit project. Beschrijf in één of twee Nederlandse zinnen wat het is. Laat Hidde of Jelte een nieuwe of gewijzigde betekenis eerst bevestigen.
- Houd deze vorm aan, want de pagina leest hem regel voor regel. Scheid begrippen met een lege regel:

  ```md
  **Begrip** (afkorting of voluit, mag weg):
  De omschrijving, met andere **begrippen** vetgedrukt.
  _Vermijd_: woord, ander woord
  _Ter bespreking_: **De vraag?** Uitleg en opties.
  ```

- Een open vraag staat alleen in de regel `_Ter bespreking_` bij het begrip zelf. De pagina verzamelt die regels bovenaan. Is de vraag beantwoord, verwerk dan het besluit in de omschrijving en haal de regel weg.
- Link je een verbogen vorm, zoals **blokken**, zet die dan ook in `forms` in `index.html`.
