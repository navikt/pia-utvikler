# Sølvlag for rapportering til Datavarehus

**Status: planlagt, ikke implementert eller verifisert i produksjon.**

Dette er et levende arbeidsdokument for Team Pia og Datavarehus (DVH).
Det oppsummerer retningen vi har avtalt for et nytt sølvlag i BigQuery, og
spørsmålene som fortsatt må avklares. Dokumentet er ikke en ferdig datakontrakt
eller en beskrivelse av dagens produksjonsløsning.

Sist oppdatert: 7. desember 2026.

Ved oppstart og under implementering oppdaterer vi felter, kildekoblinger,
arbeidsstatus og åpne spørsmål her. Når noe er levert, dokumenterer vi hva som
faktisk er satt i drift og hvilken historisk dekning som er kontrollert.

## Formål og rapporter

Team Pia utvikler Fia, med backend i `lydia-api`. Teamet skal samarbeide med DVH
om et felles rapportgrunnlag for disse tre bestillingene, i denne rekkefølgen:

| # | Rapport | Behov og grunnlag |
|---|---|---|
| 1 | Tall på hvor mange virksomheter Nav bistår med IA-samarbeid nasjonalt og per fylke | Telle unike virksomheter med minst ett tellende samarbeid. Bruker samarbeidsdata, kvartalsbilde og geografi. |
| 2 | Antall IA samarbeid | Sammenligne antall virksomheter med ferdigstilte vurderinger med antall virksomheter der vurderingen førte til samarbeid. Faktiske samarbeid telles separat dersom rapporten også trenger dette. |
| 3 | Årsaker til at det ikke inngås IA-samarbeid | Vise årsaker og underliggende begrunnelser, blant annet hvilke prioriteringskriterier som ikke treffes. Grunnlaget skal også kunne gi andelen vurderte virksomheter som takker nei. |

Rapport 1 og 2 skal kunne fordeles på næring, tilknytning til bransjeprogram,
sektor, geografi og størrelse. Rapportbestillingen omtaler størrelse som antall
ansatte; kildeverdien vi har diskutert, er antall arbeidsforhold. Begrepene må
avklares med DVH før publisering. Sølvlaget skal bevare kildeverdien som
`antall_arbeidsforhold`, ikke omtolke den til antall unike ansatte.

For rapport 2 er antatt oppdateringsfrekvens månedlig. Behovet gjelder styring og
tjenesteutvikling innen arbeidsgivertjenester. Fylkesdirektører og Seksjon for
arbeidsgivertjenester trenger tallene; bestillingen oppgir AID, Direktorat og
Fylker som primærbrukere.

## Avtalt retning

Vi bygger nye BigQuery-tabeller og views uten å basere dem på eksisterende
`dvh-ia-sak-view`, `samarbeid-v1` eller andre eksisterende BigQuery-strukturer.
Eksisterende eksport skal fortsette parallelt. Den kan avvikles senere, men det
inngår ikke i første leveranse.

### Medaljongmodellen

Medaljongmodellen deler data i lag etter hvor bearbeidet og tilpasset bruken de er:

| Lag | Rolle i løsningen vår |
|---|---|
| Bronse | Kildenære rådata. Hos oss er databasen i Fia utgangspunktet, men vi etablerer foreløpig ikke et eget bronselag. |
| Sølv | Bearbeidede data med tydelige begreper og felles nøkler. Her trer dataområdene samarbeid, vurdering, kvartalsbilde og geografi frem, og views fjerner duplikatleveringer. |
| Gull | Rapporttilpassede datasett med avtalte tellinger, koblinger og aggregeringer. DVH kan bruke disse som grunnlag for rapportene. De kan også gi grunnlag for fremtidige dashboards og visualiseringer for teamet i Metabase. |

I en vanlig medaljongarkitektur er bronse et eget lag som bevarer kildedata.
Fias operative database er derfor en kilde til løsningen, ikke automatisk et
bronselag med bevart historikk. Tilsvarende er gull datagrunnlaget for rapporter
og dashboards, ikke selve presentasjonen.

Første leveranse gjelder sølvlaget som de tre rapportene trenger. Vi har ikke
besluttet konkrete gullstrukturer eller en Metabase-integrasjon.

### Begrensning uten et eget bronselag

Vi prioriterer de tre rapportene og gjenbruk av eksisterende eksportarkitektur
fremfor et eget rådatalager. Det gir mindre lagring og forvaltning, men begrenser
muligheten til å bygge sølvlaget på nytt med andre regler senere.

Append-only sølvtabeller bevarer opplysningene vi eksporterer, ikke alle
kildeopplysninger. Hvis en senere beregning trenger data som ikke ble eksportert,
er vi avhengige av at disse fortsatt finnes i Fia eller kan hentes fra en annen
kilde. Oppdaterte eller slettede kildeopplysninger kan være umulige å rekonstruere.
Re-eksport alene løser ikke dette.

Et eget bronselag kan vurderes hvis behovet for slik rekonstruksjon oppstår.
Det vil også kreve avklaring av hvilke data som skal bevares, lagringstid og
tilgang, med tilhørende personvernansvar.

### Dataområder i sølvlaget

Sølvlaget deles i fire **dataområder**:

