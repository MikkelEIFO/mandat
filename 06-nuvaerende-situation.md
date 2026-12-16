---
titel: "Nuværende situation"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domænearkitekt, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: ["03-capabilities.md", "04-informationsobjekter.md", "05-processer.md"]
---

# Nuværende situation

Dette dokument beskriver, hvordan Mandatrapportering fungerer i dag, både forretningsmæssigt og i systemlandskabet som helhed, og hvilke udfordringer det giver. Det er udgangspunktet for gapanalysen ([09](09-gapanalyse.md)) og sammenlignes direkte med målbilledet ([08](08-maalbillede.md)).

> **Forbehold:** Beskrivelsen bygger på EIFOs kildedokumenter ([00](00-laesevejledning.md)). Flere af dem er arbejdsoplæg, og et af dem beskriver en *planlagt* nuværende situation *(KIL-08)*. Manglende dokumentation er ikke bevis for, at en funktion eller kontrol ikke findes, og status på det planlagte arbejde skal valideres. Se ANT-08, SPM-05 og FS-01.

## Forretningsmæssig status

- **Rapporteringen fungerer.** EIFO udarbejder hvert kvartal en mandatrapportering med mandatvolumen, aktivitet, bevillinger, måltal og mandatbeskrivelser. Den godkendes af CPRO og formidles til koncernledelsen (kvartalsvist), RRU (halvårligt), bestyrelsen (årligt) og Erhvervsministeriet *(KIL-01, KIL-04)*. Rapporten for 2. kvartal 2026 dækker 25 aktive mandater fordelt på fire grupper af bevillingstyper og en liste over lukkede ordninger *(KIL-03)*.
- **Løsningen er bygget til at se tilbage.** Koblingen mellem mandater og aftaler sker først på dataplatformen, ud fra kriterier for placering, efter at aftalerne er indgået *(KIL-06, KIL-08)*. Kriterierne er bl.a. kildesystemets produkt, regnskabskode, fond og investeringsmandat *(KIL-11)*.
- **Styring undervejs er svag.** Mandater kan kun oprettes direkte og med virkning med det samme; der er ingen understøttelse af kontrol af fejl eller af dokumentation af kontrollen *(KIL-06)*. Valg af tabsordning sker ikke systematisk, når aftalen indgås, og glemte sager opsamles bagefter ved manuel kontrol *(KIL-10)*.
- **Meget sker manuelt.** Figurer og tekster udarbejdes i præsentationer på SharePoint, godkendelse sker pr. mail, og overblik over bevillinger og anmodninger om udbetaling føres i regneark *(KIL-01, KIL-02)*. Data til mandatregnskab bearbejdes delvist i Excel *(KIL-08)*.
- **Tabsordninger bruges ikke fuldt ud.** EIF-tabsordninger, der udløber i marts 2027, er underudnyttede. Bevilgeren skal nu tage stilling ved bevillingen, aftaler udbetalt uden tabsordning kontrolleres månedligt, og der kan efterindberettes til EIF for op til to kvartaler *(KIL-10)*. Tabsordninger og deres kobling til kildesystemernes nøgler vedligeholdes i Mandat App og bruges til at beregne tabsdækning i nedskrivningerne *(KIL-08, KIL-11)*. Overblik over tabsdækning og nedskrivninger pr. tabsordning efterspørges *(KIL-05)*.
- **Ansvaret er delt og ikke formaliseret.** Procesansvaret er beskrevet *(KIL-01, KIL-02)*, men ingen af kildedokumenterne fastlægger, hvem der ejer mandatregler, definitioner og data.

## Systemlandskab

Systemerne beskrives ud fra deres forretningsmæssige rolle *(KIL-06, KIL-08, KIL-09, KIL-11)*.

