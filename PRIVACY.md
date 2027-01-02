# Ægir, Ægir Field and Ægir View Privacy Policy

[Norsk personvernerklæring](#norsk-personvernerklaering) · [Support](SUPPORT.md)

This policy covers the submitted Ægir for Mac 0.1.0, Ægir Field 0.1.3 and Ægir View 0.1.2 and describes the optional Ægir Relay 0.7 station. Older versions may have fewer sharing options.

## Data on your devices

Ægir Field requires no account and uses no advertising tracking, analytics collection, or automatic cloud sync. Ægir Field exchanges MAVLink data over your selected USB adapter or TCP endpoint where supported. Ægir View observes data from a private network configured by you. Vessel position, onboard routes, tracks, and readings are processed locally during the session. Adapter preferences, names and USB serial numbers, map selection and viewport, and downloaded maps are stored on the iPad. In versions that offer My location, you can choose to grant foreground location permission. Your position is displayed on your device unless you separately enable station sharing.

Ægir on Mac also requires no developer-hosted account and has no advertising tracking, analytics collection or automatic cloud sync. Vessel profiles, routes, fences, map configurations, recordings, sensor data, parameter history and settings are stored locally. Raw recordings and exported files may contain location, controller identifiers, vessel data and connection information. You control recording, export and deletion. Separate copies and backups are managed by their owners. The app exchanges data with the vessel through your selected connection.

## Private vessel networks and optional data sharing

You choose the network and its participants. On a local network, a Mac or iPad hosts the private directory. On supported networks, the apps exchange station names, identifiers, chat availability and access settings as part of network presence. On Tailscale or Headscale, each enrolled app can exchange observations with authorized peers. The network service sees connection metadata such as device identifiers, network addresses and enrollment information. Network access is managed by your administrator.

When you join, the app identifies your installation by its device name and a station identifier. Starting with Ægir for Mac build 119 and Ægir Field build 98, vessel and onboard route sharing start off when you join a new network. Your previous choices remain in effect for an existing connection. Earlier builds may start with sharing on. Check the switches in **Sources**. Shared observations may include the vessel name, position, heading, speed, mode, armed state, battery readings, navigation quality and the last read or verified route. Receivers can derive a short track in memory. Hiding a source on your map only changes your display.

Sharing sensor readings, measurement positions and sensor layers uses separate controls. Field and View can also share your own station position for the current session when you choose to do so. The station report includes the name, coordinates, accuracy and age of the fix. Stop sharing or leave the network to withdraw your own reports. Other participants control any copies they keep. Command searches run on the device. Search text stays in the app.

### Chat and operator access

Chat is enabled by default on supported networks. Messages include the sender, recipient or group, time, message identifier and text. Group messages go to participating stations with chat enabled. The app directs individual messages to the selected station and returns delivery receipts to the sender. The conversation and drafts are held in memory. **Clear local history** clears the conversation from your display. It does not recall messages already sent. Disable chat to stop sending messages and clear the local conversation and outgoing queue. Other participants may still have their own copies.

The app stores station names, identifiers, chat blocks and operator permissions locally. On a supported network, the app can share operator and chat-access settings with the station hosting the private directory. You can review them in **Team → Users**. A compatible Relay station stores a separate identity and control permissions for each radio. It shares vessel observations, the station and reported operator, reservation status and recent operation events. Authorized stations can exchange command and telemetry data through the Relay. The provisioning Mac can change access for each radio. Joining a network or displaying a vessel does not grant control.

### Network administration

If you use Mac network administration, Ægir contacts the configured Tailscale or Headscale service with your administration credentials to list devices, manage enrollment and check network key expiry. If you enable automatic Headscale renewal, Ægir stores the selected station identifiers in Keychain and checks their deadlines while the Mac app is open. Those credentials and pending invitations are stored in Keychain on the Mac. A setup invitation contains the network address and temporary enrollment information. A managed device may also include a registration identifier in its network name so the Mac can confirm that it joined. Share invitations only with the intended recipient.

### Remote Hold

Remote Hold access is optional in supported versions. The control station creates an access code that can be shared with trusted operators. Access credentials are stored locally in Keychain. Request identifiers, signed offers and outcomes pass through the selected private directory. A control station can turn off access or replace its code. A Hold request requires a compatible connected controller and acceptance of a fresh authenticated request.

## Local recordings and optional AI

Ægir on Mac and newer Field versions can save local sensor recordings, tracks, logs, routes and parameter observations. Export or delete them using the relevant app workspace. Exported copies and copies retained by other network participants are controlled by their owners. The optional AI-assisted feature uses the chosen provider and user-supplied credentials or authorized provider sign-in, where available. It requests consent for the specified data before transmission to the configured provider. Provider handling and retention follow the provider's policy. The app keeps credentials in Keychain.

## Optional map services

When you choose an online map or download N50 maps, the provider receives your network IP address and requested map area. iPadOS handles Apple Maps. You can use the coordinate grid and downloaded offline maps without new map requests. Clear map tiles and downloaded N50 maps in the app's Settings. [Kartverket privacy statement](https://www.kartverket.no/om-kartverket/personvern) · [Apple Maps & Privacy](https://www.apple.com/legal/privacy/data/en/apple-maps/)

The optional internet traffic layers on Mac connect to the selected service only when enabled. Kystverket's public AIS feed receives the connection IP address. adsb.lol receives the connection IP, rounded map center and search radius. Traffic contacts are held in memory while the source is active. Custom online maps contact the operator-selected service. Apple Maps is handled by the operating system. Local analysis, replay and core vessel operations remain available without these online services.

## Feedback and support

You choose what to submit. The bug report link pre-fills only the app version and build number. The app attaches no logs, coordinates, or device identifiers when opening a GitHub form or email draft. Submitted GitHub issues are public and GitHub handles them under its own [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

For security reports, use [private vulnerability reporting](SECURITY.md). GitHub processes the report under its own privacy policy. The repository maintainers and people invited to the private advisory can review it.

Ravenforge Dynamics Sagen handles email support. Use [post@ravenforge.no](mailto:post@ravenforge.no) for private support and for access, correction, or deletion requests. You can also lodge a complaint with the Norwegian Data Protection Authority.

<a id="norsk-personvernerklaering"></a>

## Norsk personvernerklæring

Erklæringen dekker innsendte versjoner av Ægir for Mac 0.1.0, Ægir Field 0.1.3 og Ægir View 0.1.2. Den beskriver også den valgfrie stasjonen Ægir Relay 0.7. Eldre utgaver kan ha færre delingsvalg.

Ægir Field krever ingen konto og bruker ingen reklamesporing, analyseinnsamling eller automatisk skysynkronisering. Appen utveksler MAVLink-data med fartøyet over valgt USB-adapter eller TCP-forbindelse. Ægir View mottar delte data fra et privat nettverk du velger. Posisjon, ombordrute, spor og instrumentdata behandles lokalt i den aktive økten. Adaptervalg, navn og USB-serienummer, kartvalg, kartutsnitt og nedlastede kart lagres på iPaden. I versjoner med Min posisjon kan du velge å gi posisjonstillatelse mens appen er i bruk. Posisjonen vises på enheten med mindre du også velger å dele stasjonsposisjonen.

Ægir for Mac krever heller ingen konto hos utvikleren og bruker ingen reklamesporing, analyseinnsamling eller automatisk skysynkronisering. Fartøyprofiler, ruter, geofence, kartoppsett, opptak, sensordata, parameterhistorikk og innstillinger lagres lokalt. Råopptak og eksporterte filer kan inneholde posisjoner, kontrolleridentifikatorer, fartøysdata og forbindelsesdetaljer. Du styrer opptak, eksport og sletting. Separate kopier og sikkerhetskopier forvaltes av eierne. Appen utveksler data med fartøyet gjennom valgt forbindelse.

### Privat nettverk og deling

Du velger nettverket og hvem som deltar. På lokalnett kan en Mac eller iPad være vert for den private katalogen. På nettverk som støtter det, utveksler appene stasjonsnavn, identifikatorer, chatstatus og tilgangsinnstillinger. På Tailscale eller Headscale kan hver tilkoblede app utveksle observasjoner med godkjente enheter. Nettverkstjenesten ser opplysninger om tilkoblingen, blant annet enhetsidentifikatorer, nettverksadresser og registrering. Administratoren styrer tilgangen.

Når du kobler til, identifiserer appen installasjonen med enhetsnavn og stasjonsidentifikator. Fra bygg 119 av Ægir for Mac og bygg 98 av Ægir Field er deling av fartøy og rute om bord slått av når du kobler til et nytt nettverk. For en eksisterende tilkobling beholder du valgene du har gjort. I eldre bygg kan deling være slått på fra starten. Kontroller valgene under **Kilder**. Opplysningene kan omfatte fartøynavn, posisjon, retning, fart, modus, armering, batterimålinger, navigasjonskvalitet og siste leste eller bekreftede rute. Mottakeren kan beregne et kort spor i minnet. Når du skjuler en kilde, endrer du bare visningen på ditt eget kart.

Sensormålinger, måleposisjoner og sensorlag har egne delingsvalg. I Field og View kan du også velge å dele egen stasjonsposisjon for økten. Rapporten inneholder navn, koordinater, nøyaktighet og målingens alder. Stans deling eller forlat nettverket for å trekke tilbake egne rapporter. Andre deltakere styrer kopiene de beholder. Kommandosøk skjer lokalt på enheten. Søketeksten blir i appen.

### Chat og operatørtilgang

Chat er aktivert som standard på nettverk som støtter funksjonen. Meldinger inneholder avsender, mottaker eller gruppe, tidspunkt, meldings-ID og tekst. Gruppemeldinger går til deltakende stasjoner med chat aktivert. Appen sender direkte meldinger til valgt stasjon og leveringskvitteringer tilbake til avsenderen. Samtaler og utkast holdes i minnet. **Tøm lokal historikk** fjerner meldinger fra visningen på enheten din. Det trekker ikke tilbake meldinger som allerede er sendt. Slå av chat for å stanse sending og tømme den lokale samtalen og utgående kø. Andre deltakere kan ha egne kopier.

Appen lagrer stasjonsnavn, identifikatorer, chatblokkeringer og operatørtillatelser lokalt. På nettverk som støtter dette, kan appen dele innstillinger for operatører og chattilgang med stasjonen som er vert for den private katalogen. Du kan se dem under **Team → Brukere**. En kompatibel Relay-stasjon lagrer separat identitet og styretillatelser for hver radio. Den deler fartøyobservasjoner, stasjon, rapportert operatør, reservasjonsstatus og nylige driftshendelser. Godkjente stasjoner kan utveksle kommandoer og telemetri gjennom Relay. Mac-en som opprettet stasjonen, kan endre tilgang per radio. Tilkobling til nettverket eller visning av et fartøy gir i seg selv ingen styrerett.

### Nettverksadministrasjon

Hvis du bruker nettverksadministrasjon på Mac, kontakter Ægir valgt Tailscale- eller Headscale-tjeneste med administratortilgangen din for å hente enhetslista, registrere enheter og sjekke nøkkelutløp. Slår du på automatisk fornyelse med Headscale, lagrer Ægir identifikatorene til valgte stasjoner i Nøkkelring og sjekker fristene mens Mac-appen er åpen. Tilgangsopplysningene og ventende invitasjoner lagres i Nøkkelring på Mac-en. En invitasjon inneholder nettverksadressen og midlertidige opplysninger for tilkobling. En administrert enhet kan også ta med en registreringsidentifikator i nettverksnavnet slik at Mac-en kan bekrefte at enheten har koblet seg til. Del invitasjonen bare med den tiltenkte mottakeren.

### Hold fra View

I versjoner som støtter Hold fra View kan kontrollstasjonen dele en tilgangskode med betrodde operatører. Koden lagres lokalt i Nøkkelring. Signerte tilbud, forespørsler og resultater formidles gjennom valgt privat katalog. Tilgangen kan deaktiveres eller koden byttes på kontrollstasjonen. Hold krever en kompatibel tilkoblet kontroller og en gyldig, fersk forespørsel.

### Lokale opptak og valgfri AI

Ægir for Mac og nyere versjoner av Field kan lagre sensoropptak, spor, logger, ruter og parameterobservasjoner lokalt. Eksporter eller slett i den aktuelle fanen. Det valgfrie AI-verktøyet bruker valgt leverandør og brukerens egne tilgangsopplysninger eller godkjent innlogging hos leverandøren, når funksjonen er tilgjengelig. Appen ber om samtykke til dataene som sendes til leverandøren. Leverandørens personvernregler gjelder for mottatte data. Tilgangsopplysninger lagres i Nøkkelring.

### Valgfrie karttjenester

Når du velger et nettbasert kart eller laster ned N50, mottar leverandøren IP-adressen og det forespurte kartområdet. iPadOS håndterer Apple Maps. Koordinatrutenettet og nedlastede kart fungerer uten nye kartforespørsler. Slett kartfliser og nedlastede N50-kart under Innstillinger.

Valgfrie trafikklag på Mac kontakter tjenesten først når du aktiverer den. Kystverkets offentlige AIS-feed mottar IP-adressen. adsb.lol mottar IP-adressen, avrundet kartmidtpunkt og søkeradius. Trafikkontakter ligger i minnet mens kilden er aktiv. Egne nettkart kontakter karttjenesten du har valgt. Operativsystemet håndterer Apple Maps. Lokal analyse, avspilling og grunnleggende fartøysstyring fungerer uten disse nettjenestene.

### Tilbakemelding og kundestøtte

Du velger selv hva du sender som tilbakemelding. Lenken til feilrapporten fyller bare inn appversjon og byggnummer. Appen legger ikke ved logger, koordinater eller enhetsidentifikatorer når den åpner et skjema eller en e-post. GitHub-saker er offentlige. [GitHubs personvernerklæring](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

Bruk [privat sikkerhetsvarsling](SECURITY.md#rapporter-et-sikkerhetsproblem) ved sikkerhetsproblemer. GitHub behandler meldingen etter sine personvernregler. De som administrerer prosjektet og personer som inviteres til den private sikkerhetssaken, kan lese den.

Ravenforge Dynamics Sagen håndterer kundestøtte via e-post. Skriv til [post@ravenforge.no](mailto:post@ravenforge.no) for private henvendelser, innsyn, retting eller sletting. Du kan også klage til Datatilsynet.
