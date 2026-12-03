# Topologie

```text
                         ┌─────────────────────────┐
                         │   directory (+ manager)  │   group: moza-fbs-test
                         │   trust-anchor: test-CA  │
                         └────────────▲─────────────┘
                       announce       │       announce
              ┌─────────────────┐     │     ┌─────────────────┐
              │ magazijn-a / -b  │    │    │  logius          │
              │  manager :8443   │◀───┴───▶│  manager :8443   │   (management-mesh, mTLS)
              │  inway   :443    │         │  outway          │
              │   └▶ berichten-  │         │   └▶ berichten-  │
              │      magazijn    │         │      uitvraag    │
              └──────────────────┘         └──────────────────┘
                       ▲   data (443, mTLS, passthrough op SNI)   │
                       └──────────────────────────────────────────┘
```

- Elke peer = eigen **ZAD-project** (project-isolatie, zoals bestaande FBS-deploy.yml).
- Data-pad: `berichtenuitvraag` → lokale **outway** → **inway** magazijn (A of B) → `berichtenmagazijn`.
- Twee magazijn-peers: **magazijn-a** (OIN `00000000000000100000`) en **magazijn-b** (`00000001823288444000`),
  elk eigen ZAD-project. De consumer-peer is **logius** (OIN `00000000000000001000`). OIN's zoals in
  moza-poc-fbs-berichtenbox.
- FBS-integratie is **config-only**: de `Magazijnregister`-URL (`magazijnen."<OIN>".url`) wijst
  naar de lokale outway i.p.v. direct op het magazijn (#726).
- Management-pad (8443): managers wisselen contracten/peers/tokens uit.
- Beheer-pad (HTTP-UI): elke peer draait een **controller** (dienst publiceren, afnemer-toegang
  aanvragen, contracten beheren); de directory host **directory-ui** (gedeelde dienstencatalogus).
  Via edge-Route, geen 8443-mesh — zie `docs/ontwerpkeuzes.md` (#723/#727).

## Schaal-aandachtspunt (8443-IP-schaarste, #720/#723)

Houd het aantal 8443-endpoints klein. Voorkeur: één manager per project/peer; deel publieke IP's
waar mogelijk. 443 schaalt wél via gedeeld router-IP + SNI.

**Update (#723): de manager hóeft niet op 8443/MetalLB.** De mesh authenticeert op OIN
(`Subject.SerialNumber`), niet op hostname (`InsecureSkipVerify` + `VerifyConnStatePeerID`), dus hij
kan via de gedeelde router op **443 met `passthrough` + SNI** — net als de inway, zonder eigen IP.
Bewezen met een lokale plug-and-play compose (HAProxy `mode tcp`): peers registreren zich bij de
directory met `manager_address` op `:443`. Zie [`spikes/manager-443-sni.md`](spikes/manager-443-sni.md).
Gevolg voor ZAD: de **FSC-mesh** (peer↔peer) valideert op OIN + keten naar de trust-anchor, niet op
hostnaam. Toch moet de externe hostnaam **letterlijk** in de cert-SAN staan. Vanaf OpenFSC v2.9.0
weigert de manager te starten als de host uit `SELF_ADDRESS` niet exact in CN of SAN staat; een
wildcard-SAN telt daarbij niet mee. Daarnaast doet `directory-ui` gewone hostnaamverificatie op
`DIRECTORY_MANAGER_ADDRESS`. De directory-cert heeft daarom `dirmgr-test-mft-tp9.rig.prd1.gn2.quattro.rijksapps.nl`
naast `directory.fsc-test.local` (lokaal). Een PR-deployment van de directory (`dirmgr-pr-<n>-…`)
start met dit cert niet: die hostnaam staat er niet in.
De cluster-Route op ODCN (i.p.v. de lokale sni-proxy) valt samen met de directory/group-deploy;
ZAD `attachments` (cert-mount) is sinds 2026-06-29 beschikbaar.
