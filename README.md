# walkasone-config

Public dynamic configuration and update manifests for **walkasone**, served at:

```text
https://config.walkas.one
```

This repository contains only signed, public configuration artifacts. Published snapshots are immutable and should not be edited by hand.

## Contents

- `registry.json` — public base URL, active configuration lines, and trusted Ed25519 public keys.
- `app-versions.json` — mapping from application versions to configuration lines and their bundled default snapshot.
- `v1/channels/cfg-0001/stable.json` — signed entry manifest pointing to the current snapshot.
- `v1/channels/cfg-0001/stable.json.sig` — Ed25519 signature for `stable.json`.
- `v1/channels/cfg-0001/config/<version>.json` — immutable signed configuration snapshots.
- `v1/channels/cfg-0001/config/<version>.json.sig` — Ed25519 signature for the corresponding snapshot.

## Integrity

- `stable.json` records the current snapshot version, URL, SHA-256, and byte size.
- Every manifest and snapshot is signed with Ed25519; the trusted `key_id` and public key are published in `registry.json`.
- Historical snapshots are retained and their contents are never overwritten.
- HTTPS is enforced for the site. Clients should verify signatures and hashes before using any configuration data.

Configuration sources and validation tooling are maintained in the walkasone application repository. Changes are published through its signed configuration workflow.
