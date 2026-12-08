# Arbeidsplan for sølvlag for Fia-data

**Status: første oppgaveliste. Alle oppgaver er planlagt, ikke levert.**

Sist oppdatert: 8. desember 2026.

Denne planen beskriver hvordan vi etablerer sølvlaget. Den varige beskrivelsen
av løsningen ligger i [arkitekturdokumentet](../../arktitektur/solvlag-for-fia-data.md).
Datamodell, eksportalgoritmer og avklarte telleregler skal vedlikeholdes der,
ikke kopieres til hvert oppgavekort.

Det er ikke bestemt om oppgavene skal følges opp i Trello, GitHub-issues eller
begge steder. ID-ene nedenfor beholdes når oppgaver overføres, og brukes til
lenker og avhengigheter. Oppdater status og legg inn lenke til kort/issue og PR
ved oppstart og levering. Oppgavene kan deles videre når de detaljeres.

Planen kan fjernes når arbeidet er ferdig. Før det må varige beslutninger,
dokumentert datadekning og nødvendige driftsprosedyrer være bevart i
arkitektur- eller driftsdokumentasjonen.

## Avgrensning

Første leveranse gjelder fire dataområder: Samarbeid, Vurderingsutfall, Geografi
og Kvartalsbilde. Vi bruker nye BigQuery-strukturer, men gjenbruker jobb-,
observer- og sinkmønstrene. Eksisterende BigQuery-eksport skal fortsette.

Rapportstart er fra og med `2026-04-28 00:00:00 Europe/Oslo`.
Inngående aktive samarbeid krever også eldre starthendelser. Eldre rapportperioder,
eget bronselag, gullstrukturer, dashboards og avvikling av gammel eksport er
ikke del av denne arbeidsplanens første leveranse.

Arkitekturdokumentets avklaringer om siste tilgjengelige virksomhetsopplysninger
og manuell retting av kvartalsbilder gjelder. Vi skal ikke etablere automatisk
rettelsesversjonering som del av dette arbeidet.

## Oppgaver og avhengigheter

Tabellene angir forutsetninger for å ferdigstille hver oppgave, ikke en påtvunget
rekkefølge for all utvikling. Ingen oppgaver er markert som levert.
A01 kan startes uavhengig av resten, og A02 kan gjøres parallelt.

### Forberedende kildearbeid

| ID | Oppgave | Repoer | Avhenger av |
|---|---|---|---|
| A01 | Lagre kobling mellom nye `SLETT_PROSESS`-hendelser og samarbeid | `lydia-api` | Ingen |
| A02 | Kartlegge historisk dekning, kildenøkler og tidsrepresentasjon | `lydia-api`, ved behov `pia-sykefravarsstatistikk` | Ingen |
| A03 | Lage program for etterregistrering av historiske `NY_PROSESS`-koblinger | `lydia-api` | A02 |
| A04 | Lage støtte for historiske `SLETT_PROSESS`-, `AVBRYT_PROSESS`- og `FULLFØR_PROSESS`-koblinger | `lydia-api` | A02 |
| A05 | Gjøre oppryddingsprogram tilgjengelig som manuell jobb | `ia-felles`, `lydia-api`, `pia-jobbsender` | A03, A04 |
| A06 | Godkjenne og gjennomføre etterregistrering, og avstemme nullpunktet | `lydia-api`, `pia-jobbsender` | A01, A02, A05 |

### Etablere eksport og lagring

| ID | Oppgave | Repoer | Avhenger av |
|---|---|---|---|
| A07 | Fastsette tekniske datakontrakter for de fire dataområdene | `lydia-api`, `pia-bigquery-sink` | A02 |
| A08 | Opprette BigQuery-dataset, tabeller, views og tilganger | `pia-bigquery-sink`, nødvendig plattformkonfigurasjon | A07 |
| A09 | Utvide Kafka-transport og sink for den nye eksporten | `lydia-api`, `pia-bigquery-sink`, nødvendig topic-konfigurasjon | A07, A08 |
| A10 | Lage batch og felles mapping for samarbeidshistorikk | `lydia-api` | A07 |
| A11 | Lage batch og felles mapping for vurderingsutfall og begrunnelser | `lydia-api` | A07 |
| A12 | Lage førstegangseksport av kvartalsbilder og geografi | `lydia-api` | A07 |
| A13 | Koble på løpende eksport via observers og virksomhetsimporter | `lydia-api` | A07 |
| A14 | Gjøre eksportbatchene tilgjengelige som manuelle jobber | `ia-felles`, `lydia-api`, `pia-jobbsender` | A10, A11, A12 |

