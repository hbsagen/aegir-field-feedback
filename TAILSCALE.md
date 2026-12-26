# Ægir og Tailscale

[Norsk](#norsk) · [English](#english) · [Eksempel / Example](#eksempel--example)

## Norsk

### Hvor finner jeg JSON-filen?

Åpne [Access controls → JSON editor](https://console.tailscale.com/admin/acls/file) i Tailscale. Velg riktig nettverk. Filen heter *tailnet policy* og bruker HuJSON, en JSON-variant med kommentarer. Den gjelder hele Tailscale-nettet. QR-koden i Ægir er en invitasjon for én app. Hold invitasjoner og nøkler private.

### Hva gjør reglene?

- `tagOwners` angir hvem som kan tildele en tagg. `tag:aegir` er et eksempel på en tagg for Ægir-enheter. `autogroup:admin` viser til nettverksadministratorene i Tailscale.
- `grants` angir hvilke enheter som kan nå hverandre. En regel med `"src": ["*"], "dst": ["*"], "ip": ["*"]` gir bred tilgang i nettet. Reglene virker sammen. En smalere regel begrenser derfor ikke en eksisterende bred regel.
- **TCP 39736** brukes til direkte utveksling mellom Ægir-enheter, blant annet fartøydata og meldinger. **TCP 39737** brukes i tillegg for en styringsforbindelse til Relay. Gi i så fall bare godkjente operatørstasjoner tilgang til den aktuelle Relay-stasjonen. Ægir kontrollerer operatørrettigheter og reservasjon separat.

### Før du endrer noe

Lagre en privat kopi av den gjeldende filen. Kontroller taggene i **Machines**. [Eksemplet](#eksempel--example) er for et eget nett med bare Ægir-enheter, alle med `tag:aegir`. Det dekker direkte deling. I et eksisterende nett kan andre enheter, SSH, rutere og tjenester avhenge av de gamle reglene. Behold nødvendige regler og kontroller **Preview changes** og **Preview rules** før lagring. Kontroller deretter at enhetene vises i **Nettverkskart** og at deling er aktivert på kilden.

### Invitasjoner fra Mac

I Tailscale oppretter du en [OAuth-klient](https://tailscale.com/docs/features/oauth-clients) under **Settings → Trust credentials**. Bruk samme tillatte tagg for **Auth Keys** og **Devices → Core**. Oppretting av invitasjoner krever skrivetilgang til Auth Keys. Lesetilgang til Devices → Core gir enhetsoversikt. Godkjenning og fjerning krever skrivetilgang. På Mac velger du **Nettverkskart → Legg til enhet → Administrer enheter** og oppgir klient-ID, klienthemmelighet og tagg. Ægir lagrer tilgangen i Nøkkelring. Last aldri opp disse verdiene i policyfilen.

## English

Open [Access controls → JSON editor](https://console.tailscale.com/admin/acls/file) for your selected Tailscale network. This HuJSON policy governs the entire tailnet. An Ægir invitation enrolls one app. Keep invitations and credentials private.

- `tagOwners` defines who may assign a tag. `grants` defines network access. A rule with `"src": ["*"], "dst": ["*"], "ip": ["*"]` permits broad access. Grants are cumulative.
- Allow **TCP 39736** between participating Ægir nodes for direct sharing and messaging. Relay control additionally uses **TCP 39737** from approved operator stations to the relevant Relay. Ægir checks operator permissions and reservations separately.
- Keep a private backup of the current policy. Check tags in **Machines**. The example below assumes a dedicated network where every Ægir node has `tag:aegir`. It covers direct sharing only. Preserve required access for other services on an existing network. Inspect **Preview changes** and **Preview rules** before saving. Check **Network Map** and the source sharing switches afterwards.
- For invitations from Mac, create an [OAuth client](https://tailscale.com/docs/features/oauth-clients) under **Settings → Trust credentials**. Use the same permitted tag for **Auth Keys** and **Devices → Core**. Invitations need Auth Keys write access. Device inventory needs Devices → Core read access. Approval and removal require write access. Enter the client ID, secret and tag in **Network Map → Add device → Manage devices** on Mac. Keep credentials out of the policy.

## Eksempel / Example

Kun direkte deling på et eget Ægir-nett. / Direct sharing on a dedicated Ægir network.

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

[Tailscale policy file](https://tailscale.com/docs/reference/syntax/policy-file) · [Grant syntax](https://tailscale.com/docs/reference/syntax/grants) · [Ægir support](SUPPORT.md)
