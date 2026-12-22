# Intern dokumentasjon for Min kommune og KS Digital

Denne filen beskriver klienten i Min kommune, indekseringen i Fiks Innsyn og
planlagt tilgangsstyring hos KS Digital. Leverandører som skal lage API-et,
finner kravene i [README](README.md).

Dataleverandører kan bruke ett av to API-er for å gi Min kommune tilgang til
metadata. Begge er i versjon v1 og bruker OpenAPI 3.1.

- [Metadata Polling API](specs/min-kommune-data-provider-polling-api-v1.json) gir
  gjeldende metadata og slettemarkører for én kjent mottaker om gangen.
- [Metadata Changelog API](specs/min-kommune-data-provider-changelog-api-v1.json) gir
  hver endring i loggens rekkefølge, uten mottakerfilter. Velg dette API-et
  hvis leverandøren har en logg der tidligere oppføringer ikke endres.

Spesifikasjonene viser felt, feilkoder og eksempler. API-ene kan versjoneres
uavhengig. Presentasjonen i PDF og PowerPoint beskriver en eldre kontrakt.

## Metadata Polling API

Start med mottakeren i `eksponertFor` og `changeId: 0`. Fullfør endringene i
indeksen før du sender `nextChangeId` som `changeId` i neste forespørsel.
Se [reglene for Metadata Polling API](POLLING-REGLER.md).

## Metadata Changelog API

