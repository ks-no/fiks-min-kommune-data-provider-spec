# Regler for Metadata Polling API

Dette dokumentet er normativt sammen med
[OpenAPI-kontrakten](min-kommune-data-provider-polling-api.yaml).
API-et implementeres av leverandøren; konsumenten henter metadata og vedlikeholder
indeksen. Det er én logisk konsument per mottaker, selv om den har flere instanser.

## Mottaker og identitet

- Hver forespørsel gjelder nøyaktig én `eksponertFor` og én stabil tilgangskontekst.
  Konsumenten har et separat checkpoint for hver leverandør, tilgangskontekst
  og mottaker. Oppslag om ulike mottakere kan kjøre parallelt.
- En post hører til oppslaget for mottakeren den er eksponert for. Index API
  godtar én `eksponertFor` per indeksert post. Skal samme kildepost eksponeres
  for flere mottakere, opprettes én post med egen `meldingId` per mottaker.
- `meldingId` er en globalt unik, stabil UUID for kildepost og mottaker.
  Leverandøren velger selv hvordan UUID-en opprettes, men samme par skal få samme
  ID ved gjentakelse, oppdatering, sletting og eventuell gjenoppretting. En ID
  skal aldri gjenbrukes for et annet par.
- `fiksOrganisasjonId` og meldingstype endres ikke for samme `meldingId`.
  Skjemaversjonen kan oppgraderes innen samme meldingstype. Mottakerbytte
  behandles som sletting for gammel mottaker og en ny ID for ny mottaker.
- `eksponertFor` bruker Index API-feltene `identifikatorType` og `verdi`.
  Oppslag støtter `FODSELSNUMMER` og `ORGANISASJONSNUMMER`. D-numre angis
  med `identifikatorType: FODSELSNUMMER` og behandles på samme måte som
  fødselsnumre.

## Oppslag og posisjoner

Første forespørsel sender `changeId: 0`. Leverandøren skal da gjøre alle
gjeldende poster og eventuelle bevarte slettemarkører tilgjengelige. Også ved
gjenoppretting må leverandøren kunne etablere et komplett, autoritativt grunnlag
for mottakeren, selv om eldre slettemarkører er utløpt. Senere forespørsler
sender siste behandlede `nextChangeId` som `changeId`. Hver forespørsel
returnerer siste tilstand for poster med større posisjon. Har en post blitt
slettet og gjenopprettet før den leses, returneres bare siste tilstand. Dette er
tilstandssynkronisering, ikke en komplett hendelseslogg.

`changeId` er en ikke-negativ int64-posisjon ordnet per mottaker og
tilgangskontekst. Reelle endringer har positiv verdi; `0` er startposisjonen.
Leverandøren kan bruke sekvensnummer eller et heltallstidsstempel med fast avtalt
enhet. Klienten skal bevare hele int64-verdien, også ved JSON-parsing; JavaScript
`Number` kan ikke representere alle verdier eksakt.

En senere publisert tilstand for samme `meldingId` skal ha høyere `changeId`.
Flere poster kan dele en posisjon. Leverandøren skal publisere posisjonsgrupper
komplett og lukket: etter at en posisjon er synlig, kan ingen senere synlig
endring for mottakeren få denne eller en lavere posisjon. En rå veggklokke eller
en sekvens tildelt før commit er ikke tilstrekkelig uten håndtering av sene
transaksjoner, samtidighet, klokkejustering og omstart. Ved oppdaget sletting
brukes sikker publiseringsposisjon, ikke et tidligere slettetidspunkt i kilden.

## Sider og fremdrift

Hver forespørsel leser en ny side, ikke et fast øyeblikksbilde over flere
sider. Hver enkelt respons beregnes fra ett konsistent sett publiserte
tilstander, slik at ingen kvalifiserte poster hoppes over når siden velges.
Poster sorteres etter `(changeId, meldingId)`, med leksikografisk
UTF-8-byteorden for ID ved lik posisjon. Samme `meldingId` returneres høyst én
gang per side, men kan returneres igjen på en senere side etter en ny endring.
Gjentakelse med samme posisjon kan også gi et endret resultat når nye tilstander
er publisert. Siste tilstand skal kunne behandles idempotent.

