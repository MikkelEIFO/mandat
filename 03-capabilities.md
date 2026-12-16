---
titel: "Capabilities"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domænearkitekt, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: ["02-domaenebeskrivelse.md"]
---

# Capabilities

Dette dokument beskriver, **hvad** EIFO skal kunne inden for Mandatrapportering, uafhængigt af organisation, proces og system. Capability-modellen er fundamentet for informationsobjekter ([04](04-informationsobjekter.md)), processer ([05](05-processer.md)), nuværende situation ([06](06-nuvaerende-situation.md)) og målbillede ([08](08-maalbillede.md)).

Modellen har tre niveauer: roden (niveau 0), seks capabilities på niveau 1 og 54 capabilities på niveau 2. Modellen er pakkens forslag. Den bygger videre på de tre capabilities i KIL-07, som vist i tabellen nedenfor.

> **Antagelse (ANT-07):** Ingen kildedokumenter beskriver capabilities på niveau 2. Niveau 2 er et forslag, der skal godkendes sammen med pakken.

| Capability i KIL-07 | Indhold i KIL-07 | Svarer til |
|---|---|---|
| Mandatdefinering | Opsætning og vedligehold af det enkelte mandat | MR-1 |
| Mandatafklaring | Afklaring af, hvilke aftaler der kan registreres på et mandat, og tilknytning af den enkelte aftale | MR-2 |
| Mandatrapportering | Ledelses- og compliancerapportering på mandater | MR-4, MR-6 |
| *Ikke selvstændig i KIL-07* | Rammer og kontrol | MR-3, MR-5 |

*Rammer og kontrol er gjort til selvstændige capabilities, fordi KIL-03 viser behov for at følge rammer undervejs, og KIL-06 peger på manglende kontrol som en væsentlig svaghed.*

**Tabsordninger** indgår i domænet (SPM-11). De har ikke fået deres egen capability på niveau 1, fordi de følger samme livscyklus som mandaterne: forvaltning, tilknytning af aftaler, opgørelse, kontrol og formidling. De er i stedet tilføjet som fem capabilities på niveau 2: MR-1.10, MR-2.7, MR-4.10, MR-5.10 og MR-6.9 *(KIL-05, KIL-08, KIL-10)*.

## Capability-kort

Kortet vises i to trin, så det kan læses: først de seks capabilities på niveau 1, derefter et kort pr. capability med dens capabilities på niveau 2. Farverne går igen i begge trin.

```mermaid
flowchart TB
    MR0(["MR-0 Mandatrapportering"])
    MR1["<b>MR-1</b><br/>Mandatforvaltning<br/><i>10 capabilities</i>"]
    MR2["<b>MR-2</b><br/>Mandattilknytning<br/><i>7 capabilities</i>"]
    MR3["<b>MR-3</b><br/>Mandat- og rammeovervågning<br/><i>8 capabilities</i>"]
    MR4["<b>MR-4</b><br/>Mandatopgørelse og -rapportering<br/><i>10 capabilities</i>"]
    MR5["<b>MR-5</b><br/>Mandatkontrol og kvalitetssikring<br/><i>10 capabilities</i>"]
    MR6["<b>MR-6</b><br/>Mandatformidling og opfølgning<br/><i>9 capabilities</i>"]
    MR0 --- MR1
    MR0 --- MR2
    MR0 --- MR3
    MR1 ~~~ MR4
    MR2 ~~~ MR5
    MR3 ~~~ MR6
    classDef c1 fill:#dbe9f6,stroke:#2b6cb0,color:#000;
    class MR1 c1;
    classDef c2 fill:#e3f1e3,stroke:#2f855a,color:#000;
    class MR2 c2;
    classDef c3 fill:#fdf1d8,stroke:#b7791f,color:#000;
    class MR3 c3;
    classDef c4 fill:#ece4f6,stroke:#6b46c1,color:#000;
    class MR4 c4;
    classDef c5 fill:#fbe3e3,stroke:#c53030,color:#000;
    class MR5 c5;
    classDef c6 fill:#e0f2f4,stroke:#2c7a7b,color:#000;
    class MR6 c6;
```

