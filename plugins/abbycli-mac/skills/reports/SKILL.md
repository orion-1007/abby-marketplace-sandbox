---
description: "Author an Abby report the host will open in the report viewer. Use when writing or editing a Script tagged is:report, scaffolding a new report, adding HTML/PDF/Excel output, making a report package-ready (Report Settings \"Not available for packages\"), issuing a month-end capture or snapshot, or when the user asks for print, export, download, a report toolbar, or to close / issue a month — including \"build me a WIP report\", \"add a PDF export\", \"put a Print button on the page\", \"add this report to the package\", \"why can't I pick it in Report Settings\", \"snapshot July\", \"file the month\"."
---

**Bundled executable (Bash):** `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli"`.
Use this exact path for every Abby command, including login. Reference chapters
use `abbycli` as shorthand for this executable; keep their arguments unchanged.
Do not depend on PATH, aliases, or variables set in a previous shell call.
After a plugin reload, load this skill again to get the current executable path.
If it is missing or cannot run, report a plugin installation failure.
Do not fall back to a separately installed CLI.

# Authoring Abby reports

Use **`tags: [is:report]`** to identify an Abby report. The host viewer already
exports **PDF** and **Excel** when declared. Do not put export or print in the report script.

The `cli` skill is how you run `abbycli`. The `syntax` skill is what a bundle
may contain. This skill is how a report is *shown*. Issuing a frozen month
is `snapshots.md` beside this file.

## Classification and viewer selection

The website considers classification tags, kind/type, and renderable formats.
`is:report` selects the report viewer, but it is not the only way to reach it:
an untagged renderable Script also uses the report fallback. Tool screens are
identified by `is:page` or `editor` and do not get statement chrome.

| tag | what the reader gets |
| --- | --- |
| `is:report` | report viewer — HTML plus host Print (PDF) and Excel |
| `is:api` | API viewer — no report chrome |
| `is:extension` | installed under an existing App; may own declared child resources on DEV-2802 servers. Paired with `is:report` it is a tenant report: same viewer, same package eligibility |
| `is:page` or `editor` | interactive tool screen without statement chrome |
| none of the above | renderable Script may fall back to report viewer; otherwise the app surface |

For a report, tag the Script `is:report` and declare its formats. A new report
is `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --v2 --tags is:report`; an existing v1 one already has
the tag in its `metadata.yaml`. For a tool screen, confirm
classification and target viewer behavior; adding in-page export buttons is
not how the host toolbar is configured.

`--v2 --tags is:report` writes the tag and `formats`
(`json, html, pdf, excel`) into `export const metadata`, with a `basis` enum param
and a `division` param whose options come from a Constants resource beside the
report (`x-type`, no dependency written: the build derives it); a bare
`"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name>` writes the same report. The v1 scaffold,
`"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --v1`, gives the tag by default, with `formats`
(`json, html, pdf, excel, table`) and drill-down wiring that follow
it automatically — see the `cli` skill's purpose table. `--v2` without the tag,
or `--tags none` in v1, is the
"none of the above" row above: no purpose tag and `formats: [json, html]`.
There are no PDF/Excel formats, but the report viewer fallback may still apply.
It can never join a package (see *Package-ready* below).
This CLI's `init --tags` catalog does not include `is:page`; see the syntax
compatibility chapter before choosing a tool-screen scaffold.

### A tenant's own report on an installed App — `[is:extension, is:report]`

When the report should live under an App the tenant already has (Foundation)
and appear in its sidebar and Report Settings, scaffold an extension report:

```
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --kind=script --tags is:report
```

That writes `tags: [is:extension, is:report]` with the report formats. It
opens in the report viewer like any report. On deployments with DEV-2975,
its sidebar category follows the tenant's display override, then the authored
`metadata.categories`; an empty effective category list falls back to
*Extensions*. Users can regroup it within its host App in the website, and
reinstalling the same extension preserves that assignment. See the `syntax`
metadata chapter for category actions and Reset display.