`GET /api/v1/metadata/changes?afterChangeId=40` gir endringer etter posisjon
40. Den avtalte tilgangen (tilgangskonteksten) avgjør hvilke oppføringer
klienten får. En manglende oppføring betyr ikke sletting. En slettemarkør
har `deleted: true` og beholder postens `versjon`. Se
[sletting i Fiks Innsyn](#sletting-i-fiks-innsyn).

### Lese og lagre posisjonen

1. Behandle hele siden slik at resultatet ikke går tapt ved avbrudd.
2. Lagre `nextChangeId` fra svaret, ikke en posisjon basert på klokken.
3. Send verdien som `afterChangeId` i neste forespørsel.

Fortsett til `changes` er tom, uansett hvor stor siden er. `pageSize` er
et ønske, ikke en grense. Alle oppføringer med samme `changeId` kommer på
samme side, også når siden får mer enn 1000 oppføringer. Det kan være hull
mellom posisjonene. Ved feil beholder du den lagrede posisjonen.

### Publisere oppføringer

Avklar relevante transaksjoner før du publiserer oppføringer. Publiser alle
oppføringer med samme `changeId` samtidig. Ikke endre rekkefølgen eller
legg noe til en publisert gruppe. Ikke nullstill loggen. Hvis API-et ikke
kan gi en hel gruppe, skal leverandøren svare med en feil og varsle.

Behold `int64`-verdier uten avrunding i JSON og URL-parametre. JavaScript-typen
`Number` kan ikke representere alle verdiene nøyaktig.

### Oppstart og gjenoppretting

Start ved `0` ved første synkronisering. Leverandøren skal beholde hele
historikken og alle relevante opprettelser. Klienten kan derfor lese loggen
på nytt fra `0` når tilgangen er uendret og hele historikken er bevart.

Hvis historikken går tapt eller tilgangen endres, er gjennomlesning fra `0`
ikke tilstrekkelig. Sammenlign da en oversikt med indeksen og rett forskjellene.
En leverandør som fortsatt svarer med `410`, følger ikke den oppdaterte
kontrakten. Stopp behandlingen og avklar gjenoppretting med leverandøren.

### Behandling i loggens rekkefølge

Behandle hver logg i rekkefølge med uendret tilgang. Ikke bruk `changeId`
som unik ID for en endring. Flere endringer kan ha samme posisjon,
også for samme post.

Lagre ventende oppgaver slik at de overlever avbrudd, eller bruk en annen
løsning som tåler nye forsøk. Sørg for at eldre oppføringer ikke overskriver
nyere tilstand ved nye forsøk. Behandle bare endringer parallelt hvis
dataene har en egen måte å vise hvilken versjon som er nyest.

## ID-er ved indeksering i Fiks Innsyn

Bruk `PUT /innsyn-index/api/v2/indexRequest` i
[Innsyn Index API v2](https://developers.fiks.ks.no/api/innsyn-index-api-v2.json)
for å opprette eller oppdatere poster. Send høyst 5000 meldinger i
`meldinger` per forespørsel.

- Send `meldingId`, `fiksOrganisasjonId`, `eksponertFor` og `versjon` uendret.
  `fiksOrganisasjonId` er UUID-en til Fiks-organisasjonen med ansvar for
  indekseringen, ikke mottakerens organisasjonsnummer.
- Send `meldingMetadata` som JSON i UTF-8, kodet med standard Base64.
- Bruk avtalt `sikkerhetsniva`.

Bruk `meldingId` som stabil ID for kildeposten og mottakeren. Ikke bruk et
fødselsnummer som meldings-ID. Send D-numre som `FODSELSNUMMER`, med 11 sifre
i `verdi`. Behold innledende nuller.

`versjon` angir metadatatype og skjemaversjon, ikke posisjonen `changeId`.
Bruk riktig `$id` for skjemaet i
[`schema/domain` i fiks-innsyn-json-schema](https://github.com/ks-no/fiks-innsyn-json-schema/tree/main/schema/domain).
Relative referanser i skjemaet må virke. Legg skjemaet til i kontrakten ved
nye typer. Avtal versjonsverdien og kontroller at Index API støtter den.

| `versjon` | Skjema | `meldingType` ved sletting |
| --- | --- | --- |
| `FAKTURA_V1` | `faktura.v1.json` | `faktura` |
| `MAPPE_V1` | `mappe/mappe.v1.json` | `mappe` |
| `JOURNALPOST_V1` | `mappe/journalpost.v1.json` | `journalpost` |
| `BARNEVERN_MAPPE_V1` | `barnevern/mappe.v1.json` | `barnevernmappe` |
| `BARNEVERN_JOURNALPOST_V1` | `barnevern/journalpost.v1.json` | `barnevernjournalpost` |
| `INNSENDT_SKJEMA_V1` | `innsendt.skjema.v1.json` | `innsendtskjema` |
| `SKJEMAKLADD_V1` | `skjema.kladd.v1.json` | `skjemakladd` |

### Kontroll av indeksoppdateringer

HTTP `200` betyr ikke at alle meldingene er indeksert. Kontroller antall
behandlede meldinger og bruk ID-ene i `meldingerUtenSamtykke` til å finne
meldingene i forespørselen. Bruk samme ID ved nye forsøk.

Index API avviser ikke eldre endringer basert på `changeId` eller `versjon`.
Behandle derfor sletting og indeksering av samme post i rekkefølge. Se
[reglene for polling](POLLING-REGLER.md#index-api-og-feil) eller
[endringsloggen](#behandling-i-loggens-rekkefølge).

### Sletting i Fiks Innsyn

Bruk det synkrone endepunktet `POST /innsyn-index/api/v1/delete/slettByMeldingId`
med avtalt integrasjonstilgang. Send høyst 1000 meldinger i `meldinger` per
forespørsel. Send `meldingId`. Bruk `fiksOrganisasjonId` som `fiksOrgId`.
Finn `meldingType` fra `versjon` i tabellen over.

Kontroller at slettingen lyktes før du lagrer ny posisjon. Ved bruk av
endringsloggen kan du i stedet lagre en sletteoppgave før du lagrer ny
posisjon. Oppgaven må overleve et avbrudd.

## Tilgang og drift

API-ene er ikke offentlige. Både Metadata Polling API og Metadata Changelog
API krever Maskinporten-token som beskrevet i hver spesifikasjon.

Avtal tilgang og hvordan dere skiller kunders data før produksjonsbruk.
Avtal også hvordan dere håndterer endrede rettigheter. Nye rettigheter kan
kreve et fullt oppslag.

Bruk TLS. Kontroller tilgang ved hver forespørsel. Avvis hele forespørselen
ved manglende tilgang uten å røpe hvilke numre som finnes. Send
`Cache-Control: no-store` ved status `200`. Unngå å logge innholdet i
forespørsler og svar, også i proxyer eller sporingsverktøy.

Bruk leverandørens avtalte test- og produksjonsverter, ikke `.example`-navnene
i spesifikasjonene.

### Maskinporten for metadata-API-ene

Modellen bruker ett felles scope som KS Digital eier, i stedet for ett scope
per leverandør. KS Digital må avklare med Digdir at scopet kan tildeles vår
egen klient og brukes for disse API-ene. KS Digitals organisasjonsnummer er
`931796003`, og leverandøren kontrollerer at `consumer.ID` er
`0192:931796003`. Scopeverdien er ikke fastsatt i denne dokumentasjonen.
KS Digital må oppgi scopet til leverandørene før løsningen tas i bruk.
Fetcher-tjenesten sender Maskinporten-token til både polling- og changelog-API-er.

KS Digitals klient ber Maskinporten om et token for API-ets avtalte audience.
Bruk en egen audience per API, integrasjon og miljø. Leverandøren kontrollerer
tokenet og tilgangen ved hver forespørsel, slik spesifikasjonene krever.
Tokenet identifiserer KS Digital. Det gir ikke i seg selv tilgang til en
bestemt kundes data eller til mottakeren i `eksponertFor`.

### Krav til konfigurasjonssiden for polling

Konfigurasjonssiden er planlagt. Den må støtte følgende før den brukes til
å aktivere en integrasjon:

- Kontroller den innloggede personen eller integrasjonen i autorisasjonstjenesten.
  Krev `ADMIN` på ressursen for organisasjonens Min kommune-tjeneste
  (`TJENESTE.INNSYN`). Ikke bruk organisasjonens UUID som autorisasjonsressurs.
- Registrer API-ets HTTPS-adresse og en stabil, unik audience per integrasjon
  og miljø. Administratoren registrerer adressen og audience-verdien gjennom
  API-et. Det er ingen separat operatørgodkjenning eller statisk tillatelsesliste.
  Administratorrettigheten innebærer tillit til å velge hvor tokenet skal sendes.
- Vis avtalt scope, KS Digitals organisasjonsnummer og audience-verdien som
  leverandøren skal kontrollere. Verdiene må være fastsatt før aktivering.
- Hold test og produksjon adskilt, med egne adresser, audience-verdier og
  Maskinporten-miljøer. Ikke bruk produksjonstoken mot test eller omvendt.
- Registrer hvilke kunder og data integrasjonen har avtalt tilgang til.
  Kontroller og vedlikehold denne tilgangen separat fra tokenet.
- Vis status og støtt aktivering og deaktivering. Tillat endring av adresse
  eller audience bare etter deaktivering og fullført arbeid.
  Krev bekreftelse på at kilde og tilgangskontekst er uendret.
- Gi en valgfri systemkontroll før aktivering. For polling skal et autorisert
  oppslag på `00000000000` gi `200 OK` med en tom liste.
  Kontrollen skal ikke indeksere data eller endre lagrede posisjoner.

Klienten må bare sende token til den godkjente HTTPS-adressen. Den må ikke
følge videresendinger til andre adresser med tokenet. Beskytt også adresse-
kontrollen mot uønskede kall med plattformens nettverksregler.
Mellomlagre token separat per klient, miljø, scope og audience, og ikke lenger
enn utløpstiden. Ikke logg token, heller ikke i proxyer eller sporingsverktøy.

Deaktivering må stoppe nye kall fra KS Digital. Et allerede utstedt token
kan brukes mot den tiltenkte leverandøren til det utløper. Leverandøren må
derfor også kunne stenge tilgangen på sin side.