*Niveau 0 og 1. Alle seks capabilities hører under MR-0. Tallet i hver boks er antallet af capabilities på niveau 2, som vises i et kort under hver capability nedenfor.*

## Niveau 1: oversigt og modenhed

Modenhed vurderes på en kvalitativ skala fra 1 (ikke eller meget svagt understøttet) til 5 (fuldt understøttet, målt og løbende forbedret).

> **Antagelse (ANT-02):** Nuværende modenhed er en arkitekturfaglig vurdering ud fra systemunderstøttelsen i [06](06-nuvaerende-situation.md), hvor "Mangler" svarer til 1 og "Delvis" til 2 *(grundlag: KIL-01, KIL-03, KIL-06, KIL-08)*. Ønsket modenhed er sat ud fra målbilledet. Tallene skal valideres (FS-01).

| ID | Capability | Formål | Betydning | Nu | Mål 2029 | Begrundelse |
|---|---|---|---|---|---|---|
| MR-1 | Mandatforvaltning | Forvalte mandatdefinitioner, bevillinger, vilkår, versioner, livscyklus og tabsordninger | Kritisk | 2 | 4 | Stamdata findes, men ikke godkendelse, ikrafttrædelse og versionering |
| MR-2 | Mandattilknytning | Vurdere berettigelse og knytte aftaler til et eller flere mandater | Kritisk | 2 | 4 | Regelbaseret mapping findes, men ikke operationel beslutning og historik |
| MR-3 | Mandat- og rammeovervågning | Opgøre, validere, reservere, disponere og frigive økonomisk kapacitet | Høj | 1 | 3–4 | Kun periodisk opfølgning; målniveau afhænger af behovsafklaring (SPM-06) |
| MR-4 | Mandatopgørelse og -rapportering | Beregne og rapportere aktivitet, mandatvolumen, rammeudnyttelse og mandatregnskab | Kritisk | 2 | 4 | Rapportering fungerer, men historik, reproducerbarhed og mandatregnskab mangler |
| MR-5 | Mandatkontrol og kvalitetssikring | Planlægge, gennemføre og dokumentere operationelle og uafhængige kontroller | Kritisk | 1 | 4 | Kontroller er manuelle og svagt dokumenteret |
| MR-6 | Mandatformidling og opfølgning | Styre rapporteringskrav, interessentdialog, beslutninger og opfølgning | Høj | 2 | 3 | Godkendelse og distribution fungerer; kravstyring og opfølgning er fragmenteret |

### Heatmap: gap og risiko

```mermaid
flowchart TB
    MR1["MR-1 Mandatforvaltning<br/>2 til 4"]
    MR2["MR-2 Mandattilknytning<br/>2 til 4"]
    MR3["MR-3 Mandat- og rammeovervågning<br/>1 til 3-4"]
    MR4["MR-4 Mandatopgørelse og -rapportering<br/>2 til 4"]
    MR5["MR-5 Mandatkontrol og kvalitetssikring<br/>1 til 4"]
    MR6["MR-6 Mandatformidling og opfølgning<br/>2 til 3"]
    MR1 ~~~ MR4
    MR2 ~~~ MR5
    MR3 ~~~ MR6
    classDef hoej fill:#f8d7da,stroke:#a33,color:#000;
    classDef afklar fill:#ffe5b4,stroke:#c70,color:#000;
    classDef mellem fill:#fff3cd,stroke:#b90,color:#000;
    class MR1,MR2,MR4,MR5 hoej;
    class MR3 afklar;
    class MR6 mellem;
```

