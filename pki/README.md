# PKI — test-CA als trust-anchor

Gesloten testnet → **eigen test-CA**, geen PKIoverheid (zie `docs/ontwerpkeuzes.md`).
Spiegelt OpenFSC's cfssl-tooling (`open-fsc/pki/`). Ontwerp:
`docs/superpowers/specs/2026-06-24-test-pki-design.md`.

> **Niet voor productie.** Sleutels horen **niet** in deze repo; die staan versleuteld in de geheime
> repo. De openbare helft (certificaten, ketens, CRL) staat wél in git. Zie `docs/sleutelbeheer.md`.

## Benodigdheden

- `sops` + `age` en toegang tot de geheime repo: zie `docs/sleutelbeheer.md` ("Eenmalig: toegang
  krijgen").
- `cfssl` + `cfssljson` (CloudFlare PKI-toolkit), `openssl`: alleen om certs uit te geven.

```bash
go install github.com/cloudflare/cfssl/cmd/cfssl@latest
go install github.com/cloudflare/cfssl/cmd/cfssljson@latest
```

## Gebruik

```bash
./pki/geheimen.sh ophalen       # 1. sleutels uit de geheime repo -> pki/ (draait verify.sh)
./pki/issue.sh                  # 2. ontbrekende certs uitgeven (nieuwe peer of endpoint)
./pki/verify.sh                 # 3. acceptatie-asserts incl. ankercontrole (exit 0 = groen)
./pki/geheimen.sh opslaan       # 4. nieuwe sleutels versleuteld terug; commit daar, PR met de certs hier
./pki/combine-pem.sh            # 5. (ZAD, optioneel) cert+key -> combined.pem — NIET nodig voor modus 2
./pki/zad-bundle.sh directory   # 6. (ZAD, na de merge) upload-set + manifest per peer -> pki/zad-upload/
./pki/geheimen.sh wis           # 7. lokale sleutels en afgeleide bestanden weg
```

Vernieuwen en vervangen: `docs/sleutelbeheer.md`. `init-ca.sh` maakt een nieuwe federatie en weigert
zodra het anker in git staat; `gen-crl.sh` vernieuwt de CRL.

`pki/ca/root.pem` = trust-anchor voor de group rules (`group/group-config.yaml`).

Voor ZAD (zie `docs/spikes/zad-attachments.md`):

- Modus 2 (passthrough) serveert de **losse** `TLS_GROUP_CERT`/`KEY` vanuit de pod — een
  gecombineerde cert+key-PEM is **niet** vereist (`docs/spikes/zad-attachments.md`, vraag 5).
  `combine-pem.sh` blijft een losse optie (`combined.pem` per group-endpoint) voor het geval een
  upload toch één bestand vraagt; standaard niet nodig.
- `zad-bundle.sh <peer>` verzamelt de hele upload-set (group-root + group-CRL, per-endpoint
  cert/key, internal-CA + internal cert/key) in `pki/zad-upload/<peer>/` met een `MANIFEST.md`
  dat per bestand het beoogde pod-pad (attachment) + de `TLS_*`-env-var noemt. De CRL staat in git
  en gaat vanzelf mee (nodig om `DISABLE_CRL_CHECKS` te kunnen weghalen).

Beide outputs zijn gitignored (bevatten privésleutels).

## Twee cert-ketens per endpoint

Een werkende manager wil méér dan één cert (gegrond op open-fsc `modd.conf` +
`helm/charts/open-fsc-manager/templates/deployment.yaml`). `issue.sh` levert per
endpoint twee certs uit twee losse ketens:

| Keten | Issuer | Pad | Env-vars (manager) |
|-------|--------|-----|--------------------|
| **group** (extern) | group-intermediate (`pki/ca/`) | `pki/out/<peer>/<endpoint>/` | `TLS_GROUP_CERT/KEY` + hergebruikt voor `TLS_GROUP_TOKEN_*` en `TLS_GROUP_CONTRACT_*` |
| **internal** | per-peer internal-CA (`pki/internal/<peer>/ca/`) | `pki/internal/<peer>/<endpoint>/` | `TLS_CERT/KEY` + hergebruikt voor `TLS_INTERNAL_UNAUTHENTICATED_*` |
| **internal-root** | self-signed root (zie boven) | `pki/internal/<peer>/ca/root.pem` | `TLS_ROOT_CERT` + `TLS_INTERNAL_UNAUTHENTICATED_ROOT_CERT` |

Token + contract **hergebruiken** de group-identity-cert — zoals open-fsc dat zelf
doet (`modd.conf:194-199`), geen losse certs. De internal-CA is een eigen,
self-signed root **per peer** (spiegelt open-fsc `pki/internal/<org>/ca/`), staat
los van de group-trust-anchor en wordt door `issue.sh` automatisch aangemaakt.

## Een peer toevoegen

Maak `pki/peers/<peer>/<endpoint>/csr.json` met `serialnumber` = de OIN (wordt Peer ID),
`names[].O` = peer-naam, `CN`/`hosts` = de endpoint-hostname. Draai `./pki/issue.sh`, daarna
`./pki/geheimen.sh opslaan <peer>`, en commit de nieuwe certs.
Dezelfde `csr.json` voedt beide ketens (group + internal); de internal-CA voor een
nieuwe peer wordt automatisch aangemaakt.

## Te leveren (#722)

- [x] Genereer-script test-CA (root + intermediate) — `init-ca.sh`.
- [x] Per-peer leaf-certs via script — `issue.sh` (group- én internal-keten).
- [x] Per-peer internal-CA + internal-certs (manager-cert-set compleet) — `issue.sh`.
- [x] CRL-distributie — `gen-crl.sh` (lege CRL, intermediate als issuer).
- [ ] Secrets via ZAD `attachments` (encrypted, read-only mount) — feature **beschikbaar sinds
      2026-06-29** (eerder geblokkeerd). `TODO(#723)`: mount group-trust (`pki/ca/root.pem`,
      `pki/ca/intermediate.crl`), per-peer `out/<peer>/<endpoint>/{cert,key}.pem` (group) plus
      `internal/<peer>/ca/root.pem` + `internal/<peer>/<endpoint>/{cert,key}.pem` (internal).
      Nooit in image bakken.

## Peers & OIN's

OIN = `subject.serialNumber` = Peer ID (1:1). In gebruik:

| Peer | OIN | Certs in |
|------|-----|----------|
| `directory` | `00000000000000000010` | git, deze repo (infra-peer) |
| `example-consumer` | `00000000000000000020` | git, deze repo (lokale harness) |
| `example-provider` | `00000000000000000030` | git, deze repo (lokale harness) |
| `nmc` | `00000000000000000050` | niet meer in git: gestopt na het fieldlab (Fundament, november 2026). Certs geldig tot 23-11-2029, OIN niet opnieuw uitgeven |
| `profielservice-mock` | `00000000000000000060` | niet meer in git: gestopt na het fieldlab (Fundament, november 2026). Certs geldig tot 23-11-2029, OIN niet opnieuw uitgeven |
| `logius` | `00000000000000001000` | moza-poc-fbs-berichtenbox, nog niet in git |
| `magazijn-a` | `00000000000000100000` | moza-poc-fbs-berichtenbox, nog niet in git |
| `dienstverlener` | `00000000000000900000` | git, deze repo (afnemer voor fundament-dienstverlener, ZAD `funda-xeq`) |
| `moza` | `00000000000000002000` | git, deze repo (aanbieder en afnemer, ZAD `mfp-z64`) |
| `nmc-pentest-1` | `00000000000000110000` | git, deze repo (afnemer voor de pentest van de NMC, gehost door MOZa, ZAD `mfp-z64`) |
| `nmc-pentest-2` | `00000000000000120000` | git, deze repo (afnemer voor de pentest van de NMC, gehost door MOZa, ZAD `mfp-z64`) |

Een nieuwe peer krijgt een OIN van de beheerder. Die controleert hem tegen de certs in git
(`openssl x509 -noout -subject -nameopt sep_multiline`) én tegen de directory-ui. Geen van beide is
op zichzelf volledig: de directory-ui toont alleen aangemelde peers, en de certs van `logius` en
`magazijn-a` staan nog niet in git.

Een gestopte peer verdwijnt uit git, maar blijft in de tabel tot zijn certs verlopen. Tot die datum
kan wie zijn sleutels heeft zich nog met die OIN aanmelden, want de CRL-controle staat uit. Geef zo'n
OIN dus niet opnieuw uit.

**Synthetische conventie:** 20 cijfers (`^[0-9]{20}$`), alles-nul met laag volgnummer →
herkenbaar niet-echt, botst niet met de `00000001…`-org-OIN's. Mag in dit gesloten testnet
(eigen test-CA als anchor, géén PKIoverheid-validatie).

> **OIN wijzigen = op TWEE plekken lockstep** (drift = kapotte Peer ID):
>
> 1. `pki/peers/<peer>/<endpoint>/csr.json` → veld `serialnumber`
> 2. `peers/<peer>/values.example.yaml` → veld `peer.oin`

## Placeholders

- **Hostnames** zijn placeholder (`*.fsc-test.local`). `TODO(#723)`: echte ZAD inway-SNI /
  manager-adressen; daarna `./pki/issue.sh -f`.
