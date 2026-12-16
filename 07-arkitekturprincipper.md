---
titel: "Arkitekturprincipper"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domænearkitekt, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: ["02-domaenebeskrivelse.md"]
---

# Arkitekturprincipper

Dette dokument fastlægger de principper, der styrer bevægelsen fra den nuværende situation ([06](06-nuvaerende-situation.md)) mod målbilledet ([08](08-maalbillede.md)). De bruges til at vurdere løsningsforslag og initiativer i roadmappen ([10](10-roadmap.md)).

Principperne er pakkens arkitekturvalg. Hvor et princip svarer på en konkret observation eller retning i kildedokumenterne, er det angivet under konsekvenser.

## Fra drivere til principper og målbillede

```mermaid
flowchart LR
    subgraph DRIVERE["Strategiske drivere"]
        D1["Dokumenterbar og korrekt<br/>mandatanvendelse"]
        D2["Flere og mere<br/>komplekse mandater"]
        D3["Styring, ikke kun<br/>rapportering"]
        D4["Mindre manuelt arbejde"]
        D5["Sammenhængende arkitektur"]
    end
    subgraph PRINCIPPER["Principper"]
        P02["PRI-02 Domænet ejer<br/>regler og beslutninger"]
        P03["PRI-03 Én autoritativ kilde"]
        P04["PRI-04 Regler uden for<br/>rapporteringen"]
        P05["PRI-05 Historik som<br/>førsteklassesobjekt"]
        P06["PRI-06 Operationelt adskilt<br/>fra analytisk"]
        P08["PRI-08 Kontrol adskilt<br/>fra udførelse"]
        P09["PRI-09 Fleksibel struktur"]
        P10["PRI-10 Specialiserede<br/>funktioner"]
    end
    MAAL(["Målbillede 2029"])
    D1 --> P05
    D1 --> P08
    D2 --> P09
    D3 --> P02
    D3 --> P06
    D4 --> P04
    D5 --> P03
    D5 --> P10
    PRINCIPPER --> MAAL
```

*Hvert princip kan spores til mindst én driver i [02](02-domaenebeskrivelse.md). PRI-01 og PRI-07 gælder på tværs og er udeladt af hensyn til læsbarheden.*

## Principper

### PRI-01 Capabilities først, produkter bagefter

**Udsagn:** Arkitekturen designes ud fra forretningsmæssige capabilities og informationsansvar, ikke ud fra de systemer, der findes i dag. Produkt- og leverandørvalg følger efter den logiske arkitektur.

**Begrundelse:** Undgår at fastlåse forretningen i nuværende løsninger ("systemet findes, derfor skal funktionen ligge der").

**Konsekvenser:** Ingen eksisterende løsning er fredet. Hver løsning vurderes på, om den egner sig til funktionen. Genbrug er ønskeligt, men ikke et mål i sig selv, og løsninger kan videreføres, omdannes eller erstattes af nyudviklede eller indkøbte løsninger. KIL-07, KIL-08 og KIL-09 peger på forskellige løsninger for de samme funktioner.

### PRI-02 Mandatdomænet ejer regler, beslutninger og historik

**Udsagn:** Mandatdomænet ejer mandatregler, mandatbeslutninger, rammebeslutninger, historik og kontrolresultater. Dataplatforme og rapporteringsværktøjer bruger mandatinformation, men definerer den ikke.

**Begrundelse:** Reducerer risikoen for, at samme regel anvendes forskelligt (RIS-01) og for uklart ejerskab (RIS-09).

**Konsekvenser:** Forretningen skal udpege ejere for regler og beslutninger. Rapporteringen bliver forbruger af beslutninger i stedet for at skabe dem. I dag opstår koblingen mellem aftale og mandat først på dataplatformen *(KIL-06)*.

### PRI-03 Én autoritativ kilde pr. informationsobjekt

**Udsagn:** Hvert centralt informationsobjekt har entydigt ejerskab og én autoritativ kilde.

**Begrundelse:** Forudsætning for konsistente tal og for at vide, hvilken oplysning der er gældende.

**Konsekvenser:** Kildesystemer leverer aftale- og finansielle fakta. Mandatkataloget leverer mandatdefinitioner. Regelkomponenten (Mandatmotoren) leverer mandatregler og vurderinger, og Tilknytningskataloget leverer tilknytninger. Rammemotoren leverer dispositioner og rammestatus. Andre funktioner bruger disse oplysninger uden at lave kopier, der lever deres eget liv.

### PRI-04 Regler hører ikke hjemme i rapporteringen

**Udsagn:** Forretningsregler må ikke være skjult i rapporter, beregningslag eller regneark.