| Dataområde | Hva det beskriver |
|---|---|
| Samarbeid | Start og terminal status for hvert IA-samarbeid |
| Vurdering | Hvert ferdigstilt vurderingsutfall og dets årsak/begrunnelser |
| Virksomhetens kvartalsbilde | Virksomhetsopplysninger med felles kvartalsvis oppdateringsrytme |
| Geografi | Virksomhetens siste mottatte beliggenhet |

Tabellene skal være append-only i den ordinære eksporten: nye leveringer legges
til, og eksisterende rader oppdateres ikke. Views håndterer gjentatte leveringer
og gir et entydig lesegrunnlag. Dette gjør omkjøring mulig, men krever at DVH
bruker de avtalte viewene eller dedupliserer på de samme nøklene.

## Telling og perioder

Antall virksomheter, antall vurderinger og antall samarbeid er forskjellige mål:

| Mål | Identifikator |
|---|---|
| Unike virksomheter | `orgnr` |
| Ferdigstilte vurderinger | `vurderingsutfall_id` |
| Samarbeid | `samarbeid_id` |
| Samarbeidets statusendring | Kildehendelsen, med forbeholdene under samarbeidsområdet |

«Alle vurderte virksomheter» betyr unike virksomheter med minst én ferdigstilt
vurdering i valgt periode. Pågående vurderinger er ikke med i dette målet.

En virksomhet kan takke nei i én vurdering og inngå samarbeid ved en senere
vurdering. Begge utfall skal beholdes. Det kan gjelde forskjellige avdelinger
under samme organisasjonsnummer, men modellen skal ikke forsøke å identifisere
avdelingene eller kontaktpersonene.

Andelen virksomheter som takker nei i en periode beregnes som:

```text
Unike orgnr med minst ett vurderingsutfall med årsak «takket nei» i perioden
/
Unike orgnr med minst ett ferdigstilt vurderingsutfall i perioden
```

En virksomhet kan inngå både i gruppen som takker nei og gruppen som inngår
samarbeid. Andelene er derfor ikke nødvendigvis deler som summerer til 100 %.
Flere begrunnelser for samme vurdering skal heller ikke øke antall vurderinger.

For rapport 1 skal DVH og rapportbestiller avklare om en månedstelling gjelder
virksomheter med aktive samarbeid ved månedsslutt, på et tidspunkt i måneden,
eller begge mål. Begge kan beregnes fra det planlagte sølvlaget, forutsatt
tilstrekkelig dekning av start- og slutthendelser og inngående beholdning.
Dette valget endrer ikke det planlagte sølvdesignet eller eksportutvalget;
periodetellingen hører til rapportberegningen hos DVH eller i gullaget.

Eksporten skal derfor bevare statusendringer og faglige tidspunkter, ikke
filtrere til dagens aktive samarbeid eller aggregere til ett av månedsmålene.
Historiske tellinger må bruke historikkgrunnlaget, ikke bare
`samarbeid_aktive`, som viser siste kjente aktive beholdning.

## Tabeller og views

`solv` brukes som navn på det planlagte BigQuery-datasetet i dette dokumentet.
Prosjekt, endelige felttyper og datakontrakter må fastsettes ved implementering.

### Samarbeid

| Struktur | Type | Detaljnivå og innhold |
|---|---|---|
| `solv.samarbeid_historikk` | Tabell | Leveringer av statusendringer, med `hendelse_id`, `samarbeid_id`, `orgnr`, `status`, `gyldig_fra` og `innlastet_tidspunkt` |
| `solv.samarbeid_historikk_unik` | View | Én rad per statusendring etter deduplisering |
| `solv.samarbeid_aktive` | View | Én rad per samarbeid med en `AKTIV`-rad og ingen terminal status. Viser blant annet `samarbeid_id`, `orgnr` og `aktiv_fra` |
| `solv.samarbeid_avsluttet` | View | Én rad per samarbeid med terminal status. Viser blant annet `samarbeid_id`, `orgnr`, `sluttstatus`, `aktiv_fra` og `aktiv_til` |

Et samarbeid går fra `AKTIV` til én av `AVBRUTT`, `FULLFØRT` eller `SLETTET`.
Disse er terminale statuser: samarbeidet kan ikke gjenåpnes eller gå til en annen
status etterpå.

Ved avslutning legger eksporten til en ny rad. Den opprinnelige `AKTIV`-raden
endres ikke. `gyldig_fra` er tidspunktet statusen begynte å gjelde i kilden.
`gyldig_til` lagres ikke i historikktabellen.

Eksempel med fiktive ID-er:

| hendelse_id | samarbeid_id | status | gyldig_fra |
|---|---|---|---|
| H1 | S1 | AKTIV | 2026-05-01 |
| H2 | S1 | FULLFØRT | 2026-08-15 |

I `samarbeid_avsluttet` blir dette én rad med `aktiv_fra` 1. mai og `aktiv_til`
15. august. Den terminale statusen har ikke selv en sluttdato. Den aktive perioden
inkluderer starten, men ikke avslutningstidspunktet.

Begge utvalgsviewene leser fra `samarbeid_historikk_unik`, ikke direkte fra
tabellen. De trenger ikke eksponere `hendelse_id` for å deduplisere, men feltet kan
tas med for sporbarhet.

Manglende historiske koblinger til kildehendelser skal etterregistreres i
`hendelser_til_samarbeid` før førstegangsinnlastingen, som beskrevet under
forutsetningene for pålitelig eksport.

