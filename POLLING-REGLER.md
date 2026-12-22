# Regler for Metadata Polling API

Disse reglene gjelder sammen med
[OpenAPI-spesifikasjonen](specs/min-kommune-data-provider-polling-api-v1.json), som
viser felt, feilkoder og eksempler. Du kan også åpne spesifikasjonen i
[Swagger Editor](https://editor-next.swagger.io/?url=https://developers.fiks.ks.no/api/min-kommune-data-provider-polling-api-v1.json).

## Mottaker og identitet

Lagre en egen `changeId` for hver kombinasjon av leverandør, mottaker og
tilgangskontekst (hvilke data klienten har tilgang til). Oppslag for ulike
mottakere kan kjøre parallelt.

Bruk en globalt unik `meldingId` for hver kildepost og mottaker. Behold
`meldingId`, `fiksOrganisasjonId` og meldingstype ved endringer og
gjenoppretting. Skjemaversjonen kan endres innenfor samme meldingstype.

## Systemkontroll

Reserver `FODSELSNUMMER` med verdien `00000000000` for systemkontroll.
Et gyldig, autorisert oppslag skal gi `200 OK` med `records: []`.
Sett `nextChangeId` lik forespurt `changeId`.
Klienten bruker normalt `changeId: 0` og `pageSize: 1`.

Kontroller token, scope, audience og tilgangskontekst som ved andre oppslag.
Ikke krev at testmottakeren finnes i kundens data.
Gi fortsatt `401` eller `403` ved ugyldig token eller manglende tilgang.
Kontrollen skal aldri gi metadata eller slettemarkører.

## Oppslag og posisjoner

Bruk `changeId: 0` ved første oppslag og gjenoppretting. Leverandøren må da
gi en fullstendig oversikt over gjeldende poster, også når eldre
slettemarkører er utløpt. Ta med slettemarkører som fortsatt er lagret.

Publiser poster med samme `changeId` samlet. Nye endringer skal ha høyere
`changeId` enn allerede synlige endringer for samme mottaker og
tilgangskontekst. Dette gjelder også ved samtidige eller forsinkede
transaksjoner, klokkejustering og omstart. Klokkeslett alene er ikke nok.
Et sekvensnummer tildelt før lagring er heller ikke nok. Gi slettingen
posisjonen den får ved publisering, ikke en eldre posisjon fra kilden.

Les `changeId` som `int64` uten avrunding. JavaScript-typen `Number` kan
ikke representere alle verdiene nøyaktig.

## Responser, `pageSize` og `nextChangeId`

`pageSize` er ønsket antall, ikke en grense. Gi alle poster med samme
`changeId` på én side. Svar med en feil hvis API-et ikke kan gi hele gruppen.

1. Behandle hele siden og fullfør endringene i indeksen.
2. Lagre `nextChangeId`.
3. Send verdien som `changeId` i neste forespørsel.

Fortsett til `records` er tom, også når en side har færre poster enn
`pageSize`. Ved løpende endringer kan det ta tid før listen er tom. Vent da
til neste pollingrunde. En tom liste eller en feil betyr ikke at poster skal
slettes. Klienten må tåle å behandle samme post flere ganger.

## Finne og melde slettinger

Bruk pålitelige slettehendelser eller sammenlign tidligere leverte ID-er
med alle poster for samme mottaker i samme datagrunnlag. Bruk ikke kilden
hvis ingen av metodene er mulige. Svar med en feil hvis gjennomgangen
feiler eller er ufullstendig.

Hvis kilden deler inn data etter år, skal leverandøren håndtere årstallene
internt. Kontroller alle tidligere og nye aktuelle år ved hver planlagte
gjennomgang, med mindre pålitelig slettehistorikk dekker dem. Flytt ikke
en kildepost med samme `meldingId` mellom år.

Behold slettemarkøren i minst 30 dager. Behold den også til klienten har
bekreftet at den er behandlet. Klienten bekrefter dette når den sender en
`changeId` som er lik eller høyere enn markørens `changeId`, i en ny
forespørsel for samme mottaker og tilgangskontekst. Se
[Bekreftelse fra klienten](README.md#bekreftelse-fra-klienten).
Ved oppslag fra en eldre posisjon skal leverandøren kunne gi markøren med
samme `changeId`. Hvis posten gjenopprettes, gir API-et den nye tilstanden.

Ved bytte av mottaker skal leverandøren gi en slettemarkør for den gamle
ID-en og opprette en post med ny ID når den nye mottakeren er kjent.
Sletting av en mappe sletter ikke automatisk postene i mappen. Gi en egen
slettemarkør for hver post som skal slettes.

## Index API og feil

Bruk én logisk klient per mottaker, også når klienten kjører på flere
instanser. Fullfør alle oppslag, endringer i indeksen og nye forsøk før neste
runde for mottakeren. Se [reglene for indeksering](INTERN-DOKUMENTASJON.md#id-er-ved-indeksering-i-fiks-innsyn)
og [sletting](INTERN-DOKUMENTASJON.md#sletting-i-fiks-innsyn).

En sletting er vellykket også når Index API bekrefter at ingen poster ble
slettet. Gjentatte slettinger skal ikke ha uønskede følger.

Forkast ventende metadata for ID-er i `meldingerUtenSamtykke`. Fortsett
synkroniseringen. Når en mottaker er registrert som glemt, har Index API og
Forget-tjenesten ansvar for å slette tidligere indekserte poster. Listen
bekrefter ikke at slettingen er fullført. Kontrakten beskriver ikke hva som
skjer hvis personen blir tilgjengelig igjen.

Behold forrige `changeId` ved feil i kilden, indekseringen eller slettingen.
Gjenta operasjonen hvis du ikke vet om den lyktes. Et nytt oppslag kan gi
andre poster. En forsinket forespørsel til Index API kan overskrive nyere
tilstand fordi API-et ikke kontrollerer postens versjon.

## Gjenoppretting

Hvis leverandøren har mistet dataene den trenger for å bruke `changeId`,
skal den svare med `409 / META-0011`.

1. Behold oversikten over ID-ene i indeksen før gjenopprettingen.
2. Start med `changeId: 0` og bygg en egen oversikt over gjeldende poster.
   Fjern ID-er ved slettemarkører. Legg dem til ved senere opprettelser.
3. Fullfør endringene i indeksen for hver side før du bruker `nextChangeId`.
   Fortsett til `records` er tom.
4. Sammenlign oversiktene. Slett bare tidligere indekserte poster som
   mangler i den nye oversikten.

Lagre resultatet slik at gjenopprettingen tåler avbrudd. Gå tilbake til
vanlig polling fra den lagrede posisjonen etter sammenligningen og alle
endringene i indeksen. Neste runde fanger opp endringer etter den tomme siden.

## Tilgang og lagring

Følg [kravene til tilgang og sikkerhet](README.md#tilgang-og-sikkerhet).
Autentiser klienten ved hver forespørsel. Ikke logg identifikatorer eller
metadata.

Følg tilgangs- og personvernkravene for lagring og lagringstid for
forespørsler, ID-er og slettemarkører.
