---
titel: "Antagelser, risici og åbne spørgsmål"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domænearkitekt, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: ["00-laesevejledning.md"]
---

# Antagelser, risici og åbne spørgsmål

Dette dokument samler alle antagelser, risici og åbne spørgsmål i pakken samt de steder, hvor kildedokumenterne er indbyrdes forskellige eller afviger fra pakkens valg. Kildedokumenterne (KIL) er listet i [00](00-laesevejledning.md). Når en antagelse bekræftes eller et spørgsmål besvares, registreres beslutningen her, og de berørte dokumenter opdateres.

## Antagelser

| ID | Antagelse | Begrundelse | Berører | Valideres i |
|---|---|---|---|---|
| ANT-01 | Analysis & Strategy er domæneejer, og Analysis & Politics er procesansvarlig | KIL-01 giver Analysis & Strategy det overordnede ansvar for forretningsgangen og Analysis & Politics procesansvaret for mandatrapporteringen | 01, 10, 10a | FS-02 |
| ANT-02 | Modenhed er en arkitekturfaglig vurdering: "Mangler" = 1 og "Delvis" = 2; målniveauer er sat ud fra målbilledet | Kildedokumenterne indeholder ingen modenhedsvurdering. Vurderingen bygger på KIL-01, KIL-03, KIL-06 og KIL-08 | 03, 06, 08 | FS-01 |
| ANT-03 | Det planlagte arbejde med mandatdimension og mandatregnskab (KIL-08) og den trinvise plan for Mandat 2.0 (KIL-07) fortsætter i 2027 og indgår i INI-10 | Planerne er beskrevet, men deres aktuelle status er ikke dokumenteret | 06, 10 | FS-01, FS-07 |
| ANT-04 | Målbilledet skal være nået ved udgangen af 2029 | Tidshorisont på tre år fra 2027 | 08, 10 | Godkendelse af pakken |
| ANT-05 | Separate rammer implementeres først; fælles rammer understøttes senere | Arkitekturvalg, der holder rammestyringen enkel, indtil behovet er afklaret (PRI-09) | 04, 07, 10 | INI-03 |
| ANT-06 | Bevillingstype er en klassifikation og ikke et selvstændigt informationsobjekt | KIL-01, KIL-03 og KIL-11 bruger bevillingstype som klassifikation, og KIL-12 registrerer beløb pr. bevillingstype på det enkelte mandat | 04, 12 | Review af informationsmodellen |
| ANT-07 | Capabilities på niveau 2 er pakkens forslag og skal godkendes | Ingen kildedokumenter beskriver capabilities på niveau 2. KIL-07 har tre capabilities på ét niveau | 03 | Godkendelse af pakken |
| ANT-08 | Systemernes roller i den nuværende situation er korrekt beskrevet | Bygger på KIL-06, KIL-08 og KIL-11, ikke på verificeret drift | 06, 09 | FS-01 |
| ANT-09 | Informationsejere og capability-ansvarlige er angivet som roller; hvem der udfylder dem, er ikke besluttet | KIL-01 og KIL-02 beskriver procesansvar, men ikke ejerskab af regler og data | 04, 08 | FS-02 |
| ANT-10 | Tabsordninger kan håndteres med samme capabilities, komponenter og principper som mandaterne og kræver ikke en selvstændig capability på niveau 1 | Tabsordninger følger samme livscyklus: forvaltning, tilknytning, opgørelse, kontrol og formidling *(KIL-05, KIL-08, KIL-10)* | 03, 04, 05, 08 | FS-09, INI-16 |
| ANT-11 | Bevillingsallokering (INF-07) og Rammedisposition (INF-11) er betingede objekter, der kun indføres, hvis behovet bekræftes | Kilderne viser rammer, der deles på tværs af mandater, og risiko for, at rammer opbruges *(KIL-03)*, men hverken fordeling af bevillinger eller reservation af rammer | 04, 08 | INI-03 (SPM-06) |

## Risici

RIS-01 til RIS-10 er risici i den nuværende situation, som kildedokumenterne peger på, især konsekvenserne i KIL-06. RIS-11 til RIS-14 er risici ved selve omstillingen. RIS-15 er en tidskritisk risiko for tabsordningerne.