**Åpent:** Vi må fortsatt kontrollere om det finnes statusoverganger uten egen
kildehendelse, blant annet ved avregistrering, og fastsette en stabil nøkkel for
disse. Manglende starttid må synliggjøres, ikke erstattes med en antatt dato.

Et samarbeid med sluttstatus `SLETTET` skal telle som aktivt frem til
slettetidspunktet, men ikke fra og med slettingen. Sletting fjerner dermed ikke
samarbeidet fra tidligere perioders aktive beholdning. Eksempelvis teller et
samarbeid opprettet i juni og slettet i august som aktivt i juni og juli.

`saksnummer` trengs i dagens kildekobling til virksomheten. Det er ikke avklart om
det også skal eksponeres i sølvstrukturen for samarbeid.

### Vurdering

| Struktur | Type | Detaljnivå og innhold |
|---|---|---|
| `solv.vurderingsutfall` | Tabell | Leveringer av ferdigstilte vurderinger. Felter: `vurderingsutfall_id`, `orgnr`, `saksnummer`, `ferdigstilt_tidspunkt`, `utfall`, `aarsak_kode`, `innlastet_tidspunkt` |
| `solv.vurderingsutfall_unik` | View | Én rad per `vurderingsutfall_id` |
| `solv.vurderingsutfall_uten_samarbeid` | View | Leser det dedupliserte viewet og filtrerer på `UTEN_SAMARBEID` |
| `solv.vurderingsutfall_med_samarbeid` | View | Leser det dedupliserte viewet og filtrerer på `MED_SAMARBEID` |
| `solv.vurderingsutfall_begrunnelse` | Tabell | Leveringer av valgte begrunnelser. Felter: `vurderingsutfall_id`, `begrunnelse_kode`, `innlastet_tidspunkt` |
| `solv.vurderingsutfall_begrunnelse_unik` | View | Én rad per kombinasjon av `vurderingsutfall_id` og `begrunnelse_kode` |

De to avtalte utfallsverdiene er:

| Verdi | Betydning |
|---|---|
| `MED_SAMARBEID` | Ferdigstilt vurdering som fører til IA-samarbeid |
| `UTEN_SAMARBEID` | Ferdigstilt vurdering uten IA-samarbeid |

«Takket nei» er en årsak under `UTEN_SAMARBEID`, ikke et eget utfall.
At et samarbeid senere avsluttes, endrer ikke vurderingsutfallet til
`UTEN_SAMARBEID`.

Fias `hendelse_id` kopieres til `vurderingsutfall_id`. ID-en finnes alltid for en
vurderingshendelse og skal være påkrevd gjennom eksporten. Hendelsen
`VURDERING_FULLFØRT_UTEN_SAMARBEID` identifiserer utfallet uten samarbeid.

Når virksomheten står i tilstanden `VirksomhetVurderes`, gjelder disse reglene:

| Handling | Eksport til vurderingsområdet |
|---|---|
| Angre vurdering | Ingen rad i `vurderingsutfall` |
| Opprette samarbeid, med hendelsen `NY_PROSESS` | Ett vurderingsutfall med `MED_SAMARBEID` dersom dette er første samarbeid på saksnummeret |
| Avslutte vurdering, med hendelsen `VURDERING_FULLFØRT_UTEN_SAMARBEID` | Ett vurderingsutfall med `UTEN_SAMARBEID` og årsakskode, samt eventuelle begrunnelser i `vurderingsutfall_begrunnelse` |

`NY_PROSESS` når virksomheten allerede har aktive samarbeid, skal ikke gi et
nytt vurderingsutfall. Det nye samarbeidet skal fortsatt eksporteres til
samarbeidsområdet.

En vurdering kan ikke avsluttes uten samarbeid dersom det finnes minst ett
samarbeid med en annen status enn `SLETTET`. Dette gjelder også `FULLFØRT` og
`AVBRUTT`, ikke bare `AKTIV`. Ved retur til `VirksomhetVurderes` etter sletting
må det være null ikke-slettede samarbeid; slettede rader kan fortsatt finnes.

Dermed er det mulig å opprette et samarbeid, slette det og deretter avslutte
vurderingen uten samarbeid. Det tidligere `MED_SAMARBEID` beholdes etter den
avtalte begrensningen, og avslutningshendelsen gir et eget `UTEN_SAMARBEID`.
Regelen om første samarbeid ved positivt utfall teller slettede samarbeid med
i historikken, selv om tilstandsmaskinen ser bort fra dem ved denne returen.

#### Historisk eksport av vurderingsutfall

Felles regel for historisk og løpende eksport er **maksimalt ett positivt
vurderingsutfall per saksnummer**. Sletting nullstiller ikke tellingen.
Første samarbeid på en ny sak for samme `orgnr` kan gi et nytt positivt utfall.

Den historiske eksporten skal:

1. Finne alle samarbeid på hver relevant sak, inkludert `SLETTET` og samarbeid opprettet før nullpunktet.
2. Identifisere sakens første samarbeid ut fra opprinnelig opprettelsestidspunkt. Ved likt tidspunkt eller manglende data må rekkefølgen avklares, ikke gjettes.
3. Finne dette samarbeidets `NY_PROSESS` via `hendelser_til_samarbeid`, etter den planlagte etterregistreringen av manglende koblinger.
4. Eksportere hendelsen som `MED_SAMARBEID` hvis tidspunktet er fra og med nullpunktet `2026-04-28 00:00:00` i `Europe/Oslo`. Hendelsens ID brukes som `vurderingsutfall_id`, og det opprinnelige hendelsestidspunktet beholdes.
5. Ikke eksportere senere samarbeidsopprettelser på samme sak som vurderingsutfall, heller ikke hvis første opprettelse var før nullpunktet eller samarbeidet senere ble slettet.
6. Eksportere hver `VURDERING_FULLFØRT_UTEN_SAMARBEID` fra og med nullpunktet som `UTEN_SAMARBEID`, med årsak og eventuelle begrunnelser.

Første samarbeid må identifiseres før datofilteret brukes. Et senere samarbeid
skal ikke bli først fordi eldre opprettelser er filtrert bort. Hvis første
samarbeid mangler kobling til hendelsen, skal dette gi et synlig avvik, ikke føre
til at neste samarbeid velges som erstatning. Algoritmen forutsetter
tilstrekkelig bevart historikk.

#### Løpende eksport av vurderingsutfall

Ved opprettelse av et samarbeid skal eksportgrunnlaget bestemmes slik:

1. Før opprettelsen kontrolleres det i databasetransaksjonen om saken allerede har noen samarbeid, uansett status. Slettede samarbeid skal være med i denne kontrollen.
2. Samtidige opprettelser på samme sak må serialiseres før kontrollen, slik at ikke begge oppfattes som først. En mulig løsning er felles låsing av saksraden; konkret låsemekanisme må avklares ved implementering.
3. Opprettelseshendelsen, samarbeidet og koblingen i `hendelser_til_samarbeid` lagres i samme transaksjon.
4. Eksportgrunnlaget tar med den konkrete opprettelseshendelsens ID og tidspunkt, samt om samarbeidet var først på saken.
5. Etter vellykket commit varsles observerne. Samarbeidseksporten varsles alltid. Vurderingseksporten sender `MED_SAMARBEID` bare når samarbeidet var først.

Kontrollen skal ikke bruke et repository-oppslag som filtrerer bort `SLETTET`.
At virksomheten står i `VirksomhetVurderes`, er ikke alene nok til å utløse et
positivt vurderingsutfall.

Ved avslutning uten samarbeid eksporteres den konkrete
`VURDERING_FULLFØRT_UTEN_SAMARBEID`-hendelsen, med årsak og eventuelle begrunnelser,
etter vellykket commit. Angret vurdering gir ingen eksport til vurderingsområdet.

Observeren skal ikke hente «sakens siste hendelse» senere for å identifisere
utfallet: en annen handling kan da ha overtatt som siste hendelse. Re-eksport
skal beholde samme utvalg, hendelses-ID og faglige tidspunkt. Leveringsfeil må
kunne oppdages og repareres gjennom avstemming og re-eksport.

#### Eksempel og kjent begrensning

| Handling på samme saksnummer | Eksport til vurderingsområdet |
|---|---|
| Opprette første samarbeid S1 | `MED_SAMARBEID` |
| Slette S1 | Det tidligere vurderingsutfallet beholdes |
| Opprette S2 etter slettingen | Ikke et nytt vurderingsutfall; samarbeidet eksporteres fortsatt til samarbeidsområdet |
| Avslutte vurdering uten samarbeid, når ingen ikke-slettede samarbeid finnes | `UTEN_SAMARBEID` med årsak og eventuelle begrunnelser |

En kjent og akseptert begrensning er at opprettelse etterfulgt av sletting kort
tid etterpå fortsatt teller som `MED_SAMARBEID`. Et slikt utfall trekkes ikke
tilbake fordi brukeren angret ved å slette samarbeidet. Modellen måler første
samarbeidsinngåelse per sak, ikke hvert nytt forsøk etter sletting.

I kildemodellen kan en hendelse ha maksimalt én årsak, mens en årsak kan ha flere
begrunnelser. Derfor ligger årsakskoden på vurderingsutfallet, og begrunnelsene
i en egen tabell. Begrunnelsesvalget endres ikke etterpå.

Første leveranse inkluderer bare kodeverdier, ikke tekstbeskrivelser eller
rådgiver-/kontaktpersonopplysninger. Rapportene bruker de dedupliserte viewene
ved kobling mellom utfall og begrunnelser.

### Virksomhetens kvartalsbilde

`solv.virksomhet_kvartalsbilde` er en tabell med ett logisk bilde per virksomhet
per oppdateringskvartal. Den skal inneholde `orgnr`, oppdateringsår/-kvartal,
hovednæringskode, avledet næring, bransjeprogram, sektor, antall arbeidsforhold,
kildeversjon og `innlastet_tidspunkt`.
Referanseår/-kvartal for statistikken må være eksplisitt og skilles fra
oppdateringskvartalet.

Næring, bransjeprogram og sektor kommer fra eller avledes av Brreg-baserte
opplysninger. Antall arbeidsforhold kommer fra sykefraværsstatistikk fra SSB.
Felles oppdateringsrytme er grunnen til at de samles, ikke felles kilde.

Størrelsestallet lagres som `antall_arbeidsforhold`. DVH må avklare om dette
dekker rapportbestillingenes størrelsesmål, og hvilket begrep rapportene skal
bruke. Det skal ikke presenteres som antall unike ansatte uten at det er
dokumentert grunnlag for det.

