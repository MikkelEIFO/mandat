---
titel: "Roadmap"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domæneejer, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: ["09-gapanalyse.md", "07-arkitekturprincipper.md"]
---

# Roadmap

Dette dokument beskriver initiativerne, der lukker gaps ([09](09-gapanalyse.md)), og hvordan de fordeler sig over tre faser fra 2027 til 2029. De konkrete skridt i første halvår 2027 står i [10a](10a-foerste-skridt.md).

Roadmappen følger tilgangen *reducér usikkerhed, reducér de største risici, og udvid derefter funktionaliteten*. Det svarer til den trinvise tilgang i KIL-07, hvor hvert trin har en selvstændig gevinst. Den skal koordineres med de igangværende initiativer inden for mandatrapportering og mandatregnskab ([06](06-nuvaerende-situation.md)), især projektplanen for 2026–2027 *(KIL-08)* og planen for Mandat 2.0 *(KIL-07)*.

> **Antagelse (ANT-03 og ANT-04):** Tidsplanen er grov og bygger på, at målbilledet nås ved udgangen af 2029, og at de igangværende initiativer fortsætter i 2027. Placeringen af initiativ INI-12 afhænger af beslutningen i INI-03.

## Faser og plateauer

Hver fase ender i en stabil tilstand (plateau), hvor organisationen har værdi, selv hvis næste fase forsinkes.

```mermaid
flowchart LR
    NU["I dag<br/>Rapporteringsorienteret"] --> P1
    P1["Plateau 1 – ultimo 2027<br/>Styret fundament"] --> P2
    P2["Plateau 2 – ultimo 2028<br/>Mandatdomæne etableret"] --> P3
    P3["Plateau 3 – ultimo 2029<br/>Målbillede nået"]
    classDef nu fill:#f8d7da,stroke:#a33,color:#000;
    classDef plat fill:#fff3cd,stroke:#b90,color:#000;
    classDef maal fill:#d4edda,stroke:#2a7,color:#000;
    class NU nu;
    class P1,P2 plat;
    class P3 maal;
```

| Plateau | Hvad er sandt | Værdi for organisationen |
|---|---|---|
| **Plateau 1 – Styret fundament** (ultimo 2027) | Ejere er udpeget; definitioner af nøgletal er godkendt; behovet for rammestyring er afklaret; krav til de syv komponenter er beskrevet og løsningsvalg truffet pr. komponent; kontrolmodellen er indført som fælles arbejdsgang; valget af tabsordning er eksplicit ved bevilling; igangværende initiativer er koordineret | Klare ansvar og ens tal; investeringer træffes på et godkendt grundlag |
| **Plateau 2 – Mandatdomæne etableret** (ultimo 2028) | Mandatkataloget forvalter mandater med versioner, godkendelse og ikrafttrædelse; Mandatmotoren håndterer berettigelse og beslutning, og Tilknytningskataloget registrerer tilknytningerne; datahubben leverer reproducerbare opgørelser, mandatregnskab og tabsdækning pr. tabsordning | Kontrollerede mandatændringer, korrekt henføring og efterprøvelige rapporter |
| **Plateau 3 – Målbillede nået** (ultimo 2029) | Kontrolfunktionen er systemunderstøttet; rammestyring er indført, hvor behovet er bekræftet; kravstyring og opfølgning er samlet; mapping, Mandat App, Dataverse og regneark er udfaset | Dokumenterbar forvaltning af hele mandatets livscyklus |

## Initiativer

