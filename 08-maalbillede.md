---
titel: "Målbillede"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domænearkitekt, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: ["03-capabilities.md", "04-informationsobjekter.md", "06-nuvaerende-situation.md", "07-arkitekturprincipper.md"]
---

# Målbillede

Dette dokument beskriver, hvordan Mandatrapportering fungerer, når målet er nået ved udgangen af 2029: forretningsmæssigt, informationsmæssigt og i systemlandskabet som helhed. Målbilledet følger principperne i [07](07-arkitekturprincipper.md) og sammenlignes med den nuværende situation i [06](06-nuvaerende-situation.md).

> **Bemærk:** Målbilledets systemlandskab består af **logiske komponenter** og binder sig ikke til produkter. Hvilke eksisterende løsninger der kan understøtte komponenterne, og hvor der skal udvikles eller købes, afgøres pr. komponent efter arkitektur- og risikogodkendelse (PRI-01, PRI-10).

## Forretningsmæssigt målbillede

I 2029 har EIFO **et egentligt mandatdomæne med eget ejerskab af regler, beslutninger, historik og kontrol**. Det er i tråd med idéskitsen i KIL-07, men bredere:

- **Mandater forvaltes kontrolleret.** Nye og ændrede mandater gennemgår konsekvensanalyse, godkendelse og planlagt ikrafttrædelse. Hver version bevares.
- **Aftaler henføres korrekt, når det giver mening.** Berettigelse og tilknytning kan afgøres, når aftalen oprettes, eller senere, automatisk når reglerne er entydige og manuelt ved tvivl. Uafklarede tilknytninger følges op, og fordeling på flere mandater er eksplicit.
- **Rammer styres efter behov.** Mandater, der kræver det, valideres og reserveres undervejs uden dobbeltdisponering. Øvrige mandater overvåges løbende.
- **Tallene er de samme overalt.** Aktivitet, mandatvolumen, rammeudnyttelse og mandatregnskab bygger på fælles, versionerede definitioner, og tidligere rapporter kan genskabes.
- **Tabsordninger udnyttes fuldt.** Valget af tabsordning er eksplicit, når aftalen bevilges, aftaler uden tabsordning opdages i tide, og tabsdækningen pr. tabsordning opgøres på samme grundlag som mandaterne.
- **Kontrol er dokumenterbar.** Kontroller planlægges ud fra risiko, gennemføres og dokumenteres med revisionsspor. Uafhængig kontrol er mulig.
- **Opfølgning er systematisk.** Rapporteringskrav, interessentdialog og beslutninger følges til afslutning, og korrigerede rapporter genfremsendes kontrolleret.
- **Ansvaret er klart.** Hver capability og hvert informationsobjekt har en udpeget forretningsejer.

## Capabilities i målbilledet

Ønsket modenhed og begrundelse står i [03](03-capabilities.md). Hver capability understøttes af én primær logisk komponent. MR-2 understøttes af to, fordi vurdering og registrering af tilknytninger er adskilt. Regelforvaltningen i MR-1.3 og MR-2.1 understøttes af regelkomponenten (SYS-21), selvom MR-1 i øvrigt understøttes af Mandatkataloget:

| Capability | Ønsket modenhed 2029 | Primær komponent | Ansvarlig forretningsrolle |
|---|---|---|---|
| MR-1 Mandatforvaltning | 4 | SYS-20 Mandatkatalog | Mandatejer |
| MR-2 Mandattilknytning | 4 | SYS-21 Mandatmotor og SYS-26 Tilknytningskatalog | Tilknytningsansvarlig |
| MR-3 Mandat- og rammeovervågning | 3–4 | SYS-22 Rammemotor | Rammeansvarlig |
| MR-4 Mandatopgørelse og -rapportering | 4 | SYS-23 Mandatdatahub | Rapporteringsansvarlig |
| MR-5 Mandatkontrol og kvalitetssikring | 4 | SYS-24 Kontrol- og revisionsfunktion | Kontrolansvarlig |
| MR-6 Mandatformidling og opfølgning | 3 | SYS-25 Rapportering og opfølgning | Rapporterings- og opfølgningsansvarlig |

