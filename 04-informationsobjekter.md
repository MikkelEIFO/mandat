---
titel: "Informationsobjekter"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domænearkitekt, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: ["03-capabilities.md", "08-maalbillede.md"]
---

# Informationsobjekter

Dette dokument beskriver domænets centrale forretningsobjekter, hvordan de hænger sammen, og hvem der ejer dem. Modellen er konceptuel: den beskriver forretningsbegreber og ikke, hvordan data lagres. Den bruges af processerne ([05](05-processer.md)) og målbilledet ([08](08-maalbillede.md)).

Objekterne og relationerne er pakkens forslag. De tager udgangspunkt i det, kildedokumenterne registrerer om mandater i dag: navn, status, bevillingstype, om mandatet er en del af EIFOs regnskab, gearingsfaktor, bevilling og mandatvolumen *(KIL-05, KIL-08)*, bevillinger pr. bevillingstype med gyldighedsdato *(KIL-12)* og regler for henføring af aftaler ud fra produkter og andre kendetegn i kildesystemerne *(KIL-11)*. Mandatregnskabet bygger på finansposter, der er mærket med en regnskabskode for mandatet *(KIL-08)*. For tabsordninger registreres i dag tabsdækning og kobling til kildesystemernes nøgler, som bruges i nedskrivningerne *(KIL-08, KIL-11)*, og der er behov for overblik over modpart, tabsdækning og nedskrivninger pr. tabsordning *(KIL-05)*. KIL-07 beskriver mandatet som forretningsobjekt: finansielle midler og en bekendtgørelse, der fastsætter, hvordan midlerne kan anvendes. En detaljeret logisk datamodel er bevidst fravalgt på dette niveau.

## Konceptuel informationsmodel

Modellen er delt i tre områder, så hvert diagram kan læses for sig. Oversigten viser, hvordan områderne hænger sammen. De tre diagrammer derefter viser objekterne og relationerne i hvert område. Nogle objekter, fx Mandat og Tabsordning, går igen i flere diagrammer, fordi de binder områderne sammen.

Modellen har tre slags objekter:

- **Domæneobjekter** skabes og ejes af domænet.
- **Referenceobjekter** ejes uden for domænet, men domænet skal kunne bruge dem: Aftale, Produkt og Finanspost.
- **Betingede objekter** indføres kun, hvis behovet bliver bekræftet: Bevillingsallokering og Rammedisposition (ANT-11). Relationerne til dem er markeret med *betinget* i diagrammerne.

```mermaid
flowchart LR
    A["<b>1. Mandater og bevillinger</b><br/>Hvad mandatet er, hvad det må,<br/>og hvilke midler og rammer det har"]
    B["<b>2. Aftaler, tilknytning og tabsordninger</b><br/>Hvilke aftaler der hører under<br/>hvilke mandater og tabsordninger"]
    C["<b>3. Resultater og opfølgning</b><br/>Opgørelser, kontrol, rapporter<br/>og opfølgning på dem"]
    A -->|regler og rammer| B
    B -->|tilknytninger og dispositioner| C
    A -->|definitioner og bevillinger| C
    C -.->|ændringsbehov| A
    classDef o1 fill:#dbe9f6,stroke:#2b6cb0,color:#000;
    classDef o2 fill:#e3f1e3,stroke:#2f855a,color:#000;
    classDef o3 fill:#ece4f6,stroke:#6b46c1,color:#000;
    class A o1;
    class B o2;
    class C o3;
```

### 1. Mandater og bevillinger

Formål: at vise, hvordan et mandat er bygget op. Mandatet har en stabil identitet, mens indhold og regler ligger i versioner. Bevillinger finansierer rammer, og en ramme kan deles af flere mandater. Så længe hver bevilling hører til én ramme, er der ikke brug for Bevillingsallokering.

