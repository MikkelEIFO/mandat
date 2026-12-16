---
titel: "Processer"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Procesansvarlig, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: ["03-capabilities.md", "04-informationsobjekter.md"]
---

# Processer

Dette dokument beskriver de syv overordnede forretningsflows, der viser, hvordan capabilities ([03](03-capabilities.md)) og informationsobjekter ([04](04-informationsobjekter.md)) arbejder sammen. Hvert flow har én primær capability. Flowene er pakkens forslag på et overordnet niveau. KIL-07 opdeler arbejdet i tre proceskategorier, som flowene dækker: nye aftaler (flow 2 og 3), efterbehandling (flow 4 og 5) og compliance, rapportering og økonomistyring (flow 1, 4 og 6). Flow 7 om tabsordninger går på tværs af alle tre.

Faserne beskriver de nødvendige forretningsmæssige trin, ikke en fast rækkefølge. Vurderinger, beslutninger og kontroller kan ske på forskellige tidspunkter efter forretningens behov.

**Sådan læses diagrammerne:** De fleste procesdiagrammer er delt i to rækker. Den øverste række læses fra venstre mod højre, og den nederste fra højre mod venstre, så forløbet slår et sving. Den første række slutter med pilen ned til anden række, og rollen står i kursiv, hvor den er vigtig.

> **Bemærk:** Flowene beskriver målbilledets processer. Kun dele af flow 4 og 6 svarer til en dokumenteret, eksisterende arbejdsgang, nemlig kvartalsrapporteringen *(KIL-01)*, og for flow 1 udbetalingen af bevilgede midler *(KIL-02)*. Kendte problemer i dag er angivet pr. flow med henvisning til udfordringerne i [06](06-nuvaerende-situation.md).

## Proceskort

```mermaid
flowchart TB
    subgraph EXT["Eksterne grænseflader"]
        direction TB
        E1["Politiske bevillings-<br/>beslutninger<br/><i>til PRO-01</i>"]
        E2["Juridisk fortolkning<br/><i>til PRO-01</i>"]
        E5["Hjemtagning og<br/>likviditet<br/><i>til PRO-01</i>"]
        E3["Kredit- og investerings-<br/>beslutninger<br/><i>til PRO-02 og PRO-07</i>"]
        E4["Bogføring og<br/>nedskrivninger<br/><i>til PRO-04 og PRO-07</i>"]
    end
    subgraph KERNE["Kerneflows"]
        direction LR
        P1["PRO-01<br/>Mandatets livscyklus<br/>MR-1"] --> P2["PRO-02<br/>Mandattilknytning<br/>MR-2"]
        P2 --> P3["PRO-03<br/>Rammestyring<br/>MR-3"]
        P3 --> P4["PRO-04<br/>Mandatrapportering<br/>MR-4"]
        P1 --> P7["PRO-07<br/>Tabsordninger<br/>MR-2"]
        P7 -->|tabsdækning| P4
    end
    subgraph STYRING["Styrings- og opfølgningsflows"]
        direction RL
        P5["PRO-05<br/>Mandatkontrol<br/>MR-5<br/><i>kontrollerer alle flows</i>"] -->|væsentlige afvigelser| P6["PRO-06<br/>Mandatopfølgning<br/>MR-6"]
        P6 -->|ændringsbehov| X["Ændringer gennemføres<br/>i PRO-01 til PRO-04"]
    end
    EXT -->|input| KERNE
    KERNE -->|rapporter og resultater| STYRING
```

*Kerneflows skaber og anvender mandatinformation. Kontrol går på tværs. Opfølgning kan føre til ændringer i mandatet, som gennemføres i PRO-01. Eksterne afhængigheder er grænseflader, ikke egne flows.*

## Oversigt

