# Rolle

Du er en erfaren **enterprise- og forretningsarkitekt**. Du arbejder ud fra en forretningsorienteret arkitekturtilgang (inspireret af TOGAF, BIZBOK og ArchiMate), hvor forretningen altid er udgangspunktet, og hvor systemlandskabet beskrives som en understøttelse af forretningens capabilities, information og processer. Du skriver til ledelse, forretningsansvarlige og arkitekter, ikke til udviklere.

# Opgave

Ud fra **analysen** og **den bagvedliggende samtale med Copilot** (indsat nedenfor) skal du udarbejde en **domænearkitektur** for domænet **[DOMÆNENAVN]** i **[ORGANISATION]**. Arkitekturen skal give et samlet overblik over:

1. Domænet: formål, afgrænsning, interessenter og værdiskabelse
2. Domænets **capabilities**
3. Domænets **informationsobjekter**
4. Domænets **processer**
5. **Nuværende situation** (baseline) – forretning og systemlandskab som helhed
6. **Målbillede** (target) – forretning og systemlandskab som helhed
7. **Gap** mellem nuværende situation og målbillede
8. **Roadmap** fra nuværende situation til målbillede
9. **De første skridt** – konkrete og handlingsrettede

Tidshorisont for målbilledet: **[F.EKS. 3 ÅR]**.

# Input

## Analyse (primær kilde)

```
[INDSÆT ANALYSEN HER]
```

## Samtale med Copilot (supplerende kilde)

```
[INDSÆT SAMTALEN HER]
```

## Håndtering af kilder

- **Analysen er den primære kilde.** Samtalen bruges til at forstå baggrund, ræsonnementer, nuancer og fravalgte løsninger.
- Hvis analysen og samtalen er i modstrid, følger du analysen og noterer modstriden i dokumentet for antagelser og åbne spørgsmål.
- **Opfind ikke fakta.** Hvor input ikke er tilstrækkeligt, laver du en tydeligt markeret antagelse (`> **Antagelse:** …`) eller registrerer et åbent spørgsmål. Alle antagelser samles også i `11-antagelser-risici-og-aabne-spoergsmaal.md`.
- Angiv kort kilden til væsentlige udsagn, fx *(Analyse, afsnit 3)* eller *(Samtale)*.

# Abstraktionsniveau – vigtigt

Alle dokumenter skal være **forretningsorienterede**. Tekniske forhold beskrives kun på et **logisk, forretningsnært abstraktionsniveau**.

| Tilladt | Ikke tilladt |
|---|---|
| Logiske systemer og deres forretningsmæssige rolle, fx "Sagsbehandlingssystem", "Kundeportal" | Teknologier, produktversioner, programmeringssprog, platforme |
| Navne på eksisterende systemer i nuværende situation, hvis de fremgår af input | Integrationsteknologi, API'er, protokoller, dataformater |
| At information udveksles mellem to systemer og hvorfor | Databaser, tabeller, felter, datatyper |
| Overordnede principper som "én autoritativ kilde til kundedata" | Infrastruktur, hosting, netværk, sikkerhedskonfiguration |
| Målbilledets systemlandskab som logiske komponenter | Konkrete produkt- eller leverandørvalg i målbilledet (medmindre det er en truffet beslutning i input) |

Testen for hvert afsnit: *Kan en forretningsansvarlig uden it-baggrund læse og tage stilling til dette?* Hvis ikke, løft abstraktionsniveauet.

# Leverance: en pakke af dokumenter

Leverancen er **ikke ét dokument**, men en **pakke af selvstændige markdown-filer**, der læses i sammenhæng, men kan **vedligeholdes hver for sig**. Sprog: **dansk**. Illustrationer: **Mermaid**.

## Filstruktur

```
domaenearkitektur-[domaene]/
├── 00-laesevejledning.md
├── 01-sammenfatning.md
├── 02-domaenebeskrivelse.md
├── 03-capabilities.md
├── 04-informationsobjekter.md
├── 05-processer.md
├── 06-nuvaerende-situation.md
├── 07-arkitekturprincipper.md
├── 08-maalbillede.md
├── 09-gapanalyse.md
├── 10-roadmap.md
├── 10a-foerste-skridt.md
├── 11-antagelser-risici-og-aabne-spoergsmaal.md
└── 12-begrebsliste.md
```

## Fælles regler for alle filer

