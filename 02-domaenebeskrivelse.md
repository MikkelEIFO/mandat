---
titel: "Domænebeskrivelse"
domæne: "Mandatrapportering"
version: "0.2"
status: "Udkast"
ejer: "Domæneejer, Mandatrapportering"
sidst_opdateret: "2026-12-16"
afhænger_af: []
---

# Domænebeskrivelse

Dette dokument beskriver, hvad domænet Mandatrapportering er til for, hvor grænserne går, hvem der har interesse i det, og hvilke drivere der former arkitekturen. Det er fundamentet for capabilities ([03](03-capabilities.md)), principper ([07](07-arkitekturprincipper.md)) og målbillede ([08](08-maalbillede.md)).

## Formål og værdiskabelse

Mandatrapportering er EIFOs evne til at **skabe et samlet, korrekt og efterprøveligt billede af EIFOs politiske mandater og deres anvendelse** *(KIL-01, KIL-04)*.

Et mandat er en politisk fastsat ordning, der består af finansielle midler og et regelgrundlag for, hvordan midlerne må anvendes: konkret en bekendtgørelse udstedt af erhvervsministeren *(KIL-04, KIL-07)*. Domænet skaber værdi ved at:

- sikre, at mandater er korrekt defineret, godkendt og trådt i kraft, før de anvendes
- sikre, at aftaler henføres korrekt til mandater og inden for de økonomiske rammer
- sikre, at aftaler omfattes af de tabsordninger, de kan, og at tabsdækningen kan opgøres
- levere konsistente og dokumenterede tal om aktivitet, mandatvolumen, rammeudnyttelse og mandatregnskab
- give ledelse, bestyrelse og Erhvervsministeriet et pålideligt beslutningsgrundlag
- gøre det muligt at efterprøve tidligere beslutninger, opgørelser og rapporter

## Afgrænsning

**Mandatrapportering er domænets rod-capability (niveau 0) og forstås bredt.** Den omfatter hele mandatets livscyklus: forvaltning, anvendelse, overvågning, opgørelse, kontrol, formidling og opfølgning. Det er bredere end KIL-07, der bruger Mandatrapportering om ledelses- og compliancerapportering alene (SPM-13).

En capability i domænet betyder ikke, at domænet ejer alle de organisatoriske opgaver eller data, den bruger. Capability, forretningsansvar, procesansvar, systemansvar og dataejerskab holdes adskilt.

| Inden for domænet | Uden for domænet – grænseflader |
|---|---|
| Forvaltning af mandater, bevillinger, vilkår, regler, rammer og tabsordninger | Politiske bevillingsbeslutninger |
| Vurdering af berettigelse og tilknytning af aftaler til mandater og tabsordninger | Juridisk fortolkning af mandatgrundlaget |
| Overvågning, validering og eventuel reservation af rammer | Kredit- og investeringsbeslutninger |
| Opgørelse af aktivitet, mandatvolumen, mandatregnskab og tabsdækning pr. tabsordning | Oprettelse og forvaltning af aftaler og engagementer |
| Kontrol og kvalitetssikring af mandatforvaltningen | Finansiel bogføring og regnskabsprincipper |
| Rapportering, formidling, interessentdialog og opfølgning | Hjemtagning af mandatmidler og likviditetsstyring |
| | Generel compliance, kreditrisikostyring og finansiel kriminalitet |
| Indberetning til eksterne tabsordningsgivere | Drift af den fælles dataplatform |
| | Nedskrivningsmodeller og beregning af nedskrivninger pr. engagement |

De eksterne afhængigheder beskrives som grænseflader med input og output, ikke som egne mandatflows.

### Kontekst

```mermaid
flowchart TB
    subgraph EKS["Eksterne interessenter"]
        EM["Erhvervsministeriet"]
        EIF["Eksterne tabsordningsgivere<br/>fx EIF"]
    end
    subgraph GOV["Ledelse og governance"]
        KL["Koncernledelse"]
        RRU["RRU"]
        BEST["Bestyrelse"]
        CPRO["CPRO"]
    end
    MR(["Mandatrapportering<br/>MR-1 til MR-6"])
    subgraph NAB["Tilstødende domæner og funktioner"]
        FORR["Forretningsområder<br/>lån, garantier, investeringer"]
        OEK["Økonomi<br/>bogføring og regnskab"]
        TRE["Treasury<br/>likviditet og hjemtagning"]
        JUR["Jura og International Regulation"]
        DATA["Data fabric<br/>fælles dataplatform"]
    end
    EM -->|bevillinger, mandatgrundlag, krav| MR
    MR -->|mandatrapportering| EM
    EIF -->|tabsordninger og vilkår| MR
    MR -->|indberetning af aftaler og tab| EIF
    OEK -->|nedskrivninger| MR
    MR -->|ledelsesinformation| KL
    MR -->|orientering| RRU
    MR -->|orientering| BEST
    CPRO -->|godkendelse| MR
    FORR -->|aftaler og tilsagn| MR
    MR -->|mandatvurdering og rammestatus| FORR
    OEK -->|finansielle poster| MR
    TRE -->|modtagne midler| MR
    JUR -->|fortolkning og vurderinger| MR
    DATA -.-|fælles datagrundlag| MR
```

