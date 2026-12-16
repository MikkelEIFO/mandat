---
titel: "Gapanalyse"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domænearkitekt, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: ["06-nuvaerende-situation.md", "08-maalbillede.md"]
---

# Gapanalyse

Dette dokument beskriver forskellen mellem den nuværende situation ([06](06-nuvaerende-situation.md)) og målbilledet ([08](08-maalbillede.md)). Hvert gap knyttes til de udfordringer, det stammer fra, og lukkes af initiativer i roadmappen ([10](10-roadmap.md)).

Vurderingen er kvalitativ og foreløbig og skal valideres med forretnings-, data- og systemansvarlige (FS-01).

## Gaps

**Prioritet:** P1 = skal lukkes først, P1-afklaring = behovet skal afklares først, P2 = lukkes efter P1.

| ID | Gap | Type | Påvirkede elementer | Forretningsmæssig konsekvens hvis ikke lukket | Prioritet |
|---|---|---|---|---|---|
| GAP-01 | Kontrolleret livscyklus for mandater: versioner, konsekvensanalyse, godkendelse og planlagt ikrafttrædelse | Capability / proces | MR-1, PRO-01, INF-02; UDF-02 | Ændringer anvendes uden kontrol og overblik over konsekvenser | P1 |
| GAP-02 | Fælles, autoritativt og versioneret regelgrundlag uden for rapporteringen | Information / system | MR-1.3, MR-2.1, INF-04, SYS-13; UDF-01 | Regler anvendes forskelligt og kan ikke bruges, når aftaler indgås | P1 |
| GAP-03 | Operationel berettigelse, beslutning og tilknytning som selvstændig forretningsfunktion | Capability / system | MR-2, PRO-02, INF-09, INF-10; UDF-01, UDF-03 | Forkert henføring og fejl i mandatvolumen | P1 |
| GAP-04 | Håndtering af uafklarede tilknytninger og fordeling på flere mandater | Proces / information | MR-2.3, MR-2.4, INF-10; UDF-03 | Aftaler står uafklarede uden opfølgning; dobbelttælling | P1 |
| GAP-05 | Operationel rammestyring: validering, reservation, disponering og frigivelse | Capability / system | MR-3, PRO-03, INF-11; UDF-04 | Risiko for dispositioner ud over rammen | P1-afklaring |
| GAP-06 | Fælles definitioner og reproducerbare opgørelser af aktivitet, mandatvolumen og rammeudnyttelse | Information / proces | MR-4.1 til MR-4.3, MR-4.6, INF-12; UDF-05 | Modstridende nøgletal og manuelle afstemninger | P1 |
| GAP-07 | Mandatregnskab: resultatopgørelse og balance pr. mandat | Capability | MR-4.4, INF-13; UDF-05 | Behovet for økonomisk overblik pr. mandat dækkes ikke | P1 |
| GAP-08 | Fælles kontrolmodel, uafhængig kontrol og revisionsspor | Capability / proces / system | MR-5, PRO-05, INF-14; UDF-07 | Fejl opdages sent; forvaltningen kan ikke dokumenteres | P1 |
| GAP-09 | Historik med gyldighedstid og registreringstid på tværs | Information | INF-02 til INF-16, INF-19, INF-20; UDF-06 | Tidligere beslutninger og rapporter kan ikke efterprøves | P1 |
| GAP-10 | Rapporteringskravstyring, beslutningsopfølgning og rapportversionering | Capability / proces | MR-6.5, MR-6.6, MR-6.8, INF-15, INF-17; UDF-10 | Krav og beslutninger følges ikke til afslutning | P2 |
| GAP-11 | Entydigt forretnings-, data- og systemejerskab | Forretning | Alle capabilities og INF-objekter; UDF-09 | Ingen godkender regler og definitioner; uklart hvad der er gældende | P1 |
| GAP-12 | Understøttede processer i stedet for regneark, præsentationer og mail | Proces / system | MR-1, MR-4, MR-6, SYS-12; UDF-08 | Sårbarhed over for nøglepersoner og fejl | P2 |
| GAP-13 | Arkitekturstyring af igangværende og nye initiativer | Forretning / governance | Alle; UDF-11 | Investeringer, der ikke passer til målbilledet | P1 |
| GAP-14 | Systematisk understøttelse af tabsordninger: forvaltning, eksplicit valg ved bevilling, efterkontrol, indberetning og opgørelse af tabsdækning pr. tabsordning | Capability / proces / information | MR-1.10, MR-2.7, MR-4.10, MR-5.10, MR-6.9, PRO-07, INF-18 til INF-20; UDF-12 | Tabt tabsdækning, overskredne indberetningsfrister og manglende overblik over tabsordningernes værdi | P1 |

```mermaid
quadrantChart
    title Gaps efter forretningsværdi og kompleksitet
    x-axis Lav kompleksitet --> Høj kompleksitet
    y-axis Lav forretningsværdi --> Høj forretningsværdi
    quadrant-1 Store og vigtige indsatser
    quadrant-2 Hurtige gevinster
    quadrant-3 Kan vente
    quadrant-4 Overvej nøje
    GAP-01: [0.55, 0.85]
    GAP-02: [0.60, 0.90]
    GAP-03: [0.75, 0.88]
    GAP-04: [0.45, 0.65]
    GAP-05: [0.85, 0.60]
    GAP-06: [0.35, 0.85]
    GAP-07: [0.65, 0.70]
    GAP-08: [0.60, 0.80]
    GAP-09: [0.70, 0.75]
    GAP-10: [0.30, 0.45]
    GAP-11: [0.20, 0.92]
    GAP-12: [0.40, 0.40]
    GAP-13: [0.15, 0.70]
    GAP-14: [0.30, 0.68]
```