Vi bruker bare virksomhetens **hovednæringskode**, som er den første
næringskoden i kildens rekkefølge. Listen skal ikke sorteres før hovedkoden
velges. Næringskode har fem siffer; næring har to siffer og avledes fra de to
første sifrene i hovednæringskoden. Kodene skal behandles som tekst, slik at
eventuelle innledende nuller bevares.

Kvartalsbildet skal inneholde både hovednæringskoden og den avledede næringen.
Øvrige næringskoder ignoreres og tas ikke med i sølvlaget.

Tilknytning til bransjeprogram betyr at virksomheten tilhører en bransje som
omfattes av et bransjeprogram. Feltet beskriver ikke faktisk deltakelse i
programmet og skal ikke brukes som et mål på deltakelse.

Sektorverdiene i den undersøkte koden i `pia-sykefravarsstatistikk` er:

| Kode | Verdi | Beskrivelse |
|---|---|---|
| `1` | `STATLIG` | Statlig forvaltning |
| `2` | `KOMMUNAL` | Kommunal forvaltning |
| `3` | `PRIVAT` | Privat og offentlig næringsvirksomhet |
| `0` | `UKJENT` | Ukjent sektor |

Kvartalsopplysningene kan unntaksvis korrigeres. En korreksjon skal legges til som
en ny versjon, uten å oppdatere den tidligere raden. Vi planlegger derfor viewet
`solv.virksomhet_kvartalsbilde_siste`, som viser siste kildeversjon per `orgnr`
og oppdateringsår/-kvartal, og fjerner gjentatte leveringer av samme versjon.
«Siste» gjelder versjonen innenfor hvert kvartal, ikke bare nyeste kvartal.

Viewet skal prioritere en ordnet kildeversjon eller et pålitelig
kildeendringstidspunkt foran `innlastet_tidspunkt`. Versjonen må følge
opplysningene ved re-eksport, ikke genereres på nytt ved hver levering. En eldre
versjon som lastes inn senere, skal ikke overta for den korrigerte versjonen.
Forskjellig faglig innhold med samme versjon skal bli et synlig avvik.

**Åpent:** Vi må undersøke om et egnet versjonsgrunnlag finnes i kildene, eller
må etableres og bevares i Fia. Et view alene kan ikke avgjøre hvilken opplysning
som er nyest uten dette grunnlaget. Konkrete feltnavn og versjoneringen av det
samlede bildet må avklares, siden feltene kommer fra ulike kilder.
Valg av kvartal i rapportene avklares med DVH.

I første leveranse prioriterer vi siste tilgjengelige virksomhetsopplysninger
også for eldre rapportperioder der kvartalsbilder mangler. DVH må merke dette
tydelig. De faktiske oppdaterings- og referanseperiodene beholdes; vi skal ikke
kopiere dagens verdier inn som om de var dokumenterte bilder av eldre kvartaler.
Historiske fordelinger kan dermed endres når nyere opplysninger tas i bruk,
eller når historiske kvartalsbilder senere blir tilgjengelige.

Teamet har opplyst at tidligere kvartaler, blant annet andre kvartal 2026, kan
hentes fra `virksomhet_metadata` i `pia-sykefravarsstatistikk`. Dette er en mulig
senere utvidelse med ekstra utviklingsarbeid, ikke et krav til første leveranse.
Før tilbakefylling må vi kontrollere hvilke felter og virksomheter kilden dekker,
og hvordan periodene samsvarer med kvartalsbildet. Vi har ikke verifisert at
denne tabellen alene dekker alle feltene, inkludert antall arbeidsforhold.

### Geografi

| Struktur | Type | Detaljnivå og innhold |
|---|---|---|
| `solv.virksomhet_geografi_historikk` | Tabell | Leveringer av geografi med `orgnr`, `kommunenummer`, `fylkesnummer`, eventuelt `postnummer`, `mottatt_tidspunkt` og `innlastet_tidspunkt` |
| `solv.virksomhet_geografi_siste` | View | Én rad per virksomhet, med siste mottatte geografi |

Alle tre rapportene skal bruke **siste mottatte beliggenhet**, også for
historiske rapportperioder. Vi bygger ikke geografiske kvartalsbilder som del av
denne leveransen. Geografiske fordelinger for tidligere perioder kan derfor endre
seg ved oppdateringer, noe DVH må beskrive i rapportene.

Viewet velger høyeste `mottatt_tidspunkt` per `orgnr`, med
`innlastet_tidspunkt` som sekundær sortering. Førstnevnte er når Fia mottok
opplysningen fra Brreg og må bevares ved re-eksport. Det andre er når BigQuery
mottok leveringen. En ny innlasting av eldre opplysninger skal ikke overta for
nyere geografi.

**Åpent:** Kilde og bevaring av mottakstidspunkt må kontrolleres. Hvis flere
forskjellige kildeopplysninger kan ha samme mottakstidspunkt, trenger vi en
entydig regel for hvilken som er siste. Historikktabellen er et lagringsgrunnlag,
ikke en garanti for korrekt geografihistorikk tilbake til rapportstart.

## Deduplisering og re-eksport

Batch og løpende eksport skal bruke samme datakontrakter og mapping. Samme
kildehendelse skal beholde samme ID og faglige tidspunkt ved alle leveringer.
Eksporten skal ikke generere en ny tilfeldig hendelses-ID.