```mermaid
erDiagram
    Mandat ||--|{ Mandatversion : "har"
    Mandatversion ||--o{ Mandatregel : "indeholder"
    Mandat ||--o{ Bevilling : "tildeles"
    Bevilling ||--o{ Bevillingsallokering : "bidrager via, betinget"
    Mandatramme ||--o{ Bevillingsallokering : "finansieres via, betinget"
    Mandat ||--o{ Mandatrammetilknytning : "har ramme via"
    Mandatramme ||--|{ Mandatrammetilknytning : "deles via"
```

### 2. Aftaler, tilknytning og tabsordninger

Formål: at vise, hvordan en aftale fra forretningssystemerne kobles til domænet. Aftalen er af et bestemt produkt, og mandatreglerne udpeger, hvilke produkter der kan høre under et mandat. Aftalen vurderes og knyttes til et eller flere mandater, kan omfattes af en tabsordning og kan bruge kapacitet på en ramme. En tabsordning stilles enten af et mandat med tabsramme eller af en ekstern tabsordningsgiver som EIF; derfor er relationen "kan stille" valgfri.

```mermaid
erDiagram
    Produkt ||--o{ Aftale : "er produkt for"
    Mandatregel }o--o{ Produkt : "udpeger"
    Aftale ||--o{ Mandatvurdering : "vurderes i"
    Aftale ||--o{ Mandattilknytning : "henføres via"
    Mandat ||--o{ Mandattilknytning : "omfatter"
    Aftale ||--o{ Tabsordningstilknytning : "dækkes via"
    Tabsordning ||--o{ Tabsordningstilknytning : "omfatter"
    Mandat |o--o{ Tabsordning : "kan stille"
    Aftale |o--o{ Rammedisposition : "kan udløse, betinget"
    Mandatramme ||--o{ Rammedisposition : "disponeres via, betinget"
```

### 3. Resultater og opfølgning

Formål: at vise, hvad domænet leverer, og hvordan det kan efterprøves. Mandatregnskabet bygger på finansposter fra økonomisystemet. Opgørelser, mandatregnskab og tabsdækningsopgørelser samles i rapporteringsleverancer, der opfylder rapporteringskrav. Kontroller efterprøver resultaterne, og afvigelser og spørgsmål fra rapporteringen følges op i opfølgningssager.

```mermaid
erDiagram
    Mandat ||--o{ Mandatopgørelse : "opgøres i"
    Mandat ||--o{ Mandatregnskab : "har"
    Finanspost }o--o{ Mandatregnskab : "indgår i"
    Tabsordning ||--o{ Tabsdækningsopgørelse : "opgøres i"
    Rapporteringsleverance }o--o{ Mandatopgørelse : "indeholder"
    Rapporteringsleverance }o--o{ Mandatregnskab : "indeholder"
    Rapporteringsleverance }o--o{ Tabsdækningsopgørelse : "indeholder"
    Rapporteringsleverance }o--|{ Rapporteringskrav : "opfylder"
    Kontrolresultat }o--o{ Rapporteringsleverance : "efterprøver"
    Opfølgningssag }o--o{ Rapporteringsleverance : "udspringer af"
    Opfølgningssag }o--o{ Kontrolresultat : "udspringer af"
```

*Kontroller kan også vedrøre de øvrige objekter, fx en mandatversion, en tilknytning eller en disposition. Det fremgår af tabellen over informationsobjekter og capabilities nedenfor og af sporbarhedsdiagrammet sidst i dokumentet.*

## Objektoversigt

> **Antagelse (ANT-09):** Informationsejerne er angivet som forretningsroller. Hvem der udfylder rollerne, er ikke besluttet (SPM-01 til SPM-04). Den autoritative kilde er den logiske komponent i målbilledet ([08](08-maalbillede.md)).

*Referenceobjekter er markeret med "uden for domænet" i kolonnen Skabes af. Betingede objekter er markeret med "(betinget)" efter navnet.*

