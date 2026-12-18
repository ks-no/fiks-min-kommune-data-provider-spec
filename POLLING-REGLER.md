# Regler for Metadata Polling API

Dette dokumentet er normativt sammen med
[OpenAPI-kontrakten](min-kommune-data-provider-polling-api.yaml).
Leverandøren implementerer API-et. Konsumenten henter metadata og oppdaterer
indeksen. Det skal være én logisk konsument per mottaker, men den kan kjøre på
flere instanser.

## Mottaker og identitet

- Hver forespørsel gjelder nøyaktig én `eksponertFor` og én stabil tilgangskontekst.
  Konsumenten lagrer en egen `changeId` for hver leverandør, tilgangskontekst
  og mottaker. Oppslag om ulike mottakere kan kjøre parallelt.
- En post hører til mottakeren den er eksponert for. Index API godtar én
  `eksponertFor` per post. Hvis samme kildepost skal vises for flere mottakere,
  må leverandøren opprette én post med egen `meldingId` for hver mottaker.
- `meldingId` er en globalt unik, stabil UUID for kildepost og mottaker.
  Leverandøren velger hvordan UUID-en lages, men samme kildepost og mottaker
  skal alltid få samme ID. Dette gjelder ved gjentatte forespørsler, oppdatering,
  sletting og eventuell gjenoppretting. En ID skal aldri brukes for et annet par.
- `fiksOrganisasjonId` og meldingstype skal være de samme så lenge `meldingId`
  er den samme. Skjemaversjonen kan oppgraderes innenfor samme meldingstype.
  Hvis mottakeren endres, skal leverandøren melde sletting for den gamle
  mottakeren og opprette en ny post med ny ID for den nye mottakeren.
- `eksponertFor` bruker Index API-feltene `identifikatorType` og `verdi`.
  Oppslag støtter `FODSELSNUMMER` og `ORGANISASJONSNUMMER`. D-numre angis
  med `identifikatorType: FODSELSNUMMER` og behandles på samme måte som
  fødselsnumre.

## Oppslag og posisjoner

Den første forespørselen sender `changeId: 0`. Leverandøren skal da gjøre alle
gjeldende poster og eventuelle bevarte slettemarkører tilgjengelige. Også ved
gjenoppretting må leverandøren kunne gi en fullstendig oversikt over mottakerens
poster, selv om eldre slettemarkører er utløpt. I senere forespørsler sender
konsumenten sist behandlede `nextChangeId` som `changeId`. Hver forespørsel
returnerer den nyeste tilstanden for poster med høyere posisjon. Hvis en post
har blitt slettet og gjenopprettet før den hentes, returneres bare den nyeste
tilstanden. API-et synkroniserer gjeldende tilstand; det er ikke en fullstendig
logg over alle hendelser.

`changeId` er en ikke-negativ int64-verdi som angir en posisjon i endringene for
én mottaker og tilgangskontekst. Faktiske endringer har en verdi større enn `0`;
`0` er startposisjonen. Leverandøren kan bruke et sekvensnummer eller et
tidsstempel uttrykt som heltall med en fast avtalt enhet. Klienten må bevare
hele int64-verdien når JSON leses. JavaScript-typen `Number` kan ikke
representere alle slike verdier nøyaktig.

En senere publisert tilstand for samme `meldingId` skal ha høyere `changeId`.
Flere poster kan ha samme posisjon. Leverandøren skal publisere alle postene
med samme posisjon samlet. Når en posisjon først er synlig, kan ingen senere
endring for mottakeren få samme eller en lavere posisjon. En klokkeverdi eller
et sekvensnummer som tildeles før en endring er lagret, er ikke nok til å sikre
dette. Leverandøren må også håndtere forsinkede transaksjoner, samtidige
endringer, justering av klokken og omstart. Ved sletting skal leverandøren
bruke en posisjon som viser når slettingen ble publisert, ikke et eldre
slettetidspunkt fra kildesystemet.

## Responser, `pageSize` og `nextChangeId`

Hver forespørsel gir én respons. Flere forespørsler utgjør ikke ett fast
øyeblikksbilde. For hver respons skal leverandøren hente postene fra et
konsistent datagrunnlag, slik at ingen kvalifiserte poster hoppes over.
Postene sorteres etter `(changeId, meldingId)`. Hvis flere poster har samme
`changeId`, sorteres de etter `meldingId` i leksikografisk UTF-8-byteorden.
Samme `meldingId` returneres høyst én gang per respons, men kan komme igjen i
en senere respons hvis posten endres. Gjentakelse av en forespørsel med samme
`changeId` kan gi en annen respons hvis nye tilstander er publisert. Konsumenten
må derfor kunne behandle samme post flere ganger uten uønskede følger.

