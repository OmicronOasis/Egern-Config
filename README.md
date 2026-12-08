# Proxy Configuration Hub

**One home for Egern, Clash-related rules, and Shadowrocket configuration.**

This repository consolidates four existing repositories while preserving their original configuration contents and separating stable, experimental, and legacy material.

## Quick access

| Client / purpose | File | Status |
|---|---|---|
| Egern | [Egern.yaml](./Egern.yaml) | Existing published configuration |
| Egern Lab | [egern/lab/Egern.yaml](./egern/lab/Egern.yaml) | Newer experimental candidate, imported from 2026-12-08 |
| Shadowrocket | [shadowrocket/Aether.conf](./shadowrocket/Aether.conf) | Current canonical Aether configuration |
| Clash-related rules | [clash/legacy/myRules.ini](./clash/legacy/myRules.ini) | Legacy ACL4SSR/SubConverter-style INI; **not** a complete Clash Verge YAML |

## Project structure

- `Egern.yaml`: preserves the existing Egern-Config download path.
- `egern/lab/`: keeps the newer Egern-Lab configuration separate until it has been tested and explicitly promoted.
- `clash/legacy/`: preserves the original MyConfigFile INI rules and proxy-group definitions.
- `shadowrocket/`: contains the canonical Shadowrocket Aether configuration.
- `images/`: retains the original Egern subscription setup guide.

## Important compatibility notes

1. The Egern-Lab file is newer than the published Egern-Config file, but it remains a **candidate**. The two files are intentionally not merged or overwritten.
2. The MyConfigFile repository contains an INI rules-converter configuration, not a complete Clash Verge YAML profile. A current Clash Verge YAML still needs to be added before this repository can claim a complete Clash Verge configuration.
3. The two Shadowrocket files in the source repository had identical Git blob SHA values. Only the canonical `Aether.conf` is retained here; the original source repository is left untouched.
4. Personal proxy subscriptions, credentials, tokens, and passwords are not part of this repository. Add private subscriptions locally in each client.
5. This is **Phase 1: repository consolidation**. The shared rule schema, client adapters, automated generation, and automated validation pipeline have not yet been implemented.

## Original sources

- [Egern-Config](https://github.com/OmicronOasis/Egern-Config)
- [Egern-Lab](https://github.com/OmicronOasis/Egern-Lab)
- [MyConfigFile](https://github.com/OmicronOasis/MyConfigFile)
- [shadowrocket-config](https://github.com/OmicronOasis/shadowrocket-config)

See [MIGRATION.md](./MIGRATION.md) for source revisions and migration details.
