# Recipes

End-to-end tasks. Each recipe lists the call, what you get back, and the one thing that usually
goes wrong.

## Screenshot → native `.rp`

**Use when** you have a design image and want an editable Axure file.

```json
{
  "image": "/abs/screenshot-2x.png",
  "output": "/abs/from-image.rp",
  "version": 11,
  "scale": 2,
  "page": "Home"
}
```

What you get: a native `.rp`, `<output>.assets/` with extracted icons and media, and a
`visualDiff` summary. Fix typos without touching the image:

```json
{"replace": ["Old text=New text"]}
```

Gotcha: OCR uses Apple Vision on macOS; other platforms degrade to geometry-only layering, so text
arrives as shapes rather than strings. RP 11 needs `AXURE_BLANK_TEMPLATE_RP11`.

## Brief → multi-page prototype

**Use when** you know the screens, not the pixels.

```json
{
  "source": "/abs/source.rp1",
  "output": "/abs/prototype.rp",
  "strictAudit": true
}
```

What you get: native `.rp`, page previews, layout summary, and a report path. `strictAudit: true`
also refuses aesthetic warnings (font size, spacing tokens).

Gotcha: default target is RP 11. Pass `target: 9` inside the source when you need RP 9, and expect
explicit diagnostics for the capabilities RP 9 does not model.

## Start on the canvas

**Use when** you want to iterate by hand after the first draft.

```json
{"projectDir": "/abs/my-first-prototype"}
```

Then open the returned `url`, give the agent a brief, and refine: double-click text, Shift-drag a
marquee, hold Option / Alt to measure.

Gotcha: the canvas is a working session, not a deliverable. Run `generate_prototype` when you want
the native file — generation does not replace the session.

## Large prototype without blocking

**Use when** a build takes long enough that the client times out.

```json
{"source": "/abs/source.rp1", "output": "/abs/prototype.rp", "async": true}
```

Poll with `jobs_get({ "id": ... })`: `queued → running → completed/failed/cancelled`. Cancel with
`jobs_cancel({ "id": ... })`.

Gotcha: handles live in the MCP server process. Files already written by a cancelled job stay on
disk. If the source file changes while the job is queued, the job fails with
`E_STALE_JOB_INPUT`.

## GUI edits → back into the source

**Use when** you fixed text, sizes or styles in Axure and want the RP/1 source to keep up.

```json
{
  "mode": "lift",
  "source": "/abs/app.rp1",
  "rp": "/abs/app-edited.rp",
  "outSource": "/abs/app-lifted.rp1"
}
```

Check drift first with `"mode": "status"` — `clean`, `source_ahead`, `native_ahead`, `diverged`
or `untracked`. Use `"mode": "merge"` when both sides changed; conflicts return `status:
"conflict"` with a `conflicts[]` list you resolve through `prefer` or `resolutions`.

Gotcha: only supported native edits round-trip (text, rename, geometry, style, added/removed
widgets, simple unconditional `OnClick`). Conditional or multi-case interactions are reported as
unsupported rather than silently dropped.

## Inspect a file without generating

**Use when** you received a `.rp` and need to check it.

```json
{"path": "/abs/someone-elses.rp", "deep": true}
```

`verify`, `locate`, `inspect` and `read_interactions` all accept `path` and work read-only — no
working copies, no change to the active session.

Gotcha: `duplicates` only lists same-page name clashes; cross-page duplicates from shared
components are summarised in `duplicateSummary`.

## Check a source before compiling

**Use when** you want fast feedback without fonts, Pillow or Axure.

```sh
node scripts/proto.mjs check --spec ./source.json
```

`check` runs on the standard library alone. Compile separately with
`node scripts/proto.mjs generate --spec ./source.json --out-dir ./bundle --out-rp ./prototype.rp`.

## Related

- [MCP tools](https://karlmoriaty.github.io/AxureRP-return-rp/mcp-tools/)
- [RP/1 language](https://karlmoriaty.github.io/AxureRP-return-rp/rp1-reference/)
- [Troubleshooting](https://karlmoriaty.github.io/AxureRP-return-rp/troubleshooting/)
