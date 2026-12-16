---
titel: "Sammenfatning"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domæneejer, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: ["02-domaenebeskrivelse.md", "06-nuvaerende-situation.md", "08-maalbillede.md", "09-gapanalyse.md", "10-roadmap.md", "10a-foerste-skridt.md"]
---

# Sammenfatning

> EIFO forvalter en lang række politiske mandater: ordninger, hvor staten stiller midler til rådighed og fastsætter, hvad de må bruges til. I dag kan EIFO hvert kvartal fortælle, hvordan mandaterne er blevet brugt. EIFO kan derimod ikke styre brugen undervejs, og det er svært at efterprøve tallene bagefter. Denne domænearkitektur beskriver, hvad EIFO skal kunne på mandatområdet, hvor langt der er dertil, og hvordan vi kommer derhen frem til 2029. Kernen er at flytte beslutningerne om mandater frem i processen. Reglerne skal forvaltes ét sted, tilknytningen af aftaler skal afgøres og dokumenteres tidligt, og rapporteringen skal bruge beslutningerne i stedet for at skabe dem. Arbejdet starter i første halvår 2027 med ejerskab, fælles definitioner og en afklaring af behovene, før der investeres i nye løsninger.

Sammenfatningen er skrevet til alle, der arbejder med eller er afhængige af mandaterne. De øvrige dokumenter uddyber hver sin del. Afsnittet [Hvad betyder det for dig](#hvad-betyder-det-for-dig) viser, hvor du kan læse videre.

## Baggrund

Et mandat består af finansielle midler og en bekendtgørelse, der fastsætter, hvordan midlerne må anvendes *(KIL-04)*. EIFO rapporterer hvert kvartal om mandaterne til koncernledelsen og Erhvervsministeriet, halvårligt til RRU og årligt til bestyrelsen *(KIL-01)*. Rapporteringen har ikke et lovmæssigt ophæng. Den er alligevel grundlaget for dialogen med ministeriet om tilpasning af mandaterne og for EIFOs egen styring *(KIL-01, KIL-04)*.

Mandaterne bliver flere og mere sammensatte. Ét mandat kan have flere slags bevillinger, én aftale kan høre under flere mandater, og tabsordninger fra både politiske mandater og EIF skal udnyttes og opgøres *(KIL-03, KIL-10)*. Det stiller større krav til, at tallene er korrekte, ens og til at efterprøve.

## Udfordringen

Rapporteringen fungerer, men den er bygget til at se tilbage ([06](06-nuvaerende-situation.md)):

- **Reglerne ligger sent og skjult.** Hvilke aftaler der hører til hvilke mandater, afgøres først på dataplatformen, efter at aftalerne er indgået *(KIL-06, KIL-08)*.
- **Ændringer er svære at styre.** Et mandat kan kun oprettes, så det gælder med det samme. Godkendelse, planlagt ikrafttrædelse og versioner er ikke understøttet *(KIL-06)*.
- **Rammer følges kun bagud.** Der er ingen dokumenteret styring af rammerne, når aftaler indgås.
- **Kontrol og historik er svage.** Kontroller er manuelle og svære at dokumentere, og tidligere opgørelser kan ikke altid genskabes.
- **Tabsordninger udnyttes ikke fuldt.** Valget af tabsordning er ikke eksplicit, når en aftale bevilges, og EIF-tabsordningerne udløber i marts 2027 *(KIL-10)*.
- **Ansvar og retning er uklare.** Ingen ejer formelt regler og definitioner, og der findes tre forskellige forslag til, hvor mandater og regler skal ligge *(KIL-07, KIL-08, KIL-09)*.

## Retningen

I 2029 har EIFO et egentligt mandatdomæne, som selv ejer mandatregler, beslutninger, historik og kontrol ([08](08-maalbillede.md)):

- Mandater og tabsordninger forvaltes ét sted, med versioner, godkendelse og planlagt ikrafttrædelse.
- Det afgøres og dokumenteres, hvilke mandater og tabsordninger en aftale hører under, så tidligt som det giver mening.
- Rammer styres undervejs for de mandater, der har brug for det.
- Aktivitet, mandatvolumen, mandatregnskab og tabsdækning bygger på fælles definitioner, og tidligere rapporter kan genskabes.
- Kontroller planlægges ud fra risiko og dokumenteres.
- Hver del har en udpeget ejer.

Det understøttes af syv specialiserede funktioner frem for ét stort system. De eksisterende aftale- og finanssystemer bevares som kilder. Der vælges løsning til hver funktion for sig, efter en arkitektur- og risikovurdering ([07](07-arkitekturprincipper.md)).

## Vejen derhen

```mermaid
flowchart LR
    NU["I dag<br/>Rapportering bagud,<br/>manuel og fragmenteret"] --> F1["2027 Fundament<br/>Ejerskab, definitioner,<br/>krav og tabsordninger"]
    F1 --> F2["2028 Etablering<br/>Mandatkatalog, mandatmotor,<br/>tilknytningskatalog,<br/>datahub og kontrol"]
    F2 --> F3["2029 Udbygning<br/>Rammestyring efter behov,<br/>opfølgning og udfasning"]
    F3 --> MAAL["Målbillede<br/>Styret, sporbart og<br/>dokumenterbart mandatdomæne"]
    classDef nu fill:#f8d7da,stroke:#a33,color:#000;
    classDef maal fill:#d4edda,stroke:#2a7,color:#000;
    class NU nu;
    class MAAL maal;
```

*Rød: i dag. Grøn: målbilledet. Hver fase slutter i en tilstand, der har værdi i sig selv ([10](10-roadmap.md)).*

Første halvår 2027 handler om at fjerne usikkerhed ([10a](10a-foerste-skridt.md)). Vi validerer billedet af i dag, udpeger ejere, aftaler fælles definitioner af nøgletallene, afklarer behovet for rammestyring og beskriver kravene til løsningerne, før der vælges produkter. Samtidig gøres valget af tabsordning eksplicit i indstillingen, fordi det giver gevinst med det samme.

## Hvad betyder det for dig

| Du er | Det betyder | Læs videre |
|---|---|---|
| Koncernledelse og bestyrelse | Mere pålidelige tal om mandaterne og et klart ansvar. Ledelsen skal træffe de beslutninger, der er listet nedenfor | Denne sammenfatning, [10](10-roadmap.md) |
| Analysis & Strategy og Analysis & Politics | Fælles definitioner, mindre manuelt arbejde i kvartalsrapporteringen og systematisk opfølgning på afklaringer med ministeriet | [02](02-domaenebeskrivelse.md), [05](05-processer.md), [06](06-nuvaerende-situation.md) |
| Business Finance og Økonomi | Ét fælles grundlag for mandatopgørelser, mandatregnskab og tabsdækning pr. tabsordning | [04](04-informationsobjekter.md), [05](05-processer.md), [08](08-maalbillede.md) |
| Forretningsområderne | Klarere regler for, hvilke mandater og tabsordninger en aftale kan høre under, og eksplicit valg af tabsordning ved bevilling | [03](03-capabilities.md), [05](05-processer.md), [10a](10a-foerste-skridt.md) |
| IT, data og arkitektur | En målarkitektur med syv logiske funktioner og principper for løsningsvalg; Mandat App, Dataverse og mappingregler udfases, og katalogerne får egne databaser, der afleverer data til data fabric | [07](07-arkitekturprincipper.md), [08](08-maalbillede.md), [09](09-gapanalyse.md) |
| Treasury | Afklaring af, om likviditet pr. mandat skal følges i domænet | [11](11-antagelser-risici-og-aabne-spoergsmaal.md) |

Hele pakken og dens kilder er beskrevet i [læsevejledningen](00-laesevejledning.md). Fagbegreber er forklaret i [begrebslisten](12-begrebsliste.md).

## Beslutninger, der skal træffes

| # | Beslutning | Hvornår |
|---|---|---|
| 1 | Godkende domænearkitekturen som fælles grundlag | Q1-27 |
| 2 | Udpege ejer af tabsordningerne | Q1-27 |
| 3 | Afklare, om likviditet pr. mandat hører til domænet, og om domænet skal hedde Mandatrapportering eller Mandatstyring | Q1-27 |
| 4 | Udpege en domæneejer og ejere for domænets seks hovedområder | Q2-27 |
| 5 | Godkende fælles definitioner af aktivitet, mandatvolumen og rammeudnyttelse | Q2-27 |
| 6 | Beslutte, hvilke mandater der kræver styring af rammer undervejs | Q2-27 |
| 7 | Godkende tilgangen: valg af løsning pr. funktion efter arkitektur- og risikovurdering | Q2-27 |

*De åbne spørgsmål bag beslutningerne står i [11](11-antagelser-risici-og-aabne-spoergsmaal.md).*
