# min-kommune-data-provider API-spesifikasjoner

Dette repositoryet inneholder API-spesifikasjoner som dataleverandører kan
implementere for å tilby data til Min kommune. De beskriver to alternative
OpenAPI 3.1-API-er, begge i versjon v1:

- [Metadata Polling API](min-kommune-data-provider-polling-api.yaml): oppslag for én kjent mottaker med
  per-mottaker `changeId` og eksplisitte slettemarkører.
- [Metadata Changelog API](min-kommune-data-provider-changelog-api.yaml): leverandørens endringslogg
  med int64-posisjoner, uten mottakerfilter.

[Regler for Metadata Polling API](POLLING-REGLER.md) beskriver normative krav
og eksempler på sletting, sidehåndtering, indeksering og gjenoppretting. API-ene
kan versjoneres uavhengig. Dette repositoryet inneholder spesifikasjonene,
ikke en kjørbar tjeneste eller konsument.

PDF- og PowerPoint-presentasjonen beskriver en eldre kontrakt og er ikke
oppdatert med reglene eller modellene nedenfor.

Metadata refererer til publiserte JSON Schema 2019-09-skjemaer i
`fiks-innsyn-json-schema`; deres relative referanser må kunne løses. Nye typer
krever at domain-skjemaet legges til i kontrakten. `versjon` er en åpen liste,
men mål-API må støtte verdien før indeksering. Organisasjons- og personnumre i
eksemplene er bevisst ugyldige og skal ikke brukes som virkelige numre.

## Metadata Polling API

Første forespørsel bruker `changeId: 0`:

```json
{
  "eksponertFor": {
    "identifikatorType": "FODSELSNUMMER",
    "verdi": "00000000000"
  },
  "changeId": 0
}
```

Etter holdbar behandling av en side sendes dens `nextChangeId` som `changeId`
i neste forespørsel. Fortsett til `records` er tom; hver side er en selvstendig
lesing, ikke del av et fast øyeblikksbilde. Første oppslag kan inneholde
bevarte slettemarkører. `pageSize` er valgfri og kan være 1–1000; hele grupper
med lik posisjon returneres samlet selv om svaret blir større.

## Metadata Changelog API

Metadata Changelog API er en separat kontrakt for systemer med en append-only
endringslogg, ikke en ny versjon av Metadata Polling API. Ingen kilde-ID-er eller
person-/organisasjonsidentifikatorer sendes i forespørselen. Tilgangskonteksten
avgrenser loggen gjennom avtalt autorisasjon.

```http
GET /api/v1/metadata/changes?afterChangeId=40&pageSize=100
```

Hver oppføring inneholder `changeId`, `meldingId`, `fiksOrganisasjonId` og
`versjon`. Opprettelser og oppdateringer inneholder også `eksponertFor` og
`meldingMetadata`. Index API-ID-ene ligger utenfor meldingMetadata, som i Metadata Polling API.
`meldingMetadata` er fortsatt et JSON-objekt, ikke Base64; klienten serialiserer
det som UTF-8-JSON og Base64-koder det før sending til Index API. `versjon`
identifiserer ett av de publiserte domain-skjemaene i kontrakten. `deleted` er
da `false` eller utelatt.

En sletting har `deleted: true` og postens `versjon`; `eksponertFor` og
`meldingMetadata` skal utelates. Eksempel for faktura:

```json
{
  "changeId": 43,
  "meldingId": "5086321f-5063-5d64-a825-a6838d8b2517",
  "fiksOrganisasjonId": "22222222-2222-4222-8222-222222222222",
  "versjon": "FAKTURA_V1",
  "deleted": true
}
```

Leverandøren skal publisere markøren med samme `meldingId` og
`fiksOrganisasjonId` som den tidligere posten. Konsumenten behandler den i
loggrekkefølge og kan bruke Index API sin synkrone
`POST /innsyn-index/api/v1/delete/slettByMeldingId` med
`{"meldinger":[{"fiksOrgId":"<fiksOrganisasjonId>","meldingType":"faktura","meldingId":"<meldingId>"}]}`.
Operasjonen krever riktig integrasjonstilgang og støtter inntil 1000 meldinger.
Kontroller resultatet og håndter feil og gjentakelser; fremdriften skal ikke
passere en markør uten holdbar behandling eller en holdbar sletteoppgave.
Serialiser sletting og indeksering for samme post slik at en forsinket sletting
eller eldre oppdatering ikke overskriver nyere tilstand. Manglende oppføring er
ikke en slettemarkør. Slettemarkører støttes for alle metadata-typer.