*Placeringerne er kvalitative arkitekturvurderinger. GAP-11, GAP-13 og GAP-06 har høj værdi og lav kompleksitet og er derfor naturlige første skridt. Det samme gælder den første del af GAP-14, som kan lukkes med en ændret arbejdsgang (INI-15). GAP-05 er kompleks, og værdien afhænger af behovsafklaringen.*

## Sporbarhed fra udfordring til gap

| Udfordring | Gaps |
|---|---|
| UDF-01 | GAP-02, GAP-03 |
| UDF-02 | GAP-01 |
| UDF-03 | GAP-03, GAP-04 |
| UDF-04 | GAP-05 |
| UDF-05 | GAP-06, GAP-07 |
| UDF-06 | GAP-09 |
| UDF-07 | GAP-08 |
| UDF-08 | GAP-12 |
| UDF-09 | GAP-11 |
| UDF-10 | GAP-10 |
| UDF-11 | GAP-13 |
| UDF-12 | GAP-14 |

## Gaps i systemlandskabet

Vurderingen af, hvordan nuværende løsninger passer ind i målbilledet. Vurderingen er en retning, ikke et produktvalg (PRI-01).

**Besluttet 2026-12-16:** Dataverse udfases. Mandatkataloget og Tilknytningskataloget får hver sin database, og de operationelle data afleveres derfra til data fabric, som er grundlaget for analyse og rapportering. Beslutningen lukker SPM-09.

| Nuværende løsning | Rolle i målbilledet | Vurdering |
|---|---|---|
| SYS-01 Mandat App | Ingen; brugerfladen til mandater erstattes som led i Mandatkataloget, som KIL-07 også foreslår | Udfases |
| SYS-02 Dataverse | Ingen. Mandatstamdata og mappingregler flyttes til databaser for Mandatkataloget og Tilknytningskataloget, i tråd med den dedikerede database, som KIL-07 foreslår | Udfases |
| SYS-13 Mappingregler | Reglerne erstattes af eller ombygges til Mandatmotor; tilknytningerne flyttes til Tilknytningskatalog | Sandsynlig udfasning |
| SYS-03 Dataplatform (EIFObi) | Data fabric: modtager de operationelle data fra katalogerne og er grundlaget for Mandatdatahub, analyse og rapportering, uden ansvar for regler og beslutninger. Data fabric er EIFOs fælles dataplatform, som kildedokumenterne kalder EIFObi | Bevares med ændret ansvar |
| SYS-04 Rapporteringsmodeller | Beregning og præsentation ud fra domænets beslutninger | Bevares |
| SYS-12 Excel-baseret logik | Ingen central rolle | Udfases som autoritativ logik |
| SYS-12 Mailbaseret processtyring | Kommunikation, ikke procesmotor | Omdannes |
| SYS-08 MEGA | Autoritativ kilde for finansielle hændelser | Bevares |
| SYS-09 Calypso | Kilde til forretningsfakta sammen med MEGA | Bevares |
| SYS-05 BEC / LORA, SYS-06 FRIDA, SYS-07 FIONA / eFront | Aftalekilder | Bevares |
| SYS-10 CRM | Henter mandatoplysninger fra katalogerne i stedet for at have sit eget mandatfelt uden forbindelse (KIL-08) | Omdannes |
| SYS-11 SharePoint / EIFOrum | Dokumentdeling og formidling | Bevares |
| Spredte manuelle kontroller | Kontrol- og revisionsfunktion | Ny eller væsentligt ændret funktionalitet |
| Periodiske rammeopgørelser | Resultat af operationelle rammebeslutninger | Omdannes |

```mermaid
flowchart LR
    subgraph BEHOLD["Bevares"]
        B1["Aftale- og finanskilder"]
        B2["Rapporteringsmodeller"]
        B3["SharePoint / EIFOrum"]
    end
    subgraph AENDRE["Bevares med ændret ansvar eller omdannes"]
        T1["Dataplatform (EIFObi)<br/>som data fabric"]
        T3["Mailbaseret processtyring"]
        T4["Periodiske rammeopgørelser"]
        T5["CRM"]
    end
    subgraph UDFAS["Udfases"]
        U1["Mappingregler"]
        U3["Mandat App"]
        U2["Excel som autoritativ logik"]
        U4["Dataverse"]
    end
    subgraph NY["Ny funktionalitet"]
        N1["Mandatmotor"]
        N4["Tilknytningskatalog"]
        N2["Rammemotor"]
        N3["Kontrol- og revisionsfunktion"]
        N5["Database pr. katalog"]
    end
    classDef behold fill:#d4edda,stroke:#2a7,color:#000;
    classDef aendre fill:#fff3cd,stroke:#b90,color:#000;
    classDef udfas fill:#f8d7da,stroke:#a33,color:#000;
    classDef ny fill:#cce5ff,stroke:#06c,color:#000;
    class B1,B2,B3 behold;
    class T1,T3,T4,T5 aendre;
    class U1,U2,U3,U4 udfas;
    class N1,N2,N3,N4,N5 ny;
```

*De store aftale- og finanssystemer bevares. Det største behov ligger i et egentligt mandatdomæne: Mandatkatalog, Mandatmotor, Tilknytningskatalog, Rammemotor og Kontrolfunktion. Mandatkataloget kan genbruge eksisterende data, men Mandat App og Dataverse udfases (KIL-06, KIL-07). Katalogerne har egne databaser og afleverer deres data til data fabric.*
