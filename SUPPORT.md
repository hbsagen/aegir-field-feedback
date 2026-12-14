# Ægir Field support

[Norsk kundestøtte](#norsk-kundestotte) · [Privacy Policy](PRIVACY.md)

Ægir Field is an iPad ground station for civilian unmanned surface vessels. It requires an M-series iPad and iPadOS 18 or later. The physical reference device is a 12.9-inch iPad Pro with M1.

## Try it without a vessel

Open **Settings → Simulation → Start Simulation**. In **Map**, tap **Enable Vessel Controls**, then **Route → Read Route**. The orange Simulation label identifies simulated data.

## Tested USB setup

The tested link uses an FTDI USB–UART adapter with USB ID `0403:6001` at 57,600 baud, 8N1, with no flow control. Two physical adapters exchanged telemetry and firmware responses with a Pixhawk over an RFDesign RFD868x radio pair. Check that the adapter's connector, pinout, and UART signal level match your radio. Exact retail adapter part numbers have yet to be confirmed.

Enable the included driver in iPad **Settings → Apps → Ægir Field → Drivers**, then unplug and reconnect the USB adapter. Open **Vessel → USB Adapters** to check the connection. Vessel controls support ArduRover 4.6.3 and 4.7.3 in boat configuration.

## Feedback and contact

From **Settings → Feedback**, use [Report a Bug](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=bug_report.yml) or [Request a Feature](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=feature_request.yml). GitHub issues are public and require an account.

Email [post@ravenforge.no](mailto:post@ravenforge.no) for private feedback or help without a GitHub account. Include the app version, iPad model, iPadOS version, and relevant adapter or firmware information. Remove coordinates and personal information from public reports and screenshots.

<a id="norsk-kundestotte"></a>

## Norsk kundestøtte

Ægir Field er en bakkestasjon for ubemannede overflatefartøy. Appen krever en iPad med M-seriebrikke og iPadOS 18 eller nyere. Referanseoppsettet er fysisk testet på 12,9-tommers iPad Pro med M1.

Prøv appen uten maskinvare under **Innstillinger → Simulering → Start simulering**. Trykk **Klargjør styring** på kartet og velg **Rute → Les rute**. Den oransje statusen viser at dataene er simulert.

Testoppsettet bruker en FTDI USB–UART-adapter med USB-ID `0403:6001` på 57 600 baud, 8N1, uten flytkontroll. To fysiske adaptere utvekslet telemetri og firmwareforespørsler med en Pixhawk via et RFDesign RFD868x-radiopar. Kontakt, pinnefordeling og signalnivå må passe radioen. Aktiver driveren under **Innstillinger → Apper → Ægir Field → Drivere** på iPaden og koble adapteren fra og til igjen. Status vises under **Fartøy → USB-adaptere**. Styring er verifisert med ArduRover 4.6.3 og 4.7.3 i båtkonfigurasjon.

Bruk **Innstillinger → Tilbakemelding** for [feilrapport](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=bug_report.yml) eller [funksjonsønske](https://github.com/hbsagen/aegir-field-feedback/issues/new?template=feature_request.yml). Bruk [post@ravenforge.no](mailto:post@ravenforge.no) for private henvendelser eller hvis du ikke har GitHub-konto. Fjern koordinater og personopplysninger fra offentlige saker og skjermbilder. [Personvernerklæring](PRIVACY.md#norsk-personvernerklaering)