`changeId`, `afterChangeId` og `nextChangeId` er ikke-negative, signerte int64.
Reelle oppføringer starter over 0. En leverandør kan bruke sekvensnummer eller
heltallstidsstempel, for eksempel Unix-millisekunder. Flere oppføringer kan ha
samme tidsstempel. Enhet og ID-domene avtales fast; loggen skal aldri nullstilles
eller fylle på en tidligere publisert posisjonsgruppe.
Klienter må bevare verdier helt opp til `9223372036854775807`; JavaScript
`Number` kan ikke representere hele området presist. Bruk int64-bevarende
JSON-parsing og send eksakt desimalverdi i query, ikke avrundet flyttall.

### Lesing og checkpoint uten sidepeker

`afterChangeId` er eksklusiv og brukes både til paginering og senere polling.
Returner oppføringer med større posisjon, sortert ikke-avtakende. `pageSize` er
en **myk grense**: velg de første `pageSize` oppføringene, eller alle hvis færre
finnes, og ta deretter med resten av gruppen med samme `changeId` som siste
valgte oppføring. En gruppe skal aldri deles over svar. Loggoppføringer og deres
metadata er uforanderlige. Flere
endringer av samme post returneres hver for seg, ikke slått sammen som i Metadata Polling API.
Sekvenser kan ha hull, men mellomliggende oppføringer skal ikke hoppes over.

Hver respons har `nextChangeId` lik siste returnerte ID. Etter holdbar
behandling av hele siden lagres denne og brukes direkte i neste forespørsel:

```http
GET /api/v1/metadata/changes?afterChangeId=42&pageSize=100
```

Det finnes ingen egen sidepeker eller serversesjon i Metadata Changelog API. Ønsket sidestørrelse er
1–1000, standard 100, men responsen kan inneholde flere enn dette, også mer enn
1000 oppføringer. Klienten må ikke avkorte svaret eller stoppe når antallet
avviker fra `pageSize`. Fortsett så lenge `changes` ikke er tom. En tom side gir
`changes: []` og samme `nextChangeId` som forespørselens `afterChangeId`; vent
deretter til neste planlagte poll. Ikke flytt fremdriften basert på egen klokke
eller et større maksimalt nummer som ikke er lest.

Eksempel: med `pageSize=2` og posisjonene `41, 42, 42, 42, 43` returneres
`41, 42, 42, 42` og `nextChangeId=42`. Neste forespørsel med
`afterChangeId=42` starter på `43`. Med én gruppe på 150 oppføringer og
`pageSize=100` returneres alle 150 i samme respons.

`changeId` skal stige innenfor loggens tilgangskontekst. Flere endringer kan ha
samme `changeId`. Alle endringene med denne verdien skal være tilgjengelige før
noen av dem returneres, og de skal returneres samlet. Endringer som blir
tilgjengelige senere, skal ha en høyere `changeId` enn verdiene som allerede er
gjort tilgjengelige.

Leverandøren må også håndtere forsinkede transaksjoner, justering av klokken og
omstart. Relevante transaksjoner må være avklart før endringene gjøres
tilgjengelige. Å bruke klokkeslett alene er ikke nok. Det er heller ikke nok å
tildele et sekvensnummer før transaksjonen er bekreftet.

Bevar en entydig, stabil intern rekkefølge ved like posisjoner. Ikke dedupliser
på `changeId` alene; det ville forkastet andre oppføringer i samme gruppe.
Lagre `nextChangeId` først etter at **hele** siden, inkludert siste gruppe, er
holdbart behandlet. Store grupper kan gi store svar. Hvis infrastrukturen ikke
kan levere en komplett gruppe, skal leverandøren feile eksplisitt og varsle,
ikke returnere en avkortet suksessrespons eller flytte checkpoint.

Hver forespørsel leser en ny side, ikke et fast øyeblikksbilde over flere sider.
Nye publiseringer kan bli synlige mellom forespørslene og ved gjentakelse.
Gamle oppføringer beholder innhold og rekkefølge innen historikkperioden.

### Oppstart, feil og Innsyn