The Report Settings package editor offers it as a package
member — badged *Extension* — on the same terms as the vendor's reports, as
long as it declares `pdf` and `excel`. Install it with `resources install
--parentId <app>`; it has no preview/publish (the `cli` skill). Copy
`~/.abby/examples/extension-report` — a complete package-ready one.

For saved assumptions, edits, or dated forecasts, package a `Database/jsonb`
child under this Script extension. Keep the report's store dependency `read`;
use a child `Script` tagged `is:api` with `write` for saves requiring a separate
resource grant. The root `children` list installs both; `spec.methods` alone
creates no database. See the `syntax` dependencies chapter for the layout and
server-version limits. Verify saves and reinstall retention after installation
in local or dev; `test --parentId` cannot prove newly declared store persistence.

`is:report` with `is:api` is still refused (a report is not a headless API).

## A param whose choices come from data

When a param's values are a known set, or a set the data can list, it must be
a dropdown, not a free-text box the reader has to type an exact value into.
`enum` / `oneOf` are for a fixed list written into `metadata.yaml`. When the
options come from data instead — a job list, cost codes, a prior capture —
that is the `x-type` annotation plus a sibling `kind: Constants` resource, not
a report-viewer concern. Make it `type: array` for a multi-select. Do not declare a dependency for the `x-type`: it is derived as
`ctx.<param name>`. See the `params` topic in the `syntax` skill for the
grammar and how to pick a control, and the `cli` skill's purpose table; copy
`~/.abby/examples/app-dynamic-options` for the worked shape.

## Host chrome already exports

When `metadata.formats` lists the format, the report viewer shows the control.
The reader never needs a button inside the iframe.

| format in `metadata.formats` | host control |
| --- | --- |
| `html` | the on-screen report |
| `pdf` | **Print** — server-rendered PDF |
| `excel` or `xlsx` | **Excel** — workbook download |
| `table` | **Table view** — sortable/groupable grid, drawn by the host from `main()`'s `table` block |

`xlsx` and `excel` are the same format. `metadata.formats` takes either; the
root `render` key is always `excel`.

Table view works the same way: list `table` and return a `table` block
(`columns`, `rows`, optional `drillKeys`) from `main()` — see the `templates`
topic in the `syntax` skill for the exact shape. The host draws the grid,
sorting, grouping, and row detail. Do not draw a table, sort control, or
column picker in the HTML template for it.

Row detail already includes Search / Columns / Group / Excel / Templates —
that whole toolbar is the host's grid, not something to build in the page.
A drill can also carry `accounts` / `accountLabels`, which turns on a row of
account tabs above the grid ("All accounts" plus one per code, each
re-footing the total) — this is what a GL-detail drill off a cost line
looks like. See the `templates` topic's "Answering a drill" section for the
full `drill` object shape before hand-rolling any of this.

Declare the formats and point `render` at a template and an Excel route. Then
stop. The host draws Print and Excel.

## Package-ready — `pdf` and `excel`, both

A monthly package close renders every member of the book as PDF **and**
Excel. The Report Settings package editor only offers reports that list both
in `metadata.formats` (`xlsx` = `excel`); the rest are shown under **Not
available for packages** with the formats they do have. `json`, `html` and
`table` do not count. `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check` enforces this on every `is:report`
(`ABBY_REPORT_PDF_MISSING` / `ABBY_REPORT_EXCEL_MISSING`).
Declaring `excel` is not the same as the export working: `check` never runs
the Excel entry. `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" test` does, and fails with `render_excel_export`
when the Excel button would (a `sheet` entry whose HTML has no
`x-type="workbook"` is the common case).

So when a user asks for a report to "be in the package", "be exportable",
"print", or "download to Excel", the answer is the same two formats — not a
button:

```yaml
version: 1.0.0
kind: Script
metadata:
  type: javascript
  name: job-cost-summary
  title: Job Cost Summary
  version: 1.0.0
  tags: [is:report]              # [is:extension, is:report] under an installed App
  formats: [json, html, pdf, excel, table]
spec:
  entry: main.mjs
render:
  html: templates/report.html
  pdf:  templates/report.html    # the same page, printed by headless Chromium
  excel: { entry: excel.mjs, renderer: sheet }   # see "Excel" below
```

