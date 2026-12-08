# Migration record

## Destination

The consolidation is staged in `OmicronOasis/Egern-Config` on branch `unified-proxy-core-20261209`. The existing `main` branch is not changed by this staging commit.

## Source inventory

| Source repository | Imported content | Source revision / date |
|---|---|---|
| `OmicronOasis/Egern-Config` | Existing root `Egern.yaml`, README, and subscription guide image retained | Latest source commit `6076dff06fce7c34ad3a50fba3c25a9d96419582`, 2026-11-30 |
| `OmicronOasis/Egern-Lab` | `egern/lab/Egern.yaml` | `9a1acc050f415936e8deeeb6026969e942df5581`, 2026-12-08 |
| `OmicronOasis/MyConfigFile` | `clash/legacy/myRules.ini` | Latest source commit `105ebf89f7c3eeadb1a24c7f14ce14c2c35e9e76`, 2024-01-19 |
| `OmicronOasis/shadowrocket-config` | `shadowrocket/Aether.conf` | `8977804174843ac4f18e155830eb35bfef4e8b3a`, 2026-12-08 |

## Preservation decisions

- Existing root `Egern.yaml` is retained unchanged to preserve its current raw URL.
- Egern-Lab is added as a separate candidate; it does not overwrite the existing Egern configuration.
- MyConfigFile is labeled legacy because its only configuration is an INI rules/converter file, not a full Clash Verge YAML.
- Shadowrocket's duplicate alias file is not copied twice because both source files have identical blob SHA.
- Existing Egern documentation and image remain in place; the documentation is also retained under `egern/README.md` with its image link adjusted for the new location.

## Not yet implemented

This migration consolidates source files only. It does not yet create a shared rule schema, translate between client formats, generate client files, or run client-native validation. Those are Phase 2 tasks.


## Follow-up: Clash Verge cleanup (2026-12-09)

- The latest full Clash Verge / Mihomo profile was located in the private `OmicronOasis/FileRelay` repository.
- The inherited `📊 Usage` selector was removed. The actual `Subscription` provider and its references remain in the private ready-to-use profile.
- A public `clash/ClashVerge.yaml` template was added with a reserved `example.invalid` provider URL. The personal provider hostname and token were removed from the public copy.
- The legacy `clash/legacy/myRules.ini` remains for historical reference.
- The public template was parsed as YAML after editing; it contains 39 strategy groups and 67 explicit routing rules. The private profile contains 39 strategy groups and 68 explicit routing rules (one additional private-provider direct rule).