| Deduplisert view | Nøkkel |
|---|---|
| `samarbeid_historikk_unik` | `hendelse_id`, med uavklart alternativ for overganger uten egen kildehendelse |
| `vurderingsutfall_unik` | `vurderingsutfall_id` |
| `vurderingsutfall_begrunnelse_unik` | `vurderingsutfall_id` + `begrunnelse_kode` |

Det diskuterte SQL-mønsteret er `ROW_NUMBER()` partisjonert på nøkkelen, sortert
på `innlastet_tidspunkt DESC`, og `QUALIFY ... = 1`. Dette velger én levering av
samme faglige opplysning. Det er ikke en regel om at siste innlasting alltid er
den riktige rettelsen. For `virksomhet_kvartalsbilde_siste` må sorteringen i
tillegg prioritere kildeversjon, som beskrevet under kvartalsbildet.

Samme nøkkel med forskjellig faglig innhold må gi et synlig avvik eller følge en
avtalt versjoneringsregel. En forsinket batch skal ikke overta for en nyere
kildeversjon bare fordi den ble lastet inn sist.

BigQuery håndhever ikke unikhet via deklarerte primærnøkler. Kafka-nøkkel eller
BigQuery-`insertId` skal ikke være eneste forsvar mot duplikater.

Vanlige views lagrer SQL-definisjonen, ikke resultatet. De beregnes ved spørring
og trenger ingen oppfriskningsjobb når nye rader kommer. Vi begynner med vanlige
views og måler kostnad og kjøretid før eventuell materialisering vurderes.

Hvis DVH henter inkrementelt etter `innlastet_tidspunkt`, må også DVHs innlasting
håndtere gjentatte leveringer med de avtalte nøklene. Hvordan dette gjøres,
avtales med DVH.

**Må avklares senere: deduplisering ved ny import av virksomhetsmetadata**

Ny import av virksomhetsmetadata er et svært sjeldent tilfelle. Vi utsetter
derfor beslutningen om deduplisering ved slik ny import. Ved behov kan vi vurdere
å slette de berørte dataene i BigQuery og kjøre importen på nytt manuelt. Før
sletting må vi avklare hvilke data det gjelder, og sikre at de kan gjenopprettes.

## Historisk start og førstegangsinnlasting

Nullpunktet er **`2026-04-28 00:00:00` i `Europe/Oslo`**, tilsvarende
**`2026-04-27 22:00:00 UTC`**. Grensen er inkluderende: hendelser fra og med
tidspunktet inngår i rapportperioden. Dette erstatter både tidligere foreslått
startgrense 1. mai og migreringstidspunktet som eksportgrense.

Teamet har identifisert `2026-04-27 16:33:48` som det registrerte tidspunktet for
siste `MIGRERING_TIL_NY_FLYT`-hendelse. Systemet var stengt migreringskvelden.
Vi velger derfor midnatt i norsk lokal tid som en tydelig start på rapporteringen
med ny flyt, fremfor å bruke migreringshendelsens tidspunkt direkte.

Intensjonen er å gi pålitelige rapportdata **fra 28. april 2026 og fremover**.
Databasens tidsrepresentasjon må kontrolleres ved implementering, slik at lokal
tid og UTC ikke blandes. Den avtalte startgrensen og tidssonen er fastsatt.

Førstegangsinnlastingen skal dekke:

1. Samarbeid som var `AKTIV` ved nullpunktet, også hvis de ble opprettet langt tidligere.
2. Nye samarbeid og relevante statusendringer fra og med nullpunktet til innlastingens avtalte skjæringstidspunkt.
3. Vurderinger ferdigstilt fra og med nullpunktet, også hvis vurderingen startet tidligere, med årsaks- og begrunnelsekoder der de finnes.
4. Siste tilgjengelige virksomhetsopplysninger og geografi, uten å konstruere manglende historiske kvartalsbilder.

For inngående aktive samarbeid skal den opprinnelige `NY_PROSESS`-hendelsen
inkluderes med sin faktiske opprettelsestid, selv om den er eldre enn nullpunktet.
Vi kan derfor ikke bruke et globalt datofilter på alle rader som eksporteres til
`solv.samarbeid_historikk`. At et samarbeid er avsluttet i dag, utelukker det ikke:
det skal med dersom det var aktivt ved nullpunktet eller ble opprettet etterpå.

Samarbeid som allerede var `FULLFØRT`, `AVBRUTT` eller `SLETTET` ved nullpunktet,
holdes utenfor første leveranse. `AVSLUTTET` er en saksstatus, ikke en av de fire
samarbeidsstatusene. Vi må beregne historisk samarbeidsstatus, ikke filtrere bare
på dagens sak- eller samarbeidsstatus.

Annen eldre historikk kan tilbakefylles senere dersom den kan tilpasses modellen.
Det er ikke førsteprioritet. De eldre starthendelsene som trengs for nullpunktet,
er derimot en del av første leveranse. `innlastet_tidspunkt` skal gjøre senere
leveranser synlige for DVH uten at det faglige hendelsestidspunktet flyttes.

Kodekartleggingen viser at avregistrering under bestemte vilkår kan slette
samarbeid, saker, hendelser, årsaker og begrunnelser fysisk fra databasen.
Datadekningen må undersøkes før vi lover komplette tall fra nullpunktet.