| ID | System | Forretningsmæssig rolle i dag | Capabilities | Arkitekturplan |
|---|---|---|---|---|
| SYS-01 | Mandat App | Brugerflade til mandater, tabsordninger og mapping. Mandater og tabsordninger er enkle skærmbilleder med få regler. Bygget på en teknologi, som IT ikke understøtter | MR-1, MR-2 | Experience |
| SYS-02 | Dataverse | Fælles EIFO-opbevaring af mandatstamdata og mappingregler | MR-1, MR-2 | Operational Systems |
| SYS-03 | Dataplatform (EIFObi) | Samler data fra kildesystemerne, kobler aftaler til mandater og stiller mandatet til rådighed som fælles dimension | MR-2, MR-3, MR-4 | Data Management |
| SYS-04 | Rapporteringsmodeller for forretning og finans | Beregner aktivitet og mandatvolumen pr. mandat og periode og leverer data til mandatrapportering og mandatregnskab | MR-4 | Insights & Analytics |
| SYS-05 | BEC / LORA | Lån; registreringstype bruges som mandatnøgle | MR-2, MR-4 | Operational Systems |
| SYS-06 | FRIDA | Garantier og kautioner; produktnavn bruges som mandatnøgle | MR-2, MR-4 | Operational Systems |
| SYS-07 | FIONA / eFront | Investeringer; fond og investeringsmandat bruges som mandatnøgle | MR-2, MR-4 | Operational Systems |
| SYS-08 | MEGA | Finansposter og bogføring; regnskabskode bruges som mandatnøgle | MR-4 | Operational Systems |
| SYS-09 | Calypso | Forretningssystem sammen med MEGA; regnskabskode eller aftalenummer bruges som mandatnøgle | MR-4 | Operational Systems |
| SYS-10 | CRM | Har et mandatfelt, men ingen forbindelse til mandatløsningen | MR-2 | Operational Systems |
| SYS-11 | SharePoint / EIFOrum | Arbejdsdokumenter og intern offentliggørelse af rapporteringen | MR-4, MR-6 | Experience |
| SYS-12 | Excel, PowerPoint og Outlook | Manuel proces-, rapport- og godkendelsesunderstøttelse, bevillingsoversigter | MR-1, MR-4, MR-6 | Insights & Analytics (Excel, PowerPoint) og Experience (Outlook) |
| SYS-13 | Mappingregler | Regler, der henfører aftaler til mandater ud fra kildesystemernes kendetegn. Vedligeholdes i Mandat App og anvendes på dataplatformen | MR-2 | Data Management |
### Logisk systemlandskab i dag

Systemlandskabet er placeret i EIFOs referencearkitektur *(KIL-13)*. Den deler arkitekturen i ti planer, som er logiske ansvarsområder og ikke systemgrænser. Samme ramme bruges for målbilledet i [08](08-maalbillede.md), så de to billeder kan sammenlignes plan for plan.

```mermaid
flowchart TB
    subgraph PRIM["Primære arkitekturplaner"]
        direction LR
        subgraph EXP["Experience"]
            direction TB
            S01["SYS-01 Mandat App<br/><i>brugerflade, men også<br/>data og mapping</i>"]
            S11["SYS-11 SharePoint / EIFOrum"]
            S12b["SYS-12 Outlook<br/><i>godkendelse pr. mail</i>"]
            S01 ~~~ S11 ~~~ S12b
        end
        subgraph BEX["Business Execution"]
            direction TB
            BX0["Ingen mandatfunktion<br/><i>regler og beslutninger ligger<br/>i mappingen og rapporteringen</i>"]
        end
        subgraph OPS["Operational Systems"]
            direction TB
            S02["SYS-02 Dataverse<br/><i>mandatstamdata og mappingregler</i>"]
            KA["Aftalekilder<br/>SYS-05 BEC / LORA<br/>SYS-06 FRIDA<br/>SYS-07 FIONA / eFront<br/>SYS-10 CRM"]
            KF["Finansielle kilder<br/>SYS-08 MEGA<br/>SYS-09 Calypso"]
            S02 ~~~ KA ~~~ KF
        end
        subgraph INS["Insights & Analytics"]
            direction TB
            S04["SYS-04 Rapporteringsmodeller"]
            S12a["SYS-12 Excel og PowerPoint<br/><i>rapportproduktion</i>"]
            S04 ~~~ S12a
        end
        EXP ~~~ BEX ~~~ OPS ~~~ INS
    end
    subgraph TVAER["Tværgående arkitekturplaner"]
        direction LR
        subgraph INT["Integration"]
            direction TB
            IN0["Ingen adgang til mandater<br/>for andre systemer"]
        end
        subgraph EVT["Event"]
            direction TB
            EV0["Ikke i brug"]
        end
        subgraph DM["Data Management"]
            direction TB
            S03["SYS-03 Data fabric (EIFObi)<br/><i>samler data og kobler<br/>aftaler til mandater</i>"]
            S13["SYS-13 Mappingregler<br/><i>forretningsregler</i>"]
            S03 ~~~ S13
        end
        subgraph SEC["Security"]
            direction TB
            SE0["Fælles EIFO"]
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
    classDef svag fill:#f8d7da,stroke:#a33,color:#000;
    classDef tom fill:#fff,stroke:#999,stroke-dasharray:4 3,color:#555;
    class PRIM,TVAER,ENAB raekke;
    class EXP,BEX,OPS,INS prim;
    class INT,EVT,DM,SEC tvaer;
    class ENG,ITO enab;
    class S01,S13,S12a,BX0,IN0 svag;
    class EV0,SE0,EN0,IO0 tom;
```