**Begrundelse:** Regler i rapporteringslaget kan ikke bruges operationelt, er svære at kontrollere og ændrer sig uden for forretningens kontrol.

**Konsekvenser:** Eksisterende regler i mapping og regneark skal flyttes til domænets funktioner og udfases som autoritativ logik. KIL-07 foreslår tilsvarende, at reglerne flyttes ud af dataplatformen.

### PRI-05 Historik er et førsteklassesobjekt

**Udsagn:** Centrale objekter og beslutninger historiseres med både gyldighedstid (hvornår oplysningen gælder) og registreringstid (hvornår den blev registreret). Korrektioner overskriver ikke tidligere registreringer eller frigivne rapporter.

**Begrundelse:** Gør det muligt at svare på "hvad var gældende?" og "hvad vidste vi dengang?" og at genskabe tidligere rapporter.

**Konsekvenser:** Krav til alle funktioner, der forvalter mandater, regler, tilknytninger, rammer, dispositioner, kontrolresultater og rapporter. KIL-06 peger på manglende sporbarhed som en risiko.

### PRI-06 Operationel styring er adskilt fra analytisk opgørelse

**Udsagn:** Beslutninger og kontroller, der skal ske undervejs, må ikke alene ske bagefter i rapporteringen. En beregnet rammestatus er ikke en reservation.

**Begrundelse:** Et dashboard med rammestatus forhindrer ikke en overskridelse.

**Konsekvenser:** MR-3 styrer de aktuelle rammer, mens MR-4 producerer periodebestemte opgørelser. Begge bruger samme definitioner, som i dag står i KIL-01.

### PRI-07 Genanvendelige funktioner og fleksible beslutningstidspunkter

**Udsagn:** Berettigelse, tilknytning og rammevalidering kan bruges fra alle relevante processer og forretningssystemer. Hvornår de bruges, bestemmes af forretningen og mandatets regler, ikke af arkitekturen.

**Begrundelse:** Mandater har forskellige regler, og samme regel skal give samme svar uanset hvor den bruges.

**Konsekvenser:** Funktionerne skal kunne kaldes fra forskellige processer uden at reglerne kopieres. KIL-06 peger på manglende adgang for andre systemer, og KIL-07 foreslår, at systemer bruger funktionerne gennem fælles adgang.

### PRI-08 Kontrol er adskilt fra udførelse og står i forhold til risikoen

**Udsagn:** Kontrol, korrektion og efterkontrol holdes adskilt. Kontrolfunktionen kan se på tværs, men ændrer ikke registreringer. Kontrolniveauet afhænger af risiko og væsentlighed.

**Begrundelse:** Uafhængig kontrol og dokumenterbart revisionsspor.

**Konsekvenser:** Uafhængig kontrol skal understøttes, men ikke alle kontroller skal være organisatorisk uafhængige. Korrektioner udføres af den ansvarlige capability. KIL-10 viser et eksempel, hvor en efterkontrol finder sager, der skal rettes af andre.

### PRI-09 Fleksibel struktur, enkel start

**Udsagn:** Arkitekturen understøtter flere bevillingstyper pr. mandat, flere mandater pr. aftale og fælles rammer. De er ikke påkrævede i første implementering.

**Begrundelse:** Mandaternes kompleksitet vokser, men første løsning må ikke blive unødigt kompleks.

**Konsekvenser:** Separate rammer først, fælles rammer senere (ANT-05). Rammestyring implementeres i forhold til det bekræftede behov.

### PRI-10 Specialiserede funktioner frem for ét stort system

**Udsagn:** Domænet understøttes af specialiserede logiske funktioner med klart ansvar, ikke af ét samlet mandatsystem. Valg af løsning træffes pr. funktion.

**Begrundelse:** Giver mulighed for at vælge den bedste løsning pr. funktion og udskifte dele uafhængigt af hinanden.

**Konsekvenser:** Funktionerne skal kunne udveksle information gennem veldefinerede grænseflader. Løsningsvalg kræver en vurdering pr. funktion og arkitektur- og risikogodkendelse. KIL-06 viser konsekvenserne af en løsning, som IT ikke understøtter.

## Principper og udfordringer

| Princip | Adresserer udfordringer |
|---|---|
| PRI-01 | UDF-11 |
| PRI-02 | UDF-01, UDF-09, UDF-12 |
| PRI-03 | UDF-05, UDF-09, UDF-10 |
| PRI-04 | UDF-01, UDF-08 |
| PRI-05 | UDF-02, UDF-06 |
| PRI-06 | UDF-04 |
| PRI-07 | UDF-01, UDF-03 |
| PRI-08 | UDF-07, UDF-12 |
| PRI-09 | UDF-03, UDF-04 |
| PRI-10 | UDF-11 |