*Rød: høj risiko, prioritet P1. Orange: høj risiko, P1 for afklaring af behov. Gul: mellem risiko, P2. Risiko og prioritet er en arkitekturvurdering ud fra udfordringerne i [06](06-nuvaerende-situation.md). Tallene viser nuværende og ønsket modenhed.*

## MR-1 Mandatforvaltning

Etablere, klassificere, godkende, aktivere, vedligeholde og afslutte mandater samt forvalte deres bevillinger, rammer, vilkår og regler. MR-1 er en egentlig forvaltningscapability, ikke blot et register. KIL-07 peger på behovet for at kunne oprette mandater, før de træder i kraft.

```mermaid
flowchart TB
    C1_1["1.1 Mandatoprettelse"]
    C1_2["1.2 Mandatklassifikation"]
    C1_3["1.3 Mandatvilkår og regelgrundlag"]
    C1_4["1.4 Bevillingsforvaltning"]
    C1_5["1.5 Mandatlivscyklus"]
    C1_6["1.6 Mandathistorik"]
    C1_7["1.7 Mandatgodkendelse"]
    C1_8["1.8 Mandatikrafttrædelse"]
    C1_9["1.9 Mandatændringsanalyse"]
    C1_10["1.10 Tabsordningsforvaltning"]
    C1_1 ~~~ C1_4
    C1_2 ~~~ C1_5
    C1_3 ~~~ C1_6
    C1_4 ~~~ C1_7
    C1_5 ~~~ C1_8
    C1_6 ~~~ C1_9
    C1_7 ~~~ C1_10
    classDef c1 fill:#dbe9f6,stroke:#2b6cb0,color:#000;
    class C1_1,C1_2,C1_3,C1_4,C1_5,C1_6,C1_7,C1_8,C1_9,C1_10 c1;
```

| ID | Capability | Hvad EIFO skal kunne |
|---|---|---|
| MR-1.1 | Mandatoprettelse | Etablere mandater med identitet, formål og grundlæggende oplysninger |
| MR-1.2 | Mandatklassifikation | Klassificere mandater efter bevillingstype, finansiering, formål og regulatoriske forhold |
| MR-1.3 | Mandatvilkår og regelgrundlag | Forvalte juridiske og forretningsmæssige vilkår og reglernes samlede livscyklus |
| MR-1.4 | Bevillingsforvaltning | Forvalte bevillinger, økonomiske rammer, ændringer og bevillingshistorik |
| MR-1.5 | Mandatlivscyklus | Styre mandatets status fra oprettelse over aktiv og lukket for ny aktivitet til afvikling og afslutning |
| MR-1.6 | Mandathistorik | Bevare versioner, gyldighedsperioder og registreringstidspunkter |
| MR-1.7 | Mandatgodkendelse | Understøtte intern godkendelse af nye og ændrede mandatdefinitioner med dokumenteret beslutningsgrundlag |
| MR-1.8 | Mandatikrafttrædelse | Aktivere godkendte mandatdefinitioner kontrolleret og på det rigtige tidspunkt |
| MR-1.9 | Mandatændringsanalyse | Analysere konsekvenser af nye og ændrede mandater for tilknytninger, rammer, opgørelser og kontroller |
| MR-1.10 | Tabsordningsforvaltning | Forvalte tabsordninger med tabsordningsgiver, tabsdækning i beløb og procent, betingelser, gyldighedsperiode og udløb samt de mandater og produkter, de gælder for *(KIL-05, KIL-08, KIL-10)* |

**Afgrænsning:** MR-1 understøtter godkendelse og ikrafttrædelse, men overtager ikke politiske eller juridiske beslutninger. MR-1 forvalter bevillingsgrundlaget, men ikke hjemtagning og likviditet. Mandatets livscyklus er uafhængig af de enkelte aftalers livscyklus. En tabsordning kan stilles af et politisk mandat med tabsramme eller af en ekstern tabsordningsgiver som EIF *(KIL-08, KIL-10)*. Begge forvaltes på samme måde.

## MR-2 Mandattilknytning