### Innføring og overlevering

| ID | Oppgave | Ansvar/område | Avhenger av |
|---|---|---|---|
| A15 | Verifisere hele dataflyten, omkjøring og overlapp i utviklingsmiljø | Berørte repoer | A09, A10, A11, A12, A13, A14 |
| A16 | Aktivere ny løpende eksport og gjennomføre kontrollert førstegangsinnlasting | Team Pia | A06, A15 |
| A17 | Avstemme med DVH og overlevere dokumentert lesegrunnlag | Team Pia og DVH | A16 |

## Første oppgaver med akseptansekriterier

### A01 Lagre kobling ved nye slettinger

Dette er en manglende kobling i tilstandsmaskinen og skal rettes uavhengig av
sølvlaget. Oppgaven gjelder bare nye slettinger, ikke historisk etterregistrering.

Når Fia behandler `DELETE` på
`NY_FLYT_API_PATH/virksomhet/{orgnummer}/samarbeidsperiode/{saksnummer}/samarbeid/{samarbeidId}`,
skal `hendelseId` for `SLETT_PROSESS` og `samarbeidId` lagres sammen i
`hendelser_til_samarbeid`.

Oppgaven er ferdig når:

- Koblingen peker på riktig slettingshendelse og riktig samarbeid.
- Koblingen lagres i samme databasetransaksjon som hendelsen og statusendringen.
- En mislykket transaksjon ikke etterlater en delvis endring.
- Eksisterende tilstandsoverganger og observervarsling er bevart.
- En fokusert test verifiserer koblingen, og relevante eksisterende tester består.

### A02 Kartlegge kildegrunnlaget

Undersøk hvilke opplysninger som faktisk kan hentes og kobles. Skill mellom det
kode og skjema viser, og datadekning som krever godkjente databaseoppslag.

Leveransen skal avklare:

- Databasens tidsrepresentasjon og riktig sammenligning med avtalt nullpunkt.
- Manglende hendelseskoblinger og grunnlag for å finne første samarbeid på hver sak.
- Om fysisk slettede data gjør deler av historikken ufullstendig.
- Overganger uten egen kildehendelse, blant annet ved avregistrering, og mulig stabil eksportnøkkel.
- Kilde for geografiens mottakstidspunkt og tilgjengelige kvartalsopplysninger.

Dokumenter identifiserte hull og hva som fortsatt ikke er undersøkt. Funn som
endrer løsningens forutsetninger eller datadekning, overføres til arkitekturen.
Oppgaven innebærer ikke å endre produksjonsdata.

### A03 og A04 Etterregistrere historiske hendelseskoblinger

A03 gjelder `NY_PROSESS`. A04 gjelder `SLETT_PROSESS`, `AVBRYT_PROSESS` og
`FULLFØR_PROSESS`. De kan implementeres i samme program dersom det er
hensiktsmessig, uten at historiske tvetydigheter skjules.

Programmet skal finne manglende koblinger og kunne lagre godkjente treff i
`hendelser_til_samarbeid`. Opprettelsestidspunkter og tilhørende sak er mulige
holdepunkter. Konkrete regler fastsettes etter A02; tidsnærhet alene beviser ikke
at hendelsen tilhører et bestemt samarbeid.

Akseptansekriterier:

- Tørrkjøring viser foreslåtte koblinger, manglende treff og tvetydige treff uten å skrive data.
- Bare treff som oppfyller avtalte entydighetskrav, kan lagres automatisk.
- Tvetydige tilfeller avklares manuelt eller beholdes som dokumenterte hull.
- Eksisterende koblinger overskrives ikke. Motstridende koblinger blir synlige avvik.
- Omkjøring gir ikke duplikatkoblinger, og opprinnelige ID-er og tidspunkter beholdes.
- Kontrollene omfatter flere samarbeid på samme sak, slettede samarbeid og rekkefølgen i livsløpet.
- Eldre opprettelser som trengs for aktiv beholdning ved nullpunktet, er med i undersøkelsen.