| ID | Initiativ | Fase | Formål | Lukker gaps | Løfter capabilities | Afhænger af | Gevinst | Tid |
|---|---|---|---|---|---|---|---|---|
| INI-01 | Validering af nuværende situation og igangværende initiativer | 1 Fundament | Fastslå hvad der faktisk er implementeret, og hvad der er planlagt | Grundlag for alle | Alle | – | Roadmap på sikkert grundlag | H1-27 |
| INI-02 | Ejerskab og autoritative kilder | 1 Fundament | Udpege ejere for capabilities, informationsobjekter, regler og definitioner | GAP-11 | Alle | – | Klart ansvar og beslutningskraft | H1-27 |
| INI-03 | Afklaring af behov for operationel rammestyring | 1 Fundament | Beslutte hvilke mandater og rammetyper der kræver validering og reservation undervejs | GAP-05 (beslutning) | MR-3 | INI-01 | Undgår at bygge mere end nødvendigt | H1-27 |
| INI-04 | Fælles begreber og beregningsdefinitioner | 1 Fundament | Godkende versionerede definitioner af aktivitet, mandatvolumen, rammeudnyttelse og disponibel ramme | GAP-06 | MR-3, MR-4 | INI-02 | Ens tal på tværs af rapporter | H1–H2-27 |
| INI-05 | Krav til logiske komponenter og løsningsvalg | 1 Fundament | Beskrive krav til SYS-20 til SYS-26 og deres placering i referencearkitekturens planer (KIL-13), herunder om Event Plane skal bruges, vurdere løsninger uden forhåndspræference og identificere kandidater til køb, udvikling, omdannelse og udfasning | Grundlag for GAP-01 til GAP-10 og GAP-14 | Alle | INI-01, INI-02 | Løsningsvalg pr. funktion | H1–H2-27 |
| INI-06 | Arkitekturstyring | Løbende | Arkitektur- og risikogodkendelse før løsningsvalg; løbende kvalitetssikring af igangværende og nye initiativer | GAP-13 | Alle | – | Investeringer passer til målbilledet | 2027–2029 |
| INI-07 | Fælles kontrolmodel | 1 Fundament | Indføre risikobaseret kontrolplan, kontrolansvar og dokumentation som fælles arbejdsgang | GAP-08 (del) | MR-5 | INI-02 | Dokumenterbar kontrol, før systemunderstøttelsen er klar | H2-27 |
| INI-08 | Mandatkatalog | 2 Etablering | Etablere forvaltning af mandater, bevillinger og rammer med versioner, konsekvensanalyse, godkendelse og ikrafttrædelse | GAP-01, GAP-09 | MR-1 | INI-02, INI-05 | Kontrollerede mandatændringer | Q4-27–Q1-28 |
| INI-09 | Mandatmotor og Tilknytningskatalog | 2 Etablering | Etablere regelkomponenten med versionerede, godkendte mandatregler, berettigelse og beslutning i Mandatmotoren og registrering af tilknytning, fordeling og opfølgning på uafklarede tilknytninger i Tilknytningskataloget. Tilknytningskataloget kan etableres først og fyldes med de nuværende mappingresultater | GAP-02, GAP-03, GAP-04, GAP-09 | MR-2 | INI-08 | Korrekt henføring, også når aftaler indgås | Q2–Q4-28 |
| INI-10 | Mandatdatahub og mandatregnskab | 2 Etablering | Omlægge dataplatformens ansvar, levere reproducerbare opgørelser og mandatregnskab; koordineres med igangværende arbejde | GAP-06, GAP-07, GAP-09 | MR-4 | INI-01, INI-04 | Efterprøvelige tal og økonomisk overblik pr. mandat | H2-27–2028 |
| INI-11 | Kontrol- og revisionsfunktion | 2–3 | Systemunderstøtte kontrolplaner, resultater, afvigelser og revisionsspor, inklusive uafhængig kontrol | GAP-08 | MR-5 | INI-07, INI-08 | Samlet revisionsspor | Q2-28–Q1-29 |
| INI-12 | Rammemotor | 3 Udbygning | Indføre validering, reservation, disponering og frigivelse i det omfang, INI-03 har besluttet; separate rammer først | GAP-05 | MR-3 | INI-03, INI-08, INI-09 | Ingen dispositioner ud over rammen | Q1–Q3-29 |
| INI-13 | Rapportering og opfølgning | 3 Udbygning | Samle kravstyring, rapportversionering, godkendelse, distribution og opfølgningssager | GAP-10, GAP-12 | MR-6 | INI-10 | Beslutninger og krav følges til afslutning | H1-29 |
| INI-14 | Fælles rammer og udfasning | 3 Udbygning | Understøtte fælles rammer, hvor relevant; udfase mappingreglerne, Mandat App, Dataverse og regneark som autoritativ logik. Udfasningen starter efter INI-09, fælles rammer efter INI-12 | GAP-02, GAP-05, GAP-12 | MR-1, MR-2, MR-3 | INI-09, INI-12 | Ingen skjulte regler; færre manuelle processer | Q2–Q4-29 |
| INI-15 | Tabsordninger: eksplicit valg og kontrol | 1 Fundament | Gøre valget af tabsordning eksplicit i indstillingen, dokumentere den månedlige efterkontrol og indberetningsfristerne og udpege ejer af tabsordningerne. Haster, fordi EIF-tabsordningerne udløber i marts 2027 *(KIL-10)* | GAP-14 (del) | MR-2, MR-5, MR-6 | – | Mere udnyttet tabsdækning med det samme | Q1–Q2-27 |
| INI-16 | Tabsordninger i mandatdomænet | 2 Etablering | Forvalte tabsordninger i Mandatkataloget, registrere tilknytning i Tilknytningskataloget og opgøre tabsdækning og nedskrivninger pr. tabsordning i datahubben | GAP-14 | MR-1, MR-2, MR-4, MR-5 | INI-08, INI-09, INI-10, INI-15 | Samlet overblik over tabsordninger og deres værdi | Q3–Q4-28 |

### Dækning af gaps