Vurdere, beslutte, registrere og vedligeholde tilknytningen mellem aftaler og mandater, herunder fordeling mellem flere mandater. Svarer til Mandatafklaring i KIL-07.

```mermaid
flowchart TB
    C2_1["2.1 Tilknytningsregler"]
    C2_2["2.2 Mandatberettigelse"]
    C2_3["2.3 Mandatbeslutning og undtagelseshåndtering"]
    C2_4["2.4 Aftaletilknytning"]
    C2_5["2.5 Operationel tilknytningsvalidering"]
    C2_6["2.6 Tilknytningshistorik"]
    C2_7["2.7 Tabsordningstilknytning"]
    C2_1 ~~~ C2_4
    C2_2 ~~~ C2_5
    C2_3 ~~~ C2_6
    C2_4 ~~~ C2_7
    classDef c2 fill:#e3f1e3,stroke:#2f855a,color:#000;
    class C2_1,C2_2,C2_3,C2_4,C2_5,C2_6,C2_7 c2;
```

| ID | Capability | Hvad EIFO skal kunne |
|---|---|---|
| MR-2.1 | Tilknytningsregler | Definere og vedligeholde regler for tilknytning af produkter og aftaler til mandater |
| MR-2.2 | Mandatberettigelse | Vurdere, om en aftale opfylder et mandats betingelser |
| MR-2.3 | Mandatbeslutning og undtagelseshåndtering | Understøtte valg, godkendelse og dokumentation af mandat, også når flere mandater er mulige |
| MR-2.4 | Aftaletilknytning | Etablere og vedligeholde relationen mellem aftale og mandat, inklusive fordeling |
| MR-2.5 | Operationel tilknytningsvalidering | Validere tilknytninger som led i processen og håndtere fejl, konflikter og manglende tilknytninger |
| MR-2.6 | Tilknytningshistorik | Bevare historik over beslutninger, regler og tilknytninger |
| MR-2.7 | Tabsordningstilknytning | Vurdere og dokumentere, om en aftale kan og skal omfattes af en tabsordning, når aftalen bevilges, og registrere tilknytningen *(KIL-10)* |

**Afgrænsning:** Berettigelse (må aftalen høre under mandatet?) og tilknytning (hvilket mandat hører den under?) er adskilte evner. Berettigelse er ikke en kreditbeslutning. Beslutningen kan træffes, når aftalen oprettes, senere, eller når et problem opdages. En aftale kan eksistere uden endelig tilknytning. Tilknytning til en tabsordning er en selvstændig beslutning ved siden af tilknytningen til mandatet, men følger samme principper.

## MR-3 Mandat- og rammeovervågning

Opgøre, overvåge og validere mandaters økonomiske rammer og, hvor reglerne kræver det, reservere, disponere og frigive kapacitet.

```mermaid
flowchart TB
    C3_1["3.1 Mandatrammeopgørelse"]
    C3_2["3.2 Mandataktivitetsopfølgning"]
    C3_3["3.3 Mandatvolumenovervågning"]
    C3_4["3.4 Rammeudnyttelse"]
    C3_5["3.5 Rammevalidering"]
    C3_6["3.6 Afvigelsesovervågning"]
    C3_7["3.7 Prognoser og fremskrivning"]
    C3_8["3.8 Mandatdispositionsstyring"]
    C3_1 ~~~ C3_4
    C3_2 ~~~ C3_5
    C3_3 ~~~ C3_6
    C3_4 ~~~ C3_7
    C3_5 ~~~ C3_8
    classDef c3 fill:#fdf1d8,stroke:#b7791f,color:#000;
    class C3_1,C3_2,C3_3,C3_4,C3_5,C3_6,C3_7,C3_8 c3;
```