*Rollerne er antagelser (ANT-09). Hvem der udfylder dem, afklares i FS-02.*

## Informationsmæssigt målbillede

- Hvert informationsobjekt i [04](04-informationsobjekter.md) har én informationsejer og én autoritativ kilde.
- Mandatdefinitioner, bevillinger og rammer forvaltes ét sted (SYS-20), og mandatreglerne forvaltes i regelkomponenten (SYS-21). Begge bruges af alle andre.
- Vurderinger (SYS-21), tilknytninger (SYS-26) og dispositioner (SYS-22) er selvstændige, historiserede beslutninger. Tilknytningerne har én autoritativ kilde, uanset om de er besluttet automatisk eller manuelt.
- Aftaler, produkter og finansposter er referenceobjekter. De forvaltes i forretnings- og økonomisystemerne, og domænet bruger dem uden at gøre dem til sine egne.
- Mandatkataloget (SYS-20) og Tilknytningskataloget (SYS-26) har hver sin database. Dataverse bruges ikke.
- Katalogerne afleverer deres operationelle data til data fabric, hvor de bruges til analyse og rapportering. Data fabric er ikke autoritativ kilde for mandater eller tilknytninger.
- Datahubben (SYS-23) samler data til analyse og opgørelse, men ejer ikke regler, beslutninger eller tilknytninger.
- Gyldighedstid og registreringstid understøttes, hvor det er relevant.

## Logiske komponenter

| ID | Komponent | Forretningsrolle | Primær capability | Autoritativ for | Arkitekturplan |
|---|---|---|---|---|---|
| SYS-20 | Mandatkatalog | Forvalter mandater, bevillinger, vilkår, rammer og tabsordninger med versioner, godkendelse og ikrafttrædelse. | MR-1 | INF-01 til INF-03, INF-05 til INF-07, INF-18 | Operational Systems |
| SYS-21 | Mandatmotor | Regelkomponenten. Forvalter og versionerer mandatreglerne og er autoritativ kilde for dem. Anvender reglerne: identificerer relevante mandater og tabsordninger, vurderer berettigelse, foreslår eller træffer automatiske beslutninger og håndterer undtagelser og uafklarede tilfælde. Registrerer ikke selv tilknytningen | MR-2 (og MR-1.3, MR-2.1) | INF-04, INF-09 | Business Execution |
| SYS-26 | Tilknytningskatalog | Registrerer og forvalter tilknytninger mellem aftaler og mandater og mellem aftaler og tabsordninger: fordeling, status, beslutningsgrundlag og historik. Den autoritative kilde, som rammestyring, opgørelser og kontrol bruger | MR-2 | INF-10, INF-19 | Operational Systems |
| SYS-22 | Rammemotor | Validerer kapacitet, reserverer, disponerer, justerer og frigiver; viser disponibel ramme for separate og fælles rammer | MR-3 | INF-11 (betinget) og rammestatus | Business Execution |
| SYS-23 | Mandatdatahub | Samler aftaler, mandater, tilknytninger, dispositioner og finansielle poster til et fælles grundlag for opgørelser, mandatregnskab og tabsdækningsopgørelser | MR-4 | INF-12, INF-13, INF-20 | Data Management |
| SYS-24 | Kontrol- og revisionsfunktion | Kontrolplaner, gennemførelse, resultater, afvigelser, opfølgning og revisionsspor | MR-5 | INF-14 | Business Execution |
| SYS-25 | Rapportering og opfølgning | Rapporteringskrav, rapportproduktion og versionering, godkendelse, distribution, interessentdialog og opfølgningssager | MR-6 (og MR-4.7) | INF-15, INF-16, INF-17 | Business Execution; rapportproduktionen i Insights & Analytics |
**Hvorfor to komponenter til tilknytning:** Mandatmotoren er regelkomponenten og indeholder regler og vurderinger, som ændres, når mandaterne ændres. Tilknytningskataloget indeholder resultatet: hvilke aftaler der hører under hvilke mandater og tabsordninger. Ved at holde dem adskilt kan reglerne skiftes ud, fx til en standard regelkomponent som foreslået i KIL-07, uden at tilknytningerne og deres historik påvirkes. Tilknytninger, der besluttes manuelt eller rettes efter en kontrol, registreres samme sted som de automatiske (PRI-07).