`pageSize` angir hvor mange poster konsumenten ønsker i hver respons. Verdien
kan være fra 1 til 1000, og standardverdien er 100. Leverandøren skal ta med
alle postene som har samme `changeId` som den siste valgte posten, selv om
`records` dermed inneholder mer enn 1000 poster. Hvis leverandøren ikke kan
returnere hele gruppen, skal den returnere en tydelig feil i stedet for en
ufullstendig respons med status 200.

Responsens `nextChangeId` er lik `changeId` for den siste posten i `records`.
Hvis `records` er tom, betyr det at ingen flere endringer er tilgjengelige nå,
og `nextChangeId` skal være lik forespørselens `changeId`. En tom `records`-liste
forteller ikke om det finnes gjeldende poster, og skal aldri alene tolkes som
en beskjed om å slette poster.

Konsumenten må behandle alle postene i responsen og fullføre tilhørende
indekseringer og slettinger før den lagrer `nextChangeId`. Den lagrede verdien
sendes som `changeId` i neste forespørsel for samme mottaker. Slik bekrefter
konsumenten at alle poster til og med denne posisjonen er behandlet. Send nye
forespørsler til `records` er tom, og vent deretter til neste pollingrunde.
Ikke avslutt runden bare fordi `records` inneholder færre poster enn
`pageSize`. Ved kontinuerlige endringer er det ikke sikkert at en tom respons
kommer innen en bestemt tid.

Eksempel på første forespørsel:

```json
{
  "eksponertFor": {"identifikatorType": "FODSELSNUMMER", "verdi": "00000000000"},
  "changeId": 0
}
```

Eksempel på en respons med en slettemarkør. Slettemarkører kan også forekomme
i den første responsen:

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

## Finne og melde slettinger

En slettemarkør inneholder `deleted: true`, `changeId`, `meldingId`,
`fiksOrganisasjonId` og `versjon`. Den skal ikke inneholde `eksponertFor` eller
`meldingMetadata`. Alle støttede metadata-typer kan slettes. Ved opprettelser
og oppdateringer inneholder posten fullstendig `meldingMetadata` og
`eksponertFor`; `deleted` er da `false` eller utelatt.

Leverandøren kan bruke eksplisitte slettehendelser eller finne slettinger ved å
sammenligne tidligere returnerte ID-er med en fullstendig gjennomgang av samme
mottaker og datagrunnlag. Bare en vellykket og fullstendig gjennomgang kan brukes
til å fastslå at en post mangler. En ufullstendig gjennomgang, tilgangsfeil
eller annen kildefeil skal aldri tolkes som sletting eller gi en tom
suksessrespons.

Hvis kildesystemet deler data inn etter år, skal leverandøren håndtere årstallene
internt. De skal ikke sendes i API-forespørselen. Ved hver planlagte gjennomgang
må leverandøren kontrollere både tidligere aktuelle år og nye aktuelle år, med
mindre pålitelig slettehistorikk gir samme dekning. Samme kildepost og
`meldingId` skal ikke flyttes mellom år. Kilder uten pålitelige slettehendelser
eller mulighet for en fullstendig gjennomgang kan ikke brukes med denne
kontrakten.

Leverandøren må lagre nok informasjon til å oppdage slettinger. Hvis
konsumenten gjentar en forespørsel med en eldre `changeId`, skal leverandøren
kunne returnere slettemarkøren på nytt med samme `changeId`. Leverandøren
velger selv hvordan dette sikres, for eksempel ved å lagre slettemarkøren eller
beholde en oversikt over tidligere poster.

Slettemarkøren skal beholdes i minst 30 dager og til den er bekreftet behandlet
av den ene logiske konsumenten for mottakeren. Hvis posten opprettes igjen,
returneres den nye tilstanden i stedet for slettemarkøren. Hvis posten fortsatt
er slettet, skal markøren kunne returneres med samme posisjon når konsumenten
gjentar en forespørsel med en eldre `changeId`.

Hvis mottakeren endres, må leverandøren oppdage at posten ikke lenger tilhører
den gamle mottakeren og returnere en slettemarkør for den gamle ID-en. Når den
nye mottakeren oppdages, returneres posten med sin nye ID. Det kan oppstå en
periode der posten ennå ikke er tilgjengelig for den nye mottakeren. Sletting av
en mappe sletter ikke automatisk underpostene. Leverandøren må returnere en
egen slettemarkør for hver post som skal slettes.