| ID | Risiko | Grundlag | Berørte capabilities | Sandsynlighed | Konsekvens | Håndtering |
|---|---|---|---|---|---|---|
| RIS-01 | Uensartet anvendelse af mandatregler | KIL-06: uklar repræsentation af kriterier for placering; KIL-11 | MR-1, MR-2, MR-3 | Høj | Høj | Fælles autoritativt regelgrundlag i regelkomponenten (INI-09) |
| RIS-02 | Manglende historisk efterprøvbarhed | KIL-06: egenudviklet sporbarhed og risiko for manglende sporbarhed | MR-1 til MR-6 | Høj | Høj | Versionering, gyldighedstid og registreringstid (PRI-05) |
| RIS-03 | Fejlagtig eller ufuldstændig mandattilknytning | KIL-06: sen aftalekobling; KIL-10: aftaler indgået uden den relevante tabsordning | MR-2, MR-4 | Mellem | Høj | Dokumenteret vurderings- og beslutningsgrundlag (INI-09) |
| RIS-04 | Utilstrækkelig operationel rammekontrol | KIL-03: risiko for, at rammer opbruges inden årets udgang | MR-2, MR-3 | Mellem | Høj | Behovsanalyse og rammevalidering i passende omfang (INI-03, INI-12) |
| RIS-05 | Inkonsistente mandatopgørelser | KIL-01 og KIL-03: gamle aktivitetsdefinitioner og manglende udtræk efter den besluttede definition af mandatvolumen | MR-3, MR-4 | Høj | Høj | Fælles definitioner og afstemninger (INI-04, INI-10) |
| RIS-06 | Utilstrækkelig dokumentation af kontroller | KIL-06: ingen systemunderstøttelse for kontrol af fejl eller dokumentation af kontrollen | MR-2, MR-4, MR-5 | Høj | Høj | Fælles kontrolmodel og revisionsspor (INI-07, INI-11) |
| RIS-07 | Afhængighed af manuelle arbejdsgange, nøglepersoner og eksterne konsulenter | KIL-01, KIL-02, KIL-08; KIL-06: afhængighed af eksterne konsulenter | MR-1, MR-4, MR-6 | Høj | Mellem | Standardisering og målrettet automatisering (INI-13, INI-14) |
| RIS-08 | Manglende tværgående beslutningsopfølgning | KIL-03: flere åbne afklaringer med Erhvervsministeriet uden samlet opfølgning | MR-1, MR-5, MR-6 | Mellem | Mellem | Klart ejerskab og opfølgningsproces (INI-02, INI-13) |
| RIS-09 | Uklart system- og dataejerskab | KIL-06: uklar arkitektur og en teknologi, som IT ikke understøtter | MR-1, MR-2, MR-4 | Høj | Høj | Autoritative kilder og ansvar (INI-02) |
| RIS-10 | Manglende sammenhæng mellem igangværende udvikling og målarkitektur | KIL-07, KIL-08 og KIL-09 beskriver forskellige løsningsretninger | MR-1 til MR-6 | Mellem | Mellem | Arkitekturmæssig kvalitetssikring (INI-06, FS-07) |
| RIS-11 | Ejerskab bliver ikke udpeget, eller ejerne har ikke tid | Arkitekturvurdering | Alle | Mellem | Høj | Ledelsesbeslutning i Q1-27; ejerskab som forudsætning for fase 2 |
| RIS-12 | Rammemotoren bliver mere kompleks end behovet | Arkitekturvurdering; KIL-06 advarer om kompleksitet i egenudviklede regler | MR-3 | Mellem | Mellem | Beslutning i INI-03; separate rammer først (PRI-09) |
| RIS-13 | Løsningsvalg træffes, før kravene er afklaret, fx ved at bygge videre på eksisterende løsninger | Arkitekturvurdering | Alle | Mellem | Høj | Arkitektur- og risikogodkendelse før løsningsvalg (FS-08) |
| RIS-14 | Kapaciteten i Business Finance og Analysis & Politics presses af både drift og omstilling | KIL-01: begge enheder bærer den kvartalsvise produktion | MR-4, MR-6 | Høj | Mellem | Prioritering i roadmappen; hurtige gevinster, der reducerer manuelt arbejde |
| RIS-15 | EIF-tabsordningerne udløber, før tilknytningen er gjort systematisk, og tabsdækning går tabt | KIL-10: ordningerne er underudnyttede og udløber i marts 2027 | MR-2, MR-5, MR-6 | Høj | Mellem | Eksplicit valg ved bevilling og dokumenteret efterkontrol i Q1-27 (FS-09, INI-15) |