Utelatt `afterChangeId` betyr 0, altså loggens opprinnelse, ikke «eldste beholdte
oppføring». Hvis nødvendig historikk er slettet, skal også dette gi
`410 / CHANGE-0005`, ikke et tilsynelatende komplett delresultat. Logghistorikk
beholdes i minst 30 døgn fra publisering. En komplett førstegangssynkronisering
krever enten alle relevante opprettelser i loggen eller et separat avtalt
grunnlag med tilhørende loggposisjon. Et slikt grunnlagsendepunkt er ikke lagt til.

Ved utløpt historikk må grunnlaget reetableres; ikke hopp stille til nyeste
posisjon. En ny feed etter reset eller endret tilgang krever også at grunnlaget
sammenlignes med indeksen og eventuelle forskjeller rettes opp. `429` og `503`
har `Retry-After`; feil flytter aldri checkpoint.

Behandle én logg sekvensielt i fast tilgangskontekst, og bruk en holdbar utboks
eller tilsvarende idempotent prosessering. Gjenspilling kan inneholde eldre
versjoner av poster som allerede er mottatt: bevar rekkefølgen og sørg for at
eldre versjoner ikke overskriver nyere publisert tilstand. `changeId` er en
gruppeposisjon, ikke en unik hendelses-ID eller nødvendigvis en unik postversjon.
Ved flere versjoner av samme post med lik posisjon må intern grupperekkefølge
bevares; parallell behandling krever en separat versjonsmekanisme i forretningsdata.
`meldingId` er en globalt unik og stabil UUID for kildepost og mottaker.
En kildepost som eksponeres for flere mottakere får én ID per mottaker. ID-en
skal ikke gjenbrukes, og beholdes ved oppdatering, sletting og gjenoppretting;
`changeId` skal ikke påvirke den.

## ID-er ved indeksering i Fiks Innsyn