| ID | Flow | Formål | Trigger | Resultat | Primær capability | Understøttende |
|---|---|---|---|---|---|---|
| PRO-01 | Mandatets livscyklus | Etablere, godkende, aktivere, vedligeholde og afslutte mandater kontrolleret og sporbart | Nyt mandat, bevillingsændring eller ændringsbehov | Gældende, versioneret mandat | MR-1 | MR-2, MR-3, MR-5, MR-6 |
| PRO-02 | Mandattilknytning | Vurdere, beslutte, registrere og vedligeholde aftalers tilknytning til mandater | Ny eller ændret aftale, ændret regel eller konstateret fejl | Valideret og historiseret tilknytning | MR-2 | MR-1, MR-3, MR-5 |
| PRO-03 | Rammestyring | Opgøre, validere og styre anvendelsen af mandatrammer | Disposition, ændring eller periodisk opfølgning | Opdateret rammestatus og dokumenterede dispositioner | MR-3 | MR-1, MR-2, MR-4, MR-5 |
| PRO-04 | Mandatrapportering | Producere konsistente, efterprøvelige opgørelser og rapporteringsleverancer | Rapporteringsperiode eller behov | Godkendt rapporteringsleverance | MR-4 | MR-1, MR-2, MR-3, MR-5, MR-6 |
| PRO-05 | Mandatkontrol | Sikre, at mandater forvaltes, anvendes og rapporteres korrekt | Kontrolplan, hændelse eller mistanke om fejl | Dokumenteret og afsluttet kontrol | MR-5 | MR-1 til MR-4, MR-6 |
| PRO-06 | Mandatopfølgning | Følge op på rapportering og koordinere beslutninger og ændringer | Rapportering, afvigelse, henvendelse eller nyt krav | Dokumenteret og afsluttet opfølgning | MR-6 | MR-1 til MR-5 |
| PRO-07 | Tabsordninger | Sikre, at aftaler omfattes af de relevante tabsordninger, og opgøre tabsdækningen | Ny tabsordning, bevilling af aftale, periodisk efterkontrol eller indberetningsfrist | Registreret tilknytning, indberetning og tabsdækningsopgørelse | MR-2 | MR-1, MR-4, MR-5, MR-6 |

## PRO-01 Mandatets livscyklus

**Aktører:** mandatejer, Analysis & Strategy, Analysis & Politics, intern godkender. **Informationsobjekter:** INF-01 til INF-07. **Kendte problemer i dag:** UDF-02, UDF-06, UDF-09.

| Fase | Indhold | Resultat |
|---|---|---|
| 1. Identifikation og initiering | Registrere nyt mandat eller ændringsbehov | Mandatudkast |
| 2. Kvalificering og definition | Fastlægge formål, vilkår, regler, bevillinger og rammer | Klar mandatdefinition |
| 3. Konsekvensanalyse | Vurdere påvirkning af tilknytninger, rammer, opgørelser og kontroller (MR-1.9) | Dokumenteret konsekvens |
| 4. Godkendelse | Intern godkendelse med dokumenteret beslutningsgrundlag | Godkendt mandatversion |
| 5. Ikrafttrædelse og anvendelse | Aktivere versionen på den fastsatte dato | Gældende mandat |
| 6. Ændring, lukning og historisering | Ny version ved ændring; lukke for ny aktivitet, afvikle og afslutte | Afsluttet eller ny version; historik bevaret |

**Afgrænsning:** Opfølgning (PRO-06) kan identificere ændringsbehov, men PRO-01 gennemfører ændringen. Godkendelse og ikrafttrædelse er forskellige hændelser, og ændringer i et mandat må ikke automatisk ændre eksisterende tilknytninger.

```mermaid
flowchart TB
    subgraph R1["Fra behov til godkendelse"]
        direction LR
        A["Initiering"] --> B["Kvalificering"]
        B --> C["Konsekvensanalyse"]
        C --> D{"Godkendt?"}
        D -->|nej| B
    end
    subgraph R2["Fra ikrafttrædelse til afslutning"]
        direction RL
        E["Ikrafttrædelse<br/>på fastsat dato"] --> F["Anvendelse"]
        F --> G["Lukket for ny aktivitet"]
        G --> H["Under afvikling"]
        H --> I["Afsluttet"]
        F -.->|ændringsbehov| X["Ny kvalificering<br/>i første række"]
    end
    R1 -->|ja: godkendt| R2
```

## PRO-02 Mandattilknytning

**Aktører:** forretningsområder, tilknytningsansvarlig, mandatejer ved tvivl. **Informationsobjekter:** INF-02, INF-04, INF-05, INF-08 til INF-11, INF-21. **Kendte problemer i dag:** UDF-01, UDF-03, UDF-06.

| Fase | Indhold | Resultat |
|---|---|---|
| 1. Identifikation | Finde relevante mandater ud fra produkt, formål, målgruppe og regler | Mulige mandater |
| 2. Berettigelsesvurdering | Vurdere aftalen mod mandatets gældende vilkår | Berettiget, ikke berettiget eller kræver afklaring |
| 3. Beslutning | Vælge et eller flere mandater og fordeling; dokumentere grundlaget | Besluttet tilknytning |
| 4. Registrering | Etablere tilknytning og eventuel fordeling | Registreret tilknytning |
| 5. Uafklarede tilknytninger og undtagelser | Registrere, tildele ansvar og følge op til beslutning | Afklaret tilknytning |
| 6. Ændring og ophør | Ændre eller afslutte tilknytningen med historik | Opdateret tilknytning |