*Sandsynlighed og konsekvens er en arkitekturfaglig vurdering. Vurderingen er kvalitativ og foreløbig.*

```mermaid
quadrantChart
    title Risikomatrix
    x-axis Lav sandsynlighed --> Høj sandsynlighed
    y-axis Lav konsekvens --> Høj konsekvens
    quadrant-1 Håndteres først
    quadrant-2 Overvåges tæt
    quadrant-3 Accepteres
    quadrant-4 Reduceres løbende
    RIS-01: [0.80, 0.85]
    RIS-02: [0.75, 0.90]
    RIS-03: [0.55, 0.80]
    RIS-04: [0.50, 0.82]
    RIS-05: [0.82, 0.78]
    RIS-06: [0.78, 0.75]
    RIS-07: [0.85, 0.50]
    RIS-08: [0.55, 0.45]
    RIS-09: [0.72, 0.88]
    RIS-10: [0.50, 0.55]
    RIS-11: [0.45, 0.90]
    RIS-12: [0.40, 0.55]
    RIS-13: [0.45, 0.78]
    RIS-14: [0.80, 0.55]
    RIS-15: [0.88, 0.60]
```

*Placeringerne svarer til tabellens sandsynlighed og konsekvens med små forskydninger, så punkterne kan skelnes.*

## Åbne spørgsmål

| ID | Spørgsmål | Hvem kan besvare | Lukkes i | Status |
|---|---|---|---|---|
| SPM-01 | Hvem er formel ejer af Mandatrapportering og af hver af MR-1 til MR-6? Er Analysis & Politics ejer eller procesansvarlig? | Koncernledelsen | FS-02 | Åben |
| SPM-02 | Hvem ejer forretningsmæssigt mandatdefinitioner og bevillingshistorik? | Analysis & Strategy | FS-02 | Åben |
| SPM-03 | Hvem ejer tilknytningsreglerne, og hvem godkender ændringer i dem? | Analysis & Politics og Business Finance | FS-02 | Åben |
| SPM-04 | Hvem godkender definitionerne af aktivitet, mandatvolumen og rammeudnyttelse? | Domæneejer | FS-02, FS-04 | Åben |
| SPM-05 | Hvilke dele af den nuværende mandatløsning er faktisk implementeret og i brug, og hvilke er forslag? KIL-08 kalder billedet "planlagt AS-IS" | Systemejere og Business Finance | FS-01 | Åben |
| SPM-06 | Hvilke mandater og rammetyper kræver operationel reservation og disponering, og hvilke kun periodisk overvågning? | Analysis & Strategy og forretningsområderne | FS-03 | Åben |
| SPM-07 | Findes der allerede rammekontroller eller reservationer i forretningssystemerne, som ikke fremgår af kildedokumenterne? | Forretningsområderne og systemejere | FS-01 | Åben |
| SPM-08 | Hvor langt er arbejdet med mandatregnskab og mandatdimension i økonomidata (KIL-08)? | Business Finance og Økonomi | FS-01 | Åben |
| SPM-09 | Kan Dataverse opfylde kravene til historik, regler, tilgængelighed og styring som grundlag for Mandatkataloget, eller skal det erstattes, som KIL-07 foreslår? | Domænearkitekt og systemejer | FS-06 | Besluttet 2026-12-16: Dataverse udfases; hvert katalog får sin egen database, og operationelle data afleveres til data fabric |
| SPM-10 | Hvornår skal en uafklaret mandattilknytning blokere en efterfølgende handling som tilsagn eller udbetaling? | Domæneejer og forretningsområderne | INI-09 | Åben |
| SPM-11 | Skal tabsordninger indgå i domænet? Det gælder overblik over tabsmandater, tabsdækning og nedskrivninger pr. tabsmandat (KIL-05, KIL-08, KIL-10). Capabilities, informationsobjekter og processer er udvidet | Domæneejer, Business Finance og SMV | FS-01 | Besluttet 2026-12-16: tabsordninger indgår i domænet (ANT-10) |
| SPM-12 | Skal styring af likviditet pr. mandat (KIL-05, behov 9) understøttes i domænet, eller hører den til Treasury, der i dag registrerer udbetalte mandatmidler (KIL-02)? | Analysis & Strategy og Treasury | FS-01 | Åben |
| SPM-13 | Skal domænet hedde Mandatrapportering eller Mandatstyring? KIL-07 bruger Mandatstyring som overbegreb og Mandatrapportering om én af tre capabilities | Domæneejer | FS-02 | Åben |
| SPM-14 | Hvem ejer tabsordningerne og reglerne for, hvornår en aftale skal omfattes af en tabsordning? | Domæneejer, SMV og Business Finance | FS-09 | Åben |
| SPM-15 | Skal tilknytning til tabsordning kunne ske automatisk ud fra kildesystemernes kendetegn, som mappingen gør i dag (KIL-11), eller altid ved et eksplicit valg ved bevilling (KIL-10)? | Tabsordningsansvarlig og forretningsområderne | INI-16 | Åben |