| ID | Capability | Hvad EIFO skal kunne |
|---|---|---|
| MR-3.1 | Mandatrammeopgørelse | Opgøre gældende økonomiske rammer og disponibel kapacitet til løbende styring |
| MR-3.2 | Mandataktivitetsopfølgning | Følge aftaler, tilsagn og aktivitet over tid |
| MR-3.3 | Mandatvolumenovervågning | Følge realiseret mandatvolumen og udviklingen |
| MR-3.4 | Rammeudnyttelse | Beregne udnyttelsesgrad og resterende ramme løbende |
| MR-3.5 | Rammevalidering | Kontrollere, om en konkret disposition kan rummes inden for de gældende rammer |
| MR-3.6 | Afvigelsesovervågning | Identificere overskridelser, uventede udviklinger og behov for handling |
| MR-3.7 | Prognoser og fremskrivning | Fremskrive aktivitet, mandatvolumen og forventet rammeudnyttelse |
| MR-3.8 | Mandatdispositionsstyring | Reservere, disponere, justere og frigive kapacitet efter mandatets regler |

**Afgrænsning:** En vellykket rammevalidering er ikke en reservation. Validering, reservation og disponering kan ske på forskellige tidspunkter, og mandatets regler bestemmer hvornår. Ikke alle mandater kræver operationel reservation.

## MR-4 Mandatopgørelse og -rapportering

Producere konsistente, periodebestemte og reproducerbare opgørelser af mandaterne, inklusive mandatregnskab *(KIL-01, KIL-05, KIL-08)*.

```mermaid
flowchart TB
    C4_1["4.1 Mandataktivitetsopgørelse"]
    C4_2["4.2 Mandatvolumenopgørelse"]
    C4_3["4.3 Bevillings- og rammeopgørelse"]
    C4_4["4.4 Mandatregnskab"]
    C4_5["4.5 Mandatkonsolidering"]
    C4_6["4.6 Historisk mandatopgørelse"]
    C4_7["4.7 Rapportproduktion"]
    C4_8["4.8 Ad hoc-analyse og rapportering"]
    C4_9["4.9 Mandatdatagrundlag"]
    C4_10["4.10 Tabsdækningsopgørelse"]
    C4_1 ~~~ C4_4
    C4_2 ~~~ C4_5
    C4_3 ~~~ C4_6
    C4_4 ~~~ C4_7
    C4_5 ~~~ C4_8
    C4_6 ~~~ C4_9
    C4_7 ~~~ C4_10
    classDef c4 fill:#ece4f6,stroke:#6b46c1,color:#000;
    class C4_1,C4_2,C4_3,C4_4,C4_5,C4_6,C4_7,C4_8,C4_9,C4_10 c4;
```

| ID | Capability | Hvad EIFO skal kunne |
|---|---|---|
| MR-4.1 | Mandataktivitetsopgørelse | Opgøre nye aftaler, tilsagn og akkumuleret aktivitet pr. mandat og periode |
| MR-4.2 | Mandatvolumenopgørelse | Beregne realiseret mandatvolumen efter bevillingstype og opgørelsesregler |
| MR-4.3 | Bevillings- og rammeopgørelse | Opgøre bevillinger, måltal, udnyttelse og resterende rammer til rapportering |
| MR-4.4 | Mandatregnskab | Udarbejde resultatopgørelse, balance og nøgletal fordelt på mandater |
| MR-4.5 | Mandatkonsolidering | Sammenstille oplysninger på tværs af produkter, aftaler, kilder og mandater |
| MR-4.6 | Historisk mandatopgørelse | Genskabe tidligere perioders opgørelser efter de definitioner, der gjaldt dengang |
| MR-4.7 | Rapportproduktion | Producere standardiserede og behovsbestemte rapporteringsleverancer |
| MR-4.8 | Ad hoc-analyse og rapportering | Understøtte særlige analyser og forespørgsler |
| MR-4.9 | Mandatdatagrundlag | Sikre adgang til, sammenstilling af og dokumenteret brug af data fra relevante kilder |
| MR-4.10 | Tabsdækningsopgørelse | Opgøre tabsdækning, genberegnet tabsdækning, nedskrivninger og korrigeret nedskrivningsprocent pr. tabsordning *(KIL-05, KIL-08)* |