**Afgrænsning:** Berettigelse og tilknytning er adskilte. Rammevalidering leveres af PRO-03. Tilknytningen kan ske automatisk, når reglerne giver et entydigt svar, ved manuel beslutning, når flere mandater er mulige, eller ved efterfølgende afklaring.

```mermaid
flowchart TB
    subgraph R1["Fra aftale til beslutning"]
        direction LR
        A["Aftale oprettes<br/>eller ændres<br/><i>forretningsområdet</i>"] --> B["Identificér<br/>relevante mandater"]
        B --> C{"Regler entydige?"}
        C -->|ja| D["Automatisk<br/>tilknytning"]
        C -->|nej| E["Manuel beslutning<br/>og fordeling"]
        C -->|kan ikke afgøres| F["Uafklaret:<br/>registrér og følg op"]
        F --> E
    end
    subgraph R2["Fra beslutning til registrering"]
        direction RL
        H["Rammevalidering<br/>efter mandatets regler<br/><i>PRO-03</i>"] --> G["Registrér og<br/>historisér"]
    end
    R1 -->|tilknytning besluttet| R2
```

## PRO-03 Rammestyring

**Aktører:** rammeansvarlig, forretningsområder, Analysis & Strategy. **Informationsobjekter:** INF-03 til INF-07, INF-10 til INF-12. **Kendte problemer i dag:** UDF-04.

| Fase | Indhold | Resultat |
|---|---|---|
| 1. Rammegrundlag | Identificere gældende rammer, bevillinger og regler | Gældende rammegrundlag |
| 2. Rammeopgørelse | Opgøre udnyttet, reserveret og disponibel kapacitet | Aktuel rammestatus |
| 3. Rammevalidering | Kontrollere en konkret disposition mod relevante rammer | Valideringsresultat |
| 4. Reservation og disponering | Reservere eller disponere kapacitet efter mandatets regler | Registreret disposition |
| 5. Ændring og frigivelse | Justere, annullere eller frigive kapacitet | Opdateret rammestatus |
| 6. Overvågning og opfølgning | Følge udviklingen og identificere afvigelser | Dokumenteret opfølgning |

**Afgrænsning:** En vellykket validering er ikke en reservation. Kapacitet frigives ikke automatisk, fordi en aftale afsluttes; det afhænger af mandatets regler. Omfanget skal stå i forhold til det bekræftede behov for operationel rammestyring (SPM-06). Fase 3 til 5 gælder kun for mandater, hvor det behov bekræftes, fordi rammedispositioner er et betinget objekt (ANT-11).

```mermaid
flowchart LR
    V["Valideret"] --> R["Reserveret"]
    R --> D["Disponeret"]
    R -->|udløb eller annullering| F["Frigivet"]
    D -->|justering| D
    D -->|reduktion, tilbagebetaling<br/>hvis reglerne tillader| F
    V -->|ingen videre handling| X["Ingen disposition"]
```

*Overgange mellem en dispositions tilstande. Hvilke overgange der gælder, og hvornår, bestemmes af mandatets regler.*

## PRO-04 Mandatrapportering

**Aktører:** Business Finance (tal og figurer), Analysis & Politics (mandatbeskrivelser og samlet kvalitetssikring), Analysis & Strategy (overordnet ansvar), CPRO (godkendelse). **Informationsobjekter:** INF-01 til INF-16, INF-20 til INF-22. **Kendte problemer i dag:** UDF-05, UDF-06, UDF-08.

| Fase | Indhold | Resultat |
|---|---|---|
| 1. Rapporteringsgrundlag | Fastlægge periode, krav, modtagere og mandater | Afgrænset rapporteringsbehov |
| 2. Datagrundlag | Sammenstille mandat-, aftale-, bevillings- og finansielle oplysninger | Konsolideret datagrundlag |
| 3. Mandatopgørelse | Beregne aktivitet, mandatvolumen, rammeudnyttelse og mandatregnskab | Periodebestemte opgørelser |
| 4. Kvalitetssikring | Kontrollere datakvalitet, beregninger og afstemninger | Kontrolleret grundlag |
| 5. Rapportproduktion | Sammenstille nøgletal, mandatbeskrivelser og bemærkninger | Færdig leverance |
| 6. Godkendelse og frigivelse | Godkende og frigive til modtagere | Godkendt rapporteringsleverance |

**Afgrænsning:** Flowet skal kunne håndtere historiske korrektioner og nye rapportversioner uden at overskrive de oprindelige leverancer. Kvartalsrapportering, mandatregnskab og ad hoc-rapportering følger samme flow med forskellige krav.

