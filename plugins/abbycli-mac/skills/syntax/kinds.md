## Built-in resources

An app reaches the outside world only through **resources** it declares in
`spec.dependencies`. Each is invoked `await ctx.<as>(input) → output`.

The kind set, each kind's types, and every call shape are in the **Kinds** and
**Calling a dependency** tables of `contract.md` — that is the whole list,
combining the pinned contract with local rules and runtime descriptions. Known
deployment differences are in Platform compatibility. This chapter is the envelope
you actually type.

The table above spells each kind as you write it in `metadata.yaml` — `kind: Script`,
capitalized. A **ref** spells the same kind lowercase: `script:javascript:wip`. The
`resources` skill, which searches the deployment, uses the ref spelling throughout.


`ctx.resources.assets` (the app's own read-only bundle) needs no declaration.
`ctx.fs` is the compatibility name for the same files. Declaring a dependency
`as: fs` replaces `ctx.fs` with that resource's handle. Folder write/delete
operations are refused; use `ctx.resources.install` / `delete` for mutations.

Reaching an undeclared ref throws a plain `TypeError: not a function` — the
handle was never bound onto `ctx`, so nothing names the declaration you left
out. `PermissionError` is the declared-but-refused case (most often the
target's `policy.exports: app`); a declared ref that does not resolve
server-side is rejected before the run with `data source not configured:
"<ref>" not found — connect it first`. The script topic has the full set.

### Purpose is a tag, never a kind

There is no `report` kind and no `type: report`. A report is `kind: Script`
with `tags: [is:report]`; a JSON-only endpoint is `kind: Script` with
`tags: [is:api]`; a Script you install onto another App is `kind: Script`
with `tags: [is:extension]` — and a *report* you install onto another App is
`tags: [is:extension, is:report]`. The type segment (`javascript`, `sqlserver`,
`http`, …) is always the engine, never the purpose.

**`is:report` identifies a report.** The web viewer also falls back to the report
viewer for untagged renderable Scripts; `is:page`/`editor` identify tool screens.
Report chrome already exports PDF and Excel when those formats are declared.
Do not put Print, Export,
Download, or `window.print()` in the report script or its HTML template —
the viewer chrome above the iframe is that surface.

The reserved `is:` / `for:` / `period:` catalog is in `contract.md`
(`metadata.tags`). `abbycli init --kind=script` always writes
`is:extension` — that is the shape the website's Install extension dialog
requires. `--kind=script --tags is:report` adds `is:report`: an extension
report, which opens in the report viewer and can join a close package when it
declares `pdf` and `excel` (see `templates.md`, *Package-ready*).

On DEV-2802 servers, this Script root can own declared child resources such as
`Database/jsonb` without becoming a separate App. Its host relationship places
it in the tree; its own install unit owns those children and their data. See the
dependencies chapter for a report/store/save layout and Platform compatibility
for target-version limits.

So when you are looking for what reports exist, search `script` and `app` —
filtering on a `report` kind returns nothing.

### Calling each kind

```js
await ctx.db({ query, params })                          // database:sqlserver → { rows }
await ctx.db({ op: "find", collection, filter?, sort?, limit? })  // database:jsonb
await ctx.db({ sheet, filter?, columns?, sort?, limit?, skip?, headerRow? }) // database:excel — not SQL
await ctx.db({ op: "list_sheets" })
await ctx.store.find("adjustments", { jobId }, { limit: 100 }) // database:jsonb -> { items }
await ctx.store.listCollections()                         // -> { items: [{ name, count, metadata }] }
await ctx.http({ method?, path, params?, headers?, body? }) // network:http → { status, body }
await ctx.sse.send({ topic, event?, data, userId? })    // network:sse -> { delivered }; needs write
await ctx.sse.clients({ topic? })                        // connections this instance holds
await ctx.wip(params)                                    // script:javascript / app:* → JSON
await ctx.wip.render("html", params)                     // rendered artifact; needs exec; .output is an alias
await ctx.llm({ prompt, system?, maxOutputTokens? })     // model:text; permission: exec only
```

`job:cron` is a schedule, not a handle — do not add it to `ctx`. Declare the
Job as a sibling resource; the platform invokes its target.

`database:excel` rows are objects keyed by the sheet's header labels. Do not
send `{ query }`. `model:text` is platform-seeded: a bundle depends on one, it
never ships one.