That is the declaration as an existing v1 report writes it. A v2 report writes
the same keys in `export const metadata` in `main.ts`, with a formatting script
in TypeScript (`excel: { entry: "excel.ts", renderer: "sheet" }`); see
`~/.abby/examples/app-template-v2`.

`json` is `main()`'s return, not a `render` key. `pdf` without a `render.pdf`
prints the `render.html` page. The `--v2 --tags is:report` scaffold declares
`json, html, pdf, excel`, the v1 report scaffold adds `table`, and the untagged
scaffolds declare `json, html`.
When editing an existing bundle, inspect both formats and render targets; root
`output` is a legacy alias.

### PDF

The printed page is `render.html`'s page: JavaScript runs, and print waits
until `#app` has children — render synchronously from `window.__DATA__`.
Deployed environments print **A4 portrait** unless the page declares
`@page { size: … }`; a wide report (WIP, month columns) declares
`@page { size: A4 landscape; }` itself. Breaks are plain CSS
(`break-inside: avoid`). Details: the `templates` topic's *PDF* section.

### Excel — the page is NOT converted

The Excel lane runs no JavaScript, so the report page (built by JS) is never
what ends up in the workbook. Pick a route deliberately:

| `render.excel` | renderer | the workbook |
| --- | --- | --- |
| `templates/report.html` (any template path) | `grid` | the template is **ignored**; one flat sheet of `main()`'s `table` rows (or first row array). Money/percent formatting only for columns with `num: true` / `pct: true` (or `format:`), not the Table view's `type:` |
| `{ entry: excel.mjs, renderer: sheet }` | `sheet` | the entry `main(data, ctx)` returns an **HTML string** in the `x-*` workbook grammar → sheets, title rows, subtotals, merges, number formats, frozen panes |
| `{ entry: export.mjs }` | `foundation-app-excel` | the entry returns the Foundation statement / tabular shape (`viewType`) — what balance sheet and income statement use |

For a report someone will open in Excel and read — a statement, a WIP, a
summary with subtotals — use `sheet`. `grid` is acceptable for a plain list
whose rows already are the export. The full `x-*` grammar (every `x-type`,
attribute, class and error) and both entry shapes are in the `templates`
topic of the `syntax` skill; `~/.abby/examples/extension-report/excel.mjs` is
a working `sheet` entry.

### Check passes ≠ the file works

`"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check` does not render. A `sheet` entry whose HTML the server cannot
convert (no `x-type="workbook"`, a sheet without `x-name`, `x-type="money"`
on text) passes check and fails only when someone clicks Excel — or when the
month closes, which fails the **whole** capture. After install/publish,
download both and open them:

```
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources load <id> --format excel --out report.xlsx
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources load <id> --format pdf --out report.pdf
```

## Do not put export or print in the script

The report iframe is sandboxed. Host Print/Excel already exist. In-page chrome
duplicates them, usually worse (no `reports:export` scope, no column
arrangement, no decimals toggle, often a blocked `window.print()`).

Do **not** add any of these to the entry script or the HTML template:

- `window.print()`
- a Print / PDF / Export / Download button or toolbar
- a `data:` URI or Blob download of CSV / XLSX / PDF
- an in-page "save as" that rebuilds what `?format=pdf` / `?format=excel` already return

The template renders **tables, KPIs, and charts** from `window.__DATA__`. The
host owns every control that sits above the iframe.

If the user asks to "add a Print button" or "export to Excel", add `pdf` /
`xlsx` to `metadata.formats` (and the matching `render` key). Do not draw a
button.

## Colours come from tokens, never from values

Do **not** write a colour value in a report template — no named CSS colors such
as `color: red`, no `#hex`, no `rgb()` / `hsl()`, no `bg-[#1e40af]`. `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check` refuses one
(`ABBY_TEMPLATE_HARDCODED_COLOR`).

