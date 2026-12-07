# Mind The Gap: MCM-onderzoek

Onderzoek binnen **Mind The Gap** naar de beste manier om een LLM een karakter te laten spelen in een oefengesprek. Dit bestand legt vast wat onze begrippen betekenen. Gebruik altijd het vetgedrukte woord, niet de woorden achter _Vermijd_. Wat nog niet vaststaat, staat bij het begrip achter _Ter bespreking_.

## Onderzoek

**Mind The Gap** (MTG):
De naam van het project waar dit onderzoek bij hoort.

**MCM** (modulair contextmodel):
Een manier om **blokken** aan te dragen aan een LLM. Elk MCM valt onder één **richting**. In sessieverslag 1 heet dit ook "systeem"; we kiezen voor MCM.
_Vermijd_: systeem, model (dat is het LLM zelf)

**Blok**:
Een tekstdeel (prompt) dat in de context van het LLM komt. Een **MCM** bepaalt hoe de blokken worden aangedragen.
_Vermijd_: module, component
_Ter bespreking_: **Welke labels geven we een blok?** Voorstel uit de MCM Builder (7 dec), uit de blokkentabel van v0 en V2, van statisch tot variabel: statisch (gelijk voor elk **karakter** en **scenario**, zoals **core rules**); variabel maar standaard (verandert elke beurt maar zit in elk **MCM**, zoals de chatgeschiedenis en het nieuwste bericht); statisch per karakter (vast tijdens het gesprek, anders per karakter); statisch per karakter of variabel (de **auteur** kiest per karakter of het vast is of **ontgrendeld** wordt); variabel (verandert tijdens het gesprek, zoals per **mood**).

**Richting**:
Een van de vier manieren om een **MCM** te bouwen: **single context**, **stepped**, **multi-agent** of **multi-agent stepped**.
_Vermijd_: variant, architectuur

**V0**:
De originele game. Hieruit nemen we de **mood** over.
_Vermijd_: MVP, eerste versie

**MVP-voorkant**:
De vaste voorkant met acht features die elk **MCM** krijgt tijdens het testen. Het is niet de MVP van het hele product.
_Vermijd_: MVP (zonder toevoeging), plug-in

**Baselinegesprek**:
Een testgesprek waarin een trainingsacteur, en dus geen LLM, zowel het **karakter** Mark als de **coach** speelt. Hiermee vergelijken we de gesprekken van een **MCM**.
_Vermijd_: baseline voor **single context** (dat is een richting die altijd meedraait)

**MCM-sessie**:
Een werkoverleg van Hidde en Jelte over dit onderzoek, vastgelegd in een sessieverslag.
_Vermijd_: sessie (zonder toevoeging)

## De vier richtingen

**Single context**:
De **richting** waarbij alle **blokken** samen in één LLM-aanroep gaan. Dit is de eenvoudigste richting.

**Stepped**:
De **richting** waarbij de context is verdeeld over losse LLM-turns, die na elkaar lopen.
_Vermijd_: steps, reasoning steps

**Multi-agent**:
De **richting** waarbij losse taken naar subagents gaan, zonder vaste volgorde.

**Multi-agent stepped**:
De **richting** die **stepped** combineert met subagents. De subagents werken parallel aan taken waar de stappen niet op hoeven te wachten.
_Vermijd_: multi-agent steps

## Mensen en rollen

**Speler**:
De persoon die oefent door te chatten met het **karakter** en de **coach**.
_Vermijd_: gebruiker, user

**Auteur**:
De persoon die een **scenario** invult.
_Vermijd_: gebruiker, schrijver

**Karakter**:
De gesprekspartner die het LLM speelt, zoals Mark. Elk **scenario** heeft precies één karakter.
_Vermijd_: bot, personage, **persona** (dat is de beschrijving)

**Coach**:
De tweede chatpartner, die de **speler** helpt om het eigen gesprek te beoordelen. De coach keurt een gesprek nooit goed of af.
_Vermijd_: validator, judge

## Het gesprek