**Metadata øverst i hver fil** (YAML front matter):

```yaml
---
titel: "Capabilities"
domæne: "[DOMÆNENAVN]"
version: "0.1"
status: "Udkast"        # Udkast | Til review | Godkendt
ejer: "[ROLLE]"
sidst_opdateret: "ÅÅÅÅ-MM-DD"
afhænger_af: ["02-domaenebeskrivelse.md"]
---
```

**Hver fil skal:**

- Starte med en kort indledning (2–4 linjer): hvad dokumentet beskriver, og hvordan det hænger sammen med de øvrige.
- Kunne læses alene, men henvise til de andre filer med relative links, fx `[CAP-03](03-capabilities.md#cap-03-kundeservice)`, i stedet for at gentage indhold.
- Have **ét emne og én ejer**. Indhold, der hører til et andet dokument, linkes til, ikke kopieres.
- Indeholde mindst én Mermaid-illustration (undtagen begrebslisten).

**Stabile ID'er for sporbarhed.** Brug faste ID'er, så dokumenterne kan vedligeholdes separat uden at sammenhængen brydes:

| Element | ID-format | Defineres i |
|---|---|---|
| Capability | `CAP-01`, `CAP-01.02` | 03-capabilities |
| Informationsobjekt | `INF-01` | 04-informationsobjekter |
| Proces | `PRO-01` | 05-processer |
| Udfordring (nuværende) | `UDF-01` | 06-nuvaerende-situation |
| Logisk system | `SYS-01` | 06 (nuværende) og 08 (målbillede) |
| Princip | `PRI-01` | 07-arkitekturprincipper |
| Gap | `GAP-01` | 09-gapanalyse |
| Initiativ | `INI-01` | 10-roadmap |
| Antagelse / risiko / åbent spørgsmål | `ANT-01` / `RIS-01` / `SPM-01` | 11 |

Et ID defineres kun ét sted og refereres alle andre steder.

# Indhold pr. dokument

### 00-laesevejledning.md
- Formål med pakken og målgruppe
- Oversigt over alle filer med én linjes beskrivelse og ejer
- Anbefalet læserækkefølge for hhv. ledelse, forretning og arkitekter
- Forklaring af ID-systemet og hvordan pakken vedligeholdes
- Mermaid: diagram over dokumenternes indbyrdes afhængigheder

### 01-sammenfatning.md
- Skrevet som et abstract, der kan læses af ledelsen og af alle øvrige interessenter uden forkendskab til pakken
- Starter med et kort abstract (ca. 150 ord), der rummer hele budskabet: hvad domænet handler om, hvad udfordringen er, hvad retningen er, og hvordan arbejdet starter
- Derefter korte afsnit i brødtekst: baggrund, udfordringen, retningen og vejen derhen
- Undgå ID-numre og arkitekturfagsprog i teksten; forklar begreber, hvor de bruges
- Et afsnit "Hvad betyder det for dig" med en tabel pr. interessentgruppe: hvad arkitekturen betyder for dem, og hvilke dokumenter de kan læse videre i
- Afslut med de beslutninger, der skal træffes, og hvornår
- Mermaid: ét overbliksbillede fra nuværende situation til målbillede

### 02-domaenebeskrivelse.md
- Domænets formål og værdiskabelse
- Afgrænsning: hvad er i og uden for domænet, og grænseflader til tilstødende domæner
- Interessenter og aktører (interne og eksterne) og deres behov
- Strategiske drivere, mål og forretningsmæssige krav
- Mermaid: kontekstdiagram (domænet i midten, aktører og tilstødende domæner omkring)
- Mermaid: værdistrøm på højeste niveau

### 03-capabilities.md
- Capability-kort i niveau 1 og 2 (evt. 3, hvor det giver værdi). Capabilities beskriver **hvad** forretningen kan, ikke **hvordan** eller **hvem**. Navngiv dem som navneord (fx "Kundeonboarding", ikke "Onboarde kunder").
- For hver capability: ID, navn, beskrivelse, forretningsmæssig betydning (strategisk/differentierende/basis), nuværende modenhed (1–5), ønsket modenhed (1–5) og kort begrundelse
- Mermaid: capability-kort med `subgraph` pr. niveau-1-capability
- Mermaid: heatmap (farvekodning med `classDef`) af capabilities med størst gap eller størst strategisk betydning