*Rød: placeringer, der skaber udfordringer i dag. Stiplet: planer, hvor domænet ikke har egne systemer. Business Execution Plane er tom: mandatreglerne ligger i stedet som mappingregler i Data Management Plane og som manuelt arbejde i Insights & Analytics Plane (UDF-01). Mandat App ligger i Experience Plane, men rummer også mandatdata og vedligeholdelse af regler, hvilket referencearkitekturen netop adskiller (KIL-06). Ingen andre systemer kan hente mandater eller tilknytninger via Integration Plane (KIL-06).*

**Informationsstrømme i dag** *(KIL-08)*

| Fra | Til | Hvad | Planer |
|---|---|---|---|
| SYS-01 Mandat App | SYS-02 Dataverse | Mandater, tabsordninger og mappingregler | Experience → Operational Systems |
| SYS-02 Dataverse | SYS-13 Mappingregler på SYS-03 | Mandater og mappingregler | Operational Systems → Data Management |
| Aftalekilder og finansielle kilder | SYS-03 Data fabric (EIFObi) | Aftaler og finansposter | Operational Systems → Data Management |
| SYS-03 Data fabric (EIFObi) | SYS-04 Rapporteringsmodeller | Aktivitet, mandatvolumen og rammeudnyttelse pr. mandat | Data Management → Insights & Analytics |
| SYS-04 Rapporteringsmodeller | SYS-12 Excel og PowerPoint | Tal og figurer til rapporten | Insights & Analytics |
| SYS-12 Excel og PowerPoint | SYS-12 Outlook og SYS-11 SharePoint / EIFOrum | Rapport til godkendelse og intern offentliggørelse | Insights & Analytics → Experience |

### Capabilities og systemunderstøttelse

**God** = dækker capabilityen, **Delvis** = dækker dele, **Mangler** = ingen dokumenteret understøttelse, **Manuel** = primært regneark, mail eller manuelt arbejde.

| Capability | Primær understøttelse i dag | Vurdering | Bemærkning |
|---|---|---|---|
| MR-1 Mandatforvaltning | SYS-01, SYS-02, SYS-12, SYS-11 | Delvis | Stamdata og tabsordninger findes, men mandater kan kun oprettes med virkning med det samme; godkendelse, planlagt ikrafttrædelse og versionering mangler |
| MR-2 Mandattilknytning | SYS-01, SYS-02, SYS-13, kildesystemer | Delvis | Regelbaseret mapping findes, også til tabsordninger; kombinationer af kriterier, beslutning, undtagelser og fordeling håndteres ikke, og valget af tabsordning er ikke eksplicit ved bevilling |
| MR-3 Mandat- og rammeovervågning | SYS-03, SYS-04 | Mangler (operationelt) / Delvis (periodisk) | Resterende ramme opgøres kvartalsvist som forskellen mellem mål og realiseret mandatvolumen; validering, reservation og disponering er ikke dokumenteret |
| MR-4 Mandatopgørelse og -rapportering | SYS-03, SYS-04, SYS-12, SYS-11, SYS-08 | Delvis | Kvartalsrapporten fungerer, men nogle tal følger gamle definitioner, og mandatregnskabet er under etablering |
| MR-5 Mandatkontrol og kvalitetssikring | Manuelle kontroller | Manuel | Ingen systemunderstøttelse af kontrol eller dokumentation af kontrol; månedlig manuel kontrol af aftaler uden tabsordning |
| MR-6 Mandatformidling og opfølgning | SYS-12, SYS-11 | Delvis | Godkendelse og distribution fungerer; kravstyring og opfølgning på afklaringer er fragmenteret |

*Arkitekturvurdering på grundlag af KIL-01, KIL-03, KIL-06 og KIL-08 (ANT-02).*

```mermaid
flowchart LR
    MR1["MR-1<br/>Delvis"]
    MR2["MR-2<br/>Delvis"]
    MR3["MR-3<br/>Væsentlige mangler"]
    MR4["MR-4<br/>Delvis"]
    MR5["MR-5<br/>Væsentlige mangler"]
    MR6["MR-6<br/>Delvis"]
    classDef delvis fill:#fff3cd,stroke:#b90,color:#000;
    classDef mangler fill:#f8d7da,stroke:#a33,color:#000;
    class MR1,MR2,MR4,MR6 delvis;
    class MR3,MR5 mangler;
```

*Gul: delvis understøttet. Rød: væsentlige mangler.*

## Igangværende og planlagt udvikling

Følgende arbejde er planlagt eller i gang og skal indarbejdes i roadmappen, når status er valideret (ANT-03):