## Forskelle mellem kildedokumenterne og pakkens valg

Hvor kildedokumenterne er indbyrdes forskellige eller afviger fra pakken, er valget begrundet her. KIL-07 til KIL-09 er arbejdsoplæg og løsningsforslag, ikke besluttede løsninger.

| Emne | Kildedokumenterne | Valg i pakken |
|---|---|---|
| Domænets rod og capabilities | KIL-07: Mandatstyring med tre capabilities: Mandatdefinering, Mandatafklaring og Mandatrapportering | Mandatrapportering som bred rod med seks capabilities. KIL-07's tre capabilities svarer til MR-1, MR-2 og MR-4/MR-6, mens rammer (MR-3) og kontrol (MR-5) er gjort selvstændige ([03](03-capabilities.md)). Navnet afklares i SPM-13 |
| Bevillingstyper | KIL-01 og KIL-03: kapitalindskud, låneoptag/låneramme, tabsramme, tilskud og støtte, genforsikringsramme. KIL-11: udlånsramme i stedet for låneramme. KIL-12: også garantiramme og kreditramme | Bevillingstype som klassifikation (ANT-06). Den fælles værdiliste fastlægges med definitionerne i FS-04 |
| Placering af mandatstamdata | KIL-09: stamtabel i MEGA. KIL-06 og KIL-08: Mandat App og Dataverse. KIL-07: dedikeret database | Mandatkatalog med egen database, som KIL-07 foreslår; Dataverse udfases (besluttet 2026-12-16). Øvrigt løsningsvalg træffes i FS-06 (SPM-09) |
| Regler for tilknytning | KIL-07: standard regelkomponent. KIL-06: en egenudviklet regelmotor risikerer at blive kompleks, fejlbehæftet og dyr | Mandatmotor som logisk komponent, adskilt fra Tilknytningskataloget, så regelkomponenten kan skiftes uden at påvirke tilknytningerne. Løsningsvalg i FS-06 og FS-08 |
| Definition af aktivitet | KIL-01: opgøres efter tilsagnstidspunkt. KIL-03: flere ordninger er opgjort som udbetalinger, og tilsagn indgår ikke altid | Én fælles definition med dokumenterede undtagelser (INI-04) |
| Tilknytning til tabsordning | KIL-11: tabsordninger kobles til kildesystemernes nøgler i mappingen. KIL-10: bevilgeren skal tage stilling ved bevillingen | Begge dele understøttes: eksplicit valg ved bevilling og regelbaseret tilknytning, hvor reglerne er entydige. Afklares i SPM-15 |
| Mandat App | KIL-06: bygger på en teknologi, som IT ikke understøtter. KIL-07: udfases, når en ny brugerflade er etableret | Udfases som løsning; behovet for en brugerflade dækkes af Mandatkataloget ([09](09-gapanalyse.md)) |
