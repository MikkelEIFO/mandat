---
titel: "Læsevejledning"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domænearkitekt, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: []
---

# Læsevejledning

Denne pakke beskriver domænearkitekturen for **Mandatrapportering** i EIFO: hvad domænet skal kunne, hvilken information det forvalter, hvordan arbejdet hænger sammen, hvor vi står i dag, hvor vi vil hen inden for tre år (2027–2029), og hvordan vi kommer derhen. Pakken er skrevet til ledelse, forretningsansvarlige og arkitekter og holder sig bevidst på et forretningsmæssigt abstraktionsniveau.

Pakken består af selvstændige dokumenter, der læses i sammenhæng, men vedligeholdes hver for sig.

## Formål og grundlag

Formålet er at give et samlet, efterprøveligt arkitekturgrundlag for beslutninger om EIFOs mandatområde: politiske mandater, bevillinger, aktivitet, rammeudnyttelse, kontrol og opfølgning.

Pakken bygger på EIFOs egne dokumenter om mandatområdet. De står i kilderegistret nedenfor og henvises til som *(KIL-01)* osv.

Udsagn om, hvordan EIFO arbejder i dag, har en kildehenvisning. Udsagn uden kildehenvisning er arkitekturvalg i pakken: capability-model, informationsmodel, principper, målbillede og roadmap. Hvor kilderne ikke rækker, er der gjort tydeligt markerede antagelser, som samles i [11-antagelser-risici-og-aabne-spoergsmaal.md](11-antagelser-risici-og-aabne-spoergsmaal.md) sammen med de steder, hvor kilderne er indbyrdes forskellige.

### Kilderegister

| ID | Dokument | Type og dato | Bruges til |
|---|---|---|---|
| KIL-01 | Arbejdsbeskrivelse for mandatrapportering | Arbejdsbeskrivelse, Analysis & Strategy, juni 2026 | Rapporteringens indhold, proces, roller, begreber og opgørelsesmetoder |
| KIL-02 | Arbejdsbeskrivelse for udbetaling af mandatmidler til EIFO | Arbejdsbeskrivelse, Analysis & Strategy, juni 2026 | Udbetaling af bevilgede midler og roller hos Analysis & Strategy, Business Operations og Treasury |
| KIL-03 | EIFO mandatrapportering, 2. kvartal 2026 | Kvartalsrapport | Mandatoverblik, bevillingstyper, faktabokse, definitioner og lukkede ordninger |
| KIL-04 | Mandater (informationsside om mandatoverblikket på EIFOrum) | Intranetside, december 2026 | Definition af mandat og formålet med rapporteringen |
| KIL-05 | Behovsliste vedr. mandater og tabsmandater | Arbejdsark | Rapporterings- og informationsbehov |
| KIL-06 | Mandat App – et As-Is billede | Præsentation, oktober 2026 | Observationer og konsekvenser for den nuværende løsning |
| KIL-07 | Mandat 2.0 – et To-Be billede | Præsentation, oktober 2026 | Forretningsobjekt, capabilities, idéskitse til målarkitektur og trinvis plan |
| KIL-08 | Mandatprojekt – data proces overblik AS-IS | Præsentation | Dataflow for mandatrapportering og mandatregnskab, indhold i Mandat App og projektplan 2026–2027 |
| KIL-09 | EA Board – Mandat – løsningsforslag | Præsentation, version 1.07 | Tidligere løsningsforslag for mandatstamdata, mapping og mandatdimension |
| KIL-10 | Ny indsats på tabsordninger | Præsentation | Anvendelse og kontrol af tabsordninger i SMV |
| KIL-11 | Mappingregler med bevillingstyper og udtræk af mandatmapping | Dataudtræk, december 2026 | Opbygningen af mappingreglerne: bevillingstype, produktgruppe, regel for mandatvolumen og kildesystemernes kendetegn |
| KIL-12 | Historisk bevilling – mandatfelter | Dataudtræk til Finans | Bevillingshistorik pr. mandat og bevillingstype samt mandatdimensionen |
| KIL-13 | Referencearkitektur | EIFOs fælles arkitekturbeskrivelse med oversigt over arkitekturplanerne | Ramme for de logiske systemlandskaber i 06 og 08 |

KIL-06 til KIL-09 er arbejdsoplæg og løsningsforslag. De bruges som dokumentation af observationer og retninger, ikke som besluttede løsninger. Dataudtrækkene (KIL-11 og KIL-12) bruges kun til at beskrive struktur, ikke enkelte tal. KIL-13 er EIFOs fælles referencearkitektur og ikke et dokument om mandatområdet; den bruges som ramme for placering af systemer og komponenter. Pakken gengiver ingen kundeoplysninger.

## Dokumentoversigt

