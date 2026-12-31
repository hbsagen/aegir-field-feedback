# Ægir ecosystem support

[Norsk kundestøtte](#norsk-kundestotte) · [Privacy Policy](PRIVACY.md) · [Report a security issue privately](SECURITY.md)

[Explore the Ægir family](https://ravenforge.no/aegir/) · [Ægir for Mac](https://github.com/hbsagen/aegir-field-feedback/releases/tag/mac-v0.1.0-173) · [Field for iPad](https://apps.apple.com/app/id6847173908) · [View for iPhone](https://apps.apple.com/app/id6849690946)

This guide covers Ægir for Mac 0.1.0 (173), Field 0.1.4 and View 0.1.3. Field 0.1.5 and View 0.1.4 have been submitted to Apple. If you have an earlier version, some controls may be missing.

- **Ægir for Mac** brings route planning, survey lines, vessel controls, telemetry, recordings and analysis together. Press **Command-K** to search for commands across the app.
- **Ægir Field for iPad** lets you plan and operate on the water. Use **Search** to find a command in English or Norwegian. Field requires iPadOS 18 or later. For direct USB, use a compatible iPad with an M-series chip.
- **Ægir View for iPhone** shows shared vessels. A Mac, iPad or compatible Ægir Relay must send live data. The iPhone does not connect to a MAVLink radio.
- **Ægir Relay** lets a Linux station receive data from up to five USB radios. Each radio can have its own operator. [Relay 0.7 setup guide](#set-up-relay)

Mac build 173 includes a [notarized download](https://github.com/hbsagen/aegir-field-feedback/releases/download/mac-v0.1.0-173/aegir-0.1.0-173-macos-arm64.zip) for Apple silicon on macOS 27.2 or later. Click the clock for local time, Zulu or offsets. Select **Confirm status** on the vessel card to record a shutdown or loss. The Mac setup guide links to the Linux Relay package for manual installation. The Operations panel follows the selected network vessel. An arrow shows the vessel’s heading. A dot marks a missing heading and a muted symbol shows a last known position.

## Set up Server

[Download Ægir Server for Linux](https://github.com/hbsagen/aegir-field-feedback/releases/tag/server-v0.1.2) for AMD64 or ARM64. Check the supplied SHA256SUMS and extract the matching archive. Run `./aegir-server --demo` and open [the local dashboard](http://127.0.0.1:8788/) to explore the interface with synthetic data.

For live reports, follow the included README. Run `./setup.sh` with the private IPv4 address of the Linux host. Press Return at the key prompt for Tailscale and approve the station in your browser. For Headscale, use a single-use observer key. Review the certificate and start the service with `docker compose up -d`. Open /operations for the officer’s fleet map and messages using the separate https/officer-access password. Open /wall for the shared display, /settings for administration or /manage for fleet groups and station settings. The server is optional and has no steering controls. Direct Relay administration requires a separately authorized Relay 0.9.4 or later.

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

### Tailscale access controls

Open [Access controls → JSON editor](https://console.tailscale.com/admin/acls/file) for your selected Tailscale network. This HuJSON policy governs the entire tailnet. An Ægir invitation enrolls one app. Keep invitations and credentials private.

- `tagOwners` defines who may assign a tag. `grants` defines network access. A rule with `"src": ["*"], "dst": ["*"], "ip": ["*"]` permits broad access. Grants are cumulative.
- Allow **TCP 39736** between participating Ægir nodes for direct sharing and messaging. Relay control additionally uses **TCP 39737** from approved operator stations to the relevant Relay. Ægir checks operator permissions and reservations separately.
- Keep a private backup of the current policy. Check tags in **Machines**. The example below assumes a dedicated network where every Ægir node has `tag:aegir`. It covers direct sharing only. Preserve required access for other services on an existing network. Inspect **Preview changes** and **Preview rules** before saving. Check **Network Map** and the source sharing switches afterwards.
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
      "ip": ["tcp:39736"]
    }
  ]
}
```

[Tailscale policy file](https://tailscale.com/docs/reference/syntax/policy-file) · [Grant syntax](https://tailscale.com/docs/reference/syntax/grants)

## Set up Relay

[Relay 0.9.5](https://github.com/hbsagen/aegir-field-feedback/releases/tag/relay-v0.9.5) is the current standalone Linux release. Use the README included in the archive. A designated Ægir Server can manage station and radio settings when authorized on the station. It publishes confirmed route completion when the controller supplies a matching mission ID. If the Mac asks for a specific archive, use the version and checksum shown in Ægir. For earlier builds, select the required version from the [release list](https://github.com/hbsagen/aegir-field-feedback/releases).

Use a 64-bit Raspberry Pi OS or Linux computer with systemd, SSH and permission to access the serial adapters. Connect the station to the same authorized Tailscale or Headscale network as the apps. The station can join before any radio is attached.

1. On an enrolled Mac with network administration configured, open **Network Map → Add device → Add Relay**. Choose ARM64 for a compatible Raspberry Pi or AMD64 for x86-64 Linux.
2. If the Mac has the Relay package, give the station a name and enter the SSH user, host and port. Choose **Copy setup command** and paste it into Terminal on the Mac within ten minutes. Keep Ægir open. Verify the SSH host fingerprint before signing in.
3. If the Mac requests 0.9.5, download [ARM64](https://github.com/hbsagen/aegir-field-feedback/releases/download/relay-v0.9.5/aegir-relay-0.9.5-linux-arm64.tar.gz) or [AMD64](https://github.com/hbsagen/aegir-field-feedback/releases/download/relay-v0.9.5/aegir-relay-0.9.5-linux-amd64.tar.gz) and [SHA256SUMS](https://github.com/hbsagen/aegir-field-feedback/releases/download/relay-v0.9.5/SHA256SUMS). Keep the archive compressed. Choose **Copy via SSH**, enter the station details and use **Choose file…** if the archive is outside Downloads. Run the displayed transfer command in Terminal on the Mac. Choose **Next** for installation on Linux and **Invite existing station** on the Mac after setup.
4. Return to **Network Map** and refresh. Connect radios with stable USB serial identifiers. Each USV appears after Relay receives its heartbeat. On an automatic Relay 0.8 station, Field devices on the private network can take control as soon as the USV is available. Relay 0.7 and manually configured stations use individual operator grants.

For Mac build 119, use the archive requested by that build. If Safari unpacks the archive, use the original compressed file or download it again with **Download Linked File As…**. Verify the package in Terminal on the Mac before transfer. With both files in Downloads, run `cd ~/Downloads && shasum -a 256 -c SHA256SUMS --ignore-missing` and check that the selected archive reports OK.

The automated setup uses a user-level service. For manually installed stations, check that the service can continue after logout. See the access instructions below before enabling control.

### Check contact at the harbor

1. Before you leave, join the same private Tailscale or Headscale network on Field or View. Check that the mobile device can reach Relay directly. You can then turn off the Mac.
2. Power up Relay and connect it to Wi-Fi or mobile data. Connect the USB radio and power up the USV. Open **Sources** from the map on your iPad or iPhone.
3. Look for the vessel under the station's name. A vessel with **Waiting for position** is already sending data. When the controller reports a current position, select the vessel to center the map.

In development builds Field 116 and View 34, **Sources** also shows whether Relay is responding before a USV connects. **Waiting for a USV heartbeat** means the station answered. **Receiving USV telemetry** means it has a current report. Check the individual system IDs when using multiple radios. If the station responds but the USV is missing, check the radio connection and USV power.

## Chat and control access

Open **Team** in the Mac sidebar or the Field and View toolbar. In **Users**, name your device and manage chat access. The operator role here allows a station to reserve a simulation you choose to share. Live Relay access is managed separately. In **Chat**, choose **Everyone** or select a station under **Recipients**. A receipt confirms delivery to a device. It does not show that someone has read the message. **Clear local history** removes the conversation from your device.

With automatic Relay 0.8, the provisioning Mac can restrict access under **Network Map → Control access**. Turn off **All Field devices on this network** and select individual stations, or leave the selection empty for observation only. The setting applies to one radio. On Relay 0.7 select the allowed stations individually.

On an authorized Mac or iPad, open **Operations → Vessels**, choose the Relay vessel and select **Take control**. Check the active vessel and reported operator. When handing over, verify the vessel’s condition and select **Release reservation**. Releasing control does not stop the USV or change its mode.

### Request Hold from View

On a compatible controlling station, open **Team → Users → Remote Hold access** and enable **Allow remote Hold requests**. Share the code privately. In View, paste it under **Team → Users → Remote Hold access** and select **Add Hold access**. Select the vessel, choose **Request Hold** and confirm the target. Check the reported mode. A request may remain unresolved if contact is lost. Keep independent control available.

## Tested USB setup

The reference setup uses a 12.9-inch iPad Pro with M1 and an FTDI USB–UART adapter with USB ID `0403:6001` at 57,600 baud, 8N1, without flow control. Two physical adapters exchanged telemetry and firmware responses with a Pixhawk over an RFDesign RFD868x radio pair. Match the connector, pinout and signal level to your radio. The USB ID alone cannot establish electrical compatibility.

Enable the Ægir Field driver in **Settings → General → Drivers** on iPad if prompted. Unplug and reconnect the adapter, then open **Vessel** and select the adapter if needed. For a network connection, enter the TCP endpoint in **Vessel**. Vessel controls have been tested with USVs running ArduRover 4.6.3 and 4.7.3.

## Feedback and contact

From **Settings → Feedback**, use [Report a Bug](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=bug_report.yml) or [Request a Feature](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=feature_request.yml). GitHub issues are public and require an account.

Email [post@ravenforge.no](mailto:post@ravenforge.no) for private feedback or help without a GitHub account. Include the app version, device model, operating system and relevant adapter or firmware information. Remove coordinates and personal information from public reports and screenshots.

<a id="norsk-kundestotte"></a>

## Norsk kundestøtte

[Se hvordan appene fungerer sammen](https://ravenforge.no/aegir/no/) · [Ægir for Mac](https://github.com/hbsagen/aegir-field-feedback/releases/tag/mac-v0.1.0-173) · [Field for iPad](https://apps.apple.com/app/id6847173908) · [View for iPhone](https://apps.apple.com/app/id6849690946)

Veiledningen gjelder Ægir for Mac 0.1.0 (173), Field 0.1.4 og View 0.1.3. Field 0.1.5 og View 0.1.4 er sendt til Apple. I eldre versjoner kan enkelte valg mangle.

- **Ægir for Mac** samler ruteplanlegging, kartlegging, styring, telemetri, opptak og analyse. Trykk **⌘K** for å søke etter kommandoer i hele appen.
- **Ægir Field for iPad** lar deg planlegge og styre ute på vannet. Bruk fanen **Søk** for å finne kommandoer på norsk eller engelsk. Field krever iPadOS 18 eller nyere. Direkte USB krever en kompatibel iPad med M-seriebrikke.
- **Ægir View for iPhone** viser delte fartøy. En Mac, iPad eller kompatibel Ægir Relay må sende data fra fartøyet. iPhonen har ingen direkte tilkobling til MAVLink-radioen.
- **Ægir Relay** er en Linux-stasjon for opptil fem USB-radioer. Hver radio kan ha egen operatør. [Oppsett av Relay 0.7](#sett-opp-relay)

[Mac-bygg 173](https://github.com/hbsagen/aegir-field-feedback/releases/download/mac-v0.1.0-173/aegir-0.1.0-173-macos-arm64.zip) er notarisert og krever Apple-chip og macOS 27.2 eller nyere. Trykk på klokken for lokal tid, Zulu eller tidsforskyvninger. Velg **Bekreft status** på fartøykortet for å registrere avstengning eller tap. Oppsettsveiledningen på Mac lenker til Linux-pakken for manuell installasjon av Relay. Panelet i Operations følger fartøyet du velger på nettverket. En pil viser fartøyets heading. En prikk betyr at heading mangler, og et nedtonet symbol viser sist kjente posisjon.

### Sett opp Server

[Last ned Ægir Server for Linux](https://github.com/hbsagen/aegir-field-feedback/releases/tag/server-v0.1.2) for AMD64 eller ARM64. Kontroller SHA256SUMS og pakk ut arkivet for din maskin. Kjør `./aegir-server --demo` og åpne [den lokale flåteoversikten](http://127.0.0.1:8788/) for å utforske grensesnittet med testdata.

Følg README-filen i pakken for å koble til flåten. Kjør `./setup.sh` med Linux-maskinens private IPv4-adresse. Trykk Retur når du blir bedt om en nøkkel for Tailscale, og godkjenn stasjonen i nettleseren. Bruk en engangsnøkkel for observatører med Headscale. Kontroller sertifikatet og start med `docker compose up -d`. Åpne /operations med passordet i https/officer-access for å følge flåten og sende meldinger fra offisersstasjonen. Åpne /wall for storskjerm, /settings for administrasjon eller /manage for flåtegrupper og stasjoner. Serveren er valgfri og har ingen styring av fartøy. Direkte administrasjon av Relay krever godkjenning på stasjonen og versjon 0.9.4 eller nyere.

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

### Sett opp Relay

[Relay 0.9.5](https://github.com/hbsagen/aegir-field-feedback/releases/tag/relay-v0.9.5) er den nyeste frittstående Linux-utgaven. Bruk README-filen i arkivet. En utpekt Ægir Server kan administrere stasjon og radioer etter godkjenning på stasjonen. Den deler bekreftet rutefullføring når kontrolleren oppgir riktig rute-ID. Hvis Mac-en ber om en bestemt pakke, bruker du versjonen og kontrollsummen som vises i Ægir. For eldre bygg velger du riktig versjon i [utgivelseslisten](https://github.com/hbsagen/aegir-field-feedback/releases).

Bruk en 64-bits maskin med Raspberry Pi OS eller Linux, systemd, SSH og tilgang til serieadapterne. Koble stasjonen til det samme godkjente Tailscale- eller Headscale-nettverket som appene. Du kan koble til stasjonen før du setter inn radioene.

1. Åpne **Nettverkskart → Legg til enhet → Legg til Relay** på en tilkoblet Mac med nettverksadministrasjon satt opp. Velg ARM64 for en kompatibel Raspberry Pi eller AMD64 for x86-64 Linux.
2. Hvis Mac-en har Relay-pakken, gir du stasjonen et navn og oppgir SSH-bruker, vertsnavn og port. Kopier oppsettskommandoen og lim den inn i Terminal på Mac-en innen ti minutter. La Ægir stå åpen. Kontroller SSH-vertens fingeravtrykk før du logger inn.
3. Hvis Mac-en ber om versjon 0.9.5, laster du ned [ARM64](https://github.com/hbsagen/aegir-field-feedback/releases/download/relay-v0.9.5/aegir-relay-0.9.5-linux-arm64.tar.gz) eller [AMD64](https://github.com/hbsagen/aegir-field-feedback/releases/download/relay-v0.9.5/aegir-relay-0.9.5-linux-amd64.tar.gz) og [SHA256SUMS](https://github.com/hbsagen/aegir-field-feedback/releases/download/relay-v0.9.5/SHA256SUMS). La arkivet være pakket. Velg **Kopier via SSH**, fyll inn stasjonsopplysningene og bruk **Velg fil…** hvis arkivet ligger utenfor Nedlastinger. Kjør kommandoen i Terminal på Mac-en. Velg **Neste** for installasjon på Linux, og inviter den eksisterende stasjonen fra Mac-en etter oppsettet.
4. Gå tilbake til **Nettverkskart** og oppdater. Koble til radioer med stabile USB-serieidentifikatorer. Hvert fartøy vises når Relay mottar hjerteslag fra det. På en automatisk Relay 0.8-stasjon kan Field-enheter på det private nettet ta kontroll så snart fartøyet er tilgjengelig. Relay 0.7 og manuelt konfigurerte stasjoner bruker individuelle tilganger.

På Mac-bygg 119 bruker du arkivet dette bygget ber om. Hvis Safari pakker ut arkivet, velger du den opprinnelige filen eller laster den ned på nytt med **Last ned koblet fil som …**. Kontroller pakken i Terminal på Mac-en før overføring. Når begge filene ligger i Nedlastinger, kjører du `cd ~/Downloads && shasum -a 256 -c SHA256SUMS --ignore-missing` og ser etter OK ved filnavnet.

Automatisk oppsett bruker en tjeneste som kjører under Linux-brukeren. Ved manuell installasjon må du kontrollere at tjenesten fortsetter etter utlogging. Se tilgangsvalgene nedenfor før du aktiverer styring.

### Sjekk forbindelsen i havna

1. Koble Field eller View til det samme private Tailscale- eller Headscale-nettet før du drar. Sjekk at mobilenheten når Relay direkte. Deretter kan du slå av Mac-en.
2. Slå på Relay og koble den til Wi-Fi eller mobilnett. Koble til USB-radioen og slå på fartøyet. Åpne **Kilder** fra kartet på iPad eller iPhone.
3. Finn fartøyet under stasjonens navn. **Venter på posisjon** betyr at fartøyet allerede sender data. Når kontrolleren melder en fersk posisjon, velger du fartøyet for å sentrere kartet.

I testbyggene Field 116 og View 34 viser **Kilder** også om Relay svarer før et fartøy er tilkoblet. **Venter på signal fra fartøyet** betyr at stasjonen svarer. **Mottar telemetri fra fartøyet** bekrefter at Relay har ferske data. Sjekk system-ID-en til hvert fartøy når du har flere radioer. Hvis stasjonen svarer og fartøyet mangler, sjekk radiotilkoblingen og strømmen på fartøyet.

### Meldinger og kontrolltilgang

Åpne **Team** i sidefeltet på Mac eller i verktøylinjen i Field og View. Under **Brukere** kan du navngi enheten og styre chattilgangen. Operatørrollen her gir en stasjon mulighet til å reservere en simulering du velger å dele. Tilgang til styring via Relay administreres separat. I **Chat** velger du **Alle** eller én stasjon fra mottakerlista. En kvittering viser at meldingen har nådd enheten. Velg **Tøm lokal historikk** for å fjerne samtalen fra enheten din.

På en automatisk Relay 0.8-stasjon kan Mac-en som satte opp stasjonen, begrense styringstilgangen under **Nettverkskart → Styretillgang**. Slå av **Alle Field-enheter på dette nettverket** og velg individuelle stasjoner. La lista stå tom for kun lesetilgang. Valget gjelder én radio. På Relay 0.7 velger du stasjonene enkeltvis.

På en godkjent Mac eller iPad åpner du **Operasjoner → Fartøy**, velger Relay-fartøyet og trykker **Ta kontroll**. Sjekk aktivt fartøy og rapportert operatør. Før overlevering kontrollerer du fartøyets tilstand og velger **Frigi reservasjon**. Fartøyet beholder den rapporterte modusen når du frigir reservasjonen.

### Be om Hold fra View

På en kompatibel kontrollstasjon åpner du **Team → Brukere → Fjernstyrt Hold-tilgang** og velger **Tillat fjernforespørsler om Hold**. Del tilgangskoden privat. I View legger du inn koden under **Team → Brukere → Fjernstyrt Hold-tilgang** og velger **Legg til Hold-tilgang**. Velg fartøyet, trykk **Be om Hold** og kontroller målet før du bekrefter. Sjekk rapportert modus. Utfallet kan være uavklart ved forbindelsesbrudd. Ha uavhengig styring tilgjengelig.

### Testet USB-oppsett

Referanseoppsettet bruker en 12,9-tommers iPad Pro med M1 og en FTDI USB–UART-adapter med USB-ID `0403:6001` på 57 600 baud, 8N1, uten flytkontroll. To fysiske adaptere utvekslet telemetri og firmwareforespørsler med en Pixhawk via et RFDesign RFD868x-radiopar. Kontakt, pinnefordeling og signalnivå må passe radioen. USB-ID-en alene avgjør ikke om utstyret passer elektrisk.

Aktiver Ægir Field-driveren under **Innstillinger → Generelt → Drivere** på iPaden hvis du blir bedt om det. Koble adapteren fra og til igjen, åpne **Fartøy** og velg adapteren ved behov. For nettverkstilkobling legger du inn TCP-adressen under **Fartøy**. Styring er verifisert på USV-er med ArduRover 4.6.3 og 4.7.3.

### Tilbakemelding og kontakt

[Meld fra om et sikkerhetsproblem privat](SECURITY.md#rapporter-et-sikkerhetsproblem) før du deler detaljer.

Bruk **Innstillinger → Tilbakemelding** for [feilrapport](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=bug_report.yml) eller [funksjonsønske](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=feature_request.yml). Bruk [post@ravenforge.no](mailto:post@ravenforge.no) for private henvendelser eller hvis du ikke har GitHub-konto. Fjern koordinater og personopplysninger fra offentlige saker og skjermbilder. [Personvernerklæring](PRIVACY.md#norsk-personvernerklaering)