| ID | Objekt | Forretningsmæssig definition | Informationsejer (rolle) | Autoritativ kilde (målbillede) | Skabes af | Bruges af |
|---|---|---|---|---|---|---|
| INF-01 | Mandat | Stabil identitet for en politisk eller juridisk fastsat ordning med formål og ansvarlig funktion | Mandatejer | SYS-20 Mandatkatalog | MR-1 | Alle |
| INF-02 | Mandatversion | En bestemt, tidsafgrænset udgave af mandatets definition, vilkår og status | Mandatejer | SYS-20 Mandatkatalog | MR-1 | Alle |
| INF-03 | Bevilling | Politisk eller økonomisk tildeling af midler til et mandat, med bevillingstype | Bevillingsansvarlig | SYS-20 Mandatkatalog | MR-1 | MR-3 til MR-6 |
| INF-04 | Mandatregel | Forretningsregel for mandatets anvendelse, betingelser, beregning eller begrænsninger | Mandatejer | SYS-21 Mandatmotor (regelkomponenten) | MR-1 | MR-2 til MR-5 |
| INF-05 | Mandatramme | Den økonomiske kapacitet, forretningen må disponere inden for, med tilhørende begrænsninger | Bevillingsansvarlig | SYS-20 Mandatkatalog | MR-1 | Alle |
| INF-06 | Mandatrammetilknytning | Relationen mellem et mandat og en ramme, så en ramme kan være egen eller fælles | Bevillingsansvarlig | SYS-20 Mandatkatalog | MR-1 | MR-3 til MR-5 |
| INF-07 | Bevillingsallokering (betinget) | Hvordan en bevilling bidrager til en eller flere rammer. Kun nødvendig, hvis bevillinger skal fordeles på flere rammer | Bevillingsansvarlig | SYS-20 Mandatkatalog | MR-1 | MR-3 til MR-5 |
| INF-08 | Aftale | Lån, garanti, kaution eller investering, som kan henføres til mandater | Forretningsområdet (uden for domænet) | Forretningssystemerne SYS-05 til SYS-07 | Uden for domænet | MR-2 til MR-5 |
| INF-09 | Mandatvurdering | Dokumenteret vurdering af en aftales berettigelse og valg af mandat | Tilknytningsansvarlig | SYS-21 Mandatmotor | MR-2 | MR-5 |
| INF-10 | Mandattilknytning | Relationen mellem en aftale og et mandat, med fordeling, status og beslutningsgrundlag | Tilknytningsansvarlig | SYS-26 Tilknytningskatalog | MR-2 | MR-3 til MR-5 |
| INF-11 | Rammedisposition (betinget) | En reservation, disponering, justering eller frigivelse af kapacitet på en ramme. Kun nødvendig for mandater, der kræver styring af rammer undervejs (SPM-06) | Rammeansvarlig | SYS-22 Rammemotor | MR-3 | MR-2, MR-4, MR-5 |
| INF-12 | Mandatopgørelse | Beregnet aktivitet, mandatvolumen eller rammeudnyttelse for et mandat og en periode | Rapporteringsansvarlig | SYS-23 Mandatdatahub | MR-4 | MR-3, MR-5, MR-6 |
| INF-13 | Mandatregnskab | Resultatopgørelse, balance og nøgletal fordelt på mandat og periode | Rapporteringsansvarlig i samarbejde med Økonomi | SYS-23 Mandatdatahub | MR-4 | MR-5, MR-6 |
| INF-14 | Kontrolresultat | Dokumentation af en gennemført kontrol: grundlag, regelversion, resultat og afvigelser | Kontrolansvarlig | SYS-24 Kontrol- og revisionsfunktion | MR-5 | Alle |
| INF-15 | Rapporteringskrav | Krav til indhold, frekvens, modtager, formål og dokumentation, med kilde og gyldighed | Rapporteringsansvarlig | SYS-25 Rapportering og opfølgning | MR-6 | MR-4, MR-5 |
| INF-16 | Rapporteringsleverance | En godkendt rapport i en bestemt version med modtagere og dokumentation | Rapporteringsansvarlig | SYS-25 Rapportering og opfølgning | MR-4 (rapportproduktion) | MR-5, MR-6 |
| INF-17 | Opfølgningssag | Et samlet forløb fra udløsende hændelse til beslutning, handlinger, ansvar og afslutning | Opfølgningsansvarlig | SYS-25 Rapportering og opfølgning | MR-6 | Alle |
| INF-18 | Tabsordning | En ordning, hvor et mandat med tabsramme eller en ekstern tabsordningsgiver dækker en del af tabet på aftaler, med tabsdækning, betingelser og gyldighedsperiode | Tabsordningsansvarlig | SYS-20 Mandatkatalog | MR-1 | MR-2, MR-4 til MR-6 |
| INF-19 | Tabsordningstilknytning | Relationen mellem en aftale og en tabsordning, med beslutningsgrundlag, status og tidspunkt for registrering | Tilknytningsansvarlig | SYS-26 Tilknytningskatalog | MR-2 | MR-4 til MR-6 |
| INF-20 | Tabsdækningsopgørelse | Opgjort tabsdækning, genberegnet tabsdækning, nedskrivninger og korrigeret nedskrivningsprocent for en tabsordning og en periode | Rapporteringsansvarlig i samarbejde med Økonomi | SYS-23 Mandatdatahub | MR-4 | MR-5, MR-6 |
| INF-21 | Produkt | Et af EIFOs produkter, som aftaler oprettes på, med produktgruppe og kildesystemets produktkode. Bruges til at afgøre, hvilke mandater en aftale kan høre under *(KIL-05, KIL-11)* | Forretningsområdet (uden for domænet) | Forretningssystemerne SYS-05 til SYS-09 | Uden for domænet | MR-1, MR-2, MR-4 |
| INF-22 | Finanspost | En bogført post med regnskabskode, der angiver mandatet. Grundlaget for mandatregnskabet *(KIL-08)* | Økonomi (uden for domænet) | SYS-08 MEGA | Uden for domænet | MR-4, MR-5 |
En bevillingstype (fx kapitalindskud, tabsramme, låneramme, tilskud) behandles som en klassifikation af bevillinger og rammer, ikke som et selvstændigt objekt (ANT-06, se [12](12-begrebsliste.md)).