*Domænet i midten, interessenter og tilstødende domæner omkring. Pilene viser de vigtigste forretningsmæssige leverancer.*

## Interessenter og aktører

| Interessent | Rolle i forhold til domænet | Behov |
|---|---|---|
| Erhvervsministeriet | Bevillingsmyndighed og modtager af mandatrapportering | Korrekt, rettidig og forklaret rapportering; dialog om ændringer |
| Koncernledelse | Orienteres kvartalsvist | Overblik over mandatstatus og risici |
| RRU | Orienteres halvårligt | Indsigt i kontrol og risiko |
| Bestyrelse | Orienteres årligt | Samlet status og væsentlige forhold |
| CPRO | Godkender rapporteringsmaterialet | Dokumenteret og kvalitetssikret grundlag |
| Analysis & Strategy | Overordnet ansvar for rapporteringsforretningsgangen; dialog med ministeriet om bevillinger | Styring af hele forløbet |
| Analysis & Politics | Procesansvar, mandatbeskrivelser og samlet kvalitetssikring | Konsistente definitioner og overblik |
| Business Finance | Dataudtræk, mandatvolumen, aktivitet og figurer | Pålideligt og automatiseret datagrundlag |
| International Regulation | Vurdering af mandaters internationale reguleringskategori | Adgang til mandatvilkår |
| Økonomi | Bogføring, regnskabskoder og nedskrivninger, som mandatregnskab og tabsdækning bygger på | Ens mandatdimension og klar ansvarsdeling for mandatregnskabet |
| Treasury og Business Operations | Hjemtagning af midler og likviditet | Overblik over bevillinger og modtagne midler |
| Forretningsområderne | Indgår aftaler, der skal henføres til mandater | Hurtig afklaring af berettigelse og ramme |
| Eksterne tabsordningsgivere, fx EIF | Stiller tabsordninger og modtager indberetninger | Rettidig og korrekt indberetning af aftaler og tab |
| Revision | Efterprøver forvaltning og rapportering | Revisionsspor og historik |

*(KIL-01, KIL-02, KIL-04, KIL-08, KIL-10)*

## Strategiske drivere og mål

| Driver | Mål for domænet |
|---|---|
| Krav om dokumenterbar og korrekt mandatanvendelse | Alle centrale beslutninger og opgørelser kan efterprøves historisk |
| Voksende antal og kompleksitet af mandater | Flere bevillingstyper pr. mandat, flere mandater pr. aftale og fælles rammer kan håndteres |
| Behov for styring, ikke kun rapportering | Regler og rammer kan anvendes, når aftaler indgås, ikke kun bagefter |
| Underudnyttede tabsordninger *(KIL-10)* | Valget af tabsordning er eksplicit, når aftaler bevilges, og tabsdækningen pr. tabsordning er kendt |
| Afhængighed af manuelle processer og nøglepersoner | Standardiserede, understøttede processer med klart ansvar |
| Ønske om sammenhængende arkitektur | Specialiserede funktioner med entydigt informationsansvar frem for ét stort system |

## Værdistrøm

Den overordnede værdistrøm viser, hvordan domænet skaber værdi fra et nyt mandat til opfølgning. De seks trin svarer til de seks capabilities og de første seks flows ([05](05-processer.md)). Tabsordninger (PRO-07) følger samme trin.

```mermaid
flowchart LR
    V1["Forvalte mandat<br/>MR-1"] --> V2["Tilknytte aftaler<br/>MR-2"]
    V2 --> V3["Overvåge rammer<br/>MR-3"]
    V3 --> V4["Opgøre og rapportere<br/>MR-4"]
    V4 --> V6["Formidle og følge op<br/>MR-6"]
    V6 -.->|ændringsbehov| V1
    V5["Kontrollere og kvalitetssikre<br/>MR-5"] -.-> V1
    V5 -.-> V2
    V5 -.-> V3
    V5 -.-> V4
```

*MR-5 kontrollerer på tværs af hele værdistrømmen. Opfølgning kan føre til ændringer i mandatet, som gennemføres i MR-1.*