The server injects the tenant's brand as `:root{ --tenant-*; --brand-* }` at serve
time, and the design system's tokens resolve through it — so `bg-primary`,
`bg-card`, `bg-muted`, `text-foreground`, `text-muted-foreground` and
`border-border` retint per tenant, on screen and through the PDF export, with no
rebuild. A literal is outside that mechanism and stays one colour forever.

It looks right, which is the trap: the hexes an agent reaches for (`#16a34a`,
`#f8fafc`, `#0f172a`, `#e2e8f0`) are the tokens' own *unthemed defaults*, so the
page renders perfectly on any tenant that has not set a brand.

- Chrome and surfaces → `bg-background` / `bg-card` / `bg-muted` / `border-border`
  / `bg-primary` + `text-primary-foreground`. **Never `text-white` on a brand fill** —
  the server picks that ink by WCAG contrast against the tenant's own brand, so
  pinning it leaves a yellow-branded tenant with unreadable white text. `check`
  errors on it too. (`text-white` on `bg-red-600` is fine: fixed palette, settled
  contrast.)
- Financial meaning → `text-negative`, `text-positive`, `text-severity-1…5`,
  `bg-<role>-surface`. These are **fixed for every tenant on purpose** and are never
  flagged; a loss is red whatever the branding.
- CSS a utility cannot express → reference the token, not a value:
  `color: var(--muted-foreground)`.
- Never write a `dark:` variant or a `prefers-color-scheme` block. The tokens flip
  themselves, and dark is the viewer's choice (`?theme=dark`), not the OS's.

`"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" preview --theme loud` stages the draft under a magenta fake tenant so you
can see whether the page actually follows the brand. The `syntax` skill's
**colours** chapter has the full vocabulary.

## What `main()` returns

`main(params, ctx)` — `main(ctx, params)` when the entry is written in
TypeScript — returns **JSON**. The template paints it. Do not return
HTML, a PDF buffer, or a workbook from `main()` — those are rendered formats,
produced by `render` (a template, or a format entry such as `excel.mjs`).

Keep the JSON a dataset (`asOf`, `rows`, KPIs). No `notes` / `commentary`
fields unless the user asked for them. `#app`, `__TENANT__` and the table-view
shape are the `templates` chapter of the `syntax` skill, and the colour
vocabulary is its `colours` chapter — not a `.rpt-*` component layer (retired).

## Issue a month, do not draw export chrome

When the user asks to snapshot / file / issue a month, that is
`snapshots.md` — `{ render: "export", options }`, then stop. Do not close
the books (`readonly` on the month) unless they asked to.

## Ship

A new report the user should open from My Apps is `--v2 --tags is:report`:

```
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --v2 --tags is:report
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check && abbycli test
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" preview --open
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" publish
```

`src/<name>/main.ts` declares it (`export const metadata`, `tags: ["is:report"]`,
`formats: ["json", "html", "pdf", "excel"]`) and the template is
`src/<name>/app/page.html`. The App root holds it beside `src/<name>-divisions/`,
the Constants resource behind its `division` param: its options are a placeholder,
so replace them. The params show in the filter bar when the report itself is
opened, not on the App's page. `preview` opens the App.

An existing v1 report (an App root with a child Script, `metadata.yaml` +
`main.mjs`) ships through the same last three commands, as it is. Do not convert
it to add a format or fix a figure.

A report that belongs on an App the tenant already has is an extension
report — no preview/publish; install it, then download both package formats:

```
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --kind=script --tags is:report
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" test --parentId <app>                 # host imports; no child-store provisioning
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources install . --parentId <app>
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources load <id> --format excel --out report.xlsx
```

For an extension owning a store, also exercise its installed save endpoint and
reload the report, reinstall the identical artifact, and confirm the saved value
or dated forecast remains. Increment the root version for changed contents.
Do not treat activating a prior extension version as database recovery on
release/v1.0.0; that capability is outside the DEV-2802 backport.