`pageSize` er ønsket antall poster, mellom 1 og 1000, med standard 100. Hele
gruppen med samme `changeId` som siste valgte post skal returneres på samme side,
selv om svaret overstiger 1000 poster. Hvis gruppen ikke kan leveres komplett,
skal leverandøren returnere en eksplisitt feil, aldri et avkortet vellykket svar.

Hver side inneholder `nextChangeId` lik siste returnerte posts `changeId`. En
tom side betyr at ingen flere endringer er tilgjengelige nå, og har samme
`nextChangeId` som forespørselens `changeId`. En tom side skiller ikke mellom
uendrede poster og ingen gjeldende poster, og er aldri alene en sletteinstruks.

Konsumenten behandler hele siden, inkludert alle indekseringer og slettinger,
før `nextChangeId` lagres og brukes som `changeId` i neste forespørsel for samme
mottaker. Denne senere forespørselen bekrefter holdbar behandling til og med
posisjonen. Fortsett til `records` er tom; vent deretter til neste poll. Ikke
stopp bare fordi siden inneholder færre enn `pageSize` poster. Ved kontinuerlig
publisering er det ikke garantert at en tom side nås innen en bestemt tid.

Eksempel på første forespørsel:

```json
{
  "eksponertFor": {"identifikatorType": "FODSELSNUMMER", "verdi": "00000000000"},
  "changeId": 0
}
```

Eksempel på en side med en slettemarkør, også mulig ved første oppslag:

```json
{
  "records": [
    {
      "changeId": 43,
      "meldingId": "5086321f-5063-5d64-a825-a6838d8b2517",
      "fiksOrganisasjonId": "22222222-2222-4222-8222-222222222222",
      "versjon": "FAKTURA_V1",
      "deleted": true
    }
  ],
  "nextChangeId": 43
}
```

## Oppdaging og levering av slettinger

En slettemarkør har `deleted: true`, `changeId`, `meldingId`,
`fiksOrganisasjonId` og `versjon`. Den skal ikke ha `eksponertFor` eller
`meldingMetadata`. Alle støttede metadata-typer kan slettes. Opprettelser og
oppdateringer har fullstendig `meldingMetadata` og `eksponertFor`; `deleted` er
da `false` eller utelatt.

Leverandøren kan bruke eksplisitte slettehendelser, eller sammenligne tidligere
returnerte ID-er med en komplett, autoritativ kildeskanning av samme mottaker og
kildeomfang. Bare én vellykket, komplett og autoritativ skanning trengs for å
fastslå fravær. En ufullstendig skanning, tilgangsfeil eller annen kildefeil
skal aldri tolkes som sletting eller en tom suksessrespons.

Ved kilder som leses per år, håndteres år internt hos leverandøren, ikke i
API-forespørselen. Ved hvert planlagte oppslag må relevante tidligere returnerte
år og relevante nye år kontrolleres, med mindre pålitelig slettehistorikk gir
tilsvarende dekning. Samme kildepost og `meldingId` flyttes ikke mellom år.
Kilder som verken gir pålitelige slettehendelser eller et komplett autoritativt
grunnlag kan ikke brukes som kilde for denne kontrakten.

Leverandøren må ha tilstrekkelig holdbar tidligere tilstand til å oppdage
slettinger. En markør må kunne returneres igjen med samme `changeId` ved
gjentakelse med gammelt checkpoint; implementasjonen velger selv hvordan dette
sikres, for eksempel ved å lagre markøren eller beholde tidligere inventar.
Markøren beholdes i minst 30 dager **og** til den er bekreftet behandlet av den
ene logiske konsumenten for mottakeren. En senere endring kan erstatte markøren
i den returnerte siste tilstanden. Dersom markøren fortsatt er siste tilstand,
skal den kunne returneres med samme posisjon ved gjentakelse fra et eldre
checkpoint.

Ved mottakerbytte må leverandøren oppdage at posten ikke lenger tilhører den
gamle mottakeren og returnere en slettemarkør for gammel ID. Når den nye
mottakeren oppdages, returneres posten med sin egen ID. Dette kan gi en periode
der posten ikke er tilgjengelig for den nye mottakeren. Sletting av en mappe
innebærer ikke automatisk sletting av underposter: hver post som skal slettes,
må ha sin egen markør.