### A05 Gjøre oppryddingsjobbene kjørbare

Gjenbruk manuell workflow i `pia-jobbsender` og `Jobblytter` i `lydia-api`.
Registrer nødvendig jobbtype i `ia-felles`. Antall jobber og parameterformat
fastsettes ved detaljering.

Det skal være tydelig hvilket miljø og utvalg en jobb gjelder, og om kjøringen er
tørrkjøring eller skriver data. Test at jobbmeldingen når riktig behandling.
At workflowen har sendt jobben, skal ikke rapporteres som at oppryddingen er
fullført.

### A06 Godkjenne og kjøre etterregistrering

Dette er en egen operativ oppgave, ikke en automatisk følge av at programmet er
implementert. Gjennomfør først tørrkjøring, godkjenn regler og utvalg, og avklar
hvordan feilskrevne koblinger kan rettes før kjøring som endrer data.

Oppgaven er ferdig når koblede og uløste hendelser er avstemt, og inngående
aktive samarbeid ved nullpunktet kan dokumenteres innenfor kjent datadekning.
Samarbeid som er avsluttet i dag, må fortsatt være med dersom de var aktive ved
nullpunktet. Dette må ikke forveksles med bare dagens aktive beholdning.

## Leveransekriterier for resten av oppgavene

Disse er foreløpige og detaljeres per oppgave før implementering.

| ID | Forventet resultat |
|---|---|
| A07 | Feltnavn, datatyper, påkrevde felt, kildekoblinger og stabile nøkler er avtalt. Ordinære duplikatleveringer av kvartalsbilder har en definert håndtering. Samme kontrakt og mapping brukes av batch og løpende eksport. |
| A08 | Alle avtalte tabeller og views finnes i utviklingsmiljø, og definisjonene er versjonsstyrt. DVHs lesegrensesnitt og tilgang er avklart. Eksisterende BigQuery-strukturer endres ikke. |
| A09 | Nye meldinger når riktig sølvtabell med faglig tidspunkt og innlastingstid. Feil er synlige, og nødvendig Kafka-oppsett er på plass uten å bryte gammel flyt. |
| A10 | Batchen følger samarbeidets historikk, tar med eldre starter for inngående aktive samarbeid og bruker samme identitet ved omkjøring. Manglende koblinger skjules ikke. |
| A11 | Batchen følger den dokumenterte første-samarbeid-regelen og tar med alle relevante avslutninger uten samarbeid. Årsak og begrunnelser eksporteres på riktig detaljnivå, uten tekst- eller rådgiveropplysninger. |
| A12 | Relevante virksomheter får siste tilgjengelige kvartalsbilde og geografi med riktige periode- og kildeopplysninger. Dagens verdier presenteres ikke som eldre kvartalsbilder. |
| A13 | Opprettelse, terminale statuser og vurderingsutfall eksporteres etter commit, med den konkrete hendelsens ID. Navneendring blir ikke en ny statusendring. Kvartals- og geografiske oppdateringer eksporteres for relevante virksomheter. Samtidige opprettelser gir høyst ett positivt vurderingsutfall per sak. |
| A14 | Batchene kan startes manuelt med avklart utvalg og skjæringstidspunkt. Feil og faktisk fullføring kan spores. Omkjøring bruker de samme kildenøklene. |
| A15 | Hele kjeden er verifisert med fokuserte tester og syntetiske data. Kontrolltilfellene nedenfor er dekket, inkludert leveringsfeil og ny kjøring. |
| A16 | Sink og BigQuery-strukturer er klare før løpende eksport aktiveres. Batch kjøres etter aktivering, med kontrollert overlapp. Ny flyt kan stoppes uten å stoppe gammel flyt. |
| A17 | DVH og Team Pia har avstemt tellinger, kjente hull og begrensninger. Månedstelling, kvartalskobling, størrelsesbegrep og inkrementell innlasting er dokumentert før rapportene tas i bruk. Arkitekturdokumentet beskriver det som faktisk er levert. |

## Kontroller før innlasting godkjennes

