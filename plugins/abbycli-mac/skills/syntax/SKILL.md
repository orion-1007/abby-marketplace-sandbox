---
description: "Abby App/Report bundle syntax — the declaration (export const metadata, or metadata.yaml), spec, the entry's main(ctx, params), dependency refs, parameter schemas, output formats and HTML templates. Use while writing or editing a bundle, and when abbycli check reports a validation error you need the contract for."
---

**Bundled executable (Bash):** `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli"`.
Use this exact path for every Abby command, including login. Reference chapters
use `abbycli` as shorthand for this executable; keep their arguments unchanged.
Do not depend on PATH, aliases, or variables set in a previous shell call.
After a plugin reload, load this skill again to get the current executable path.
If it is missing or cannot run, report a plugin installation failure.
Do not fall back to a separately installed CLI.

# Abby bundle syntax

How to write an Abby App/Report bundle: the judgement calls below, then one
chapter file per topic beside this file. contract.md describes the pinned
contract and local checker limits; compatibility.md records known platform differences.

To *run* the tool — sign-in, the check/test/preview/publish loop, every command and
flag — see the `cli` skill. To find an existing report to start from, see `resources`.
To author a report (classification, viewer fallback, Print/Excel chrome) —
see `reports`. To issue a month-end capture — `reports/snapshots.md`.

## Before you write anything

- **Open a worked example first.** `~/.abby/examples/` has one per shape
  (`extension-report`, `app-sqlserver`, `app-jsonb`, `app-methods`, `todo`), plus `balance-sheet` — the
  signed-in deployment's own report, present after `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" login`. One settles
  the layout, entry signature and template wiring at once.
- **A param whose choices come from data is `x-type`, not `enum`.** A job
  list, cost codes, or picking a prior capture needs a live source, not a
  list written into `metadata.yaml`: `x-type: constants:javascript:<name>`
  on the param, plus a sibling `kind: Constants` resource that resolves it.
  Copy `~/.abby/examples/app-dynamic-options` for the shape; params.md has the
  annotation grammar.
- **New work is v2; existing v1 stays v1.** v2 is TypeScript: `main.ts` / `main.tsx`
  with `export const metadata`, no `metadata.yaml`, functions `(ctx, params)`; see
  the `-v2` examples. An existing `metadata.yaml` + `main.mjs`
  `(params, ctx)` project is edited as it is, not converted. Never both in one
  resource. See script.md.
- **Scripts run; Apps contain.** Logic lives in a `Script`; an App has no own entry
  and opens a descendant through `metadata.home`. `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --v2` writes
  one Script, and `preview` / `publish` wrap it in an App for My Apps. A v1 app is
  `--kind=app`: root and child on disk.
- **Purpose is never the kind.** There is no `report` kind and no `api` kind. A
  report is `kind: Script` with `tags: [is:report]`; an extension hung under another
  App is `tags: [is:extension]`. The kind names
  the interface, type names the engine, and tags name purpose. contract.md lists
  the CLI tag catalog. The report viewer also has a renderable-Script fallback;
  see `reports` for tool-screen classification and host Print/Excel controls.
- **An extension is installed, not published.** `--kind=script` creates an
  `is:extension` Script installed onto another App, with no preview/publish lane;
  `--kind=script --tags is:report` makes it an extension *report*
  (`[is:extension, is:report]`), which Report Settings can put in a package.
  A childless App does not become a Script: native Apps need a descendant home.
- **A package report declares `pdf` AND `excel`.** A close renders every member
  as both; Report Settings hides the rest under "Not available for packages".
  The Excel file is never a conversion of the report page — a bare template is
  the flat `grid` dump; a styled workbook is `{ entry, renderer: sheet }`
  returning `x-*` HTML. See templates.md.

## Rules that cost a rewrite when missed

- **Platform metadata is closed; the CLI catalog can lag.** An unknown metadata
  key warns locally (`ABBY_RESOURCE_SCHEMA_INVALID`) but can fail publication.
  Typed driver specs can accept fields beyond the CLI's closed spec tables.
  Read compatibility.md before treating a local refusal as a platform limitation.
  Do not invent fields or remove required functionality just to pass local check.