| Fil | Indhold | Ejer (rolle) |
|---|---|---|
| [00-laesevejledning.md](00-laesevejledning.md) | Denne vejledning | Domænearkitekt |
| [01-sammenfatning.md](01-sammenfatning.md) | Kort sammenfatning til ledelse og øvrige interessenter: udfordring, retning, vej derhen og beslutninger | Domæneejer |
| [02-domaenebeskrivelse.md](02-domaenebeskrivelse.md) | Formål, afgrænsning, interessenter og drivere | Domæneejer |
| [03-capabilities.md](03-capabilities.md) | Capability-model niveau 0–2 med modenhed | Domænearkitekt |
| [04-informationsobjekter.md](04-informationsobjekter.md) | Konceptuel informationsmodel og ejerskab | Domænearkitekt / informationsejere |
| [05-processer.md](05-processer.md) | De syv overordnede forretningsflows | Procesansvarlig |
| [06-nuvaerende-situation.md](06-nuvaerende-situation.md) | Forretning og systemlandskab i dag, udfordringer | Domænearkitekt |
| [07-arkitekturprincipper.md](07-arkitekturprincipper.md) | Principper, der styrer bevægelsen mod målet | Domænearkitekt |
| [08-maalbillede.md](08-maalbillede.md) | Forretning, information og logisk systemlandskab i 2029 | Domænearkitekt |
| [09-gapanalyse.md](09-gapanalyse.md) | Forskellen mellem i dag og målbilledet | Domænearkitekt |
| [10-roadmap.md](10-roadmap.md) | Initiativer, faser og afhængigheder 2027–2029 | Domæneejer |
| [10a-foerste-skridt.md](10a-foerste-skridt.md) | Konkrete skridt i H1-27 | Domæneejer |
| [11-antagelser-risici-og-aabne-spoergsmaal.md](11-antagelser-risici-og-aabne-spoergsmaal.md) | Antagelser, risici, åbne spørgsmål og forskelle mellem kilderne og pakkens valg | Domænearkitekt |
| [12-begrebsliste.md](12-begrebsliste.md) | Definitioner af alle begreber | Domænearkitekt |

## Anbefalet læserækkefølge

| Læser | Rækkefølge |
|---|---|
| **Ledelse** | 01 → 10a → 10 → 09 |
| **Forretning** | 01 → 02 → 03 → 05 → 06 → 08 → 10a |
| **Arkitekter** | Hele pakken i nummerorden, med 12 som opslagsværk |

## Sådan hænger dokumenterne sammen

Pilene viser, hvilke dokumenter der bygger på hvilke.

```mermaid
flowchart LR
    D02["02 Domænebeskrivelse"] --> D03["03 Capabilities"]
    D03 --> D04["04 Informationsobjekter"]
    D03 --> D05["05 Processer"]
    D04 --> D05
    D03 --> D06["06 Nuværende situation"]
    D04 --> D06
    D05 --> D06
    D02 --> D07["07 Principper"]
    D06 --> D08["08 Målbillede"]
    D07 --> D08
    D06 --> D09["09 Gapanalyse"]
    D08 --> D09
    D09 --> D10["10 Roadmap"]
    D10 --> D10A["10a Første skridt"]
    D10 --> D01["01 Sammenfatning"]
    D11["11 Antagelser og risici"] -.-> D06
    D11 -.-> D10
    D12["12 Begrebsliste"] -.-> D03
```

*Fuldt optrukne pile: indholdsmæssig afhængighed. Stiplede pile: tværgående opslag.*

## ID-system

Alle centrale elementer har et fast ID, der defineres ét sted og refereres alle andre steder. Det gør det muligt at opdatere ét dokument uden at bryde sporbarheden.

| Element | ID-format | Defineres i |
|---|---|---|
| Capability | `MR-1` (niveau 1), `MR-1.1` (niveau 2) | 03 |
| Informationsobjekt | `INF-01` | 04 |
| Proces | `PRO-01` | 05 |
| Udfordring | `UDF-01` | 06 |
| System, nuværende | `SYS-01` til `SYS-13` | 06 |
| Logisk komponent, målbillede | `SYS-20` til `SYS-26` | 08 |
| Princip | `PRI-01` | 07 |
| Gap | `GAP-01` | 09 |
| Initiativ | `INI-01` | 10 |
| Første skridt | `FS-01` | 10a |
| Antagelse / risiko / åbent spørgsmål | `ANT-01` / `RIS-01` / `SPM-01` | 11 |
| Kildedokument | `KIL-01` | 00 |

Capabilities har præfikset MR for Mandatrapportering i stedet for et generisk format.

Sporbarheden går fra udfordring til initiativ:

```mermaid
flowchart LR
    UDF["Udfordring UDF"] --> GAP["Gap GAP"]
    GAP --> INI["Initiativ INI"]
    INI --> FS["Første skridt FS"]
    CAP["Capability MR"] --> GAP
    PRI["Princip PRI"] --> INI
```

## Vedligeholdelse

- Hvert dokument har én ejer og egen version i metadata. Opdatér `version` og `sidst_opdateret` ved hver ændring.
- Nye elementer får næste ledige ID. ID'er genbruges aldrig; udgåede elementer markeres som *udgået*.
- Ændres et ID's betydning, opdateres alle dokumenter, der refererer til det. Søg på ID'et i hele pakken.
- Antagelser og åbne spørgsmål lukkes i fil 11 med dato og beslutning, og de berørte dokumenter opdateres.
- Statusforløb: *Udkast* → *Til review* → *Godkendt*.