Følgende eksisterende roller fortsætter i målbilledet:

| Rolle i målbilledet | Nuværende løsning | Arkitekturplan |
|---|---|---|
| Kilder til aftale- og finansielle fakta | SYS-05 BEC / LORA, SYS-06 FRIDA, SYS-07 FIONA / eFront, SYS-08 MEGA, SYS-09 Calypso, SYS-10 CRM | Operational Systems |
| Data fabric: analytisk grundlag og Mandatdatahub | SYS-03 Dataplatform (EIFObi) | Data Management |
| Rapporteringsmodeller og præsentation | SYS-04 Rapporteringsmodeller for forretning og finans | Insights & Analytics |
| Dokumentdeling og intern formidling | SYS-11 SharePoint / EIFOrum | Experience |
| Kommunikation (ikke processtyring) | SYS-12 Outlook | Experience |

### Logisk systemlandskab i målbilledet

Komponenterne er placeret i EIFOs referencearkitektur *(KIL-13)* på samme måde som systemerne i [06](06-nuvaerende-situation.md).

```mermaid
flowchart TB
    subgraph PRIM["Primære arkitekturplaner"]
        direction LR
        subgraph EXP["Experience"]
            direction TB
            UI["Brugerflader til domænets funktioner<br/><i>uden egen forretningslogik og data</i>"]
            S11["SYS-11 SharePoint / EIFOrum"]
            S12["SYS-12 Outlook<br/><i>kommunikation</i>"]
            UI ~~~ S11 ~~~ S12
        end
        subgraph BEX["Business Execution"]
            direction TB
            S21["SYS-21 Mandatmotor<br/><i>regelkomponent</i>"]
            S22["SYS-22 Rammemotor"]
            S24["SYS-24 Kontrol- og revisionsfunktion"]
            S25["SYS-25 Rapportering og opfølgning"]
            S21 ~~~ S22 ~~~ S24 ~~~ S25
        end
        subgraph OPS["Operational Systems"]
            direction TB
            S20["SYS-20 Mandatkatalog<br/><i>egen database</i>"]
            S26["SYS-26 Tilknytningskatalog<br/><i>egen database</i>"]
            KA["Aftalekilder<br/>SYS-05 BEC / LORA<br/>SYS-06 FRIDA<br/>SYS-07 FIONA / eFront<br/>SYS-10 CRM"]
            KF["Finansielle kilder<br/>SYS-08 MEGA<br/>SYS-09 Calypso"]
            S20 ~~~ S26 ~~~ KA ~~~ KF
        end
        subgraph INS["Insights & Analytics"]
            direction TB
            S04["SYS-04 Rapporteringsmodeller"]
            RP["Rapportproduktion<br/><i>tal og figurer til SYS-25</i>"]
            S04 ~~~ RP
        end
        EXP ~~~ BEX ~~~ OPS ~~~ INS
    end
    subgraph TVAER["Tværgående arkitekturplaner"]
        direction LR
        subgraph INT["Integration"]
            direction TB
            IN1["Udstiller mandater, vurderinger,<br/>tilknytninger og rammestatus<br/>til kildesystemer og CRM"]
        end
        subgraph EVT["Event"]
            direction TB
            EV1["Kandidat: hændelser ved ny aftale,<br/>ny mandatversion og ny tilknytning<br/><i>afklares i INI-05</i>"]
        end
        subgraph DM["Data Management"]
            direction TB
            S03["SYS-03 Data fabric (EIFObi)<br/><i>fælles dataplatform</i>"]
            S23["SYS-23 Mandatdatahub<br/><i>realiseres i data fabric</i>"]
            S03 ~~~ S23
        end
        subgraph SEC["Security"]
            direction TB
            SE1["Adgangsstyring, der adskiller<br/>kontrol fra udførelse (PRI-08)"]
        end
        INT ~~~ EVT ~~~ DM ~~~ SEC
    end
    subgraph ENAB["Enablement- og livscyklusplaner"]
        direction LR
        subgraph ENG["Engineering"]
            EN0["Fælles EIFO"]
        end
        subgraph ITO["IT Operations"]
            IO0["Fælles EIFO"]
        end
        ENG ~~~ ITO
    end
    PRIM ~~~ TVAER ~~~ ENAB
    classDef raekke fill:#fff,stroke:#bbb,color:#000;
    classDef prim fill:#dae8fc,stroke:#6c8ebf,color:#000;
    classDef tvaer fill:#d5e8d4,stroke:#82b366,color:#000;
    classDef enab fill:#fff2cc,stroke:#d6b656,color:#000;
    classDef ny fill:#c3e6cb,stroke:#2a7,stroke-width:2px,color:#000;
    classDef tom fill:#fff,stroke:#999,stroke-dasharray:4 3,color:#555;
    class PRIM,TVAER,ENAB raekke;
    class EXP,BEX,OPS,INS prim;
    class INT,EVT,DM,SEC tvaer;
    class ENG,ITO enab;
    class S20,S21,S22,S24,S25,S26,S23,UI ny;
    class EV1,EN0,IO0 tom;
```

