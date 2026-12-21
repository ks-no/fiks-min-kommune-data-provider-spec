# API for dataleverandører til Min kommune

Dette repoet beskriver API-et som en dataleverandør skal lage. Min kommune
henter metadata fra API-et og indekserer dem i Fiks Innsyn. Klienten er
tjenesten i Min kommune som kaller API-et.

Lag ett av de to API-ene. Begge er i versjon v1 og bruker OpenAPI 3.1.

| API | Spesifikasjon | Swagger Editor | Velg dette API-et når |
| --- | --- | --- | --- |
| Metadata Polling API | [polling-api-v1.json](specs/min-kommune-data-provider-polling-api-v1.json) | [Åpne](https://editor-next.swagger.io/?url=https://developers.fiks.ks.no/api/min-kommune-data-provider-polling-api-v1.json) | du kan slå opp gjeldende poster for én mottaker om gangen |
| Metadata Changelog API | [changelog-api-v1.json](specs/min-kommune-data-provider-changelog-api-v1.json) | [Åpne](https://editor-next.swagger.io/?url=https://developers.fiks.ks.no/api/min-kommune-data-provider-changelog-api-v1.json) | du har en logg der tidligere oppføringer ikke endres |

Swagger Editor viser spesifikasjonen med endepunkter, felt og eksempler.

Spesifikasjonene er kontrakten. De viser felt, feilkoder og eksempler.
Denne filen gir en oversikt. Presentasjonen i PDF og PowerPoint beskriver en
eldre kontrakt.

## Slik implementerer du API-et

1. Velg API ut fra tabellen over.
2. Lag en tabell for publiserte poster. Se [Datamodell](#datamodell).
3. Lag en publiseringsjobb som tildeler `changeId`. Se
   [Tildele `changeId`](#tildele-changeid).
4. Lag endepunktet. Se
   [Implementere Metadata Polling API](#implementere-metadata-polling-api) eller
   [Implementere Metadata Changelog API](#implementere-metadata-changelog-api).
5. Kontroller Maskinporten-tokenet og tilgangen ved hver forespørsel. Se
   [Tilgang og sikkerhet](#tilgang-og-sikkerhet).
6. Kontroller svarene mot spesifikasjonen i testmiljøet før du tar API-et i
   bruk i produksjon.

Stegene beskriver én måte å lage API-et på. Du kan velge en annen løsning hvis
den oppfyller kravene i spesifikasjonen.

### Konfigurasjon

Gjør disse verdiene konfigurerbare. Bruk egne verdier for test og produksjon.

- vertsnavnet til API-et (ikke `.example`-navnene i spesifikasjonene)
- utstederen (`iss`) og signeringsnøklene til Maskinporten
- audience-verdien (`aud`) for API-et
- scopet
- KS Digitals organisasjonsnummer
- hvilke kunder og data klienten har tilgang til

Scopet og KS Digitals organisasjonsnummer er ikke fastsatt ennå. Klienten
sender ikke Maskinporten-token ennå.

## Felles krav til postene

En post er metadata for én kildepost og én mottaker. Kravene gjelder for
begge API-ene.

- `meldingId` er en globalt unik UUID for én kildepost og én mottaker. Bruk en
  egen ID for hver mottaker. Behold ID-en ved oppdatering, sletting og
  gjenoppretting.
- Ikke bruk et fødselsnummer som `meldingId`.
- `fiksOrganisasjonId` er UUID-en til Fiks-organisasjonen som har ansvar for
  indekseringen. Det er ikke mottakerens organisasjonsnummer.
- Behold `fiksOrganisasjonId` og metadatatypen for samme `meldingId`.
- `eksponertFor` er mottakeren. Send D-numre som `FODSELSNUMMER`, med 11 sifre
  i `verdi`. Behold innledende nuller.
- `meldingMetadata` inneholder alle metadata for posten. API-et gir ikke
  delvise oppdateringer.
- En slettemarkør har `deleted: true`. Utelat `eksponertFor` og
  `meldingMetadata` i en slettemarkør.

### Metadatatyper

`versjon` angir metadatatypen og skjemaversjonen. `meldingMetadata` skal følge
skjemaet for verdien. Skjemaene ligger i `fiks-innsyn-json-schema/schema/domain`.

| `versjon` | Skjema |
| --- | --- |
| `FAKTURA_V1` | `faktura.v1.json` |
| `MAPPE_V1` | `mappe/mappe.v1.json` |
| `JOURNALPOST_V1` | `mappe/journalpost.v1.json` |
| `BARNEVERN_MAPPE_V1` | `barnevern/mappe.v1.json` |
| `BARNEVERN_JOURNALPOST_V1` | `barnevern/journalpost.v1.json` |
| `INNSENDT_SKJEMA_V1` | `innsendt.skjema.v1.json` |
| `SKJEMAKLADD_V1` | `skjema.kladd.v1.json` |

Andre verdier er tillatt, men Fiks Innsyn må støtte verdien før klienten kan
indeksere posten.

## Datamodell

Lagre hver publisert tilstand som en rad i en tabell. Tabellen under er et
forslag. Kolonnenavnene er bare eksempler.

| Kolonne | Innhold |
| --- | --- |
| `change_id` | `changeId`, som `bigint` |
| `melding_id` | `meldingId` |
| `fiks_organisasjon_id` | `fiksOrganisasjonId` |
| `mottaker_type`, `mottaker_verdi` | `eksponertFor` |
| `versjon` | `versjon` |
| `melding_metadata` | `meldingMetadata` som JSON. Tom ved sletting. |
| `deleted` | `true` for en slettemarkør |
| `tilgangskontekst` | kunden eller dataene raden tilhører |
| `publisert` | tidspunktet da publiseringsjobben skrev raden |

Behold mottakeren i raden også for en slettemarkør. Metadata Polling API
trenger mottakeren for å finne markøren. Utelat `eksponertFor` bare i svaret.

Lag en egen tabell som kobler kildepostens ID og mottakeren til `meldingId`.
Lag en tilfeldig UUID (versjon 4) første gang du ser kombinasjonen. Bruk
deretter samme `meldingId` hver gang.

- Metadata Polling API: Behold én rad per `meldingId`. Oppdater raden ved
  hver endring.
- Metadata Changelog API: Legg til en ny rad for hver endring. Ikke endre
  rader som er publisert.

## Felles krav til posisjonen `changeId`

`changeId` er posisjonen der du publiserte en endring. Den er et ikke-negativt
64-biters heltall (`int64`). `0` er startposisjonen.

- Gi nye endringer en høyere `changeId` enn alle endringer klienten allerede
  kan se. Dette gjelder også ved forsinkede transaksjoner, justering av
  klokken og omstart.
- Klokkeslett alene er ikke nok. Et sekvensnummer som du tildeler før
  transaksjonen er fullført (committed), er heller ikke nok.
- Publiser alle poster med samme `changeId` samtidig.
- Gi alle poster med samme `changeId` på samme side, også når siden får mer
  enn 1000 poster.
- Svar med en feil hvis du ikke kan gi hele gruppen. Ikke gi et ufullstendig
  svar.
- Ikke avrund `changeId` i JSON eller i URL-parametre. JavaScript-typen
  `Number` kan ikke representere alle `int64`-verdiene nøyaktig.

`pageSize` er antallet klienten ønsker, ikke en grense. Alle leverandører må
støtte verdier fra 1 til 1000. Standardverdien er 100.

### Tildele `changeId`

En databasesekvens alene er ikke nok. To transaksjoner kan få 41 og 42, og
transaksjonen med 42 kan bli fullført først. Klienten leser da 42 og lagrer
posisjonen. Når 41 blir synlig, ber klienten bare om poster etter 42, og 41
går tapt.

Bruk derfor en utboks (outbox) og én publiseringsjobb:

1. Skriv endringen til en utbokstabell i samme transaksjon som endringen i
   kildesystemet.
2. La én publiseringsjobb lese fullførte rader fra utboksen.
3. Start en transaksjon i jobben, og ta en lås som bare én jobb kan ha.
4. Tildel én ny `changeId` til gruppen. Verdien må være høyere enn alle
   tidligere publiserte verdier.
5. Skriv alle radene i gruppen til tabellen for publiserte poster.
6. Fjern radene fra utboksen i samme transaksjon.
7. Fullfør transaksjonen (commit).

Klienten ser da hele gruppen samtidig, og nye grupper får alltid høyere
`changeId`. Bruker du et tidsstempel som `changeId`, tildeler du det i steg 4.
Bruk aldri en lavere eller lik verdi som forrige gruppe, også når klokken går
tilbake.

Ved sletting tildeler du en ny `changeId` da publiseringsjobben publiserer
slettingen. Ikke bruk et eldre slettetidspunkt fra kilden.

## Metadata Polling API

`POST /api/v1/metadata/queries` gir gjeldende metadata og slettemarkører for
én mottaker. Klienten sender mottakeren i `eksponertFor` og posisjonen i
`changeId`.

- Ved `changeId: 0` gir du en fullstendig oversikt over gjeldende poster for
  mottakeren. Ta med slettemarkører som du fortsatt har lagret.
- Ved en høyere `changeId` gir du bare den nyeste tilstanden for poster med
  høyere `changeId`.
- Gi samme `meldingId` høyst én gang per side.
- Sorter etter `changeId`, laveste først. Ved lik `changeId` sorterer du etter
  `meldingId` i leksikografisk UTF-8-byteorden.
- Behold en slettemarkør i minst 30 dager. Behold den også til klienten har
  bekreftet at den er behandlet. Se
  [Bekreftelse fra klienten](#bekreftelse-fra-klienten).
- Svar med `409 / META-0011` hvis du har mistet dataene du trenger for å bruke
  `changeId`.

[Reglene for Metadata Polling API](POLLING-REGLER.md) beskriver hvordan du
finner slettinger, håndterer bytte av mottaker og støtter gjenoppretting.

### Implementere Metadata Polling API

Behandle hver forespørsel slik:

1. Kontroller tokenet. Se [Tilgang og sikkerhet](#tilgang-og-sikkerhet).
2. Kontroller at klienten har tilgang til mottakeren. Svar med
   `403 / META-0004` hvis den ikke har det.
3. Kontroller kroppen. `changeId` må være et heltall fra 0 til
   9223372036854775807. `pageSize` må være fra 1 til 1000. Svar med
   `400 / META-0001` ved ugyldige verdier.
4. Start en lesetransaksjon som ser samme datagrunnlag hele tiden (for
   eksempel `REPEATABLE READ` i PostgreSQL).
5. Hent de første postene. Se spørringen under.
6. Hvis du fikk poster, hent resten av gruppen med samme `changeId` som den
   siste posten.
7. Sett `nextChangeId` til `changeId` for den siste posten. Hvis listen er tom,
   bruker du `changeId` fra forespørselen.
8. Svar med `200` og `Cache-Control: no-store`.

```sql
-- Steg 5
SELECT * FROM publisert_post
WHERE tilgangskontekst = :kontekst
  AND mottaker_type = :type AND mottaker_verdi = :verdi
  AND change_id > :changeId
ORDER BY change_id, melding_id COLLATE "C"
LIMIT :pageSize;

-- Steg 6
SELECT * FROM publisert_post
WHERE tilgangskontekst = :kontekst
  AND mottaker_type = :type AND mottaker_verdi = :verdi
  AND change_id = :sisteChangeId
  AND melding_id COLLATE "C" > :sisteMeldingId
ORDER BY melding_id COLLATE "C";
```

`COLLATE "C"` gir byteorden i PostgreSQL. Bruk tilsvarende sortering i andre
databaser.

#### Bekreftelse fra klienten

Klienten sender ingen egen bekreftelse. Klienten bekrefter med `changeId` i
neste forespørsel for samme mottaker:

1. Klienten får en side med poster.
2. Klienten behandler alle postene på siden og fullfører endringene i
   indeksen.
3. Klienten lagrer `nextChangeId` fra svaret.
4. Klienten sender verdien som `changeId` i neste forespørsel for samme
   mottaker.

En forespørsel med `changeId: 43` betyr at klienten har behandlet alle poster
for mottakeren med `changeId` 43 eller lavere.

Gjør dette i API-et:

1. Kontroller tokenet, tilgangen og kroppen. Se steg 1–3 over.
2. Les `changeId` fra forespørselen.
3. Sammenlign verdien med den bekreftede verdien du har lagret for mottakeren
   og tilgangskonteksten.
4. Lagre den nye verdien hvis den er høyere. Ikke lagre en lavere verdi.

Klienten sender `changeId: 0` ved gjenoppretting. Behold da den bekreftede
verdien du har lagret.

En jobb kan slette en slettemarkør når begge disse vilkårene er oppfylt:

- Slettemarkøren er minst 30 dager gammel.
- Den bekreftede verdien for mottakeren og tilgangskonteksten er lik eller
  høyere enn markørens `changeId`.

Eksempel: En slettemarkør har `changeId` 43 og er 31 dager gammel. Den
bekreftede verdien er 42. Behold markøren. Neste forespørsel har
`changeId: 43`. Nå kan jobben slette markøren.

Hvis klienten ikke sender en ny forespørsel for mottakeren, er markøren ikke
bekreftet. Behold markøren.

Svar med `409 / META-0011` hvis du har mistet dataene du trenger for å bruke
`changeId`. Et eksempel er at du har lest inn en sikkerhetskopi som mangler
publiserte endringer.

## Metadata Changelog API

`GET /api/v1/metadata/changes?afterChangeId=40` gir oppføringene i loggen etter
posisjon 40. Forespørselen har ikke et mottakerfilter. Tilgangen klienten har,
avgjør hvilke oppføringer klienten får.

- Gi hver endring av en post som en egen oppføring.
- Sorter etter `changeId`, laveste først. Ikke hopp over oppføringer.
- Ikke endre innholdet eller rekkefølgen i publiserte oppføringer.
- Ikke legg til oppføringer i en publisert gruppe.
- Ikke nullstill loggen.
- Behold historikken i minst 30 døgn fra publisering. Behold eller slett alle
  oppføringer med samme `changeId` samlet.
- Svar med `410 / CHANGE-0005` hvis klienten ber om historikk som er slettet.
- Svar med `400 / CHANGE-0001` ved ukjente eller gjentatte URL-parametre.

Klienten trenger enten en logg med alle relevante opprettelser, eller en
oversikt over gjeldende poster med en tilhørende posisjon i loggen. API-et gir
ikke en slik oversikt. Har kildesystemet poster fra før du starter loggen,
legger du inn en opprettelse for hver gjeldende post når du starter loggen.

### Implementere Metadata Changelog API

Lagre et internt løpenummer for hver oppføring. Det holder rekkefølgen fast
mellom oppføringer med samme `changeId`.

Behandle hver forespørsel slik:

1. Kontroller tokenet. Se [Tilgang og sikkerhet](#tilgang-og-sikkerhet).
2. Finn tilgangskonteksten til klienten. Svar med `403 / CHANGE-0003` hvis
   klienten ikke har tilgang til loggen.
3. Avvis andre URL-parametre enn `afterChangeId` og `pageSize`. Avvis også
   gjentatte parametre. Svar med `400 / CHANGE-0001`.
4. Kontroller at `afterChangeId` er et heltall fra 0 til den siste publiserte
   posisjonen. Kontroller at `pageSize` er fra 1 til 1000. Ikke avrund eller
   rett verdiene. Svar med `400 / CHANGE-0001` ved ugyldige verdier.
5. Svar med `410 / CHANGE-0005` hvis `afterChangeId` er lavere enn den høyeste
   `changeId` du har slettet fra loggen.
6. Start en lesetransaksjon som ser samme datagrunnlag hele tiden.
7. Hent de første oppføringene. Se spørringen under.
8. Hvis du fikk oppføringer, hent resten av gruppen med samme `changeId` som
   den siste oppføringen.
9. Sett `nextChangeId` til `changeId` for den siste oppføringen. Hvis listen er
   tom, bruker du `afterChangeId`, eller `0` hvis parameteren mangler.
10. Svar med `200` og `Cache-Control: no-store`.

```sql
-- Steg 7
SELECT * FROM endringslogg
WHERE tilgangskontekst = :kontekst
  AND change_id > :afterChangeId
ORDER BY change_id, lopenummer
LIMIT :pageSize;

-- Steg 8
SELECT * FROM endringslogg
WHERE tilgangskontekst = :kontekst
  AND change_id = :sisteChangeId
  AND lopenummer > :sisteLopenummer
ORDER BY lopenummer;
```

Lag en jobb som sletter gamle oppføringer:

1. Finn grupper der alle oppføringene er publisert for minst 30 døgn siden.
2. Slett hele grupper. Ikke slett bare en del av en gruppe.
3. Lagre den høyeste `changeId` du slettet, i samme transaksjon. Steg 5 over
   bruker verdien.

## Tilgang og sikkerhet

API-ene er ikke offentlige. Klienten sender et Maskinporten-token i
`Authorization: Bearer <token>`. Tokenet identifiserer KS Digital. Det gir ikke
i seg selv tilgang til en bestemt kundes data eller mottaker.

Kontroller tokenet ved hver forespørsel:

1. Kontroller signaturen med Maskinportens signeringsnøkler og tillatte
   algoritmer.
2. Kontroller at `iss` er Maskinporten for riktig miljø.
3. Kontroller at tokenet ikke er utløpt. Kontroller `nbf` hvis feltet finnes.
4. Kontroller at `aud` er den konfigurerte audience-verdien for API-et og
   miljøet.
5. Kontroller at `scope` inneholder det konfigurerte scopet som en egen verdi.
6. Kontroller at `consumer.authority` er `iso6523-actorid-upis`.
7. Kontroller at `consumer.ID` er `0192:` og KS Digitals organisasjonsnummer.
8. Avvis tokenet hvis det inneholder `supplier`. Delegert tilgang støttes ikke.

Svar med `401` når tokenet mangler eller er ugyldig. Svar med `403` når et
gyldig token har `supplier`, eller mangler scope, organisasjon eller tilgang
til kundens data. Et token for ett API skal ikke gi tilgang til et annet API.

Følg også disse kravene:

- Bruk TLS.
- Kontroller tilgangen til kundens data ved hver forespørsel.
- Avvis hele forespørselen ved manglende tilgang. Ikke vis om mottakeren
  finnes eller har poster.
- Send `Cache-Control: no-store` ved status `200`.
- Ikke logg token, identifikatorer eller metadata. Dette gjelder også proxyer
  og sporingsverktøy.
- Ikke legg personidentifikatorer eller metadata i feilsvar.
- Gjør det mulig å stenge tilgangen for klienten på din side.

## Feilsvar

Feilsvar følger det felles Fiks-formatet med `status`, `message` og
`errorCode`. Ved `429` og `503` sender du `Retry-After`. Spesifikasjonene viser
alle feilkodene:

- Metadata Polling API bruker koder som begynner med `META-`.
- Metadata Changelog API bruker koder som begynner med `CHANGE-`.

## Mer informasjon

- [Innsyn Index API v2 i Swagger Editor](https://editor-next.swagger.io/?url=https://developers.fiks.ks.no/api/innsyn-index-api-v2.json),
  som klienten bruker til å indeksere postene i Fiks Innsyn
- [Reglene for Metadata Polling API](POLLING-REGLER.md)
- [Intern dokumentasjon](INTERN-DOKUMENTASJON.md) om klienten, indekseringen i
  Fiks Innsyn og tilgangsstyringen hos KS Digital
- Kontakt: Fiks brukerstøtte, <fiks@ksdigital.no>