## Forutsetninger for pålitelig eksport

Disse oppgavene gjelder kildegrunnlaget i Fia og må gjennomføres før historisk
samarbeidseksport kan godkjennes. De er planlagt, ikke implementert.

### Lagre kobling ved nye slettinger

Når Fia behandler `DELETE` på
`NY_FLYT_API_PATH/virksomhet/{orgnummer}/samarbeidsperiode/{saksnummer}/samarbeid/{samarbeidId}`,
skal `hendelseId` for `SLETT_PROSESS` og `samarbeidId` lagres sammen i
`hendelser_til_samarbeid`, i samme databasetransaksjon som slettingen og hendelsen.

Dette er en manglende kobling i dagens tilstandsmaskin som skal rettes uavhengig
av sølvlaget. Rettingen hindrer nye hull, men fyller ikke historiske hull.

### Etterregistrere historiske opprettelser

Vi trenger et program som finner manglende koblinger mellom `NY_PROSESS` og
samarbeidet hendelsen opprettet. Eldre Fia-versjoner lagret ikke koblingen.
Programmet skal kjøres manuelt gjennom `pia-jobbsender` og lagre godkjente
koblinger i `hendelser_til_samarbeid`.

Opprettelsestidspunktene til hendelsen og samarbeidet er mulige holdepunkter,
sammen med tilhørende sak. Reglene skal utformes når oppgaven detaljeres.
Formålet er blant annet å identifisere starthendelsene til samarbeid som var
aktive ved nullpunktet.

### Etterregistrere historiske avslutninger og slettinger

Tilsvarende må manglende koblinger for `SLETT_PROSESS`, `AVBRYT_PROSESS` og
`FULLFØR_PROSESS` finnes og lagres i `hendelser_til_samarbeid`. Disse trengs for å
rekonstruere aktiv beholdning ved nullpunktet og senere statusendringer.

Dette kan gjøres i samme program som opprettelsene dersom det er hensiktsmessig,
eller i separate jobber. Kjøringen skal være manuell gjennom `pia-jobbsender`.

### Krav til historisk kobling

Tidsnærhet alene beviser ikke at en hendelse tilhører et bestemt samarbeid,
særlig når samme sak har flere samarbeid. Programmet må ha tørrkjøring som viser
foreslåtte koblinger, manglende treff og tvetydige treff før noe lagres.

Bare treff som oppfyller avtalte entydighetskrav, skal kunne lagres automatisk.
Øvrige treff må avklares manuelt eller stå som dokumenterte hull, ikke lagres som
«mest sannsynlige» fakta. Kontrollen må også ta hensyn til rekkefølgen i
samarbeidets livsløp.

Omkjøring skal ikke gi duplikatkoblinger eller overskrive eksisterende koblinger.
Etterregistreringen skal bevare opprinnelige hendelses-ID-er og tidspunkter.
Antall koblede og uløste hendelser må avstemmes før samarbeidshistorikken
eksporteres.

## Planlagt dataflyt og arbeid

```text
Manuell workflow i pia-jobbsender
    -> Jobblytter i lydia-api
    -> eksporttjeneste for førstegangsinnlasting/re-eksport
                                                  \
                                                   -> Kafka
                                                  /      -> pia-bigquery-sink
Løpende endringer i Fia -> nye observers                      -> nye sølvtabeller
                                                                  -> views -> DVH
```

Jobb- og observermønstrene skal gjenbrukes, men vi må ikke sende hver
observervarsling som en ny statusendring. Eksisterende samarbeidsobservers får
også varsler om andre endringer, som navneendring.

Observerne varsles etter databasetransaksjonen. En lagret endring er derfor ikke
i seg selv en garanti for at Kafka-meldingen ble levert. Synlige eksportfeil,
avstemming og gjenkjørbar eksport må inngå i løsningen. Vi har ikke besluttet å
innføre en annen leveringsarkitektur.

Alle oppgavene nedenfor er planlagt, ikke levert. Kildeoppryddingen kommer før
godkjenning av historisk innlasting; øvrig utvikling kan gjøres parallelt der
oppgavene ikke avhenger av de reparerte koblingene.

### Forberedende kildearbeid

- [ ] Lagre koblingen mellom nye `SLETT_PROSESS`-hendelser og samarbeid i tilstandsmaskinen.
- [ ] Lage manuell jobb med tørrkjøring for å etterregistrere manglende `NY_PROSESS`-koblinger, inkludert eldre opprettelser som trengs for nullpunktet.
- [ ] Lage støtte i samme eller en egen manuell jobb for manglende `SLETT_PROSESS`-, `AVBRYT_PROSESS`- og `FULLFØR_PROSESS`-koblinger.
- [ ] Gjøre oppryddingsjobbene tilgjengelige via `pia-jobbsender`, kontrollere tvetydige treff og gjennomføre godkjent etterregistrering.
- [ ] Kontrollere databasens tidsrepresentasjon og avstemme historisk kildegrunnlag, inkludert beholdningen av aktive samarbeid ved `2026-04-28 00:00:00` i `Europe/Oslo`.

### Etablere og fylle sølvlaget