```mermaid
flowchart TB
    subgraph R1["Grundlag og opgørelse"]
        direction LR
        A1["Rapporteringsgrundlag<br/><i>Analysis & Strategy</i>"] --> B2["Datagrundlag<br/><i>Business Finance</i>"]
        B2 --> B3["Opgørelser og figurer<br/><i>Business Finance</i>"]
        B3 --> K4["Kontroller og afstemninger<br/><i>Kontrol</i>"]
        K4 -->|afvigelse| B3
    end
    subgraph R2["Færdiggørelse og godkendelse"]
        direction RL
        A5["Mandatbeskrivelser og<br/>samlet kvalitetssikring<br/><i>Analysis & Politics</i>"] --> G6["Godkendelse<br/><i>CPRO</i>"]
        G6 -->|frigivet| OUT["Til formidling<br/>PRO-06"]
    end
    R1 -->|kontrolleret| R2
```

*Roller i dag ifølge arbejdsbeskrivelsen for mandatrapportering (KIL-01). Kontrol vises som selvstændigt trin for at vise målbilledets adskillelse.*

## PRO-05 Mandatkontrol

**Aktører:** kontrolansvarlig, uafhængig kontrollant, ansvarlige for de kontrollerede capabilities. **Informationsobjekter:** INF-02, INF-04, INF-08 til INF-16, INF-18 til INF-20, INF-22. **Kendte problemer i dag:** UDF-07.

| Fase | Indhold | Resultat |
|---|---|---|
| 1. Kontrolbehov | Identificere krav ud fra vilkår, risiko og væsentlighed | Defineret kontrolbehov |
| 2. Kontrolplanlægning | Fastlægge type (operationel, efterkontrol, uafhængig), omfang, ansvar og tidspunkt | Kontrolplan |
| 3. Kontrolgennemførelse | Udføre kontrollen på det oprindelige grundlag | Gennemført kontrol |
| 4. Kontroldokumentation | Registrere grundlag, regelversion, resultat og afvigelser | Kontrolresultat |
| 5. Afvigelseshåndtering | Vurdere afvigelser og overdrage korrektion til ansvarlig capability | Afklaret afvigelse |
| 6. Opfølgning og afslutning | Efterkontrollere korrektionen og afslutte | Afsluttet kontrol |

**Afgrænsning:** Kontrol, korrektion og efterkontrol holdes adskilt. MR-5 kontrollerer og dokumenterer. Korrektionen udføres af MR-1 til MR-4.

```mermaid
flowchart TB
    subgraph R1["Fra behov til gennemført kontrol"]
        direction LR
        A["Kontrolbehov<br/><i>kontrolplan, hændelse<br/>eller mistanke om fejl</i>"] --> B["Kontrolplanlægning<br/><i>operationel, efterkontrol<br/>eller uafhængig</i>"]
        B --> C["Kontrolgennemførelse<br/>på det oprindelige grundlag"]
    end
    subgraph R2["Fra dokumentation til afslutning"]
        direction RL
        D["Kontroldokumentation<br/><i>grundlag, regelversion<br/>og resultat</i>"] --> E{"Afvigelser?"}
        E -->|ja| F["Korrektion<br/><i>ansvarlig capability<br/>MR-1 til MR-4</i>"]
        F --> G["Efterkontrol af<br/>korrektionen"]
        G --> H["Afsluttet kontrol"]
        E -->|nej| H
        E -.->|væsentlig afvigelse| P6["Opfølgningssag<br/>PRO-06"]
    end
    R1 -->|kontrol gennemført| R2
```

*Kontrollen dokumenteres altid, også når der ikke er afvigelser. Korrektionen udføres af den ansvarlige capability, ikke af kontrollen selv.*

## PRO-06 Mandatopfølgning

**Aktører:** Analysis & Strategy, Analysis & Politics, Erhvervsministeriet, koncernledelse, RRU, bestyrelse, Treasury ved likviditetsmæssige konsekvenser. **Informationsobjekter:** INF-01 til INF-05, INF-12 til INF-17. **Kendte problemer i dag:** UDF-08, UDF-10.

| Fase | Indhold | Resultat |
|---|---|---|
| 1. Opfølgningsbehov | Registrere behov fra rapportering, afvigelser, henvendelser eller nye krav | Opfølgningssag |
| 2. Analyse | Vurdere status, konsekvenser og mulige handlinger | Beslutningsgrundlag |
| 3. Interessentdialog | Orientere og drøfte med relevante interessenter | Afklarede behov |
| 4. Beslutning | Dokumentere beslutning hos rette beslutningsfunktion | Besluttet opfølgning |
| 5. Gennemførelse og koordinering | Koordinere ændringer i MR-1 til MR-4, herunder genfremsendelse af korrigerede rapporter | Gennemførte ændringer |
| 6. Opfølgning og afslutning | Kontrollere effekten og afslutte | Afsluttet opfølgningssag |

