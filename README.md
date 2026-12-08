# Proxy Configuration Hub

**One home for Egern, Clash Verge / Mihomo, and Shadowrocket configuration.**

This repository is the single public entry point for the three clients. Public templates do not contain personal subscription URLs or credentials.

## Quick access

| Client / purpose | File | Status |
|---|---|---|
| Egern stable | [Egern.yaml](./Egern.yaml) | Existing published configuration |
| Egern candidate | [egern/lab/Egern.yaml](./egern/lab/Egern.yaml) | Newer candidate; test before promotion |
| Clash Verge / Mihomo | [clash/ClashVerge.yaml](./clash/ClashVerge.yaml) | Public template; subscription URL is a placeholder |
| Shadowrocket | [shadowrocket/Aether.conf](./shadowrocket/Aether.conf) | Current canonical Aether configuration |
| Legacy Clash rules | [clash/legacy/myRules.ini](./clash/legacy/myRules.ini) | Historical ACL4SSR / SubConverter INI |

## Project structure

- `Egern.yaml`: existing Egern configuration and original public download path.
- `egern/lab/`: newer Egern candidate, kept separate until tested and promoted.
- `clash/ClashVerge.yaml`: public Clash Verge / Mihomo template without personal subscription credentials.
- `clash/legacy/`: original INI rules kept for historical reference.
- `shadowrocket/`: canonical Shadowrocket Aether configuration.
- `images/`: Egern subscription setup guide.

## Subscription privacy

- The public Clash file uses a reserved example URL. Replace it only in a private local copy before using it.
- The ready-to-use Clash profile, including your personal subscription URL, remains in the private `OmicronOasis/FileRelay` repository.
- Never commit personal subscription URLs, tokens, passwords, or credentials to this public repository.

## Compatibility notes

1. The Egern-Lab configuration is newer than the root Egern configuration, but remains a candidate until it is tested on the Egern client.
2. The public Clash template retains the current routing and strategy groups, but its provider URL is intentionally a placeholder. It will not load your nodes until you insert your own subscription URL in a private copy.
3. The legacy `myRules.ini` is an ACL4SSR / SubConverter-style file, not a complete Clash Verge profile.
4. Shadowrocket has its own native format and client-specific behavior; it is not a direct YAML conversion.
5. The shared Core schema, automatic client generation, and automated validation pipeline have not yet been implemented.

## Maintenance

Use this repository as the public source for client configuration templates. Keep private subscription data in private storage. See [MIGRATION.md](./MIGRATION.md) for the consolidation history.