*Mørkegrøn: nye komponenter og den største forskel fra i dag. Stiplet: kandidat eller fælles EIFO-plan uden mandatspecifikke komponenter. Business Execution Plane rummer nu domænets regler, beslutninger, kontrol og opfølgning. Katalogerne er autoritative kilder i Operational Systems Plane med hver sin database, og data fabric i Data Management Plane modtager deres operationelle data til analyse og rapportering.*

**Placering i planerne**

- **Business Execution:** Mandatmotoren er regelkomponenten: den forvalter mandatreglerne og evaluerer dem. Sammen med Rammemotoren træffer den beslutninger. Kontrol- og revisionsfunktionen og Rapportering og opfølgning koordinerer forretningsforløb med godkendelse, afvigelser og opfølgningssager. Det følger PRI-02 og PRI-04: regler og beslutninger ligger i domænet, ikke i data eller rapportering.
- **Operational Systems:** Mandatkatalog og Tilknytningskatalog registrerer forretningsmæssige forhold og er autoritative kilder (PRI-03), ligesom aftale- og finansielle kilder.
- **Insights & Analytics:** Rapporteringsmodellerne beregner tal og figurer. De bruger beslutningerne, men skaber dem ikke.
- **Data Management:** Mandatdatahub realiseres i data fabric og ejer ikke regler eller beslutninger (PRI-06).
- **Experience:** Brugerflader sammensætter funktionerne for brugerne, men ejer hverken logik eller data. Det er den adskillelse, Mandat App mangler i dag.
- **Integration, Event og Security:** Integration Plane gør mandater, vurderinger, tilknytninger og rammestatus tilgængelige for kildesystemer og CRM. Event Plane er en kandidat til hændelser, når en aftale, mandatversion eller tilknytning ændres; om det bruges, afklares i INI-05. Security Plane sikrer, at kontrollen kan læse på tværs uden at kunne ændre registreringer (PRI-08).

**Informationsstrømme i målbilledet**

| Fra | Til | Hvad | Planer |
|---|---|---|---|
| SYS-20 Mandatkatalog | SYS-21 Mandatmotor og SYS-22 Rammemotor | Godkendte mandatversioner og rammer | Operational Systems → Business Execution |
| Aftalekilder | SYS-21 Mandatmotor | Aftaler til vurdering | Operational Systems → Business Execution, via Integration |
| SYS-21 Mandatmotor | SYS-26 Tilknytningskatalog | Besluttede tilknytninger | Business Execution → Operational Systems |
| SYS-26 Tilknytningskatalog | SYS-22 Rammemotor | Tilknytninger | Operational Systems → Business Execution |
| SYS-21 Mandatmotor og SYS-22 Rammemotor | Aftalekilder | Mandatvurdering og rammestatus | Business Execution → Operational Systems, via Integration |
| SYS-20, SYS-26 og SYS-22 | SYS-23 Mandatdatahub i data fabric | Operationelle data | → Data Management |
| Finansielle kilder | SYS-23 Mandatdatahub | Finansposter | Operational Systems → Data Management |
| SYS-23 Mandatdatahub | SYS-04 Rapporteringsmodeller og SYS-25 Rapportering og opfølgning | Opgørelser, mandatregnskab og tabsdækning | Data Management → Insights & Analytics → Business Execution |
| SYS-24 Kontrol- og revisionsfunktion | SYS-25 Rapportering og opfølgning | Kontrolresultater; læser på tværs uden at ændre | Business Execution |
| SYS-25 Rapportering og opfølgning | SYS-20 Mandatkatalog | Ændringsbehov | Business Execution → Operational Systems |
| SYS-25 Rapportering og opfølgning | Brugerflader, SYS-11 og SYS-12 | Rapporter, distribution og dialog | Business Execution → Experience |