- **Declare every dependency you call.** An undeclared handle is never bound onto
  `ctx`, so `ctx.<as>(…)` dies with `TypeError: not a function` — nothing in the
  message names the declaration you left out. It is a run-time failure:
  `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check` is offline and shape-only, so it passes, and `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" test`
  exits 3. `PermissionError` is the other case — declared, but the target's
  `exports: app` keeps it importable only inside its own bundle.
- **The template needs its injection point.** Put `<script src="data.js"></script>`
  in `<head>` and read `window.__DATA__` and `window.__TENANT__`. A page that
  reads the globals without that tag renders empty. `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check` warns about
  this; the warning is not optional.
- **Colours come from tokens, never from values.** A `#hex`, an `rgb()`/`hsl()`
  literal or an arbitrary value like `bg-[#1e40af]` fails `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check`
  (`ABBY_TEMPLATE_HARDCODED_COLOR`): the tenant theme block the server injects
  overrides the design system's TOKENS, so a literal is the one colour on the page
  that cannot follow the brand. Write `bg-background` /
  `bg-card` / `bg-muted` / `text-foreground` / `border-border` / `bg-primary`, and
  `text-primary-foreground` for ink on a brand fill — never `text-white`, which
  `check` also refuses: the server picks that ink by WCAG contrast against the
  tenant's own brand, so pinning it leaves a yellow-branded tenant with unreadable
  white text. Never `.rpt-*` either — that component vocabulary is retired.
  Financial semantics are FIXED and never flagged: `text-negative`,
  `text-positive`, `text-severity-1…5`. **colors.md** is the whole vocabulary;
  `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" preview --theme loud` shows whether a page actually retints.
- **Params annotations are a closed set of four:** `x-type`, `x-filter-by`,
  `x-hidden`, and root `x-order` (a `string[]` beside `properties`, not a
  per-property int). Multi-select is `type: array` + `x-type`; the `x-type`
  dependency is derived, do not write it. Do not author `x-component` —
  publish rejects it. See params.md.
- **Do not put Print, Export, Download, or `window.print()` in a report
  template.** The host report viewer already exports PDF and Excel when
  `metadata.formats` lists them. The `reports` skill is the whole rule.
- **A drill or detail view the page draws needs a Back button.** Abby's Back
  and sidebar cannot see it. First in its header, named for where it goes, one
  level up with filters kept; never `history.back()` or `<a href>`. Pattern:
  templates.md. Row detail: `drillKeys` / `flash:drill` (Back built in).

## What the report says

- **Tables, not commentary.** No explanatory footnotes, no methodology note, no
  "how to read this table" paragraph, unless the user asked for one.
- **Format figures as the platform does**: thousands separators at ≥1,000,
  `$` on currency, one decimal on percentages, negatives in parentheses. Typed
  amounts too, live; never `type="number"`.

## When `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check` fails

Read the `code`, `path`, message and hint. contract.md lists the pinned
platform codes, not every newer server or local checker code. A generic
`ABBY_RESOURCE_SCHEMA_INVALID` can describe several shape failures; its message
is the diagnostic. Check compatibility.md for known differences, fix actual
document errors, and report unsupported capabilities instead of bypassing checks.

## Chapters beside this file

Open the file for the thing you are writing. Do not write a `ctx` call,
a template, or a data-source query from memory.

- **contract.md** — pinned vocabulary, CLI limits and platform codes. Read before writing
  any field, and when a `check` finding names a code you do not recognise.
- **metadata.md** — `kind`, `home`, `policy`, `settings`, `children`, `cache`, `scope`
- **script.md** — v2 TypeScript entry, v1 `main(params, ctx)`, `ctx.resources`, `ctx.req`, timeout, spec.methods
- **params.md** — filter bar, `x-type`, `x-order`, `x-hidden`. Do not author `x-component`.
- **dependencies.md** — refs, `--with`, `policy.exports`
- **kinds.md** — calling sqlserver / jsonb / excel / http / model / job
- **templates.md** — HTML output, PDF paper, Excel `x-*`, table view
- **colors.md** — the colour vocabulary. Read it before styling anything: a
  `#hex`, an `rgb()`/`hsl()` literal or `bg-[#…]` fails `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check`.
- **compatibility.md** — platform facts versus current CLI limits and known schema drift.
