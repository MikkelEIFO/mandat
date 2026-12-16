---
titel: "Første skridt"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domæneejer, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: ["10-roadmap.md"]
---

# Første skridt – H1-27

Dette dokument beskriver de konkrete skridt i første halvår 2027. De er den første del af fase 1 i roadmappen ([10](10-roadmap.md)) og adresserer de største usikkerheder i kildedokumenterne: uafklaret ejerskab, forskellige løsningsretninger *(KIL-07, KIL-08, KIL-09)* og definitioner, der endnu ikke er ensartede *(KIL-01, KIL-03)*. Formålet er at fjerne usikkerhed og skabe et godkendt grundlag, før der investeres i løsninger.

> **Antagelse (ANT-01):** Ansvarlige roller er foreslået ud fra den nuværende procesansvarsfordeling. Analysis & Strategy er antaget domæneejer, indtil FS-02 er gennemført.

## Skridt

| ID | Hvad | Hvorfor | Ansvarlig rolle | Forventet resultat | Succeskriterium | Initiativ | Tid |
|---|---|---|---|---|---|---|---|
| FS-01 | Validér den nuværende situation og de væsentligste gaps med forretnings-, data- og systemansvarlige, herunder status på igangværende initiativer | Vurderingerne bygger på dokumentation, som kan være ufuldstændig | Domænearkitekt med Business Finance og systemejere | Valideret version af [06](06-nuvaerende-situation.md) og [09](09-gapanalyse.md) samt status på igangværende initiativer | SPM-05, SPM-07 og SPM-08 er besvaret; modenhedstal er bekræftet eller rettet | INI-01 | Jan–apr |
| FS-02 | Fastlæg ejerskab for mandat, regler, tilknytning, rammer og rapporteringsresultater og udpeg ejere for MR-1 til MR-6 | Uden ejere kan regler og definitioner ikke godkendes | Domæneejer med koncernledelsen | Godkendt ejerskabsoversigt | Alle capabilities og informationsobjekter har en navngiven ejer; SPM-01 til SPM-04 er lukket | INI-02 | Jan–maj |
| FS-03 | Afklar hvilke mandater og rammetyper der kræver operationel reservation og disponering | Rammemotoren skal ikke være mere kompleks end behovet | Rammeansvarlig med Analysis & Strategy og forretningsområderne | Behovsanalyse og beslutningsoplæg | Beslutning truffet om omfanget af INI-12; SPM-06 er lukket | INI-03 | Feb–jun |
| FS-04 | Udarbejd fælles definitioner af aktivitet, mandatvolumen, rammeudnyttelse, disponibel ramme og bevilling | Forskellige definitioner giver forskellige tal | Analysis & Politics med Business Finance | Første version af definitionskatalog, godkendt af ejerne | Definitionerne er godkendt og bruges i næste kvartalsrapport | INI-04 | Feb–jun (fortsætter H2) |
| FS-05 | Beskriv forretningsmæssige og kvalitetsmæssige krav til de syv logiske komponenter | Grundlag for at vurdere løsninger | Domænearkitekt med ejerne fra FS-02 | Kravbeskrivelse pr. komponent | Kravene er godkendt af ejerne | INI-05 | Mar–jun |
| FS-06 | Vurdér eksisterende løsninger mod kravene uden forhåndspræference for genbrug, og identificér kandidater til køb, udvikling, omdannelse og udfasning | Løsningsvalg skal ske pr. funktion | Domænearkitekt med systemejere | Vurdering pr. komponent | Påbegyndt i H1; færdig i H2-27 | INI-05 | Maj–okt |
| FS-07 | Koordinér igangværende udvikling inden for mandatrapportering og mandatregnskab med målarkitekturen | Undgå at bygge videre i en retning, der ikke passer til målbilledet | Domænearkitekt med projektledelsen | Aftalt plan for, hvordan igangværende initiativer indgår i INI-10 | Alle igangværende initiativer er vurderet mod principperne i [07](07-arkitekturprincipper.md) | INI-06, INI-10 | Jan–mar |
| FS-08 | Etablér arkitektur- og risikogodkendelse før løsningsvalg og implementering | Sikrer sammenhæng og styring | Domæneejer med arkitekturfunktionen | Fast godkendelsesforløb | Ingen løsningsvalg i domænet uden godkendelse | INI-06 | Jan–mar |
| FS-09 | Gør valget af tabsordning eksplicit i indstillingen, dokumentér den månedlige efterkontrol og fristerne for efterindberetning, og udpeg ejer af tabsordningerne | EIF-tabsordningerne er underudnyttede og udløber i marts 2027 *(KIL-10)* | Tabsordningsansvarlig med SMV og Business Finance | Opdateret indstillingsskabelon og beskrevet kontrol | Alle nye bevillinger har et dokumenteret valg af tabsordning; SPM-14 er lukket | INI-15 | Jan–mar |