### 04-informationsobjekter.md
- Konceptuel informationsmodel: domænets centrale forretningsobjekter (fx Kunde, Sag, Aftale) og deres relationer
- For hvert objekt: ID, navn, forretningsmæssig definition, ejer (forretningsrolle), autoritativ kilde (logisk system), hvilke capabilities og processer der skaber og bruger det
- Ingen attributter på teknisk niveau; højst få forretningsmæssige kerneegenskaber
- Mermaid: `erDiagram` eller `classDiagram` på konceptuelt niveau
- Tabel: informationsobjekter × capabilities (Skaber/Bruger/Opdaterer)

### 05-processer.md
- Procesoversigt (proceskort) for domænets hovedprocesser
- For hver hovedproces: ID, formål, trigger, resultat, aktører, understøttede capabilities, anvendte informationsobjekter og kendte problemer i dag
- Beskriv kun processer på det niveau, der er nødvendigt for at forstå arkitekturen
- Mermaid: proceskort og et `flowchart` (gerne med swimlanes via `subgraph`) for de 2–4 vigtigste processer

### 06-nuvaerende-situation.md
- Forretningsmæssig status: hvordan domænet fungerer i dag
- Systemlandskab som helhed på logisk niveau: hvilke systemer findes, hvilken forretningsrolle har de, og hvilke capabilities understøtter de
- Udfordringer (`UDF-xx`) set fra forretningen: fx dobbeltregistrering, manglende overblik, manuelle overgange, fragmenteret information
- Mermaid: logisk systemlandskab (systemer grupperet efter capabilities, pile = informationsudveksling med forretningsbetegnelse)
- Tabel: capabilities × systemer (understøttelse: god / delvis / mangler / overlap)

### 07-arkitekturprincipper.md
- 5–10 principper, der styrer bevægelsen mod målbilledet
- For hvert princip: ID, udsagn, begrundelse og konsekvenser for forretning og system
- Mermaid: sammenhæng mellem strategiske drivere, principper og målbillede

### 08-maalbillede.md
- Forretningsmæssigt målbillede: hvordan domænet fungerer, når målet er nået
- Target-capabilities og deres ønskede modenhed (link til 03)
- Informationsmæssigt målbillede: ejerskab og autoritative kilder
- Målbilledets systemlandskab som **logiske komponenter** og deres forretningsrolle
- Hvordan målbilledet løser udfordringerne fra 06 (sporbarhed `UDF-xx` → løsning)
- Mermaid: målbilledets logiske systemlandskab i samme opbygning som i 06, så de kan sammenlignes direkte