- **Mandatprojektet 2026–2027:** mandatet som fælles dimension i data til mandatrapportering, og mandatregnskab, hvor alle finansposter mærkes med en regnskabskode, der repræsenterer et mandat. Det kræver tilpasninger i lånesystemet, i garantisystemet, i modellerne for nedskrivninger og i den manuelle bearbejdning *(KIL-08)*.
- **Mandat 2.0 (forslag):** en trinvis plan, hvor reglerne for tilknytning flyttes ud af dataplatformen til en selvstændig mandatfunktion med adgang for andre systemer, derefter til en standard regelkomponent, og hvor Mandat App til sidst udfases. Planen giver også mulighed for at oprette mandater, før de træder i kraft *(KIL-07)*.
- **Nye definitioner:** tal, der følger gamle definitioner, opdateres, når det er systemmæssigt muligt, og der mangler et opdateret udtræk af mandatvolumen efter den besluttede definition *(KIL-01, KIL-03)*.
- **Registrering af nye ordninger:** for mindst én ny ordning er det endnu ikke afklaret, hvordan sager skal registreres, og der er nedsat en arbejdsgruppe *(KIL-03)*.

## Udfordringer

| ID | Udfordring | Forretningsmæssig konsekvens | Berørte capabilities | Kilde |
|---|---|---|---|---|
| UDF-01 | Mandatregler og tilknytning ligger i mapping og på dataplatformen, ikke i en selvstændig forretningsfunktion | Regler kan ikke bruges, når aftaler indgås; andre systemer har ingen adgang til mandater og tilknytninger | MR-1, MR-2, MR-3 | KIL-06, KIL-07, KIL-08 |
| UDF-02 | Mandatets livscyklus er ikke systematisk understøttet: godkendelse, ikrafttrædelse, versionering og konsekvensanalyse | Ændringer kan træde i kraft uden tilstrækkelig kontrol og uden overblik over konsekvenser | MR-1 | KIL-06, KIL-07 |
| UDF-03 | Berettigelse og tilknytning er ikke adskilt; kombinationer af kriterier, uafklarede tilknytninger og fordeling på flere mandater håndteres ikke | Risiko for forkert henføring, fejl i mandatvolumen og aftaler uden den relevante ordning | MR-2 | KIL-06, KIL-10 |
| UDF-04 | Ingen dokumenteret operationel rammestyring: validering, reservation, disponering og frigivelse | Risiko for, at rammer opbruges uden varsel; den kvartalsvise opgørelse bruges som styringsgrundlag | MR-3 | KIL-01, KIL-03 |
| UDF-05 | Beregningsdefinitioner er ikke ensartede, og mandatregnskabet er ufuldstændigt | Tal er ikke sammenlignelige på tværs af mandater; behovet for resultatopgørelse og balance pr. mandat er ikke dækket | MR-3, MR-4 | KIL-01, KIL-03, KIL-05, KIL-08 |
| UDF-06 | Historik og sporbarhed er fragmenteret; tidligere opgørelser kan ikke altid genskabes | Vanskelig revision og efterprøvning; korrektioner kan ændre tidligere resultater | MR-1 til MR-6 | KIL-06, KIL-12 |
| UDF-07 | Kontroller er manuelle og svagt dokumenteret; ingen uafhængig kontrol eller samlet revisionsspor | Fejl opdages sent og kan påvirke flere perioder | MR-5 | KIL-06, KIL-10 |
| UDF-08 | Betydelig afhængighed af regneark, præsentationer, mail, nøglepersoner og eksterne konsulenter | Sårbarhed ved fravær, risiko for fejl og ringe skalerbarhed | MR-1, MR-4, MR-6 | KIL-01, KIL-02, KIL-06 |
| UDF-09 | Uklart forretnings-, system- og dataejerskab | Ingen entydig autoritativ kilde; uklart, hvem der godkender regler og definitioner | MR-1, MR-2, MR-4 | KIL-01, KIL-06 |
| UDF-10 | Rapporteringskrav og beslutningsopfølgning styres ikke samlet | Afklaringer med ministeriet og beslutninger følges ikke systematisk til afslutning | MR-6 | KIL-01, KIL-03 |
| UDF-11 | Igangværende udvikling er ikke koordineret med en fælles målarkitektur | Tre forskellige løsningsretninger for mandatstamdata og regler; risiko for at bygge videre på løsninger, der ikke passer til målbilledet | MR-1 til MR-6 | KIL-07, KIL-08, KIL-09 |
| UDF-12 | Tabsordninger er ikke systematisk understøttet: valget er ikke eksplicit ved bevilling, manglende tabsordninger findes bagefter ved manuel kontrol, og tabsdækning og nedskrivninger pr. tabsordning kan ikke opgøres samlet | Tabt tabsdækning, risiko for at overskride indberetningsfrister og manglende overblik over tabsordningernes værdi | MR-1, MR-2, MR-4, MR-5, MR-6 | KIL-05, KIL-08, KIL-10 |