Målkontrakten er [Innsyn Index API v2](https://developers.fiks.ks.no/api/innsyn-index-api-v2.json),
med `PUT /innsyn-index/api/v2/indexRequest`. Fetcher-responsen inneholder
Index API-feltene som klienten trenger for opprettelse og oppdatering, med samme
navn og format der det er mulig. `meldingId` er den eneste stabile post-ID-en i
fetcher-responsen.

| Fetcher-respons / klientkonfigurasjon | Innsyn Index v2 |
| --- | --- |
| `meldingId` (UUID, returnert og stabil) | `meldingId` |
| `fiksOrganisasjonId` (UUID, returnert) | `fiksOrganisasjonId` |
| `eksponertFor` (Index API v2-format, returnert) | `eksponertFor` |
| UTF-8 JSON av `meldingMetadata`-objektet, deretter standard Base64 | `meldingMetadata` |
| `versjon` (returnert) | `versjon` |
| Avtalt krav til sikkerhetsnivå (klientkonfigurasjon) | `sikkerhetsniva` |

`fiksOrganisasjonId` er organisasjonen som er ansvarlig for indekseringen, ikke
organisasjonsnummeret til den forespurte mottakeren. Leverandøren returnerer
verdien som UUID; ikke konverter et organisasjonsnummer til UUID eller bruk
personnummer som meldings-ID. `eksponertFor` skal følge Index API sin enum og
format. Metadata Polling API bruker samme `eksponertFor` i forespørselen og
ved opprettelse eller oppdatering; en slettemarkør knyttes til forespørselen.
`changeId` er synkroniseringsposisjon, ikke Innsyns `versjon`, som beskriver
typen og versjonen av forretningsskjemaet.

**D-nummer:** Index API har ingen egen enum for D-nummer. Send D-numre med
`identifikatorType: FODSELSNUMMER`; de behandles på samme måte som
fødselsnumre. `verdi` er fortsatt en streng med 11 sifre, inkludert eventuelle
innledende nuller.

Domain-metadata følger skjemaene i
`fiks-innsyn-json-schema/schema/domain`. Skjemaene har hver sin `$id`, som
brukes til å finne riktig skjema. De fem typene er `faktura`, `mappe`,
`journalpost`, `innsendtskjema` og `skjemakladd`. For `mappe` og `journalpost`
finnes både ordinære og barnevern-varianter; bruk den `$id`-en som svarer til
postens faktiske form. `versjon` skal samsvare med avtalt Index API-versjon for
denne formen:

| `versjon` | Domain-skjema | Index `meldingType` ved sletting |
| --- | --- | --- |
| `FAKTURA_V1` | `faktura.v1.json` | `faktura` |
| `MAPPE_V1` | `mappe/mappe.v1.json` | `mappe` |
| `JOURNALPOST_V1` | `mappe/journalpost.v1.json` | `journalpost` |
| `BARNEVERN_MAPPE_V1` | `barnevern/mappe.v1.json` | `barnevernmappe` |
| `BARNEVERN_JOURNALPOST_V1` | `barnevern/journalpost.v1.json` | `barnevernjournalpost` |
| `INNSENDT_SKJEMA_V1` | `innsendt.skjema.v1.json` | `innsendtskjema` |
| `SKJEMAKLADD_V1` | `skjema.kladd.v1.json` | `skjemakladd` |

Listen over `versjon`-verdier er åpen, men nye metadata må følge et skjema som
er lagt til i kontrakten. Index API må støtte den nye `versjon`-verdien før den
kan indekseres.

Slik kan en eksempelpost sendes til indeksen. Organisasjons-UUID,
mottakernummer og sikkerhetsnivå er kun illustrasjoner og må avtales separat:

```json
{
  "meldinger": [
    {
      "meldingId": "5086321f-5063-5d64-a825-a6838d8b2517",
      "fiksOrganisasjonId": "22222222-2222-4222-8222-222222222222",
      "eksponertFor": {
        "identifikatorType": "FODSELSNUMMER",
        "verdi": "00000000000"
      },
      "sikkerhetsniva": 4,
      "versjon": "FAKTURA_V1",
      "meldingMetadata": "eyJ0aXR0ZWwiOiJGw7hyc3RlIGZha3R1cmEiLCJmYWt0dXJhRGF0byI6IjIwMjYtMTEtMDEiLCJmb3JmYWxsRGF0byI6IjIwMjYtMTItMDEiLCJmYWt0dXJhTW90dGFrZXIiOiJFa3NlbXBlbG1vdHRha2VyIiwiYmV0YWxlc1RpbCI6IkVrc2VtcGVsa29tbXVuZSIsImJlbG9wIjoxMDAsInN0YXR1cyI6IklLS0VfQkVUQUxUIn0="
    }
  ]
}
```

### Retry og fremdrift mot indeksen

Indeksoperasjonen er ikke atomisk, og HTTP `200` betyr ikke at alle meldinger
er indeksert. Kontroller tellere og `meldingerUtenSamtykke`; sistnevnte inneholder
`meldingId`-ene for meldinger som mangler samtykke. Bruk disse ID-ene til å
korrelere svar med forespørselen. Ved gjentakelse beholdes **samme ID-er**, ikke
nye UUID-er.
Måloperasjonen tillater maksimalt 5000 meldinger.

Målkontrakten har ikke et versjonskontrollfelt for `changeId`; `versjon` er ikke
en slik kontroll. Forsinkede forespørsler kan derfor overskrive nyere tilstand.
Metadata Polling API krever serialisering av hele løpet per mottaker og lagring
av checkpoint først etter fullførte Index-operasjoner; se
[pollingreglene](POLLING-REGLER.md). Changelog-konsumenter må bevare
loggrekkefølgen og behandle siden holdbart før de flytter sitt checkpoint.

For polling forkastes ventende metadata for ID-er i `meldingerUtenSamtykke`, og
synkroniseringen fortsetter. Index og Forget sletter tidligere indekserte poster
når en identifikator legges til som glemt; `meldingerUtenSamtykke` bekrefter
ikke i seg selv at slettingen er fullført. En tom respons er ikke en
sletteinstruks.

## Tilgang og drift

Autentisering, tenantmodell og tilgangsomfang er bevisst utenfor kontrakten.
Den mangler derfor `securitySchemes`, ikke fordi tjenesten er offentlig.
Avtal en konkret sikkerhetsprofil før produksjonsbruk, inkludert autentisering,
autorisasjon, stabile tilgangskontekster og håndtering av endrede rettigheter.
En endring i tilgang som gjør tidligere skjulte poster synlige kan kreve fullt
oppslag selv om postene ikke har nye endringstidspunkter.

Bruk TLS. Begge API-ene skal returnere `Cache-Control: no-store` på 200-responser.
Unngå logging av forespørsels-/responskropper, numre og metadata, også i proxyer
og sporingsverktøy. POST alene hindrer ikke logging. Autoriser hver forespørsel
på nytt, og avvis uautorisert utvalg samlet uten å røpe hvilke numre som finnes.

Produksjons- og testverter i OpenAPI-filen bruker reserverte `.example`-navn.
Erstatt dem med leverandørens avtalte verter. Ingen virkelig leverandør,
OAuth-utsteder eller produksjonstilgang er konfigurert her.