## Hurtige gevinster

Små tiltag, der skaber tillid og momentum, mens fundamentet lægges. De kræver ikke nye systemer.

| Tiltag | Gevinst | Lukker delvist |
|---|---|---|
| Gem hver frigivet kvartalsrapport sammen med dens datagrundlag og de anvendte definitioner | Tidligere rapporter kan genskabes og forklares | GAP-09, GAP-10 |
| Før en fælles liste over uafklarede eller tvivlsomme mandattilknytninger med ansvarlig og frist | Synlighed og opfølgning på tvivlstilfælde | GAP-04 |
| Dokumentér de kontroller, der allerede udføres i kvartalsrapporteringen | Første skridt mod en fælles kontrolmodel; viser hvad der faktisk findes | GAP-08 |
| Før en enkel log over beslutninger og opfølgningspunkter fra rapporteringen | Beslutninger følges til afslutning | GAP-10 |
| Registrér kendte mandatændringer med godkendelsesdato og ikrafttrædelsesdato | Første skridt mod gyldigheds- og registreringstid | GAP-01, GAP-09 |
| Før en samlet oversigt over tabsordninger med tabsordningsgiver, tabsdækning og udløbsdato | Overblik og rettidig varsling af udløb | GAP-14 |

## Beslutninger i H1-27

| Beslutning | Træffes af | Hvornår | Grundlag |
|---|---|---|---|
| Godkende domænearkitekturen som baseline | Koncernledelsen efter indstilling fra domæneejer | Q1-27 | Denne pakke |
| Udpege ejer af tabsordningerne | Koncernledelsen | Q1-27 | FS-09 (SPM-14) |
| Afklare, om likviditet pr. mandat hører til domænet, og om domænet skal hedde Mandatrapportering eller Mandatstyring | Domæneejer med koncernledelsen | Q1-27 | SPM-12, SPM-13 |
| Udpege ejere for MR-1 til MR-6 og centrale informationsobjekter | Koncernledelsen | Q2-27 | FS-02 |
| Godkende fælles definitioner af nøgletal | Domæneejer og capability-ejere | Q2-27 | FS-04 |
| Beslutte omfanget af operationel rammestyring | Domæneejer med forretningsområderne | Q2-27 | FS-03 |
| Godkende tilgangen med løsningsvalg pr. komponent efter arkitektur- og risikogodkendelse | Koncernledelsen | Q2-27 | FS-05, FS-08 |

## Tidsforløb

```mermaid
timeline
    title Første skridt H1-27
    Januar : FS-01 Validering starter : FS-02 Ejerskab starter : FS-07 Koordinering : FS-08 Arkitekturgodkendelse etableres : FS-09 Tabsordninger
    Februar : FS-03 Behov for rammestyring : FS-04 Fælles definitioner
    Marts : FS-05 Krav til komponenter : Godkendt domænearkitektur : FS-09 afsluttet før EIF-tabsordningerne udløber
    April : FS-01 afsluttet
    Maj : FS-02 afsluttet : FS-06 Vurdering af løsninger starter
    Juni : FS-03 beslutning : FS-04 første version godkendt : FS-05 afsluttet
```

```mermaid
flowchart LR
    FS08["FS-08 Arkitektur-<br/>godkendelse"] --> FS06
    FS01["FS-01 Validering"] --> FS03["FS-03 Rammebehov"]
    FS01 --> FS05["FS-05 Krav"]
    FS02["FS-02 Ejerskab"] --> FS04["FS-04 Definitioner"]
    FS02 --> FS05
    FS05 --> FS06["FS-06 Vurdering<br/>af løsninger"]
    FS01 --> FS07["FS-07 Koordinering"]
    FS09["FS-09 Tabsordninger"]
```

*FS-01 og FS-02 er forudsætninger for de øvrige skridt og bør startes først. FS-09 er uafhængig og haster på grund af udløbet af EIF-tabsordningerne.*