**Scenario**:
De situatie die de **speler** oefent, met één **karakter** en een **doel**. Een scenario wordt in een **MCM** geplugd; een MCM is nooit voor één scenario gebouwd.
_Vermijd_: casus, verhaal
_Ter bespreking_: **Nieuw begrip scenariostappen?** Voorstel uit de MCM Builder (7 dec): de stappen binnen een scenario met hun voorwaarden, zoals de flowchart van v0. Vermijden: verhaalstappen, omdat "verhaal" al bij scenario vermeden wordt.
_Ter bespreking_: **Nieuw begrip stapcheck?** Voorstel uit de MCM Builder (7 dec): de LLM-aanroep die beoordeelt of een stap in het scenario gehaald is (in v0 de "judge"). Het is geen **coach**. Vermijden: judge.

**Spelsessie**:
Eén afgeschermd spel van één **speler**, met alles wat daarin is gebeurd en **ontgrendeld**.
_Vermijd_: sessie (zonder toevoeging), sandbox

**Onboarding**:
De vijf schermstappen die de **speler** ziet voordat het gesprek begint.
_Vermijd_: onboarding voor het invullen door de **auteur**

**Mood**:
De stemming van het **karakter**, zichtbaar als groen, oranje of rood.
_Vermijd_: emotie, humeur
_Ter bespreking_: **Zijn mood en vertrouwen hetzelfde?** **Mood** is een kleur. Vertrouwen is in sessieverslag 1 een cijfer, zoals "boven 6". Hidde denkt dat het hetzelfde is, maar dat is nog niet zeker.

**Doel**:
Wat de **speler** in het gesprek wil bereiken, zoals een afspraak maken met Mark. Het is duidelijk wel of niet gehaald.
_Vermijd_: **behoefte** (dat is wat het karakter nodig heeft)

**Hard bewijs**:
Het antwoord op de vraag of het **doel** is gehaald.

**Zacht bewijs**:
De stand van de **mood** aan het eind van het gesprek.

**Ontgrendelen**:
Informatie pas aan het LLM geven als aan een voorwaarde is voldaan. Dat kan lineair, losstaand of als combinatie.
_Vermijd_: unlocken, triggeren
_Ter bespreking_: **Is mood het enige variabele blok?** Bij **ontgrendelen** verandert er ook tekst in de context. Optie A: nu nog niet ontgrendelen, dan blijft **mood** het enige variabele **blok**. Optie B: wel ontgrendelen, dan is mood niet meer het enige. Input uit de MCM Builder (7 dec): de blokkentabel van v0 en V2 kiest in feite optie B. Vijf blokken kunnen per karakter vast of ontgrendeld zijn (delen van de **persona**, zoals familie en achtergrond, en hoe het karakter de speler en het probleem ziet), en vijf andere zijn variabel. Voorstel: optie B.
_Ter bespreking_: **Hoe heet het omgekeerde van ontgrendelen?** Informatie later weer uit de context halen. Voorstel uit de MCM Builder (7 dec): "vergrendelen". Kanttekening: wat al in de chat staat, blijft bekend, dus vergrendelen werkt alleen vooruit.

## Voorgestelde inhoud

Hier staat wat deze woorden betekenen. Of we ze ook als **blok** gebruiken, is nog niet besloten.

**Core rules**:
De regels die liefst voor elk **scenario** hetzelfde zijn.

**Persona**:
De beschrijving van het **karakter**: naam, leeftijd, domeinen en manier van praten.
_Vermijd_: **karakter** (dat is de gesprekspartner zelf)

**Behoefte**:
Wat het **karakter** nodig heeft, met een duidelijke voorwaarde voor wanneer dat bereikt is.
_Vermijd_: need, **doel** (dat is van de speler)

**Secret**:
Een verborgen feit over het **karakter**, met een voorwaarde om het te **ontgrendelen**.

**Domain**:
Een soort problematiek, zoals schulden of verslaving, die de **auteur** kan kiezen, combineren en verfijnen.
_Vermijd_: sociaal domein (dat is het werkveld)

**World facts**:
Feiten over hoe dingen in de wereld werken, zoals wat een jobcoach doet.

**Opening**:
Een mogelijk begin van het gesprek met een **karakter**. Dat kan een eerste zin zijn, maar ook nieuwe informatie.

**Soft detail**:
Een opvallend detail dat tijdens het gesprek ontstaat en dat het **karakter** moet onthouden.
