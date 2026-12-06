# Upgrading

Current version: **1.4.5**. Check what you have:

```sh
npm view return_rp version                       # latest published
node -p "require('./package.json').version"      # local checkout
```

## Update a checkout

```sh
git pull
npm ci
python -m pip install -r requirements.txt        # when requirements.txt changed
```

Node sources are TypeScript (`.mts` / `studio/web/*.ts`) compiled to `.mjs` / `.js` at the same
paths. `npm ci` rebuilds them; the generated runtime is committed too, so a plain checkout still
runs without a build step.

Using npx instead of a checkout? `npx -y -p return_rp` always resolves the latest published
version.

## Reconnect MCP after upgrading

Tool schemas are read at connection time. Restart or reconnect the client after an upgrade, or the
tool list stays stale — and stale schemas are the most common cause of "unknown argument" errors
right after a version bump.

If the list is empty rather than stale, the optional `@modelcontextprotocol/sdk` dependency is
missing: run `npm ci --ignore-scripts` and reconnect.

## The repository was renamed

The repository moved from `AxurePR-return-rp` to **`AxureRP-return-rp`** (the old spelling was
missing an `R`). GitHub redirects the old URL, so existing clones keep working, but update
anything that pins the old name:

- `git remote set-url origin https://github.com/karlmoriaty/AxureRP-return-rp.git`
- MCP client configs that point at an absolute `bin/mcp.mjs` path — the path usually contains the
  directory name, so a fresh clone is the simplest fix
- CI scripts, docs links and your own notes

## Behavior changes worth knowing

| Version | Change that can surprise you |
|---|---|
| 1.3.2 | `saved` is only `true` when the file was actually written; `saveCommandIssued` is reported separately. Unmodified documents may return `saved: false` |
| 1.3.1 | Lightweight share packages were missing `scripts/trim-to-single-page.mjs`, which made CLI and MCP fail at startup ("no tool list"). Fixed by checking the static import closure before packing |
| 1.3.0 | `generate_from_image` writes RP 11 natively; `version: 11` no longer needs the GUI paste path. Non-macOS hosts skip OCR and use geometry-only layering |
| 1.2.0 | Capability matrix became symmetric; a version can now be `partial` or `explicit-diagnostic` instead of silently dropping a parameter |
| 1.4.4 | TypeScript build chain: `.mts` sources compile to same-path `.mjs`; CI fails if generated files are stale |

## Version pins

- Blank templates are version-bound: keep one RP 9 and one RP 11 single-page project, and point
  `AXURE_BLANK_TEMPLATE_RP9` / `AXURE_BLANK_TEMPLATE_RP11` at them.
- The native target defaults to RP 11. Changing `AXURE_TARGET_VERSION` or `target=9` changes the
  file format you get, so pin it explicitly in automation.
- `schemaVersion`-style JSON artifacts are not used here, but generated capability tables and the
  `DOCUMENTED_GAPS` ledger are asserted by tests — do not hand-edit them.

## Requirements

Node.js 18+, Python 3.10+, and Axure RP 9 or RP 11 only if you need native output. See
[Installation](https://karlmoriaty.github.io/AxureRP-return-rp/installation/).

## Related

- [Changelog](https://github.com/karlmoriaty/AxureRP-return-rp/blob/main/CHANGELOG.md)
- [FAQ](FAQ)
- [Version parity](https://karlmoriaty.github.io/AxureRP-return-rp/version-parity/)