- [ ] Fastsette telleregler og dokumenterte hull i datadekningen med DVH.
- [ ] Definere datakontrakter og nøkler, særlig positivt vurderingsutfall og samarbeidsoverganger uten koblet hendelse.
- [ ] Opprette nytt BigQuery-dataset med tabeller, versjonsstyrte views og avtalte tilganger.
- [ ] Utvide `pia-bigquery-sink` og nødvendig Kafka-oppsett for den nye eksporten, uten å endre gammel eksport.
- [ ] Lage batch for samarbeidshistorikk, inngående beholdning og vurderingsutfall med begrunnelser.
- [ ] Lage førstegangseksport av kvartalsopplysninger og geografi.
- [ ] Koble på løpende eksport via observers og relevante importer av virksomhetsopplysninger.
- [ ] Registrere jobber i `ia-felles`, koble dem til `Jobblytter` og gjøre dem tilgjengelige i workflowen i `pia-jobbsender`.
- [ ] Gjennomføre kontrollert innlasting, avstemming og overlevering av lesegrunnlag til DVH.

Antall eksportjobber og fordelingen mellom dem fastsettes når oppgavene
detaljeres. Vi starter ikke med detaljerte funksjonsnavn.

## Innføring og kontroller

Sink og BigQuery-strukturer må være klare før ny løpende eksport aktiveres.
Deretter aktiveres løpende eksport før historisk batch kjøres. Et avtalt
skjæringstidspunkt og stabile nøkler skal håndtere overlapp uten hull eller
dobbeltelling.

Før DVH tar grunnlaget i bruk, må vi kontrollere at:

- To kjøringer av samme batch gir uendrede tellinger i viewene.
- En forsinket `AKTIV`-levering ikke gjør et avsluttet samarbeid aktivt igjen.
- Et senere slettet samarbeid fortsatt teller i den aktive perioden før slettingen, men ikke fra og med slettetidspunktet.
- Forskjellige vurderinger av samme `orgnr` beholdes, også ved ulike utfall.
- Flere begrunnelser ikke øker antall vurderinger.
- Inngående aktive samarbeid ved startgrensen er med.
- Opprinnelige starthendelser før nullpunktet er med for disse samarbeidene.
- Samarbeid avsluttet før eller ved nullpunktet ikke inngår i første leveranse.
- Etterregistrerte hendelseskoblinger er entydige og uløste tilfeller synlige.
- Manglende startdata, kildekoblinger og uventede kodeverdier blir synlige.
- Positivt vurderingsutfall ikke forveksles med hvert ekstra samarbeid.
- Opprettelse av S1, sletting av S1 og opprettelse av S2 på samme sak gir bare ett positivt vurderingsutfall, både historisk og løpende.
- Samtidige opprettelser på samme sak ikke gir flere positive vurderingsutfall.
- Første samarbeid før nullpunktet ikke erstattes av et senere samarbeid som positivt vurderingsutfall etter nullpunktet.
- Re-eksport av eldre geografi ikke erstatter nyere opplysninger.

Vi trenger oversikt over eksportfeil, forsinkelse og batchenes faktiske
fullføring. En vellykket workflow i jobbsenderen betyr ikke at alle rader er
lagret i BigQuery.

Ved problemer skal ny eksport kunne stoppes uten å stoppe eksisterende flyt.
Etter retting kan data eksporteres på nytt med samme nøkler. Behov for å rette
allerede eksporterte feilopplysninger må avklares separat; deduplisering alene
løser ikke dette.

## Åpne beslutninger før implementering

Dette er de viktigste gjenstående spørsmålene, ikke nye avtalte funksjoner:

| Tema | Avklaring |
|---|---|
| Samarbeid | Entydige regler for historisk etterregistrering, statusoverganger uten egen kildehendelse ved blant annet avregistrering, og eventuell eksponering av `saksnummer` |
| Vurdering | Konkret samtidighetskontroll ved opprettelse, entydig historisk rekkefølge og eksportgrunnlag med den konkrete hendelsens ID og tidspunkt |
| Tidsregler | Databasens tidsrepresentasjon, historisk beholdning og kvartalskobling. DVH og rapportbestiller velger månedsslutt og/eller aktivitet i måneden for rapport 1; dette krever ikke endring i planlagt sølvdesign eller eksport. |
| Fysisk sletting | Om historiske data som er fysisk fjernet fra Fia fortsatt kan hentes |
| Klassifisering | DVH må avklare om `antall_arbeidsforhold` dekker rapportenes størrelsesmål og velge rapportbegrep; sølv beholder kildeverdien som arbeidsforhold. Ved eventuell historisk tilbakefylling må felt- og periodedekning i `pia-sykefravarsstatistikk.virksomhet_metadata` kontrolleres; første leveranse prioriterer tydelig merket bruk av siste tilgjengelige opplysninger der kvartalsbilder mangler. |
| Rettelser | Kildeversjon eller pålitelig endringstidspunkt for korrigerte kvartalsbilder, og håndtering av motstridende innhold med samme versjon |
| Geografi | Pålitelig kilde for mottakstidspunkt og første fullstendige innlasting |
| DVH-kontrakt | Views som skal konsumeres, inkrementell henting, tilgang, kontroll av datadekning og dokumentasjon i rapportene |

Sølvlaget er gjenbrukbart, men rapportberegninger og konkrete gullstrukturer er
ikke ferdig utformet. Nye rapportbehov vurderes mot disse dataområdene før vi
utvider modellen.