## Informationsobjekter og capabilities

**S** = skaber, **O** = opdaterer, **B** = bruger.

| Objekt | MR-1 | MR-2 | MR-3 | MR-4 | MR-5 | MR-6 |
|---|---|---|---|---|---|---|
| INF-01 Mandat | S/O | B | B | B | B | B |
| INF-02 Mandatversion | S/O | B | B | B | B | B |
| INF-03 Bevilling | S/O | | B | B | B | B |
| INF-04 Mandatregel | S/O | B | B | B | B | |
| INF-05 Mandatramme | S/O | B | B | B | B | B |
| INF-06 Mandatrammetilknytning | S/O | | B | B | B | |
| INF-07 Bevillingsallokering (betinget) | S/O | | B | B | B | |
| INF-08 Aftale | | B | B | B | B | |
| INF-09 Mandatvurdering | | S/O | | | B | |
| INF-10 Mandattilknytning | | S/O | B | B | B | |
| INF-11 Rammedisposition (betinget) | | B | S/O | B | B | |
| INF-12 Mandatopgørelse | | | B | S/O | B | B |
| INF-13 Mandatregnskab | | | | S/O | B | B |
| INF-14 Kontrolresultat | B | B | B | B | S/O | B |
| INF-15 Rapporteringskrav | | | | B | B | S/O |
| INF-16 Rapporteringsleverance | | | | S | B | O/B |
| INF-17 Opfølgningssag | B | B | B | B | B | S/O |
| INF-18 Tabsordning | S/O | B | | B | B | B |
| INF-19 Tabsordningstilknytning | | S/O | | B | B | B |
| INF-20 Tabsdækningsopgørelse | | | | S/O | B | B |
| INF-21 Produkt | B | B | | B | | |
| INF-22 Finanspost | | | | B | B | |

## Besluttede informationsprincipper