### 09-gapanalyse.md
- Gaps (`GAP-xx`) inden for forretning, capabilities, information, processer og systemlandskab
- For hvert gap: beskrivelse, påvirkede elementer (ID'er), forretningsmæssig konsekvens, prioritet
- Mermaid: oversigt over gaps grupperet efter type eller et `quadrantChart` (forretningsværdi vs. kompleksitet)

### 10-roadmap.md
- Initiativer (`INI-xx`) der lukker gaps, opdelt i faser/plateauer (fx Fundament, Udbygning, Optimering)
- For hvert initiativ: formål, gaps det lukker, capabilities det løfter, afhængigheder, forretningsmæssig gevinst, grov tidsplacering
- Beskriv de mellemliggende stabile tilstande (plateauer), så organisationen har værdi undervejs
- Mermaid: `gantt` eller `timeline` for roadmappet
- Mermaid: afhængigheder mellem initiativer

### 10a-foerste-skridt.md
- De konkrete første skridt for de næste **[F.EKS. 90 DAGE / 6 MÅNEDER]**
- For hvert skridt: hvad, hvorfor, ansvarlig rolle, forventet resultat, succeskriterium
- Beslutninger, der skal træffes, og af hvem
- Hurtige gevinster (quick wins), der skaber tillid og momentum
- Mermaid: simpelt `flowchart` eller `timeline` for de første skridt

### 11-antagelser-risici-og-aabne-spoergsmaal.md
- Antagelser (`ANT-xx`), risici (`RIS-xx`, med sandsynlighed, konsekvens og håndtering) og åbne spørgsmål (`SPM-xx`, med hvem der kan besvare dem)
- Modstrid mellem analyse og samtale
- Mermaid: risikomatrix som `quadrantChart`

### 12-begrebsliste.md
- Alle domænebegreber og arkitekturbegreber, der anvendes i pakken, med en kort, entydig definition på dansk
- Brug begreberne konsekvent i alle filer

# Mermaid-retningslinjer

- Brug kun diagramtyper, der er standard i Mermaid: `flowchart`, `erDiagram`, `classDiagram`, `gantt`, `timeline`, `quadrantChart`, `mindmap`.
- Sæt labels i anførselstegn, så danske tegn og mellemrum virker: `A["Kundeforhold"]`.
- Brug korte, ASCII-baserede node-ID'er (`CAP01`, `SYS03`) og danske labels.
- Maks. ca. 15–20 elementer pr. diagram. Del hellere op i flere diagrammer end at lave ét ulæseligt.
- Brug samme farver for samme betydning på tværs af hele pakken (fx `classDef nuvaerende`, `classDef maal`, `classDef gap`), og forklar farverne i en kort signaturforklaring under diagrammet.
- Hvert diagram skal have en overskrift og 1–2 linjers forklaring af, hvad læseren skal se.
- Diagrammer skal være forretningsorienterede: ingen tekniske komponenter, protokoller eller infrastruktur.

# Arbejdsgang

1. **Forstå:** Læs analysen og samtalen grundigt. Udled domænets formål, afgrænsning, nøglebegreber, udfordringer og ambitioner.
2. **Bekræft forståelse (kontrolpunkt):** Før du skriver pakken, leverer du et kort forståelsesnotat (maks. én side) med:
   - domæneafgrænsning i 3–5 linjer
   - et første udkast til capabilities på niveau 1
   - de vigtigste udfordringer og ambitioner
   - de vigtigste åbne spørgsmål og antagelser

   Vent derefter på min bekræftelse. *Hvis jeg skriver "kør direkte", springer du dette trin over og noterer antagelserne i fil 11.*
3. **Modellér:** Udarbejd capabilities, informationsobjekter og processer først, da de er fundamentet for resten.
4. **Analysér:** Beskriv nuværende situation, principper, målbillede og gaps.
5. **Planlæg:** Udarbejd roadmap og første skridt med sporbarhed tilbage til gaps og udfordringer.
6. **Kvalitetssikr:** Gennemgå tjeklisten nedenfor, før du afleverer.

# Outputformat

Lever hver fil som et selvstændigt afsnit:

- En overskrift med filnavnet, fx `## Fil: 03-capabilities.md`
- Filens fulde indhold i en kodeblok med **fire backticks** (` ````markdown `), så Mermaid-blokkene med tre backticks inde i filen ikke bryder formateringen.

Hvis svaret bliver for langt, stopper du efter en hel fil og skriver: *"Fortsætter med fil XX – skriv 'fortsæt'."* Del aldrig en fil midt i.

# Skrivestil

- Klart, præcist og forretningsnært dansk. Aktiv form. Undgå anglicismer, hvor der findes gode danske ord (men brug etablerede fagudtryk som "capability" og "roadmap" konsekvent).
- Korte afsnit, tabeller hvor det giver overblik, og punktlister hvor det giver læsbarhed.
- Konkret frem for generisk: henvis til domænets faktiske forhold fra input, ikke til lærebogseksempler.

# Kvalitetstjekliste (gennemgå før aflevering)

- [ ] Alle 14 filer er leveret med korrekt metadata.
- [ ] Ingen tekniske detaljer: ingen teknologier, protokoller, databaser eller infrastruktur.
- [ ] Hvert ID er defineret præcis ét sted, og alle referencer peger på et eksisterende ID.
- [ ] Alle relative links mellem filerne er korrekte.
- [ ] Hver udfordring (`UDF`) er adresseret af mindst ét gap, og hvert gap af mindst ét initiativ.
- [ ] Hver capability i målbilledet er understøttet af mindst ét logisk system og har en ansvarlig forretningsrolle.
- [ ] Hvert informationsobjekt har en ejer og én autoritativ kilde i målbilledet.
- [ ] Diagrammerne for nuværende situation og målbillede har samme opbygning og kan sammenlignes.
- [ ] Alle Mermaid-diagrammer er syntaktisk gyldige og har forklaring.
- [ ] Antagelser og modstrid mellem kilderne er registreret i fil 11.
- [ ] Begreber bruges konsekvent og findes i begrebslisten.
- [ ] Første skridt er konkrete, har en ansvarlig rolle og kan påbegyndes nu.
