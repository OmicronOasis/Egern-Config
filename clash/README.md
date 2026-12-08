# Clash Verge / Mihomo

## Public template

- [ClashVerge.yaml](./ClashVerge.yaml): public configuration template.
- The subscription provider uses a reserved `example.invalid` URL, not a real account URL.
- Before use, copy the file to a private location and replace the placeholder with your own subscription URL.
- The public file intentionally excludes the private provider hostname and subscription token.

## Private ready-to-use profile

The full configuration with the personal subscription URL is stored in the private repository `OmicronOasis/FileRelay`, at `ClashVerge.yaml`.

## Legacy rules

- [legacy/myRules.ini](./legacy/myRules.ini): original ACL4SSR / SubConverter-style rules and custom proxy groups, retained for reference.

## Change in this revision

The inherited `📊 Usage` selector has been removed. The `Subscription` provider remains and is still referenced by the manual and regional groups. All other strategy groups and routing rules are retained in the private profile.
