# return_rp

**Give AI a canvas. Bring the design back to Axure.**

Turn a screenshot, a brief, or RP/1 source into a native `.rp` you keep editing in
Axure RP 9 / RP 11 — not another prototype screenshot.

| You give it | You get back |
|---|---|
| A screenshot, brief, PRD, or RP/1 source | A native `.rp`, browser preview, HTML/CSS/JS export, structure and acceptance reports |

This wiki holds the hands-on guides. The [README](https://github.com/karlmoriaty/AxureRP-return-rp#readme)
is the source of truth for the full feature list.

| Page | Contents |
|---|---|
| [Installation](Installation) | Requirements, source and archive installs, blank templates |
| [Workflow](Workflow) | The four-step pipeline and what each artifact proves |
| [MCP tools](MCP-Tools) | Client config, generation, sync, image tracing, GUI roundtrip |
| [RP/1 reference](RP1-Reference) | Header, pages, layout primitives, runtime values, data |
| [Verification](Verification) | Structure, browser and native roundtrip layers |
| [Troubleshooting](Troubleshooting) | Paste, save, preview and MCP failures |
| [Version parity](Version-Parity) | RP 9 / RP 11 capability matrix and registered gaps |

## Requirements

| Dependency | Version | Purpose |
|---|---|---|
| Node.js | 18+ | CLI, MCP, Studio, tests |
| Python | 3.10+ | Native compilation and image processing |
| Axure RP | 9 or 11 | Native generation, save/reopen, automatic preview (optional) |

## Install

```sh
git clone https://github.com/karlmoriaty/AxureRP-return-rp.git
cd AxureRP-return-rp
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
npm ci
```

Windows PowerShell:

```powershell
git clone https://github.com/karlmoriaty/AxureRP-return-rp.git
cd AxureRP-return-rp
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
npm ci
```

CLI or MCP only, without cloning:

```sh
npx -y -p return_rp return_rp --help
npx -y -p return_rp return_rp-mcp
```

## First prototype

1. Save a **single-page blank project** in Axure and point
   `AXURE_BLANK_TEMPLATE_RP9` / `AXURE_BLANK_TEMPLATE_RP11` at it.
2. Call `studio_open_project` with a project directory and open the returned URL.
3. Give your agent a brief. It drafts on the canvas; you select, edit text, adjust layout.
4. Run `generate_prototype` to compile a native `.rp`, or export HTML/CSS/JS for a runnable build.

Native generation targets RP 11 by default; use `target=9` or `AXURE_TARGET_VERSION=9` for RP 9.

## Documentation

| Topic | Link |
|---|---|
| Quickstart and feature overview | [README](https://github.com/karlmoriaty/AxureRP-return-rp#readme) |
| RP/1 language reference | [references/rp-language.md](https://github.com/karlmoriaty/AxureRP-return-rp/blob/main/references/rp-language.md) |
| RP 9 / RP 11 parity | [docs/version-parity.md](https://github.com/karlmoriaty/AxureRP-return-rp/blob/main/docs/version-parity.md) |
| Capabilities and limits | [references/capabilities.md](https://github.com/karlmoriaty/AxureRP-return-rp/blob/main/references/capabilities.md) |
| Troubleshooting | [references/troubleshooting.md](https://github.com/karlmoriaty/AxureRP-return-rp/blob/main/references/troubleshooting.md) |
| Studio workflow | [docs/studio-design-workflow.md](https://github.com/karlmoriaty/AxureRP-return-rp/blob/main/docs/studio-design-workflow.md) |
| Releases | [github.com/.../releases](https://github.com/karlmoriaty/AxureRP-return-rp/releases) |
| npm package | [return_rp](https://www.npmjs.com/package/return_rp) |

## FAQ

**Do I need Axure installed?**
Not for Studio, browser previews, or code export. Native `.rp` generation, save/reopen, and
automatic preview need local Axure.

**MCP connects but the tool list is empty.**
The optional `@modelcontextprotocol/sdk` dependency is missing. Run `npm ci --ignore-scripts`
in the project directory, then reconnect the client.

**Does it run on Windows?**
Yes. Windows uses a PowerShell host, verified with RP 9 and RP 11; macOS uses a Swift host.
GUI features need a desktop session.