## Index API og feil

Konsumenten skal behandle én mottaker om gangen, også når den kjører på flere
instanser. Fullfør henting av responser, Index-operasjoner og eventuelle
gjentakelser før neste pollingrunde for mottakeren. Bruk Index API v2
`PUT /innsyn-index/api/v2/indexRequest` for opprettelse og oppdatering.
`meldingMetadata` serialiseres som UTF-8-JSON og kodes med Base64.
Hver indekseringsforespørsel kan inneholde maksimalt 5000 meldinger.

Bruk det synkrone endepunktet
`POST /innsyn-index/api/v1/delete/slettByMeldingId` for sletting. Hver
forespørsel kan inneholde opptil 1000 meldinger. Send `fiksOrgId`, `meldingId`
og Index API-feltet `meldingType`. Finn `meldingType` fra markørens `versjon`
ved hjelp av mappingen i [README](README.md#id-er-ved-indeksering-i-fiks-innsyn).
Hvis API-et bekrefter at ingen poster ble slettet, regnes slettingen likevel
som vellykket. Gjentatte slettinger skal være trygge.

Index API kan svare med HTTP 200 og samtidig oppgi meldinger i
`meldingerUtenSamtykke`. Dette skjer når mottakeren er registrert som glemt.
Konsumenten skal forkaste ventende metadata for disse meldingene og fortsette
synkroniseringen. Index og Forget-tjenesten har ansvar for å slette alle
tidligere indekserte poster når en person registreres som glemt.
`meldingerUtenSamtykke` bekrefter ikke i seg selv at slettingen er fullført.
Denne kontrakten beskriver ikke hva som skjer hvis personen senere blir
tilgjengelig igjen.

Hvis kildeskanningen feiler, skal leverandøren avvise forespørselen. Konsumenten
skal ikke endre sin lagrede `changeId`. Hvis indeksering eller sletting feiler,
beholder konsumenten den forrige `changeId`-verdien. Den kan da sende
forespørselen på nytt, men responsen kan ha endret seg. Hvis utfallet er
usikkert, for eksempel ved tidsavbrudd, skal konsumenten prøve operasjonen på
nytt og fortsette synkroniseringen. En forsinket Index-operasjon kan da
overskrive en nyere tilstand. Denne risikoen kan ikke fjernes fordi Index API
ikke støtter versjonskontroll.

Leverandøren må oppdage hvis den mister synkroniseringstilstanden som trengs
for å bruke mottatt `changeId`. I så fall skal API-et svare med
`409 / META-0011`, ikke med ufullstendige data. Konsumenten beholder oversikten
over ID-ene som allerede er indeksert og starter en separat gjenoppretting med
`changeId: 0`. For hver respons lagrer konsumenten den nyeste tilstanden den har
mottatt for hver ID. Den må fullføre alle Index-operasjonene for responsen før
den sender neste forespørsel med gjenopprettingens `nextChangeId`.
Gjenopprettingen må kunne fortsette etter et avbrudd uten at mottatte data går
tapt. At `nextChangeId` er lagret, betyr ikke at gjenopprettingen er fullført.

Når konsumenten mottar en respons med tom `records`-liste, sammenligner den
tilstandene den har mottatt med oversikten over poster som var indeksert før
gjenopprettingen. En slettemarkør fjerner ID-en fra oversikten over mottatte
poster, mens en senere opprettelse legger den til. Konsumenten skal bare slette
poster som mangler i den fullstendige oversikten fra gjenopprettingen.
Gjenopprettingen er fullført først når sammenligningen og alle tilhørende
Index-operasjoner er fullført. Først da kan konsumenten begynne vanlig polling
fra den lagrede posisjonen.

Forespørslene under gjenoppretting er ikke del av samme øyeblikksbilde.
Endringer som skjer etter at konsumenten har mottatt en tom respons, blir
fanget opp i neste pollingrunde. Derfor kan indeksen være midlertidig utdatert.
En tom respons eller en feilrespons er aldri alene grunnlag for å slette poster.

Autentisering og autorisasjon avtales separat, men skal håndheves for hver
forespørsel. Bruk TLS, og returner `Cache-Control: no-store` på alle 200-svar.
Ikke logg identifikatorer eller metadata. Håndter lagring og lagringstid for
forespørsler, ID-er og slettemarkører i tråd med gjeldende tilgangs- og
personvernkrav.
