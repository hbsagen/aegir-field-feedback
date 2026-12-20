# Ægir, Ægir Field and Ægir View Privacy Policy

[Norsk personvernerklæring](#norsk-personvernerklaering) · [Support](SUPPORT.md)

## Data on your devices

Ægir Field requires no account and uses no advertising tracking, analytics collection, or automatic cloud sync. Ægir Field exchanges MAVLink data over your selected USB adapter or TCP endpoint where supported. Ægir View observes data from a private network configured by you. Vessel position, onboard routes, tracks, and readings are processed locally during the session. Adapter preferences, names and USB serial numbers, map selection and viewport, and downloaded maps are stored on the iPad. In versions that offer My location, you can choose to grant foreground location permission. Your position is displayed on your device unless you separately enable station sharing.

Ægir on Mac also requires no developer-hosted account and has no advertising tracking, analytics collection or automatic cloud sync. Vessel profiles, routes, fences, map configurations, recordings, sensor data, parameter history and settings are stored locally. Raw recordings and exported files may contain location, controller identifiers, vessel data and connection information. You control recording, export and deletion. Separate copies and backups are managed by their owners. The app exchanges data with the vessel through your selected connection.

## Private vessel networks and optional data sharing

In versions that include vessel sharing, the operator configures a private local network, Tailscale or Headscale directory. Sharing is controlled in Vessel Sharing. The selected directory and admitted observers receive the device and vessel names, vessel position, speed, heading and available telemetry. Onboard routes, sensor measurements, sensor layers and the device's own station position are shared only when the corresponding sharing option is enabled. Directory presence records expire after a short lease. Receivers derive limited tracks from received positions. You can stop sharing, hide sources or leave the network in the app. The network operator and other admitted participants control their own infrastructure and copies.

Remote Hold access is optional in supported versions. The control station creates an access code that can be shared with trusted operators. Access credentials are stored locally in Keychain. Request identifiers, signed offers and outcomes pass through the selected private directory. A control station can turn off access or replace its code. A Hold request requires a compatible connected controller and acceptance of a fresh authenticated request.

Ægir on Mac and newer Field versions can save local sensor recordings, tracks, logs, routes and parameter observations. Export or delete them using the relevant app workspace. Exported copies and copies retained by other network participants are controlled by their owners. The optional AI-assisted feature uses the chosen provider and user-supplied credentials or authorized provider sign-in, where available. It requests consent for the specified data before transmission to the configured provider. Provider handling and retention follow the provider's policy. The app keeps credentials in Keychain.

## Optional map services

When you choose an online map or download N50 maps, the provider receives your network IP address and requested map area. iPadOS handles Apple Maps. You can use the coordinate grid and downloaded offline maps without new map requests. Clear map tiles and downloaded N50 maps in the app's Settings. [Kartverket privacy statement](https://www.kartverket.no/om-kartverket/personvern) · [Apple Maps & Privacy](https://www.apple.com/legal/privacy/data/en/apple-maps/)

The optional internet traffic layers on Mac connect to the selected service only when enabled. Kystverket's public AIS feed receives the connection IP address. adsb.lol receives the connection IP, rounded map center and search radius. Traffic contacts are held in memory while the source is active. Custom online maps contact the operator-selected service. Apple Maps is handled by the operating system. Local analysis, replay and core vessel operations remain available without these online services.

## Feedback and support

You choose what to submit. The bug report link pre-fills only the app version and build number. The app attaches no logs, coordinates, or device identifiers when opening a GitHub form or email draft. Submitted GitHub issues are public and GitHub handles them under its own [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Ravenforge Dynamics Sagen handles email support. Use [post@ravenforge.no](mailto:post@ravenforge.no) for private support and for access, correction, or deletion requests. You can also lodge a complaint with the Norwegian Data Protection Authority.

<a id="norsk-personvernerklaering"></a>

## Norsk personvernerklæring

Ægir Field krever ingen konto og bruker ingen reklamesporing, analyseinnsamling eller automatisk skysynkronisering. Appen utveksler MAVLink-data med fartøyet over valgt USB-adapter. Posisjon, ombordrute, spor og instrumentdata behandles lokalt i den aktive økten. Adaptervalg, navn og USB-serienummer, kartvalg, kartutsnitt og nedlastede kart lagres på iPaden. I versjoner med Min posisjon kan du velge å gi posisjonstillatelse mens appen er i bruk. Posisjonen vises på enheten med mindre du også velger å dele stasjonsposisjonen.

Ægir for Mac krever heller ingen konto hos utvikleren og bruker ingen reklamesporing, analyseinnsamling eller automatisk skysynkronisering. Fartøyprofiler, ruter, geofence, kartoppsett, opptak, sensordata, parameterhistorikk og innstillinger lagres lokalt. Råopptak og eksporterte filer kan inneholde posisjoner, kontrolleridentifikatorer, fartøysdata og forbindelsesdetaljer. Du styrer opptak, eksport og sletting. Separate kopier og sikkerhetskopier forvaltes av eierne. Appen utveksler data med fartøyet gjennom valgt forbindelse.

I versjoner med fartøydeling kan du konfigurere et privat lokalnett, en Tailscale- eller Headscale-katalog. Når du deler, mottar katalogen og godkjente observatører enhets- og fartøynavn, posisjon, fart, retning og tilgjengelig telemetri. Ruter, sensormålinger, sensorlag og egen stasjonsposisjon deles når du aktiverer de respektive valgene. Katalogoppføringer utløper etter kort tid. Du kan avslutte deling, skjule kilder eller forlate nettverket i appen. Nettverksoperatøren og andre deltakere styrer egne kopier og infrastruktur.

I versjoner som støtter Hold fra View kan kontrollstasjonen dele en tilgangskode med betrodde operatører. Koden lagres lokalt i Nøkkelring. Signerte tilbud, forespørsler og resultater formidles gjennom valgt privat katalog. Tilgangen kan deaktiveres eller koden byttes på kontrollstasjonen. Hold krever en kompatibel tilkoblet kontroller og en gyldig, fersk forespørsel.

Ægir for Mac og nyere versjoner av Field kan lagre sensoropptak, spor, logger, ruter og parameterobservasjoner lokalt. Eksporter eller slett i den aktuelle fanen. Det valgfrie AI-verktøyet bruker valgt leverandør og brukerens egne tilgangsopplysninger eller godkjent innlogging hos leverandøren, når funksjonen er tilgjengelig. Appen ber om samtykke til dataene som sendes til leverandøren. Leverandørens personvernregler gjelder for mottatte data. Tilgangsopplysninger lagres i Nøkkelring.

Når du velger et nettbasert kart eller laster ned N50, mottar leverandøren IP-adressen og det forespurte kartområdet. iPadOS håndterer Apple Maps. Koordinatrutenettet og nedlastede kart fungerer uten nye kartforespørsler. Slett kartfliser og nedlastede N50-kart under Innstillinger.

Valgfrie trafikklag på Mac kontakter tjenesten først når du aktiverer den. Kystverkets offentlige AIS-feed mottar IP-adressen. adsb.lol mottar IP-adressen, avrundet kartmidtpunkt og søkeradius. Trafikkontakter ligger i minnet mens kilden er aktiv. Egne nettkart kontakter karttjenesten du har valgt. Operativsystemet håndterer Apple Maps. Lokal analyse, avspilling og grunnleggende fartøysstyring fungerer uten disse nettjenestene.

Du velger selv hva du sender som tilbakemelding. Lenken til feilrapporten fyller bare inn appversjon og byggnummer. Appen legger ikke ved logger, koordinater eller enhetsidentifikatorer når den åpner et skjema eller en e-post. GitHub-saker er offentlige. [GitHubs personvernerklæring](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

Ravenforge Dynamics Sagen håndterer kundestøtte via e-post. Skriv til [post@ravenforge.no](mailto:post@ravenforge.no) for private henvendelser, innsyn, retting eller sletting. Du kan også klage til Datatilsynet.