| Princip | Indhold | Kilde |
|---|---|---|
| Mandat og version adskilles | Mandatet har en stabil identitet, mens definitioner og vilkår ændres gennem nye versioner | Arkitekturvalg; KIL-12 viser bevillinger, der ændres over tid |
| Gyldighedstid og registreringstid | Hvor det er relevant, skal objekterne kunne vise både, hvornår en oplysning gælder, og hvornår den blev registreret | Arkitekturvalg; KIL-11 og KIL-12 registrerer gyldighed |
| Flere bevillingstyper pr. mandat | Hver bevillingstype kan have egen ramme, egne regler og egen historik | KIL-03 og KIL-12, fx tabsramme og låneramme på samme mandat |
| Fælles rammer | En ramme kan deles af flere mandater. Separate rammer prioriteres i første omgang (ANT-05) | Arkitekturvalg |
| Flere mandater pr. aftale | En aftale kan fordeles på flere mandater med eksplicit beløb eller andel | Arkitekturvalg |
| Ingen dobbelttælling | Fordelte beløb og fælles rammer må kun tælle én gang | Arkitekturvalg |
| Ingen dobbeltdisponering | En fælles ramme har én samlet kapacitet | Arkitekturvalg |
| Uafklaret er ikke afvist | En aftale kan stå uden endelig tilknytning med status som fx *ikke vurderet*, *afventer beslutning* eller *kræver revurdering* | Arkitekturvalg; KIL-03 nævner sager, hvis registrering udestår |
| Opgørelse er ikke disposition | En beregnet rammestatus er ikke en reservation | Arkitekturvalg; KIL-03 skelner mellem reservation og trukket likviditet |
| Tabsordning er ikke mandat | En tabsordning har egen identitet, også når den stilles af et mandat, fordi den kan have egen modpart, dækning og gyldighed | KIL-08 og KIL-10: tabsordninger fra både politiske mandater og EIF |
| Referenceobjekter ejes, hvor de opstår | Aftaler, produkter og finansposter forvaltes i forretnings- og økonomisystemerne. Domænet bruger dem og kopierer dem ikke som egne | Arkitekturvalg (PRI-02) |
| Betingede objekter indføres efter behov | Bevillingsallokering og Rammedisposition indføres først, når behovet er bekræftet | Arkitekturvalg (PRI-09, ANT-11) |
| Regler ligger i regelkomponenten | Mandatregler forvaltes og versioneres i regelkomponenten (SYS-21), men hører til en mandatversion i Mandatkataloget. Reglerne og mandatversionen godkendes og træder i kraft sammen | Arkitekturvalg (PRI-03, PRI-04); review 2026-12-16 |
| Historik overskrives ikke | Korrektioner laves som nye registreringer, så tidligere beslutninger og rapporter kan genskabes | Arkitekturvalg (PRI-05) |

## Sporbarhed gennem informationskæden

```mermaid
flowchart LR
    I1["Mandatversion<br/>INF-02"] --> I2["Bevilling og ramme<br/>INF-03, INF-05"]
    I2 --> I3["Mandattilknytning<br/>INF-10"]
    I9["Produkt<br/>INF-21"] --> I3
    I8["Aftale<br/>INF-08"] --> I3
    I3 --> I5["Mandatopgørelse<br/>INF-12"]
    I3 -.->|betinget| I4["Rammedisposition<br/>INF-11"]
    I4 -.-> I5
    I10["Finanspost<br/>INF-22"] --> I11["Mandatregnskab<br/>INF-13"]
    I5 --> I6["Rapporteringsleverance<br/>INF-16"]
    I11 --> I6
    I7["Kontrolresultat<br/>INF-14"] -.-> I3
    I7 -.-> I5
    I7 -.-> I11
    classDef ref fill:#f1f1f1,stroke:#888,stroke-dasharray:4 3,color:#000;
    classDef bet fill:#fff,stroke:#b90,stroke-dasharray:4 3,color:#000;
    class I8,I9,I10 ref;
    class I4 bet;
```

*Det skal være muligt at følge en rapporteret værdi tilbage til de definitioner, tilknytninger og dispositioner, den bygger på, og til de kontroller, der er gennemført. Grå bokse er referenceobjekter. Rammedisposition er betinget og indgår kun, hvis den indføres.*
