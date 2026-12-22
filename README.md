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

## Slik lager du API-et

Denne dokumentasjonen beskriver hva API-et må gjøre. Du velger selv teknologi
og hvordan du lager det.

1. Velg ett av API-ene ut fra tabellen over.
2. Gi postene innholdet som [Felles krav til postene](#felles-krav-til-postene)
   beskriver.
3. Tildel `changeId` slik at kravene i
   [Tildele `changeId`](#tildele-changeid) er oppfylt.
4. Gi svarene som seksjonen for API-et beskriver:
   [Metadata Polling API](#metadata-polling-api) eller
   [Metadata Changelog API](#metadata-changelog-api).
5. Kontroller Maskinporten-tokenet og tilgangen ved hver forespørsel. Se
   [Tilgang og sikkerhet](#tilgang-og-sikkerhet).
6. Kontroller svarene mot spesifikasjonen i testmiljøet før du tar API-et i
   bruk i produksjon.

### Konfigurasjon

Gjør disse verdiene konfigurerbare. Bruk egne verdier for test og produksjon.

- vertsnavnet til API-et (ikke `.example`-navnene i spesifikasjonene)
- utstederen (`iss`) og signeringsnøklene til Maskinporten
- audience-verdien (`aud`) for API-et
- scopet
- hvilke kunder og data klienten har tilgang til

KS Digitals organisasjonsnummer er `931796003`. Verdien er den samme i test og
produksjon. Scopet er ikke fastsatt ennå. Klienten sender ikke
Maskinporten-token ennå.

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
skjemaet for verdien. Skjemaene ligger i
[`schema/domain` i fiks-innsyn-json-schema](https://github.com/ks-no/fiks-innsyn-json-schema/tree/main/schema/domain).

| `versjon` | Skjema |
| --- | --- |
| `FAKTURA_V1` | [`faktura.v1.json`](https://github.com/ks-no/fiks-innsyn-json-schema/blob/main/schema/domain/faktura.v1.json) |
| `MAPPE_V1` | [`mappe/mappe.v1.json`](https://github.com/ks-no/fiks-innsyn-json-schema/blob/main/schema/domain/mappe/mappe.v1.json) |
| `JOURNALPOST_V1` | [`mappe/journalpost.v1.json`](https://github.com/ks-no/fiks-innsyn-json-schema/blob/main/schema/domain/mappe/journalpost.v1.json) |
| `BARNEVERN_MAPPE_V1` | [`barnevern/mappe.v1.json`](https://github.com/ks-no/fiks-innsyn-json-schema/blob/main/schema/domain/barnevern/mappe.v1.json) |
| `BARNEVERN_JOURNALPOST_V1` | [`barnevern/journalpost.v1.json`](https://github.com/ks-no/fiks-innsyn-json-schema/blob/main/schema/domain/barnevern/journalpost.v1.json) |
| `INNSENDT_SKJEMA_V1` | [`innsendt.skjema.v1.json`](https://github.com/ks-no/fiks-innsyn-json-schema/blob/main/schema/domain/innsendt.skjema.v1.json) |
| `SKJEMAKLADD_V1` | [`skjema.kladd.v1.json`](https://github.com/ks-no/fiks-innsyn-json-schema/blob/main/schema/domain/skjema.kladd.v1.json) |

Andre verdier er tillatt, men Fiks Innsyn må støtte verdien før klienten kan
indeksere posten.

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

Tildelingen av `changeId` må oppfylle disse kravene:

1. Tildel `changeId` når endringen blir synlig for klienten. Ikke tildel den
   når kildesystemet lager endringen.
2. Gi hver ny verdi en høyere verdi enn alle verdier som klienten allerede kan
   se.
3. Gjør en verdi synlig bare når alle lavere verdier er synlige. En endring
   med lavere `changeId` må aldri bli synlig senere.
4. Gjør alle poster med samme `changeId` synlige samtidig.
5. Ikke legg poster til en `changeId` som er synlig.
6. Ikke bruk en verdi på nytt, heller ikke etter omstart eller gjenoppretting.

Krav 3 er det vanligste problemet. En databasesekvens alene oppfyller ikke
kravet. To transaksjoner kan få 41 og 42, og transaksjonen med 42 kan bli
fullført først. Klienten leser da 42 og lagrer posisjonen. Når 41 blir
synlig, ber klienten bare om poster etter 42, og 41 går tapt.

Hvis flere prosesser eller transaksjoner kan tildele verdier, må bare én av
dem tildele og gjøre verdier synlige om gangen. Bruk for eksempel en lås i
databasen.

Bruker du et tidsstempel som `changeId`, gjelder de samme kravene. Bruk aldri
en lavere eller lik verdi som forrige gruppe, også når klokken går tilbake.

Ved sletting tildeler du en ny `changeId` når slettingen blir synlig for
klienten. Ikke bruk et eldre slettetidspunkt fra kilden.

## Metadata Polling API

`POST /api/v1/metadata/queries` gir gjeldende metadata og slettemarkører for
én mottaker. Klienten sender mottakeren i `eksponertFor` og posisjonen i
`changeId`.

[Reglene for Metadata Polling API](POLLING-REGLER.md) beskriver hvordan du
finner slettinger, håndterer bytte av mottaker og støtter gjenoppretting.

### Forespørselen

Kontroller forespørselen i denne rekkefølgen:

1. Kontroller tokenet. Se [Tilgang og sikkerhet](#tilgang-og-sikkerhet).
   Svar med `401 / META-0003` hvis tokenet er ugyldig.
2. Kontroller at klienten har tilgang til mottakeren og tilgangskonteksten.
   Svar med `403 / META-0004` hvis den ikke har det.
3. Kontroller kroppen. `changeId` må være et heltall fra 0 til
   9223372036854775807. `pageSize` må være fra 1 til 1000. Standardverdien er
   100. Svar med `400 / META-0001` ved ugyldige verdier.

### Systemkontroll uten persondata

Fødselsnummeret `00000000000` er reservert for systemkontroll.
Klienten sender `identifikatorType: FODSELSNUMMER`, `changeId: 0` og `pageSize: 1`
til det vanlige endepunktet. Leverandøren skal svare med `200 OK`,
`records: []` og `nextChangeId: 0`.

Kontroller token, scope, audience og klientens tilgang til den avtalte
tilgangskonteksten før du svarer. Testmottakeren trenger ikke å finnes i kundens
data. Ugyldig token og manglende tilgang skal fortsatt gi `401` eller `403`.
Gi aldri metadata eller slettemarkører for testmottakeren.
Ved andre gyldige posisjoner skal `nextChangeId` være lik forespurt `changeId`.

### Svaret

Et svar med status `200` må oppfylle disse kravene:

- Siden har bare poster for mottakeren i forespørselen, i tilgangskonteksten
  til klienten.
- Siden har bare poster med høyere `changeId` enn verdien i forespørselen.
- Ved `changeId: 0` gir sidene til sammen alle gjeldende poster for
  mottakeren og alle slettemarkører som du fortsatt har lagret.
- Hver post viser den nyeste tilstanden. Samme `meldingId` er høyst én gang
  på siden.
- Postene er sortert etter `changeId`, laveste først. Ved lik `changeId` er de
  sortert etter `meldingId` i leksikografisk UTF-8-byteorden.
- Siden har de første `pageSize` postene, eller alle hvis det er færre.
- Siden har også resten av postene med samme `changeId` som den siste posten.
  Dette gjelder også når siden får mer enn `pageSize` eller 1000 poster.
- Hele siden bygger på ett og samme sett med publiserte tilstander.
- `nextChangeId` er `changeId` for den siste posten. Hvis `records` er tom,
  er `nextChangeId` lik `changeId` i forespørselen.
- Svaret har headeren `Cache-Control: no-store`.

Svar med en feil i stedet for en ufullstendig side:

- `409 / META-0011` hvis du har mistet dataene du trenger for å bruke
  `changeId`. Et eksempel er en sikkerhetskopi som mangler publiserte
  endringer.
- `503 / META-0010` med `Retry-After` hvis du ikke kan gi et svar fra ett og
  samme datagrunnlag nå.
- En feil, for eksempel `500 / META-0009`, hvis gjennomgangen av kilden feiler
  eller er ufullstendig, eller hvis du ikke kan gi hele gruppen.

### Slettemarkører

Behold en slettemarkør i minst 30 dager. Behold den også til klienten har
bekreftet at den er behandlet.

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

API-et må derfor huske den høyeste `changeId` som klienten har sendt for hver
mottaker og tilgangskontekst. Det er den bekreftede verdien. En lavere verdi
endrer ikke den bekreftede verdien. Dette gjelder også `changeId: 0` ved
gjenoppretting.

Du kan slette en slettemarkør når begge disse vilkårene er oppfylt:

- Slettemarkøren er minst 30 dager gammel.
- Den bekreftede verdien for mottakeren og tilgangskonteksten er lik eller
  høyere enn markørens `changeId`.

Eksempel: En slettemarkør har `changeId` 43 og er 31 dager gammel. Den
bekreftede verdien er 42. Behold markøren. Neste forespørsel har
`changeId: 43`. Nå kan du slette markøren.

Hvis klienten ikke sender en ny forespørsel for mottakeren, er markøren ikke
bekreftet. Behold markøren.

## Metadata Changelog API

`GET /api/v1/metadata/changes?afterChangeId=40` gir oppføringene i loggen etter
posisjon 40. Forespørselen har ikke et mottakerfilter. Tilgangen klienten har,
avgjør hvilke oppføringer klienten får.

### Loggen

Loggen må oppfylle disse kravene:

- Hver endring av en post er en egen oppføring.
- Opprettelser og oppdateringer har hele `meldingMetadata`.
- Innholdet og rekkefølgen i publiserte oppføringer endres ikke.
- Ingen oppføringer blir lagt til i en publisert gruppe.
- Loggen blir aldri nullstilt.
- Behold hele historikken, også slettemarkører, så lenge loggen er i bruk.
- Gi alle oppføringer fra starten av loggen når klienten starter fra `0`.

Loggen må inneholde alle relevante opprettelser. Har kildesystemet poster fra
før du starter loggen, legger du inn en opprettelse for hver gjeldende post.
Hvis historikken går tapt eller tilgangen endres, må du kontakte klienten.
Ikke fortsett fra en nyere posisjon uten å avklare gjenoppretting.

Dette kravet erstatter det tidligere kravet om minst 30 døgns lagring.
Kontroller at leverandøren oppfyller kravet før API-et tas i bruk.

### Forespørselen

Kontroller forespørselen i denne rekkefølgen:

1. Kontroller tokenet. Se [Tilgang og sikkerhet](#tilgang-og-sikkerhet).
   Svar med `401 / CHANGE-0002` hvis tokenet er ugyldig.
2. Kontroller at klienten har tilgang til loggen i tilgangskonteksten. Svar
   med `403 / CHANGE-0003` hvis den ikke har det.
3. Kontroller URL-parametrene. Svar med `400 / CHANGE-0001` i disse
   tilfellene:
   - en annen parameter enn `afterChangeId` og `pageSize`
   - en gjentatt parameter
   - `afterChangeId` er ikke et heltall fra 0 til den siste publiserte
     posisjonen
   - `pageSize` er ikke fra 1 til 1000
Ikke avrund eller rett parameterverdiene. Uten `afterChangeId` starter
oppslaget ved `0`. Standardverdien for `pageSize` er 100.

### Svaret

Et svar med status `200` må oppfylle disse kravene:

- Siden har bare oppføringer i tilgangskonteksten til klienten.
- Siden har bare oppføringer med høyere `changeId` enn `afterChangeId`.
- Oppføringene er sortert etter `changeId`, laveste først. Ingen oppføringer
  er hoppet over.
- Oppføringer med samme `changeId` har alltid samme rekkefølge.
- Siden har de første `pageSize` oppføringene, eller alle hvis det er færre.
- Siden har også resten av oppføringene med samme `changeId` som den siste
  oppføringen. Dette gjelder også når siden får mer enn `pageSize` eller 1000
  oppføringer.
- Hele siden bygger på ett og samme datagrunnlag.
- `nextChangeId` er `changeId` for den siste oppføringen. Hvis `changes` er
  tom, er `nextChangeId` lik `afterChangeId`, eller `0` hvis parameteren
  mangler.
- Svaret har headeren `Cache-Control: no-store`.

Svar med en feil i stedet for en ufullstendig side:

- `503 / CHANGE-0008` med `Retry-After` hvis du ikke kan gi et svar fra ett og
  samme datagrunnlag nå.
- En feil, for eksempel `500 / CHANGE-0007`, hvis du ikke kan gi hele gruppen.
  Ikke gi en høyere posisjon.

## Tilgang og sikkerhet

API-ene er ikke offentlige. Hver forespørsel må ha et gyldig token fra
Maskinporten.

### Slik får klienten tokenet

1. KS Digital har én klient i Maskinporten. Klienten har tilgang til ett
   felles scope.
2. Klienten ber Maskinporten om et token med scopet og med audience-verdien
   for API-et ditt.
3. Maskinporten signerer tokenet med sin private nøkkel.
4. Klienten sender tokenet i `Authorization: Bearer <token>` ved hver
   forespørsel til API-et ditt.

Du trenger ikke en egen klient i Maskinporten for å kontrollere tokenet.
Maskinporten publiserer de offentlige nøklene som du kontrollerer signaturen
med.

Tokenet identifiserer KS Digital. Det gir ikke i seg selv tilgang til en
bestemt kundes data eller mottaker. Du må kontrollere den tilgangen separat.

### Verdier for hvert miljø

| Verdi | Test | Produksjon |
| --- | --- | --- |
| Utsteder (`iss`) | `https://test.maskinporten.no/` | `https://maskinporten.no/` |
| Nøkler (JWKS) | `https://test.maskinporten.no/jwk` | `https://maskinporten.no/jwk` |
| Metadata | `https://test.maskinporten.no/.well-known/oauth-authorization-server` | `https://maskinporten.no/.well-known/oauth-authorization-server` |
| Audience (`aud`) | din verdi for test | din verdi for produksjon |
| Scope | det felles scopet | det felles scopet |
| `consumer.ID` | `0192:931796003` | `0192:931796003` |

Velg en stabil audience-verdi for hvert miljø, for eksempel API-ets
HTTPS-adresse. Ikke bruk samme verdi i test og produksjon. Ikke bruk samme
verdi for to API-er.

`931796003` er organisasjonsnummeret til KS Digital. `0192` er koden for
norske organisasjonsnumre. Scopet er ikke fastsatt ennå.

### Innholdet i tokenet

Tokenet er en JWT. Når du dekoder tokenet, ser innholdet omtrent slik ut:

```jsonc
// Header
{ "kid": "<nøkkel-ID>", "alg": "RS256" }

// Innhold
{
  "iss": "https://test.maskinporten.no/",
  "aud": "https://api.test.leverandor.example/min-kommune",
  "scope": "<scope>",
  "consumer": {
    "authority": "iso6523-actorid-upis",
    "ID": "0192:931796003"
  },
  "client_id": "<klient-ID>",
  "token_type": "Bearer",
  "iat": 1766340000,
  "exp": 1766340120,
  "jti": "<token-ID>"
}
```

### Kontroller tokenet

Gjør disse kontrollene ved hver forespørsel, i denne rekkefølgen:

1. Les headeren `Authorization`. Svar med `401` hvis den mangler eller ikke
   begynner med `Bearer `.
2. Les `alg` fra headeren i tokenet. Godta bare `RS256`, `RS384` og `RS512`.
   Avvis alle andre verdier, også `none` og `HS256`.
3. Les `kid` fra headeren i tokenet. Finn nøkkelen med samme `kid` i JWKS for
   miljøet. Avvis tokenet hvis du ikke finner nøkkelen, også etter at du har
   hentet nøklene på nytt.
4. Kontroller signaturen med den offentlige nøkkelen og algoritmen fra steg 2.
   Avvis tokenet hvis signaturen er ugyldig. Ikke stol på feltene i innholdet
   før signaturen er kontrollert.
5. Kontroller at `iss` er nøyaktig lik utstederen for miljøet, med `/` til
   slutt. Avvis et token fra testmiljøet i produksjon, og omvendt.
6. Kontroller tiden:
   - Avvis tokenet hvis `exp` mangler eller er passert.
   - Avvis tokenet hvis `nbf` finnes og er i framtiden.
   - Tillat et avvik i klokken på høyst 60 sekunder.
7. Kontroller at `aud` er nøyaktig lik audience-verdien for API-et og miljøet.
   Avvis tokenet hvis `aud` mangler.
8. Del `scope` på mellomrom. Kontroller at én av verdiene er nøyaktig lik
   scopet. Ikke søk etter scopet som en del av teksten.
9. Kontroller at `consumer.authority` er `iso6523-actorid-upis`.
10. Kontroller at `consumer.ID` er nøyaktig lik `0192:931796003`.
11. Avvis tokenet hvis det har feltet `supplier`. Delegert tilgang støttes ikke.
12. Kontroller at klienten har tilgang til kundens data og til mottakeren.

Ikke bruk `client_id` til tilgangskontroll. Digdir anbefaler det ikke, og
KS Digital kan bytte klient uten at scopet eller organisasjonsnummeret
endres.

| Resultat | Status |
| --- | --- |
| Steg 1–7 feiler | `401` (`META-0003` eller `CHANGE-0002`) |
| Steg 8–12 feiler | `403` (`META-0004` eller `CHANGE-0003`) |

Avvis hele forespørselen ved `401` og `403`. Ikke vis om mottakeren finnes
eller har poster.

### Nøkler og mellomlagring

Maskinporten bytter nøkler. Hent derfor nøklene fra JWKS-adressen, og ikke
legg dem inn i koden.

- Mellomlagre nøklene.
- Hent nøklene på nytt når tokenet har en `kid` som du ikke finner.
- Begrens hvor ofte du henter nøklene på nytt. Da kan ugyldige token ikke
  lage mange kall til Maskinporten.
- Ikke mellomlagre resultatet av kontrollen lenger enn til `exp`.

### Bruk et bibliotek

Bruk et ferdig bibliotek for JWT-kontroll. Eksempler er Spring Security OAuth2
Resource Server for Java og `Microsoft.AspNetCore.Authentication.JwtBearer`
for .NET. Konfigurer utsteder, JWKS-adresse, audience og tillatte algoritmer.
Da kontrollerer biblioteket signaturen, `iss`, `aud`, `exp` og `nbf` (steg 2–7).
Legg til egne kontroller for `scope`, `consumer` og `supplier`. Bibliotekene
kontrollerer ikke disse feltene selv.

### Andre krav

- Bruk TLS.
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