Disse kontrollene brukes i A15 og i avstemmingen i A16/A17:

- To kjøringer av samme batch gir uendrede tellinger i lesegrunnlaget.
- En forsinket `AKTIV`-levering gjør ikke et avsluttet samarbeid aktivt igjen.
- Et senere slettet samarbeid teller frem til slettetidspunktet, men ikke fra og med slettingen.
- Forskjellige vurderinger av samme `orgnr` beholdes, også ved ulike utfall.
- Flere begrunnelser øker ikke antall vurderinger.
- Inngående aktive samarbeid har med sine opprinnelige starthendelser, også før nullpunktet.
- Samarbeid avsluttet før eller ved nullpunktet inngår ikke i første leveranse.
- Etterregistrerte hendelseskoblinger er entydige og uløste tilfeller synlige.
- Manglende kildekoblinger og uventede kodeverdier blir synlige.
- Opprettelse av S1, sletting av S1 og opprettelse av S2 på samme sak gir bare ett positivt vurderingsutfall, både historisk og løpende.
- Samtidige opprettelser på samme sak gir ikke flere positive vurderingsutfall.
- Første samarbeid før nullpunktet erstattes ikke av et senere samarbeid som positivt vurderingsutfall etter nullpunktet.
- Re-eksport av eldre geografi erstatter ikke nyere opplysninger.
- Innlasting av et eldre kvartal gjør det ikke til siste kvartalsbilde.

## Kode som gir et startpunkt

Stiene er relative til roten av `pia-utvikler`, og må kontrolleres mot aktuell
repo-versjon når oppgaven starter:

| Område | Startpunkt |
|---|---|
| Slettingshendelse og observervarsling | `repos/lydia-api/src/main/kotlin/no/nav/lydia/tilstandsmaskin/sideeffect/SlettSamarbeidSideEffect.kt` |
| Lagring av hendelseskobling | `repos/lydia-api/src/main/kotlin/no/nav/lydia/tilstandsmaskin/sideeffect/transactional/SamarbeidsperiodeTransactional.kt` |
| Opprettelse og vurdering uten samarbeid | `OpprettSamarbeidSideEffect.kt` og `AvsluttVurderingSideEffect.kt` i samme `sideeffect`-mappe |
| Eksisterende samarbeidseksport | `repos/lydia-api/src/main/kotlin/no/nav/lydia/samarbeid/SamarbeidBigqueryEksporterer.kt` og `SamarbeidBigqueryProdusent.kt` |
| Jobbmottak | `repos/lydia-api/src/main/kotlin/no/nav/lydia/integrasjoner/jobblytter/Jobblytter.kt` |
| Jobbtyper og manuell workflow | `repos/ia-felles/src/main/kotlin/ia/felles/integrasjoner/jobbsender/Jobb.kt` og `repos/pia-jobbsender/.github/workflows/manuell-deploy.yaml` |
| BigQuery-skjemaer og lagring | `repos/pia-bigquery-sink/src/main/kotlin/no/nav/pia/bigquery/sink/datadefenisjoner/SchemaRegistry.kt` og `repos/pia-bigquery-sink/src/main/kotlin/no/nav/pia/bigquery/sink/BigQueryService.kt` |

Les relevante repo-instruksjoner og eksisterende tester før implementering.
Arbeid på én avgrenset oppgave om gangen. Produksjonsoppslag og kjøring som
endrer data er egne aktiviteter som krever avklart tilgang og godkjenning.

## Avklaringer og utsatt arbeid

Tekniske spørsmål undersøkes i den oppgaven de blokkerer. A01 trenger
eksempelvis ikke vente på valg av rapportenes månedstelling.

DVH-avklaringer om rapportberegning kan gå parallelt med utviklingen, men må være
avklart før rapportene publiseres. De endrer ikke eksportutvalget dersom de
kan beregnes fra det avtalte sølvgrunnlaget.

Tilbakefylling av eldre kvartalsopplysninger fra
`pia-sykefravarsstatistikk.virksomhet_metadata`, automatisk rettelsesversjonering,
eget bronselag og eventuell avvikling av gammel eksport krever egne senere
prioriteringer. Ikke utvid de første oppgavene med dette.