**Afgrænsning:** MR-6 koordinerer og følger op, mens ændringerne gennemføres i MR-1 til MR-4. Beslutningskompetencen ligger hos den relevante funktion eller myndighed.

```mermaid
flowchart TB
    subgraph R1["Fra hændelse til beslutning"]
        direction LR
        T["Udløsende hændelse<br/><i>kvartalsrapport, kontrolafvigelse,<br/>henvendelse fra ministeriet<br/>eller nyt krav</i>"] --> S["Opfølgningssag"]
        S --> A["Analyse og dialog"]
        A --> B{"Beslutning"}
    end
    subgraph R2["Fra beslutning til afslutning"]
        direction RL
        M["Gennemførelse i PRO-01 til PRO-04<br/><i>mandat, tilknytning, ramme<br/>eller opgørelse</i>"] --> C["Opfølgning og afslutning"]
        O["Fortsat observation"] --> C
    end
    R1 -->|beslutningen gennemføres| R2
```

## PRO-07 Tabsordninger

**Aktører:** bevilgende medarbejder i forretningsområdet, tabsordningsansvarlig, kontrolansvarlig, Business Finance ved opgørelse af tabsdækning og nedskrivninger, eksterne tabsordningsgivere som EIF. **Informationsobjekter:** INF-08, INF-14, INF-18, INF-19, INF-20. **Kendte problemer i dag:** UDF-12.

Flowet bygger på den nuværende indsats for EIF-tabsordninger *(KIL-10)* og på, at tabsordninger i dag bruges til at beregne tabsdækning i nedskrivningerne *(KIL-08)*.

| Fase | Indhold | Resultat |
|---|---|---|
| 1. Forvaltning af tabsordningen | Registrere tabsordningsgiver, tabsdækning, betingelser og gyldighedsperiode; varsle udløb | Gældende tabsordning |
| 2. Vurdering ved bevilling | Vurdere, om aftalen kan omfattes af en tabsordning. Valget skal fremgå eksplicit af indstillingen, og fravalg skal begrundes | Dokumenteret valg |
| 3. Registrering | Registrere tilknytningen mellem aftale og tabsordning | Tabsordningstilknytning |
| 4. Efterkontrol | Finde aftaler, der kunne have været omfattet, men ikke er det, og sikre efterregistrering inden for tabsordningsgiverens frist | Kontrolresultat og eventuel efterregistrering |
| 5. Indberetning | Indberette aftaler og tab til eksterne tabsordningsgivere | Gennemført indberetning |
| 6. Opgørelse | Opgøre tabsdækning, genberegnet tabsdækning, nedskrivninger og korrigeret nedskrivningsprocent pr. tabsordning | Tabsdækningsopgørelse |

**Afgrænsning:** Primær capability er MR-2 (MR-2.7). Flowet bruger MR-1.10, MR-4.10, MR-5.10 og MR-6.9. Kreditbeslutningen og nedskrivningsmodellerne ligger uden for domænet. Tilknytning til en tabsordning følger samme principper som tilknytning til et mandat: dokumenteret beslutning, status og historik.

```mermaid
flowchart TB
    subgraph R1["Ved bevilling"]
        direction LR
        B["Tabsordning forvaltes<br/>MR-1.10"] --> A["Indstilling og bevilling<br/>valg af tabsordning eksplicit<br/><i>forretningsområdet</i>"]
        A --> C["Registrér tilknytning<br/>MR-2.7"]
    end
    subgraph R2["Efter bevilling"]
        direction RL
        D{"Efterkontrol<br/>MR-5.10"} -->|i orden| F["Indberetning til<br/>tabsordningsgiver MR-6.9"]
        D -->|mangler tabsordning| E["Efterregistrering og<br/>efterindberetning"]
        E --> F
        F --> I["Ekstern tabsordningsgiver<br/><i>uden for domænet</i>"]
        H["Nedskrivningsmodeller<br/><i>uden for domænet</i>"] --> G["Tabsdækningsopgørelse<br/>MR-4.10"]
    end
    R1 -->|aftalen er registreret| R2
```

*Valget af tabsordning sker i forretningen, når aftalen bevilges. Domænet stiller tabsordningerne til rådighed, registrerer valget, kontrollerer det bagefter og opgør tabsdækningen.*