**Afgrænsning:** MR-4 udarbejder mandatregnskab, men Økonomi bevarer ansvaret for bogføring, kontoplan og regnskabsprincipper. På samme måde bruger MR-4.10 nedskrivningerne fra nedskrivningsmodellerne, men ejer ikke selve modellerne. MR-3 håndterer den løbende styring, mens MR-4 laver de periodebestemte opgørelser. Begge bruger samme definitioner.

## MR-5 Mandatkontrol og kvalitetssikring

Sikre, at mandater forvaltes, anvendes og rapporteres korrekt, gennem operationelle kontroller, efterkontroller og uafhængige kontroller.

```mermaid
flowchart TB
    C5_1["5.1 Mandatregelkontrol"]
    C5_2["5.2 Uafhængig tilknytningskontrol"]
    C5_3["5.3 Ramme- og dispositionskontrol"]
    C5_4["5.4 Datakvalitetskontrol"]
    C5_5["5.5 Opgørelses- og afstemningskontrol"]
    C5_6["5.6 Afvigelses- og fejlhåndtering"]
    C5_7["5.7 Sporbarhed og revisionsgrundlag"]
    C5_8["5.8 Kontrolstyring og dokumentation"]
    C5_9["5.9 Uafhængig mandatkontrol"]
    C5_10["5.10 Tabsordningskontrol"]
    C5_1 ~~~ C5_4
    C5_2 ~~~ C5_5
    C5_3 ~~~ C5_6
    C5_4 ~~~ C5_7
    C5_5 ~~~ C5_8
    C5_6 ~~~ C5_9
    C5_7 ~~~ C5_10
    classDef c5 fill:#fbe3e3,stroke:#c53030,color:#000;
    class C5_1,C5_2,C5_3,C5_4,C5_5,C5_6,C5_7,C5_8,C5_9,C5_10 c5;
```

| ID | Capability | Hvad EIFO skal kunne |
|---|---|---|
| MR-5.1 | Mandatregelkontrol | Kontrollere mandatdefinitioner, vilkår og korrekt anvendelse af regler |
| MR-5.2 | Uafhængig tilknytningskontrol | Efterkontrollere og uafhængigt efterprøve tilknytninger og beslutningsgrundlag |
| MR-5.3 | Ramme- og dispositionskontrol | Kontrollere reservationer, disponeringer og overholdelse af rammer |
| MR-5.4 | Datakvalitetskontrol | Kontrollere fuldstændighed, korrekthed, aktualitet og konsistens |
| MR-5.5 | Opgørelses- og afstemningskontrol | Kontrollere beregninger, mandatregnskab og afstemninger |
| MR-5.6 | Afvigelses- og fejlhåndtering | Registrere, undersøge og følge op på afvigelser |
| MR-5.7 | Sporbarhed og revisionsgrundlag | Sikre, at beslutninger, regelversioner, ændringer og kontrolresultater kan efterprøves |
| MR-5.8 | Kontrolstyring og dokumentation | Definere kontrolkrav, ansvar, frekvens og dokumentation |
| MR-5.9 | Uafhængig mandatkontrol | Understøtte uafhængig efterprøvning af beslutninger, dispositioner og rapporterede tal |
| MR-5.10 | Tabsordningskontrol | Efterkontrollere, om aftaler, der kunne være omfattet af en tabsordning, er det, og sikre rettidig efterregistrering *(KIL-10)* |

**Afgrænsning:** MR-5 kontrollerer og dokumenterer. Korrektioner udføres af den ansvarlige capability. MR-5 omfatter mandatrelateret compliancekontrol, men ikke generel juridisk compliance eller risikostyring.

## MR-6 Mandatformidling og opfølgning

