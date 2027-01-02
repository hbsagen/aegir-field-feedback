# Ægir ecosystem support

[Norsk kundestøtte](#norsk-kundestotte) · [Privacy Policy](PRIVACY.md) · [Report a security issue privately](SECURITY.md)

[Explore the Ægir family](https://ravenforge.no/aegir/) · [Ægir for Mac](https://github.com/hbsagen/aegir-field-feedback/releases/tag/mac-v0.1.0-198) · [Field for iPad](https://apps.apple.com/app/apple-store/id6847172908?pt=118278928&ct=aegir-github&mt=8) · [View for iPhone](https://apps.apple.com/app/apple-store/id6849690946?pt=118278928&ct=aegir-github&mt=8)

This guide covers Ægir for Mac 0.1.0 (198), Field 0.1.5 and View 0.1.4. If you have an earlier version, some controls may be missing.

- **Ægir for Mac** brings route planning, survey lines, vessel controls, telemetry, recordings and analysis together. Press **Command-K** to search for commands across the app.
- **Ægir Field for iPad** lets you plan and operate on the water. Use **Search** to find a command in English or Norwegian. Field requires iPadOS 18 or later. For direct USB, use a compatible iPad with an M-series chip.
- **Ægir View for iPhone** shows shared vessels. A Mac, iPad or compatible Ægir Relay must send live data. The iPhone does not connect to a MAVLink radio.
- **Ægir Relay** lets a Linux station receive data from up to five USB radios. Each radio can have its own operator. [Relay setup guide](#set-up-relay)

Mac build 198 includes a [notarized download](https://github.com/hbsagen/aegir-field-feedback/releases/download/mac-v0.1.0-198/aegir-0.1.0-198-macos-arm64.zip) for Apple silicon on macOS 27.2 or later. Click the clock for local time, Zulu or offsets. Select **Confirm status** on the vessel card to record a shutdown or loss. The Mac setup guide links to the Linux Relay package for manual installation. The Operations panel follows the selected network vessel. An arrow shows the vessel’s heading. A dot marks a missing heading and a muted symbol shows a last known position.

In **Vessels**, taking control keeps you on the same page. For an armed USV in Hold, choose **Mode → AUTO · Onboard route** to verify the route on that USV without replacing the local draft. **Route Planning → Start route** checks the local draft against the route on board. Confirm the start separately.

## Set up Server

[Download Ægir Server for Linux](https://github.com/hbsagen/aegir-field-feedback/releases/tag/server-v0.2.1) for AMD64 or ARM64. Check the supplied SHA256SUMS and extract the matching archive. Run `./aegir-server --demo` and open [the local dashboard](http://127.0.0.1:8788/) to explore the interface with synthetic data.

For live reports, follow the included README. Run `./setup.sh` with the private IPv4 address of the Linux host. Press Return at the key prompt for Tailscale and approve the station in your browser. For Headscale, use a single-use observer key. Review the certificate and start the service with `docker compose up -d`. Open /operations for the officer’s fleet map and messages using the separate https/officer-access password. Open /wall for the shared display, /settings for administration or /manage for fleet groups and station settings. The server is optional and has no steering controls. Direct Relay administration requires a separately authorized Relay 0.9.4 or later.

Open **Operations → Watch** to assign incidents, replay positions and review the shift log. Draw a SAR or Survey area in **Assignments** to see positions and measurements separately. Use **Settings → Users and access** to set group permissions. **Maintenance** shows versions and expiry dates. For an existing Compose installation, run `./upgrade.sh /absolute/path/to/existing-server` from the separately extracted, verified archive.

[Server guide and GIS settings](https://ravenforge.no/aegir/support/#server)

## Try it without a vessel

On Mac, select **Start simulation**. In Field, open **Settings → Simulation → Start simulation**. In **Operations**, select **Enable vessel controls** if prompted, then open **Routes → Read Route**. The orange simulation label identifies synthetic data. End the simulation before connecting to a real vessel.

The activity bar distinguishes a request, an acknowledgement and a confirmed result. If a command or write has an unknown outcome, check the vessel before repeating it. Use **More activity** when several actions overlap.

<a name="connect-your-crew"></a>

## Connect your team

On Mac, open **Network Setup → Sign in with Tailscale**. On Field 0.1.5 and View 0.1.4, use the same button in **Sources** or on the first screen. Sign in on the same network on each device. Enable **Share vessel** on the publishing station and use **Check sharing** to check position delivery. The older mobile releases use the invitation steps below.

1. For a local network, open **Sources → Host local network** on Mac or Field. Keep the host running and reachable. On Mac, you can also use **Network Map → Add device**.
2. For different locations, enroll each app in the same authorized Tailscale or Headscale network. Use **Sources → Join Ægir network**. Each installation needs its own invitation. For managed networks, a Mac with administration access can generate invitations under **Network Map → Add device**.
3. In Field or View, scan the QR code, paste the setup code or import a setup file. Check the details and select **Join network**. Keep invitations private.
4. On the station connected to the USV, open **Sources** and turn on vessel sharing to let others see it. In Mac build 119 and Field build 98, both vessel and route sharing start off for new networks. Expand **Sharing settings** if needed. Use **Share my onboard route** to share a route after reading or verifying it. Hiding a marker on your map only changes your own display.

If no vessel appears, check that the publisher is running, both devices are on the same private network and the source is visible. A live position needs a fresh navigation fix. On iPhone, select **Vessels** or tap a marker for position, track, heading, reported mode and other available data. **Receiver** identifies the station sending telemetry. The operator is shown separately.

### Device key expiry

On Mac, open **Network Setup → Manage devices**. Each device shows its deadline and time remaining, or whether expiry is off. Choose **Key expiry…** to change one device. This requires administrator write access. An invitation has a separate deadline.

Choose **Keep stations connected…** to review approved Relay and Server stations together. Select the stations you want to manage.

- **Tailscale**. Choose **Disable expiry** to keep the selected stations connected without a key deadline. The change takes effect without restarting the stations. To restore the original future deadline, open **Key expiry…** on that device. To obtain a new deadline, sign in again on the device.
- **Headscale**. In versions 0.28 and 0.29, **Enable automatic renewal** checks the selected stations when Ægir starts and daily while the Mac app is open. With 30 days or less remaining, Ægir adds 180 days to the deadline. **Stop renewal** keeps the current deadline.

### Tailscale access controls

Open [Access controls → JSON editor](https://console.tailscale.com/admin/acls/file) for your selected Tailscale network. This HuJSON policy governs the entire tailnet. An Ægir invitation enrolls one app. Keep invitations and credentials private.

- `tagOwners` defines who may assign a tag. `grants` defines network access. A rule with `"src": ["*"], "dst": ["*"], "ip": ["*"]` permits broad access. Grants are cumulative.
- Allow **TCP 39736** between participating Ægir nodes for direct sharing and messaging. Relay control additionally uses **TCP 39737** from approved operator stations to the relevant Relay. Ægir checks operator permissions and reservations separately.
- Keep a private backup of the current policy. Check tags in **Machines**. The example below assumes a dedicated network where every Ægir node has `tag:aegir`. It covers sharing and Relay control for a dedicated, trusted Ægir network. On a mixed network, scope TCP 39737 to operators and their Relays. Preserve required access for other services on an existing network. Inspect **Preview changes** and **Preview rules** before saving. Check **Network Map** and the source sharing switches afterwards.
- For invitations from Mac, create an [OAuth client](https://tailscale.com/docs/features/oauth-clients) under **Settings → Trust credentials**. Use the same permitted tag for **Auth Keys** and **Devices → Core**. Invitations need Auth Keys write access. Device inventory needs Devices → Core read access. Approval and removal require write access. Enter the client ID, secret and tag in **Network Map → Add device → Manage devices** on Mac. Keep credentials out of the policy.

Example for direct sharing on a dedicated Ægir network.

```json
{
  "tagOwners": {
    "tag:aegir": ["autogroup:admin"]
  },
  "grants": [
    {
      "src": ["tag:aegir"],
      "dst": ["tag:aegir"],
      "ip": ["tcp:39736", "tcp:39737"]
    }
  ]
}
```

[Tailscale policy file](https://tailscale.com/docs/reference/syntax/policy-file) · [Grant syntax](https://tailscale.com/docs/reference/syntax/grants)

## Set up Relay

Download [Relay 0.9.18](https://github.com/hbsagen/aegir-field-feedback/releases/tag/relay-v0.9.18) for Linux on ARMv7, ARM64 or AMD64. Select the architecture of the Docker engine for a Docker installation. Check the archive against SHA256SUMS. The README covers new installations and upgrades. Retain your station identity and private state.

1. On Mac, open **Network Map → Add device → Add Relay**. Choose a Linux service, Docker or Docker with updates. The last option allows the managing Mac to deliver signed packages over the private network.
2. For SSH, verify the host fingerprint and run the copied setup command in Terminal. For a station without SSH, save the setup folder, copy the entire folder to the Linux computer and run `sh install.sh` there. Approve the first connection on the same private network.
3. Connect a radio. A vessel appears after a controller heartbeat, even before the first position fix. Name it in Ægir when the controller identifies itself.

For managed stations, use **Network Map → Update Relay**. From 0.9.13, Relay can receive an update while in use and switch when idle. Older versions and fixed Docker installations may require a one-time upgrade on the host. From 0.9.15, **Force update** ends all control sessions on the station and interrupts telemetry. An armed vessel may keep moving or enter failsafe. Verify independent control first and take control again after reconnection.

### Check contact at the harbor

1. Before you leave, join the same private Tailscale or Headscale network on Field or View. Check that the mobile device can reach Relay directly. You can then turn off the Mac.
2. Power up Relay and connect it to Wi-Fi or mobile data. Connect the USB radio and power up the USV. Open **Sources** from the map on your iPad or iPhone.
3. Look for the vessel under the station's name. A vessel with **Waiting for position** is already sending data. When the controller reports a current position, select the vessel to center the map.

In development builds Field 116 and View 34, **Sources** also shows whether Relay is responding before a USV connects. **Waiting for a USV heartbeat** means the station answered. **Receiving USV telemetry** means it has a current report. Check the individual system IDs when using multiple radios. If the station responds but the USV is missing, check the radio connection and USV power.

## Chat and control access

Open **Team** in the Mac sidebar or the Field and View toolbar. In **Users**, name your device and manage chat access. The operator role here allows a station to reserve a simulation you choose to share. Live Relay access is managed separately. In **Chat**, choose **Everyone** or select a station under **Recipients**. A receipt confirms delivery to a device. It does not show that someone has read the message. **Clear local history** removes the conversation from your device.

On a trusted private network, Relay 0.9.18 lets Mac and Field request control of newly configured automatic radios. On Mac build 198, open **Network Map → Control access**. Turn off both network groups and select named stations, or leave all choices clear for observation only. Existing grants remain in effect. **Server 0.2.1 → Settings → Relay settings** manages the same permissions and can restrict administration to a single server. Earlier Relay versions require a server ID.

On an authorized Mac or iPad, open **Operations → Vessels**, choose the Relay vessel and select **Take control**. Check the active vessel and reported operator. When handing over, verify the vessel’s condition and select **Release reservation**. Releasing control does not stop the USV or change its mode.

### Request Hold from View

On a compatible controlling station, open **Team → Users → Remote Hold access** and enable **Allow remote Hold requests**. Share the code privately. In View, paste it under **Team → Users → Remote Hold access** and select **Add Hold access**. Select the vessel, choose **Request Hold** and confirm the target. Check the reported mode. A request may remain unresolved if contact is lost. Keep independent control available.

## Tested USB setup

[Guide to the RFD868x USB link](https://ravenforge.no/aegir/field/)

The reference setup uses a 12.9-inch iPad Pro with M1 and an FTDI USB–UART adapter with USB ID `0403:6001` at 57,600 baud, 8N1, without flow control. Two physical adapters exchanged telemetry and firmware responses with a Pixhawk over an RFDesign RFD868x radio pair. Match the connector, pinout and signal level to your radio. The USB ID alone cannot establish electrical compatibility.

Enable the Ægir Field driver in **Settings → General → Drivers** on iPad if prompted. Unplug and reconnect the adapter, then open **Vessel** and select the adapter if needed. For a network connection, enter the TCP endpoint in **Vessel**. Vessel controls have been tested with USVs running ArduRover 4.6.3 and 4.7.3.

## Feedback and contact

From **Settings → Feedback**, use [Report a Bug](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=bug_report.yml) or [Request a Feature](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=feature_request.yml). GitHub issues are public and require an account.

Email [post@ravenforge.no](mailto:post@ravenforge.no) for private feedback or help without a GitHub account. Include the app version, device model, operating system and relevant adapter or firmware information. Remove coordinates and personal information from public reports and screenshots.

<a id="norsk-kundestotte"></a>

## Norsk kundestøtte

[Se hvordan appene fungerer sammen](https://ravenforge.no/aegir/no/) · [Ægir for Mac](https://github.com/hbsagen/aegir-field-feedback/releases/tag/mac-v0.1.0-198) · [Field for iPad](https://apps.apple.com/app/apple-store/id6847172908?pt=118278928&ct=aegir-github&mt=8) · [View for iPhone](https://apps.apple.com/app/apple-store/id6849690946?pt=118278928&ct=aegir-github&mt=8)

Veiledningen gjelder Ægir for Mac 0.1.0 (198), Field 0.1.5 og View 0.1.4. I eldre versjoner kan enkelte valg mangle.

- **Ægir for Mac** samler ruteplanlegging, kartlegging, styring, telemetri, opptak og analyse. Trykk **⌘K** for å søke etter kommandoer i hele appen.
- **Ægir Field for iPad** lar deg planlegge og styre ute på vannet. Bruk fanen **Søk** for å finne kommandoer på norsk eller engelsk. Field krever iPadOS 18 eller nyere. Direkte USB krever en kompatibel iPad med M-seriebrikke.
- **Ægir View for iPhone** viser delte fartøy. En Mac, iPad eller kompatibel Ægir Relay må sende data fra fartøyet. iPhonen har ingen direkte tilkobling til MAVLink-radioen.
- **Ægir Relay** er en Linux-stasjon for opptil fem USB-radioer. Hver radio kan ha egen operatør. [Oppsett av Relay](#sett-opp-relay)

[Mac-bygg 198](https://github.com/hbsagen/aegir-field-feedback/releases/download/mac-v0.1.0-198/aegir-0.1.0-198-macos-arm64.zip) er notarisert og krever Apple-chip og macOS 27.2 eller nyere. Trykk på klokken for lokal tid, Zulu eller tidsforskyvninger. Velg **Bekreft status** på fartøykortet for å registrere avstengning eller tap. Oppsettsveiledningen på Mac lenker til Linux-pakken for manuell installasjon av Relay. Panelet i Operations følger fartøyet du velger på nettverket. En pil viser fartøyets heading. En prikk betyr at heading mangler, og et nedtonet symbol viser sist kjente posisjon.

Når du tar kontroll under **Fartøy**, blir du på samme side. Velg **Modus → AUTO · Rute om bord** for å kontrollere ruta på det armerte fartøyet i Hold. Det lokale utkastet beholdes. **Ruteplanlegging → Start rute** sammenligner utkastet med ruta om bord. Bekreft starten separat.

### Sett opp Server

[Last ned Ægir Server for Linux](https://github.com/hbsagen/aegir-field-feedback/releases/tag/server-v0.2.1) for AMD64 eller ARM64. Kontroller SHA256SUMS og pakk ut arkivet for din maskin. Kjør `./aegir-server --demo` og åpne [den lokale flåteoversikten](http://127.0.0.1:8788/) for å utforske grensesnittet med testdata.

Følg README-filen i pakken for å koble til flåten. Kjør `./setup.sh` med Linux-maskinens private IPv4-adresse. Trykk Retur når du blir bedt om en nøkkel for Tailscale, og godkjenn stasjonen i nettleseren. Bruk en engangsnøkkel for observatører med Headscale. Kontroller sertifikatet og start med `docker compose up -d`. Åpne /operations med passordet i https/officer-access for å følge flåten og sende meldinger fra offisersstasjonen. Åpne /wall for storskjerm, /settings for administrasjon eller /manage for flåtegrupper og stasjoner. Serveren er valgfri og har ingen styring av fartøy. Direkte administrasjon av Relay krever godkjenning på stasjonen og versjon 0.9.4 eller nyere.

Åpne **Operasjoner → Vakt** for å fordele hendelser, spille av posisjoner og se vaktloggen. Tegn et søke- eller kartleggingsområde under **Oppdrag** for å se posisjoner og målinger hver for seg. Angi gruppetilgang under **Innstillinger → Brukere og tilgang**. **Vedlikehold** viser versjoner og utløpsdatoer. For en eksisterende Compose-installasjon kjører du `./upgrade.sh /full/sti/til/eksisterende-server` fra den kontrollerte pakken du har pakket ut i en egen mappe.

[Veiledning for Server og GIS](https://ravenforge.no/aegir/no/support/#server)

### Prøv uten fartøy

Velg **Start simulering** på Mac. I Field velger du **Innstillinger → Simulering → Start simulering**. Åpne **Operasjoner**, trykk **Klargjør styring** hvis du blir bedt om det, og velg **Ruter → Les rute**. Den oransje statusen viser at dataene er simulert. Avslutt simuleringen før du kobler til et ekte fartøy.

Statuslinjen skiller mellom en forespørsel, bekreftet mottak og bekreftet resultat. Hvis utfallet er ukjent, sjekk fartøyet før du prøver igjen. Velg **Flere hendelser** når flere handlinger pågår samtidig.

<a name="koble-sammen-mannskapet"></a>

### Koble sammen teamet

Åpne **Nettverksoppsett → Logg inn med Tailscale** på Mac. I Field 0.1.5 og View 0.1.4 finner du samme knapp under **Kilder** eller på første skjerm. Velg samme nettverk på alle enheter. Slå på fartøydeling på stasjonen som sender, og sjekk at posisjonen er mottatt. Bruk invitasjonene nedenfor med eldre mobilversjoner.

[Tailscale-oppsett for administratorer (engelsk)](#tailscale-access-controls)

1. På samme lokalnett åpner du **Kilder → Opprett lokalt nettverk** på Mac eller iPad. La vertsappen være åpen og tilgjengelig. På Mac kan du også åpne **Nettverkskart → Legg til enhet**.
2. På ulike steder kan appene kobles til samme private Tailscale- eller Headscale-nettverk. Velg **Kilder → Koble til Ægir-nettverk**. Hver installasjon trenger sin egen invitasjon. En Mac med administratortilgang kan lage invitasjoner under **Nettverkskart → Legg til enhet**.
3. I Field eller View kan du skanne QR-koden, lime inn oppsettskoden eller importere en oppsettsfil. Sjekk opplysningene og velg **Koble til nettverket**. Hold invitasjonen privat.
4. På stasjonen som er koblet til fartøyet, åpner du **Kilder** og slår på fartøydeling hvis du vil at andre skal se fartøyet. Fra bygg 119 på Mac og 98 i Field er både fartøydeling og rutedeling slått av når du kobler til et nytt nettverk. Åpne **Delingsinnstillinger** ved behov. Velg **Del ruten om bord** etter at den er lest eller bekreftet. Når du skjuler en markør, endrer du bare visningen på din egen enhet.

Hvis fartøyet mangler, sjekk at stasjonen som deler data, er aktiv, at begge enheter er på samme private nettverk, og at kilden er synlig. En oppdatert posisjon krever ferske navigasjonsdata. På iPhone velger du et fartøy fra lista eller trykker på markøren for å se posisjon, spor, kurs og rapportert modus. Mottakeren er stasjonen som sender telemetrien. Operatøren vises separat.

<a name="nokkelutlop-for-enheter"></a>

### Nøkkelutløp for enheter

Åpne **Nettverksoppsett → Administrer enheter** på Mac. Ved hver enhet ser du fristen og hvor lang tid som gjenstår, eller om utløp er slått av. Velg **Nøkkelutløp…** for å endre én enhet. Du trenger skrivetilgang som administrator. Invitasjoner har en egen frist.

Velg **Hold stasjonene tilkoblet…** for å se de godkjente Relay- og Server-stasjonene samlet. Velg hvilke stasjoner du vil administrere.

- **Tailscale**. Velg **Slå av utløp** for å gi de valgte stasjonene tilgang uten utløpsdato. Endringen gjelder med en gang, uten omstart. Du kan gjeninnføre den opprinnelige fristen under **Nøkkelutløp…** hvis fristen fortsatt ligger frem i tid. Logg inn på enheten på nytt for å få en ny frist.
- **Headscale**. I versjon 0.28 og 0.29 sjekker **Slå på automatisk fornyelse** de valgte stasjonene ved oppstart og daglig mens Ægir er åpen på Mac-en. Når det er 30 dager eller mindre igjen, forlenger Ægir fristen med 180 dager. **Stopp fornyelse** beholder gjeldende frist.

### Sett opp Relay

Last ned [Relay 0.9.18](https://github.com/hbsagen/aegir-field-feedback/releases/tag/relay-v0.9.18) for Linux på ARMv7, ARM64 eller AMD64. Ved Docker-installasjon velger du arkitekturen til Docker-motoren. Kontroller arkivet mot SHA256SUMS. README-filen beskriver oppsett og oppgradering. Behold stasjonens identitet og private data.

1. Åpne **Nettverkskart → Legg til enhet → Legg til Relay** på Mac. Velg Linux-tjeneste, Docker eller Docker med oppdateringer. Det siste valget lar Mac-en som satte opp stasjonen, sende signerte pakker over det private nettverket.
2. Med SSH kontrollerer du vertens fingeravtrykk og kjører den kopierte oppsettskommandoen i Terminal. Uten SSH lagrer du oppsettsmappen, kopierer hele mappen til Linux-maskinen og kjører `sh install.sh` der. Godkjenn første tilkobling på samme private nettverk.
3. Koble til en radio. Fartøyet vises når kontrolleren sender hjerteslag, også før første posisjon. Gi det et navn i Ægir når kontrolleren har identifisert seg.

Bruk **Nettverkskart → Oppdater Relay** på administrerte stasjoner. Fra 0.9.13 kan Relay motta en oppdatering under drift og bytte versjon når stasjonen er ledig. Eldre versjoner og Docker uten fjernoppdatering kan kreve en oppgradering på verten først. Fra 0.9.15 avslutter **Tving oppdatering** alle kontrolløkter på stasjonen og avbryter telemetrien. Et armert fartøy kan fortsette å bevege seg eller gå i failsafe. Sjekk uavhengig styring på forhånd og ta kontroll på nytt etter oppkobling.

### Sjekk forbindelsen i havna

1. Koble Field eller View til det samme private Tailscale- eller Headscale-nettet før du drar. Sjekk at mobilenheten når Relay direkte. Deretter kan du slå av Mac-en.
2. Slå på Relay og koble den til Wi-Fi eller mobilnett. Koble til USB-radioen og slå på fartøyet. Åpne **Kilder** fra kartet på iPad eller iPhone.
3. Finn fartøyet under stasjonens navn. **Venter på posisjon** betyr at fartøyet allerede sender data. Når kontrolleren melder en fersk posisjon, velger du fartøyet for å sentrere kartet.

I testbyggene Field 116 og View 34 viser **Kilder** også om Relay svarer før et fartøy er tilkoblet. **Venter på signal fra fartøyet** betyr at stasjonen svarer. **Mottar telemetri fra fartøyet** bekrefter at Relay har ferske data. Sjekk system-ID-en til hvert fartøy når du har flere radioer. Hvis stasjonen svarer og fartøyet mangler, sjekk radiotilkoblingen og strømmen på fartøyet.

### Meldinger og kontrolltilgang

Åpne **Team** i sidefeltet på Mac eller i verktøylinjen i Field og View. Under **Brukere** kan du navngi enheten og styre chattilgangen. Operatørrollen her gir en stasjon mulighet til å reservere en simulering du velger å dele. Tilgang til styring via Relay administreres separat. I **Chat** velger du **Alle** eller én stasjon fra mottakerlista. En kvittering viser at meldingen har nådd enheten. Velg **Tøm lokal historikk** for å fjerne samtalen fra enheten din.

På et privat nett med betrodde enheter kan Mac og Field be om kontroll over nye radioer på automatisk Relay 0.9.18. Åpne **Nettverkskart → Styretilgang** i Mac-bygg 198. Slå av begge nettverksgruppene og velg enkeltstasjoner, eller fjern alle valg for kun lesetilgang. Eksisterende tillatelser beholdes. Under **Server 0.2.1 → Innstillinger → Relay-innstillinger** kan du styre de samme tillatelsene og begrense administrasjonen til én server. Eldre Relay-versjoner krever en server-ID.

På en godkjent Mac eller iPad åpner du **Operasjoner → Fartøy**, velger Relay-fartøyet og trykker **Ta kontroll**. Sjekk aktivt fartøy og rapportert operatør. Før overlevering kontrollerer du fartøyets tilstand og velger **Frigi reservasjon**. Fartøyet beholder den rapporterte modusen når du frigir reservasjonen.

### Be om Hold fra View

På en kompatibel kontrollstasjon åpner du **Team → Brukere → Fjernstyrt Hold-tilgang** og velger **Tillat fjernforespørsler om Hold**. Del tilgangskoden privat. I View legger du inn koden under **Team → Brukere → Fjernstyrt Hold-tilgang** og velger **Legg til Hold-tilgang**. Velg fartøyet, trykk **Be om Hold** og kontroller målet før du bekrefter. Sjekk rapportert modus. Utfallet kan være uavklart ved forbindelsesbrudd. Ha uavhengig styring tilgjengelig.

### Testet USB-oppsett

[Veiledning for RFD868x over USB](https://ravenforge.no/aegir/no/field/)

Referanseoppsettet bruker en 12,9-tommers iPad Pro med M1 og en FTDI USB–UART-adapter med USB-ID `0403:6001` på 57 600 baud, 8N1, uten flytkontroll. To fysiske adaptere utvekslet telemetri og firmwareforespørsler med en Pixhawk via et RFDesign RFD868x-radiopar. Kontakt, pinnefordeling og signalnivå må passe radioen. USB-ID-en alene avgjør ikke om utstyret passer elektrisk.

Aktiver Ægir Field-driveren under **Innstillinger → Generelt → Drivere** på iPaden hvis du blir bedt om det. Koble adapteren fra og til igjen, åpne **Fartøy** og velg adapteren ved behov. For nettverkstilkobling legger du inn TCP-adressen under **Fartøy**. Styring er verifisert på USV-er med ArduRover 4.6.3 og 4.7.3.

### Tilbakemelding og kontakt

[Meld fra om et sikkerhetsproblem privat](SECURITY.md#rapporter-et-sikkerhetsproblem) før du deler detaljer.

Bruk **Innstillinger → Tilbakemelding** for [feilrapport](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=bug_report.yml) eller [funksjonsønske](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=feature_request.yml). Bruk [post@ravenforge.no](mailto:post@ravenforge.no) for private henvendelser eller hvis du ikke har GitHub-konto. Fjern koordinater og personopplysninger fra offentlige saker og skjermbilder. [Personvernerklæring](PRIVACY.md#norsk-personvernerklaering)