| Gap | Initiativer |
|---|---|
| GAP-01 | INI-08 |
| GAP-02 | INI-09, INI-14 |
| GAP-03 | INI-09 |
| GAP-04 | INI-09 |
| GAP-05 | INI-03, INI-12, INI-14 |
| GAP-06 | INI-04, INI-10 |
| GAP-07 | INI-10 |
| GAP-08 | INI-07, INI-11 |
| GAP-09 | INI-08, INI-09, INI-10 |
| GAP-10 | INI-13 |
| GAP-11 | INI-02 |
| GAP-12 | INI-13, INI-14 |
| GAP-13 | INI-06 |
| GAP-14 | INI-15, INI-16 |

## Tidsplan

```mermaid
gantt
    title Roadmap Mandatrapportering 2027 til 2029
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m
    section Fase 1 Fundament
    INI-01 Validering af nuværende situation   :ini01, 2027-01-04, 2027-04-30
    INI-02 Ejerskab og autoritative kilder     :ini02, 2027-01-04, 2027-05-31
    INI-03 Afklaring af rammestyring           :ini03, 2027-02-01, 2027-06-30
    INI-04 Fælles definitioner                 :ini04, 2027-02-01, 2027-09-30
    INI-05 Krav og løsningsvalg                :ini05, 2027-03-01, 2027-10-31
    INI-07 Fælles kontrolmodel                 :ini07, 2027-07-01, 2027-12-31
    INI-15 Tabsordninger valg og kontrol       :ini15, 2027-01-04, 2027-06-30
    Plateau 1 Styret fundament                 :milestone, m1, 2027-12-31, 0d
    section Fase 2 Etablering
    INI-08 Mandatkatalog                       :ini08, 2027-10-01, 2028-03-31
    INI-10 Mandatdatahub og mandatregnskab     :ini10, 2027-07-01, 2028-12-31
    INI-09 Mandatmotor og tilknytninger        :ini09, 2028-04-01, 2028-12-31
    INI-11 Kontrol- og revisionsfunktion       :ini11, 2028-04-01, 2029-03-31
    INI-16 Tabsordninger i mandatdomænet       :ini16, 2028-07-01, 2028-12-31
    Plateau 2 Mandatdomæne etableret           :milestone, m2, 2028-12-31, 0d
    section Fase 3 Udbygning
    INI-13 Rapportering og opfølgning          :ini13, 2029-01-01, 2029-06-30
    INI-12 Rammemotor efter behov              :ini12, 2029-01-01, 2029-09-30
    INI-14 Fælles rammer og udfasning          :ini14, 2029-04-01, 2029-12-31
    Plateau 3 Målbillede nået                  :milestone, m3, 2029-12-31, 0d
    section Løbende
    INI-06 Arkitekturstyring                   :ini06, 2027-01-04, 2029-12-31
```

## Afhængigheder mellem initiativer

```mermaid
flowchart LR
    INI01["INI-01 Validering"] --> INI03["INI-03 Rammebehov"]
    INI01 --> INI05["INI-05 Krav og løsningsvalg"]
    INI01 --> INI10["INI-10 Datahub og mandatregnskab"]
    INI02["INI-02 Ejerskab"] --> INI04["INI-04 Definitioner"]
    INI02 --> INI05
    INI02 --> INI07["INI-07 Kontrolmodel"]
    INI02 --> INI08["INI-08 Mandatkatalog"]
    INI04 --> INI10
    INI05 --> INI08
    INI08 --> INI09["INI-09 Mandatmotor og<br/>Tilknytningskatalog"]
    INI08 --> INI11["INI-11 Kontrolfunktion"]
    INI07 --> INI11
    INI03 --> INI12["INI-12 Rammemotor"]
    INI08 --> INI12
    INI09 --> INI12
    INI10 --> INI13["INI-13 Rapportering og opfølgning"]
    INI15["INI-15 Tabsordninger valg og kontrol"] --> INI16["INI-16 Tabsordninger i domænet"]
    INI08 --> INI16
    INI09 --> INI16
    INI10 --> INI16
    INI09 --> INI14["INI-14 Fælles rammer og udfasning"]
    INI12 --> INI14
    INI06["INI-06 Arkitekturstyring"] -.-> INI05
    INI06 -.-> INI08
    INI06 -.-> INI10
```

*Stiplede pile: arkitekturgodkendelse, før løsningsvalg og implementering. INI-01 og INI-02 er de mest kritiske. Forsinkes de, forsinkes hele roadmappen.*

## Arkitekturmilepæle og beslutningspunkter

| Milepæl | Indhold | Hvornår |
|---|---|---|
| Godkendt domænearkitektur | Denne pakke er godkendt som baseline | Q1-27 |
| Valideret nuværende situation | Resultat af INI-01 er indarbejdet i [06](06-nuvaerende-situation.md) | Q2-27 |
| Godkendt ejerskab og definitioner | Resultat af INI-02 og INI-04 | Q2–Q3-27 |
| Beslutning om rammestyring | Resultat af INI-03; fastlægger omfanget af INI-12 | Q2-27 |
| Besluttet løsningsstrategi pr. komponent | Resultat af INI-05 med arkitektur- og risikogodkendelse | Q4-27 |