## Index API og feil

Konsumenten serialiserer hele løp for samme mottaker på tvers av instanser:
henting av sider, Index-operasjoner og gjentakelser før neste løp. Bruk
Index API v2 `PUT /innsyn-index/api/v2/indexRequest` for opprettelse og
oppdatering. `meldingMetadata` serialiseres til UTF-8-JSON og Base64-kodes.
Maksimalt 5000 meldinger sendes per indekseringsforespørsel.

For sletting brukes den synkrone
`POST /innsyn-index/api/v1/delete/slettByMeldingId`, med opptil 1000 meldinger.
Send `fiksOrgId`, `meldingId` og Index API sin `meldingType`, avledet fra
markørens `versjon` etter avtalt mapping. De kjente mappingene finnes i
[README](README.md#id-er-ved-indeksering-i-fiks-innsyn). Antall slettede lik 0
behandles som vellykket; gjentatt sletting er idempotent.

Index API kan returnere HTTP 200 med `meldingerUtenSamtykke`. I implementasjonen
blokkeres disse fordi mottakeren er registrert som glemt. Forkast tilhørende
ventende metadata og fortsett synkroniseringen. Når en identifikator legges til
som glemt, har Index og Forget ansvar for å slette alle tidligere indekserte
poster for personen. `meldingerUtenSamtykke` er ikke i seg selv en bekreftelse
på at slettingen er fullført. Håndtering når en person senere blir tilgjengelig
igjen er utenfor denne kontrakten.

En feil under kildeskanning avviser forespørselen og flytter ikke checkpoint.
Ved feil under indeksering eller sletting beholdes forrige checkpoint; samme
posisjon kan forespørres igjen, men responsen kan ha endret seg. Ved usikkert
utfall, for eksempel timeout, gjentas operasjonen
og synkroniseringen fortsetter; dette innebærer en akseptert risiko for at en
forsinket eldre Index-operasjon overskriver nyere tilstand. Index API gir ingen
versjonskontroll som fjerner denne risikoen.

Leverandøren skal oppdage tap av nødvendig synkroniseringstilstand. Hvis mottatt
`changeId` ikke kan brukes på grunn av tilstandstapet, skal API-et returnere
`409 / META-0011` i stedet for et ufullstendig svar. Konsumenten beholder sin
oversikt over indekserte ID-er og starter
en separat, holdbar gjenoppretting med `changeId: 0`. For hver side lagres
siste observerte tilstand per ID holdbart, og sidens Index-operasjoner
behandles før gjenopprettingens sideposisjon lagres og sendes. Håndter avbrudd
slik at ingen ufullførte Index-operasjoner hoppes over. Gjenopprettingen skal
kunne fortsette uten å miste grunnlaget, og et slikt sidecheckpoint betyr ikke
at gjenoppretting er fullført.

Først når en tom side er nådd, sammenlignes den siste observerte tilstanden per
ID med den opprinnelige indeksoversikten. En senere slettemarkør fjerner ID-en
fra grunnlaget, og en senere opprettelse legger den til igjen. Fjern bare poster
som er bekreftet manglende i det komplette grunnlaget. Marker gjenopprettingen
som fullført og ta posisjonen i bruk for normal polling først etter at
sammenligningen og alle tilhørende Index-operasjoner er fullført. De uavhengige
sidene er ikke et fast øyeblikksbilde; senere endringer fanges opp ved fortsatt polling.
Endringer som publiseres etter den tomme responsen kan gi midlertidig utdatert
indeks frem til neste poll.
En tom respons eller en feilrespons er ikke i seg selv grunnlag for sletting.

Autentisering og autorisasjon avtales separat og håndheves på alle sider. Bruk
TLS og returner `Cache-Control: no-store` på 200-responser; ikke logg
identifikatorer eller metadata.
Antall og lagringstid for lagrede oppslag, ID-er og markører skal
håndteres etter gjeldende tilgangs- og personvernkrav.
