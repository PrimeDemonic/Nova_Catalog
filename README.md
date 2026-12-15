# Nova MCP Catalog

Public manifest + binaries for the **Nova Toolkit**'s MCP Catalog feature. The toolkit GUI fetches `catalog.json` from this repo at session start and once per 24 h to discover available MCP servers, version updates, and tarball download URLs.

This repo is intentionally separate from the (private) toolkit source so consultant machines can fetch catalog state without GitHub credentials.

## Layout

```
catalog.json                                # Live manifest (toolkit fetches this URL)
                                            # https://raw.githubusercontent.com/.../master/catalog.json

Releases (one per upstream MCP version):
  v<mcp-version>/                           # GitHub release tag
    <id>-bundle-<version>.tgz               # Tarball asset
                                            # https://github.com/.../releases/download/v<version>/<filename>
```

## Adding a server

1. Build the tarball using the toolkit's `scripts/build-<id>-catalog-tarball.sh` (or equivalent for non-Playwright MCPs)
2. Compute SHA-256
3. Create a release in this repo with the tarball as an asset
4. Update `catalog.json` on master with the new entry (or version bump on an existing entry)

The toolkit's GUI fetcher honours a 24 h cache TTL, so changes here propagate to consultants on next launch + a daily-tick.

## Instance packages (Nova 5.11.0 and later)

`instancePackages[]` lists update sets for a customer's ServiceNow instance, such as Nova Data Guard. Nova never installs them. In **Add-ons**, a consultant saves the files to Downloads, and the customer's admin imports them. Novas before 5.11.0 ignore the key.

To publish one:
1. Create a release here, `<id>-v<version>`, with each XML as an asset.
2. Add or update the entry with each file's `url`, `sha256` and exact `bytes`, in commit order.
3. Set `minimumGuiVersion` to the first Nova that should show it.

Nova downloads only over https from GitHub. It stops reading past `bytes`, and saves nothing unless the size and SHA-256 match.

## Two hosts (Nova 5.15.0 and later)

Nova runs on two hosts: Nova Desktop (the app) and Nova Cloud. Both read this catalogue. These fields are the catalogue's part of Nova's host contract (`docs/specs/host-contract.md` in the toolkit repo, point H18). Older Novas ignore every one of them.

| Field | Meaning |
|---|---|
| `hosts` | The hosts an add-on runs on: `["desktop","cloud"]` when absent. A host leaves out an entry that doesn't name it. |
| `hostNote` | Why a host-only add-on runs on one host, in plain words. Required when `hosts` names one host. |
| `minimumContract` | The lowest host-contract version (`"<major>.<minor>"`) a host must meet to drive the entry. A host below it leaves the entry out. |
| `tarballs["linux-x64"]` | Nova Cloud's bundle (its containers run Linux x64). Built by the toolkit's bundle scripts on Linux (`mac-catalog-bundles.yml` with `linux=true`). |
| `platformNeutral` | The one bundle runs on every platform (plain JavaScript, no native parts). Still list it under each platform key in `tarballs`, with the same file. |
| `settings` | How each `configSchema` value reaches the server: `arg:<flag>`, `argIfFalse:<flag>`, `env:<NAME>`, `configFile:<file>#<key>`, `url`, `oauthClientId`, `configJson` or `host:<topic>`. Every `configSchema` key has one. |
| `remote.oauth.redirect` | Where the sign-in returns, per host: `desktop` (`http://localhost:<callbackPort>/callback`) and `cloud` (`{origin}/api/addons/oauth/callback`). An app registration needs both as redirect URIs. |
| `egress` | The hosts the add-on calls beyond its download (`*.` for subdomains, `{instance}` for the ServiceNow instance), so a gateway can allow exactly those. |

**Install steps.** `postInstallCommands` run only when every step passes this rule, on both hosts:
- `cmd` is `node` or `npx`;
- the first argument is a `.js`, `.cjs` or `.mjs` script inside the bundle, written as a relative path (`./` required for `npx`), with no `..` and no shell characters in any argument (`&`, `|`, `;`, `<`, `>`, a backtick, `$`, `(`, `)` or a line break);
- the script resolves to a file inside the install folder.

The toolkit's catalogue test checks every entry against these rules. Run it on this file before a publish: from `toolkit-gui-v2`, `$env:NOVA_CATALOG_JSON="<this folder>\catalog.json"; npx vitest run src/main/__tests__/catalog-hosts-768.test.ts`.

## Contents are public by design

`catalog.json` and the tarball assets must be readable without authentication — the toolkit GUI's fetcher has no GitHub credentials. Don't put anything sensitive here.

## See also

- Toolkit source (private): https://github.com/PrimeDemonic/Nova_Toolkit
- Catalog spec: `docs/specs/mcp-catalog.md` in the toolkit repo
- User-facing docs: `docs/mcp-catalog.md` in the toolkit repo