### Den vigtigste ændring

```mermaid
flowchart LR
    subgraph NU["I dag"]
        direction TB
        N1["Mandatdata"] --> N2["Dataplatform"] --> N3["Mapping og regler"] --> N4["Rapportering"]
    end
    subgraph MAAL["Målbillede"]
        direction TB
        M1["Mandatkatalog"] --> M2["Mandatmotor"] --> M6["Tilknytningskatalog"] --> M3["Rammemotor"] --> M4["Datahub"] --> M5["Rapportering"]
    end
    NU ==>|regler og beslutninger flyttes op i domænet| MAAL
```

*I dag opstår mandatbeslutningerne sent i dataflowet, i Data Management og Insights & Analytics. I målbilledet træffes de i Business Execution, registreres i Operational Systems, og rapporteringen bruger dem.*

## Hvordan målbilledet løser udfordringerne

| Udfordring | Løsning i målbilledet | Komponent og princip |
|---|---|---|
| UDF-01 Regler i mapping og rapportering | Regler forvaltes og anvendes i regelkomponenten (Mandatmotoren); resultatet registreres i Tilknytningskataloget | SYS-21, SYS-26; PRI-02, PRI-04 |
| UDF-02 Livscyklus ikke understøttet | Versioner, konsekvensanalyse, godkendelse og planlagt ikrafttrædelse | SYS-20; PRI-05 |
| UDF-03 Berettigelse og tilknytning ikke adskilt | Adskilt vurdering, beslutning og registrering; uafklarede tilknytninger følges op; eksplicit fordeling | SYS-21, SYS-26; PRI-07, PRI-09 |
| UDF-04 Ingen operationel rammestyring | Validering, reservation, disponering og frigivelse efter behov | SYS-22; PRI-06, PRI-09 |
| UDF-05 Uensartede definitioner, ufuldstændigt mandatregnskab | Fælles, versionerede definitioner og mandatregnskab i datahubben | SYS-23; PRI-03 |
| UDF-06 Fragmenteret historik | Gyldighedstid og registreringstid i alle funktioner; rapportversionering | Alle; PRI-05 |
| UDF-07 Manuel, udokumenteret kontrol | Samlet kontrolfunktion med risikobaseret plan og revisionsspor | SYS-24; PRI-08 |
| UDF-08 Manuelle processer og nøglepersoner | Understøttede processer; Excel og mail er ikke længere procesmotor | SYS-20 til SYS-26; PRI-04 |
| UDF-09 Uklart ejerskab | Udpegede ejere og autoritative kilder | Alle; PRI-02, PRI-03 |
| UDF-10 Krav og opfølgning ikke samlet | Kravstyring og opfølgningssager med én autoritativ kilde | SYS-25; PRI-03 |
| UDF-11 Udvikling uden fælles målarkitektur | Løsningsvalg pr. komponent med arkitektur- og risikogodkendelse | PRI-01, PRI-10 |
| UDF-12 Tabsordninger ikke systematisk understøttet | Tabsordninger forvaltes i Mandatkataloget, tilknytning registreres og efterkontrolleres, og tabsdækningen opgøres i datahubben | SYS-20, SYS-21, SYS-23, SYS-24, SYS-26; PRI-02, PRI-08 |
