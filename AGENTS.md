# AGENTS.md - Werkafspraken voor AI agents

Dit bestand is de canonieke, operationele instructie voor alle AI agents (GitHub Copilot, Claude Code en andere) en voor mensen.
Project: Business Central met Azure-component.

Lees voor het werk begint:

- [`docs/ai/BasicRules.md`](docs/ai/BasicRules.md)
- [`docs/ai/Architect-Led-AI-Delivery.md`](docs/ai/Architect-Led-AI-Delivery.md)
- De relevante ADR's in `docs/adr/`, indien aanwezig.

## 1. Bronnen van waarheid

Voor architectuurbesluiten geldt deze volgorde:

1. `docs/adr/` - ADR's met status `accepted`; deze zijn bindend.
2. `docs/togaf/` - TOGAF-fasebestanden; onderbouwing en context.
3. `docs/diagrams/` - Mermaid-diagrammen; illustratief en niet bindend.
4. Code en overige documentatie.

Bij een conflict wint altijd de hogere bron. Een diagram of oude tekst gaat nooit boven een geaccepteerde ADR. Deze `AGENTS.md` beschrijft het werkproces; het introduceert geen architectuurbesluiten.

## 2. Rollen en besluitvorming

- **Architect**: een mens die de architectuurdocumentatie onderhoudt en ADR's beoordeelt. Alleen de architect accepteert ADR's.
- **Developer**: een mens die met een coding agent bouwt binnen de geaccepteerde ADR's.
- Agents zijn hulpmiddelen. Mensen nemen en bevestigen beslissingen.

## 3. Regels voor alle agents

1. Lees voor elke wijziging de relevante ADR's in `docs/adr/`, indien aanwezig.
2. Wijk nooit af van een ADR met status `accepted`.
3. Stop als het verzoek botst met een geaccepteerde ADR. Leg het conflict uit en vraag om architectbeoordeling; wijzig geen code of bestaande ADR stilzwijgend.
4. Als werk een architectuurbesluit vereist waarvoor geen passende geaccepteerde ADR bestaat, stop dan met de implementatie en stel een nieuwe ADR met status `proposed` voor. Hervat architectuurafhankelijk bouwwerk pas nadat de architect de ADR heeft geaccepteerd.
5. Zet nooit zelf een ADR op `accepted`. Alleen de menselijke architect mag dat doen.
6. Verzin geen architectuurbeslissingen, componenten of integraties die niet in de documentatie staan. Vraag bij onduidelijkheid.
7. Werk zonder nieuw architectuurbesluit kan doorgaan als het binnen de bestaande geaccepteerde besluiten valt.
8. Houd wijzigingen klein en binnen de gevraagde scope.

## 4. ADR-conventies

- Eén bestand per beslissing: `docs/adr/NNNN-korte-titel.md`.
- Velden: Status (`proposed`/`accepted`/`superseded`), Context, Beslissing, Overwogen opties, Gevolgen.
- Een vervangen ADR blijft staan met status `superseded by NNNN`. Verwijder deze niet.
- Verwijs vanuit het relevante TOGAF-fasebestand naar de ADR.

## 5. Diagrammen en review

- Mermaid-diagrammen staan in `docs/diagrams/`.
- Als een geaccepteerd architectuurbesluit een diagram raakt, werk het diagram bij.
- Diagrammen zijn illustratief; bij afwijking geldt de ADR.
- Controleer bij review of de wijziging overeenkomt met de relevante geaccepteerde ADR's.