Planlægge, godkende, formidle og distribuere mandatrapportering, føre dialog med interessenter og følge op på beslutninger og krav *(KIL-01)*.

```mermaid
flowchart TB
    C6_1["6.1 Rapporteringsplanlægning"]
    C6_2["6.2 Rapportgodkendelse"]
    C6_3["6.3 Mandatformidling"]
    C6_4["6.4 Interessentdialog"]
    C6_5["6.5 Beslutningsopfølgning"]
    C6_6["6.6 Rapporteringskravstyring"]
    C6_7["6.7 Rapportdistribution og tilgængeliggørelse"]
    C6_8["6.8 Rapporteringshistorik og arkivering"]
    C6_9["6.9 Indberetning til tabsordningsgivere"]
    C6_1 ~~~ C6_4
    C6_2 ~~~ C6_5
    C6_3 ~~~ C6_6
    C6_4 ~~~ C6_7
    C6_5 ~~~ C6_8
    C6_6 ~~~ C6_9
    classDef c6 fill:#e0f2f4,stroke:#2c7a7b,color:#000;
    class C6_1,C6_2,C6_3,C6_4,C6_5,C6_6,C6_7,C6_8,C6_9 c6;
```

| ID | Capability | Hvad EIFO skal kunne |
|---|---|---|
| MR-6.1 | Rapporteringsplanlægning | Planlægge perioder, leverancer, modtagere og frister |
| MR-6.2 | Rapportgodkendelse | Understøtte godkendelse og frigivelse af rapporteringsmateriale |
| MR-6.3 | Mandatformidling | Formidle mandatstatus, udvikling og væsentlige forhold |
| MR-6.4 | Interessentdialog | Understøtte dialog med ledelse, bestyrelse, Erhvervsministeriet og andre, også om ændringer i mandater og bevillinger |
| MR-6.5 | Beslutningsopfølgning | Registrere og følge op på beslutninger og handlinger |
| MR-6.6 | Rapporteringskravstyring | Identificere, dokumentere, versionere og vedligeholde rapporteringskrav |
| MR-6.7 | Rapportdistribution og tilgængeliggørelse | Sikre kontrolleret distribution og adgang til godkendte leverancer |
| MR-6.8 | Rapporteringshistorik og arkivering | Bevare tidligere rapporter, godkendelser, modtagere og dokumentation |
| MR-6.9 | Indberetning til tabsordningsgivere | Indberette aftaler og tab til eksterne tabsordningsgivere inden for deres frister, også efterindberetninger *(KIL-10)* |

**Afgrænsning:** MR-4 producerer indholdet, og MR-6 sørger for, at det bliver godkendt, formidlet og fulgt op. MR-6 koordinerer ændringer, men de gennemføres i MR-1 til MR-5.

## Samspil mellem capabilities

```mermaid
flowchart LR
    MR1["MR-1<br/>Mandatforvaltning"] -->|mandatdefinitioner, regler, rammer| MR2["MR-2<br/>Mandattilknytning"]
    MR1 -->|rammer og bevillinger| MR3["MR-3<br/>Rammeovervågning"]
    MR2 -->|tilknytninger og fordelinger| MR3
    MR2 -->|tilknytninger| MR4["MR-4<br/>Opgørelse og rapportering"]
    MR3 -->|rammestatus og dispositioner| MR4
    MR1 -->|definitioner og historik| MR4
    MR4 -->|rapporteringsindhold| MR6["MR-6<br/>Formidling og opfølgning"]
    MR6 -->|ændringsbehov| MR1
    MR5["MR-5<br/>Kontrol"] -.->|kontrolresultater| MR6
    MR5 -.-> MR1
    MR5 -.-> MR2
    MR5 -.-> MR3
    MR5 -.-> MR4
```

*Fuldt optrukne pile: forretningsmæssige leverancer. Stiplede pile: kontrol. Pilene beskriver logisk samspil, ikke en bestemt teknisk løsning.*
