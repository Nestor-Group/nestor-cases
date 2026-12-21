# Regels van Stijn (Nestor Group)

Herhaling van de regels uit `~/.claude/CLAUDE.md`, hier in de repo gezet zodat ze ook gelden
waar dat bestand niet gelezen wordt: in een **cloud-sessie** (die werkt met een verse kloon van
GitHub) en bij collega's. Staat er in dit project een eigen `CLAUDE.md`, dan gaat die voor op
een detail; deze regels zijn de ondergrens.

Dit bestand wordt in alle repo's gelijk gehouden. Wijzig het niet hier, maar in
`Claude-sessies/nestor-regels.md` in iCloud, en rol het opnieuw uit met `regels-uitrollen.sh`.

## Geheimen en persoonsgegevens

- Commit nooit `.env`, secrets, sleutels of tokens. Houd `.env.example` up-to-date met de namen
  van de variabelen, zonder de waarden.
- Let op een `.gitignore`-regel als `.env.*`: die sluit ook `.env.example` uit. Hoort dat bestand
  wel in git, voeg dan `!.env.example` toe.
- Commit nooit `.claude/settings.local.json`. Dat bevat de goedgekeurde commando's letterlijk,
  inclusief eventuele tokens.
- Commit nooit echte kandidaat- of klantdata: geen dumps, geen testfixtures met echte namen,
  geen logbestanden met persoonsgegevens. Een voorbeeldbestand maak je geanonimiseerd.
- Gebruik nooit realistisch ogende tokens of wachtwoorden in tests, docs of commentaar, ook niet
  als ze nep zijn: scanners kijken naar entropie. Gebruik iets als `testtoken_0000000ABCD`.
- Een geheim dat ooit gecommit is, blijft in de historie. Controleer dus vóór de commit.

## Afhankelijkheden en beveiliging

- Vóór elke build of deploy: `npm audit --omit=dev` moet nul kwetsbaarheden geven.
- Framework exact pinnen, geen `^` op next en eslint-config-next. Transitieve afhankelijkheden
  met een CVE via `overrides` in package.json op de gepatchte versie zetten.
- Server-side `fetch` naar een URL uit invoer: alleen https, host-allowlist, geen redirects
  (`redirect: "manual"`), time-out, en het antwoord nooit doorgeven aan de gebruiker.
  Webhooks eerst op signatuur en afzender controleren.
- JWT-verificatie: issuer, audience en maxTokenAge nooit leeg of 0 meegeven.
- Docker multi-stage, zodat devDependencies niet in de productie-image zitten.

## Lessen uit de Aikido-meldingen (sinds 18 dec 2026)

Bron en volledige lijst: `Claude-sessies/security-regels-claude-code.md` in iCloud.

- Patches van het framework dezelfde dag meenemen, ook als `npm audit` ze nog niet kent.
  Eigen `overrides` bij elke update nakijken: ze kunnen een kwetsbare versie vastzetten.
- Audit, Dependabot en Aikido op de branch die live draait, niet blind op `main`.
- Python exact pinnen. Node-versie vastleggen (`engines` = Dockerfile, alleen LTS,
  `@types/node` gelijk). GitHub Actions pinnen op commit-hash.
- Auth faalt dicht: ontbreekt een auth-instelling, dan weigert de app alles.
- Rechten per klant in de query zelf, ook voor exports en downloads; standaard weigeren.
  Elke server action begint met de rechtencontrole, met een test die faalt als ze ontbreekt.
- Google-login: `email_verified` en de Workspace-claim `hd` eisen; koppelen aan `iss`+`sub`.
- Inkomende mail: klant bepalen op de geverifieerde afzender; domeinen matchen op de grens
  (`dom === p || dom.endsWith('.' + p)`), nooit met een ruwe suffix.
- Doorverwijzingen alleen naar relatieve paden of eigen hosts; nooit een host uit
  `x-forwarded-host` of de query. "Lokaal" = alleen localhost/loopback.
- Geen `document.write`, `innerHTML` of `dangerouslySetInnerHTML` met data.
- Bestandspaden uit config of invoer begrenzen tot de projectmap.
- Nooit echte mails (`.eml`), exports of klantbestanden als voorbeeld committen.
- Google Cloud: geen default-allow-ssh/rdp; Cloud SQL zonder geautoriseerde netwerken,
  `ENCRYPTED_ONLY` en connector verplicht; eigen serviceaccounts met minimale rechten (nooit
  het standaard Compute-account met Editor); rechten op de eigen bucket en per geheim.
- **Elke nieuwe app standaard achter IAP** (regel van Stijn, 21 dec 2026): ingress
  `internal-and-cloud-load-balancing`, `--no-allow-unauthenticated`, alleen de IAP-agent als invoker,
  en in de app de IAP-header (`x-goog-iap-jwt-assertion`) verifiëren met audience en issuer; de eigen
  login blijft de tweede laag. Moet een deel publiek zijn (kandidaten, webhooks, widgets, scheduler),
  dan een load balancer met een aparte host of backend zonder IAP, en weigert de app interne schermen
  op die publieke host (met een test die faalt als dat ontbreekt). Kan IAP niet (bv. Microsoft-login),
  motiveer dat in de README en laat de app-login dicht falen met tenant- en domeincontrole.
- Deployen alleen via het script van de repo, nooit `--set-env-vars`/`--set-secrets` op een
  live dienst; het script mag afscherming, geheugen en tijdslimiet niet terugzetten.
- Geheimen nooit doorgeven aan code die bij een fout zijn invoer toont (bv. `new URL()` op een
  verbindingsregel met wachtwoord); zelf ontleden, fouten afvangen en alleen een foutcode tonen.
  Verscheen een geheim toch in uitvoer of logs: meteen vervangen.

## Werkwijze

- Elke repo hoort een `README.md` te hebben met: wat het project doet, hoe je het lokaal start,
  hoe je deployt, en waar de data en secrets zitten. Ontbreekt die, meld het.
- Geen stubs of neppe data die er af uitzien. Wat niet gebouwd is, gooit een duidelijke fout.
- Taal: code en commits in het Engels, docs en UI-teksten in het Nederlands, tenzij deze repo het
  anders doet. Volg wat er al staat.
- Commit en push alleen wanneer Stijn daarom vraagt.

## Wat in een cloud-sessie anders is

- **Pushen gaat naar één remote.** Op Stijns Mac heeft elke repo twee push-URL's: `Nestor-Group`
  (leidend) en de persoonlijke spiegel `stijnln` (back-up). In de cloud pusht Claude via de
  GitHub-proxy naar `Nestor-Group`, en dat is goed. Voeg geen tweede remote toe en waarschuw niet
  over een ontbrekende spiegel; die wordt apart bijgehouden.
- **Data die in `.gitignore` staat is er niet**, en dat hoort zo. Databanken, CSV-exports en
  `Data/`-mappen blijven bewust lokaal. Reconstrueer ze niet en behandel hun afwezigheid niet als
  een fout. Tests die echte data nodig hebben kunnen daar niet draaien — meld dat gewoon.
