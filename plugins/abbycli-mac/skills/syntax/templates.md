## templates & output

The root `render` block (legacy spelling `output`) — a sibling of `spec`, not
nested under it — maps each non-JSON format to a **template path**, `null`
(format defaults), or an object `{ entry?, template?, renderer?, options? }`
with at least one property. `main()`'s own return shape
is declared separately, as `spec.output` (`spec.returns` is the deprecated alias).

```yaml
spec:
  entry: main.mjs
  output: { asOf: string, rows: array }   # shape of the JSON main() returns
render:
  html:  templates/report.html             # template path
  pdf:   templates/report.html
  excel: { entry: export.mjs }             # format entry script
```

`render.json` / `output.json` is not a v1 render format — `json` is `main()`'s
own return value, not a rendering of it, so it is declared as `spec.output`
instead. The root `output:` spelling is still accepted.

- **Template path** — an HTML file. At serve time the platform inlines the design
  system + runtime and injects the report JSON as `window.__DATA__`; the template
  reads it and renders (Preact via importmap, no bundler).
- **`{ entry: x.mjs }`** — a *format entry*: a module exporting
  `main(data, ctx)` (or default). `data` is `main()`'s JSON output; the run's
  own params are `ctx.params` (there is no separate `params` argument). Its
  return value is handed to the renderer (below). A string ending in `.mjs`
  is read as an entry, any other string as a template.
- **Canonical object** — `template` supplies an HTML path, `entry` transforms
  the data, `renderer` chooses a registered renderer, and `options` configures
  it. For example, `html: { template: templates/report.html, renderer: html }`.
  Choose the renderer for the desired format; do not infer arbitrary
  combinations are valid merely because their keys pass JSON Schema.

**Which renderer runs** when `renderer` is omitted:

| format | template only | entry only | both | neither |
| --- | --- | --- | --- | --- |
| `html` | `html` | `raw` | `html` | `html` |
| `pdf` | `pdf` | `auto-export` | `pdf` | `pdf` |
| `excel` | **`grid`** | `foundation-app-excel` | `foundation-app-excel` | `grid` |

| renderer | formats | what it consumes |
| --- | --- | --- |
| `html` | html | the template, with `window.__DATA__` = `main()` JSON (or the entry's return) |
| `pdf` | pdf | the `html` page, printed by headless Chromium |
| `raw` | any | the entry's return verbatim: a string, or `{ contentType?, body, encoding? }` (`encoding: "base64"` is decoded) |
| `grid` | excel | `main()` JSON (or the entry's return) — a flat one-sheet dump, see Excel below |
| `sheet` | excel | the entry's return: an HTML **string** in the `x-*` workbook grammar. A `template` on a `sheet` spec is ignored |
| `foundation-app-excel` | excel | the entry's return in the Foundation statement / tabular shape (`viewType`) |

If `pdf` is not declared in `render`, it borrows the `html` template and entry.

`main()` JSON is format `json`; `html` is the default rendered format. The two
spellings of the format vocabulary — the root `render` keys here versus the
`metadata.formats` values — are listed in `contract.md`; using one where the
other belongs fails validation.

An `is:report` Script is opened in the host report viewer. Listing `pdf` and
`excel`/`xlsx` in `metadata.formats` is what turns on that viewer's Print and
Excel controls. Do not add Print, Export, Download, or `window.print()` to the
HTML template — the chrome above the iframe is that surface. Issuing a
month-end capture is the `reports` skill (`snapshots.md`).

A template path that is not in the bundle is a `check` failure, so a missing
file is caught offline.

### Theme and injection

The template is source; the server inlines CSS/JS and injects two globals.
Write one HTML file that:

1. Has `<script src="data.js"></script>` in `<head>` (the injection point
   `abbycli check` warns about when missing).
2. Reads **`window.__DATA__`** (report JSON) and **`window.__TENANT__`**
   (name, logo, brand colours, locale) with fallbacks. Never fetch.
3. Mounts into an element **`id="app"`** — PDF print waits until that node
   has children (or until there is no `#app` at all).
4. Styles with semantic tokens, not a retired component layer and not
   arbitrary hex:

| Use | Class |
| --- | --- |
| Page / ink | `bg-background` `text-foreground` |
| Cards, tables | `bg-card` `text-card-foreground` `border-border` |
| Muted | `bg-muted` `text-muted-foreground` |
| Brand fill | `bg-primary` **`text-primary-foreground`** (never `text-white`) |
| Negative / positive | `text-negative` `text-positive` |
| Aging | `text-severity-1` … `text-severity-5` |

Width: `max-w-3xl` (statements), `max-w-6xl` (summaries), `max-w-none` (WIP /
wide grids). Do not write `dark:` variants. The `.rpt-*` component classes
are retired (DEV-1343) — they are not a design vocabulary.

### Package-ready = `pdf` **and** `excel`

A reporting-period close renders every member of the book as PDF **and**
Excel. The Report Settings package editor only offers `is:report` Scripts
whose `metadata.formats` list both (`xlsx` counts as `excel`); anything else is
shown under **Not available for packages** with its formats. A member that
lacks one fails the capture: `<name> does not declare the "excel" format`.
`json`, `html` and `table` do not count. A tenant's own report hung under an
App (`[is:extension, is:report]`) is a candidate on the same terms.

So a package report declares, at minimum:

```yaml
metadata:
  tags: [is:report]              # or [is:extension, is:report] under an App
  formats: [json, html, pdf, excel]
render:
  html: templates/report.html
  pdf:  templates/report.html
  excel: …                       # one of the three Excel routes below
```

Worked example: `~/.abby/examples/extension-report` (sheet workbook) and
`~/.abby/examples/balance-sheet` (`foundation-app-excel`, multi-month).

### PDF — the same page, printed

`render.pdf: templates/report.html` prints the page in headless Chromium
(Gotenberg on deployed environments). JavaScript runs first, and print waits
until `#app` has children — so render synchronously from `window.__DATA__`.

- Paper: A4 portrait, 0.4in margins, backgrounds printed. The page's own
  `@page { size: … }` wins (`preferCSSPageSize`). The automatic A4 → A4
  landscape → A3 landscape fit (`FitPaper`) exists only on the local-Chromium
  engine; deployed environments ignore it. A wide report (WIP, a grid with
  many month columns) should declare `@page { size: A4 landscape; }` itself,
  or it prints on portrait and Chromium clips or shrinks the columns.
- Page breaks are plain CSS (`break-before`, `break-inside: avoid`); there is
  no custom pagination. Single-report PDFs get no header/footer — only the
  merged package PDF is stamped with footers.
- `renderer: pdf` has no landscape option; landscape is `@page`.

### Excel — three routes, pick one

The Excel file is **never** a conversion of the report page. The Excel lane
runs no JavaScript, and a report page's DOM is built by JavaScript — there is
nothing in the static template to convert.

| route | `render.excel` | produces | use when |
| --- | --- | --- | --- |
| **grid** | a template path, or `null` | one flat sheet: header row + `main()`'s rows | a list report whose `table` block already *is* the export |
| **sheet** | `{ entry: excel.mjs, renderer: sheet }` | a styled workbook: sheets, titles, subtotals, merges, number formats, frozen panes | the workbook should look like the report |
| **foundation-app-excel** | `{ entry: export.mjs }` (the default for an entry) | a Foundation statement / tabular workbook | the report already uses the Foundation statement shape (balance sheet, income statement) |

#### grid — `excel: templates/report.html`

The template is **ignored**. `grid` reads `main()`'s JSON:

1. a `{ columns, rows }` pair at the top level, else under `table`;
2. otherwise the first row array it finds (`rows` / `data` / `items` /
   `results`, then `table`, then a top-level array, then the first non-empty
   array field), with columns = the union of row keys and numeric columns as
   money.

Declared columns format by **`num: true`** or `format: currency|number|money`
(money, `#,##0;[Red](#,##0);"-"`) and **`pct: true`** or `format: percent`.
The Table view's `type: currency|percent` is **not** read here — add
`num`/`pct` (or `format`) to the same column when the grid export should be
formatted. Declared columns with no rows export headers only. No columns at
all → `415 unsupported format`.

#### sheet — an entry that returns workbook HTML

```yaml
render:
  excel: { entry: excel.mjs, renderer: sheet }
```

```js
// excel.mjs — main(data, ctx): data = main()'s JSON, ctx.params = run params
export async function main(data) {
  const rows = data.rows.map((r) =>
    `<tr><td>${esc(r.job)}</td><td x-type="money" x-value="${r.cost}">${r.cost}</td></tr>`).join("");
  return `<div x-type="workbook">
    <section x-type="sheet" x-name="Job Cost" x-freeze="A3">
      <div x-type="title">Job Cost — as of ${esc(data.asOf)}</div>
      <table>
        <colgroup><col x-width="14" /><col x-width="16" /></colgroup>
        <thead><tr><th>Job</th><th>Cost</th></tr></thead>
        <tbody>${rows}</tbody>
      </table>
    </section>
  </div>`;
}
```

The string is parsed as static HTML (no JS, `<script>`/`<style>` skipped).
**HTML-escape every data value** you interpolate (`&`, `<`, `>`, `"`). The
whole workbook is all-or-nothing: every problem is collected and any one of
them means no file, with an error naming the element.

`abbycli check` does not run this entry, so it cannot see what it returns.
`abbycli test` does: for a report that declares `excel` it exports the run's
output through the same lane the viewer's Excel button calls and fails
(`render_excel_export`) with that export's error — e.g. `no element with
x-type="workbook" — this page is not a convertible workbook`. Run `test`
after any change to an Excel entry.

**Structure** (`x-type` on block elements):

| `x-type` | rule |
| --- | --- |
| `workbook` | exactly one; required. Everything outside it is ignored. Missing → `no element with x-type="workbook" — this page is not a convertible workbook` |
| `sheet` | at least one, not nested. **`x-name` required**: ≤ 31 chars, none of `[ ] : * ? / \`, no leading/trailing `'`, unique ignoring case. Must contain a `<table>` |
| `title` | a sheet child: one bold row (size 13) merged across the sheet's used width |
| `row` | a sheet child whose tables sit side by side, one blank column apart |

Inside a sheet only `title`, `<table>`, `<img>` and `row` blocks are
collected; other elements and loose text (a `<p>`, a KPI card) are silently
dropped. Stacked blocks get one blank row between them.

**Cells** (`x-type` on `th`/`td`; default `text`):

| `x-type` | value rules | default number format |
| --- | --- | --- |
| `text` | written as text; formula-injection guarded | — |
| `number` / `money` | `(1,234)` is negative; `$` `,` `%` spaces stripped; `""` `-` `–` `—` `n/a` write an empty cell; anything else is an error | `#,##0.00;[Red](#,##0.00);"-"` |
| `percent` | a ratio (`0.125` → 12.5%); divided by 100 only when the value contains `%` | `0.0%;[Red](0.0%)` |
| `date` | RFC3339, `2006-01-02`, `2006/01/02`, `01/02/2006`, `Jan 2, 2006`, `January 2, 2006`, `2006-01` … | `yyyy-mm-dd` |
| `formula` | must start with `=`; written as a live formula | — |
| `blank` | writes nothing, keeps style, can take part in merges | — |

Any other value is an error. **Attributes:**

| attribute | on | meaning |
| --- | --- | --- |
| `x-value` | cell | the real value; the cell's text is used only when absent — put the unformatted number here |
| `x-format` | cell | any Excel number format; overrides the type default |
| `x-width` | `<col>` (with `span`) in `<colgroup>`, or a cell | column width in character units, > 0. Widths are sheet-wide; the widest request wins |
| `x-freeze` | sheet | a cell ref like `A3`: freezes the rows above and columns left of it |
| `x-name` | sheet | the tab name (rules above) |
| `x-bg` / `x-color` | cell / row | `#RGB` or `#RRGGBB` fill / ink (overrides classes; invalid is ignored) |
| `x-font` | cell / row | a font name |

This `x-type` is unrelated to the `x-type` annotation on `spec.params`, and
`data-excel-*` is not the grammar (it never shipped).

**Tables:** `thead`/`tbody`/`tfoot` are flattened; a `<th>` or any cell in
`<thead>` is a bold, centred header. `colspan`/`rowspan` become merged cells
(positive integers only). `<caption>` becomes a bold label row above the
table. Nested tables are not walked; an empty table is an error.

**Styling** — Tailwind-style classes cascade sheet → table → row → cell;
unknown classes are ignored:

- weight / style: `font-bold` `font-semibold` (on), `font-normal` (off),
  `italic`, `underline`
- alignment: `text-left|center|right`, `align-top|middle|bottom`
- size: `text-xs` 9 · `text-sm` 10 · `text-base` 11 · `text-lg` 13 ·
  `text-xl` 16 · `text-2xl` 20; family: `font-sans` / `font-serif` / `font-mono`
- borders: `border-t` / `border-b` thin, `-2` medium, `-4` or `-double`
  double (`border-t border-b-double` is the grand-total rule); `border-l`,
  `border-r`, `border`
- indent: `pl-N` → Excel indent N/2 (max 15)
- fills: `bg-brand`, `bg-brand-section`, `bg-brand-zebra`, `bg-brand-total`,
  `text-brand`; plus `text-*`/`bg-*` for white, black, slate, gray, red,
  green, blue, amber at 50–900
- wrap text is always off

**Images:** `<img>` with a base64 `data:` URI (PNG, JPEG, GIF only; no SVG,
no URLs); `width`/`height` in px. One image per cell.

`render.excel.options` for `sheet` accepts only `moneyFormat`,
`numberFormat`, `percentFormat`, `dateFormat` (override the defaults above).

#### foundation-app-excel — the statement / tabular shape

`excel: { entry: export.mjs }` (or with `renderer: foundation-app-excel`).
The entry returns `viewType: "statement"` (default) or `"tabular"`, plus
optional `landscape`, `alwaysShowColumnHeader`, `labelWidthPct`.

- **statement:** `dashboard.totals.{subtitle, period_end, period_start}`,
  `data.rendered_columns: [{ key, label, group? }]` (a `group` draws a
  two-row header), `data.rendered: [{ kind, label, amounts: { <colKey>: number } }]`.
  `kind`: `section` (upper-case band), `group` (italic label), `item`
  (indented, zebra), `detailItem` (deeper, outline level 1), `subtotal` /
  `grand` / `ending` (flush left), `subGroupSubtotal` (bold), `summary`,
  `check`, `pct` (percent format), `meta` (skipped), `blank` (dropped).
- **tabular:** `sections: [{ heading, columns: [{ key, label, type:
  string|currency|number|percent|date, align?, group?, width? }], rows: [{
  cells: [{ display, value, hasValue, negative? }], indent?, style?:
  group|sub|subtotal|total|grand|spacer }], totals? }]` plus
  `dashboard.totals`.

Copy `~/.abby/examples/balance-sheet/export.mjs` for a working statement
entry, including `packageMultiMonth` columns (the entry receives
`report.packageMonths: [{ month, params, content }]` — prior issued months).

#### Verify the file, not the check

`abbycli check` validates shape only — it does not render. A `sheet` entry
whose HTML the server cannot convert, or a `grid` export with no rows, passes
check and fails when someone clicks Excel or the month closes. After
publishing / installing, download it:
`abbycli resources load <id> --format excel --out report.xlsx` (and
`--format pdf`) and open the file.

### Table view — `metadata.formats: [..., table]`

Listing `table` in `metadata.formats` opens a second, host-drawn view next to
the HTML report: a sortable, groupable grid with column show/hide and
drag-to-reorder, plus subtotals. The reader switches between the two views;
neither is the other's fallback. `main()` returns a `table` block alongside
whatever else it returns — this is not a separate call, and not an `output` key:

```yaml
# one main() return value, JSON mode
{
  asOf: "2026-08-31",
  table: {
    columns: [ { key, label, num?, type?, defaultHidden?, doc? } ],
    rows: [ { /* one object per row, keyed by column key */ } ],
    drillKeys: ["job"]   # optional
  }
}
```

`columns[].type` (`currency` | `number` | `percent` | `date` | `string`) sets
formatting and whether the grid sums the column into a subtotal; `num: true`
is the older, currency-only spelling of the same additive behaviour.
`defaultHidden` keeps a column out of the initial arrangement without
removing it from the picker. `doc: true` marks a source-document column — the
grid draws a "view invoice" control instead of the raw value.

`drillKeys` (optional) names entries of `columns[].key`. Clicking a row — or a
grouped subtotal, using the group's own value at that level instead — resolves
those keys and, if at least one has a value, re-runs the same resource with
`drill_<key>=<value>` appended to the current params (the same `drill_*`
convention a sandboxed template uses when it posts `flash:drill` by hand) and
renders the answer in the drill popup. A `drillKeys` entry that does not name a
`columns[].key` is dropped rather than sent as a param nothing on the row can
supply. A click that resolves nothing — no `drillKeys` declared, or none of
them have a value on that row — opens a no-network detail panel listing every
column instead; there is always something to show, whether or not a drill
answers it.

#### Answering a drill — the `drill` object

`drillKeys` only decides what triggers a drill. What the popup actually shows
is whatever `main()` returns as a top-level `drill` object when it sees the
`drill_<key>` param — same call, same JSON response, a sibling of `table`:

```yaml
# one main() return value, JSON mode, when a drill_<key> param is present
{
  drill: {
    title: "Labor",                  # popup header; falls back to "GL detail"
    division: "Construction",        # optional; shown as "GL detail · Construction"
    viewKey: "labor::5000,5050",     # optional; a stable key so the popup's own column
                                      # arrangement persists per drill context — falls back
                                      # to `${title}::${accounts.join(',')}`
    accounts: ["5000", "5050"],      # optional; account codes behind this drill. More than
                                      # one turns on the account tabs ("All accounts" plus one
                                      # tab per code, each re-footing the total to its own rows)
    accountLabels: {                 # optional; account_no -> display name, so a tab reads
      "5000": "LABOR",                # "5000 LABOR" instead of the bare code
      "5050": "PAYROLL TAXES/BURDEN"
    },
    total: 12834074,                 # optional; the "All accounts" tab's amount — falls back
                                      # to summing rows by the first `num: true` column
    columns: [ { key, label, num?, defaultHidden?, doc? } ],  # no `type` currency/percent/date
                                      # enum here, unlike table.columns — num is the only
                                      # formatting hint a drill column takes
    rows: [ { account: "5000", /* … */ } ]  # a row needs an `account` key (matching one entry
                                      # in `accounts`) for the tabs to filter it, even if the
                                      # row also carries a friendlier `accountName`
  }
}
```

A drill that skips `accounts` and `accountLabels` still gets the full Search /
Columns / Group / Excel / Templates toolbar on its rows — those two fields
exist only to turn on the account-tab row above it, for a drill whose rows
span more than one account (a GL-detail drill off an income-statement line,
for instance). `title`, `division`, `viewKey`, `accounts`, `accountLabels` and
`total` are all optional with a stated fallback; `columns` and `rows` are the
only two a drill must supply.

See `~/.abby/examples/balance-sheet/main.mjs` (synced locally after
`abbycli login`, not checked into this repo — DEV-1434) for a working
`drillObject()` that builds this shape off real GL rows.

Do not draw a table, sort control, or column picker in the HTML template for
`table` or `drill` — that is what the host draws from these blocks. The
template still owns the `html` format's own rendering; both are sibling views
of the same `main()` call, not a replacement for it.

### A way back from every drill and detail view

A page that opens a detail view — a record from a list, a drill into a
subtotal, a second level below that — gives the reader a visible way back to
where they came from. Abby cannot draw one for it: what a page shows inside its
frame is not in Abby's address, so the tab strip's Back steps over it and the
page's sidebar row starts the page over rather than going back one level.

- **Row detail of tabular data: let the host draw it.** Declare `drillKeys` or
  post `flash:drill` (above); the drill popup has its own Back to report.
- **A view the page draws itself: a Back button, first in its header.** Keep
  which view is open in state. Label the button with where it goes
  (`← Releases`, not a bare `Back`) and return to that view as the reader left
  it: keep its filters, sort and selection in the parent's state so closing the
  detail does not reset them. A detail opened from a detail goes back one level,
  not to the start.
- **Never `history.back()`, `location.reload()` or an `<a href>` for it.** The
  frame's history is not the reader's: with no entry of its own to go back to,
  `history.back()` moves Abby itself. A link resolves against the frame's
  authenticated address and lands on an error page.

A Preact page (`app/page.tsx`, or `Page` in `main.tsx`):

```tsx
import { useState } from "preact/hooks"

export function Page({ data }: { data: { releases: { id: string; name: string }[] } }) {
  const [openId, setOpenId] = useState<string | null>(null)
  const open = data.releases.find((r) => r.id === openId)
  if (open) {
    return (
      <main class="p-6">
        <button type="button" class="mb-4 text-sm text-primary hover:underline" onClick={() => setOpenId(null)}>
          ← Releases
        </button>
        <h1 class="text-xl font-semibold">{open.name}</h1>
      </main>
    )
  }
  return (
    <main class="p-6">
      {data.releases.map((r) => (
        <button type="button" class="block py-1 text-left hover:underline" onClick={() => setOpenId(r.id)}>
          {r.name}
        </button>
      ))}
    </main>
  )
}
```

The same in a template page, through the one Preact import a template may use:

```html
<div id="app"></div>
<script type="module">
  import { html, render, useState } from "https://esm.sh/htm@3/preact"

  function App({ releases }) {
    const [openId, setOpenId] = useState(null)
    const open = releases.find((r) => r.id === openId)
    if (open) {
      return html`
        <button type="button" class="mb-4 text-sm text-primary hover:underline" onClick=${() => setOpenId(null)}>
          ← Releases
        </button>
        <h1 class="text-xl font-semibold">${open.name}</h1>`
    }
    return releases.map((r) => html`
      <button type="button" class="block py-1 text-left hover:underline" onClick=${() => setOpenId(r.id)}>
        ${r.name}
      </button>`)
  }

  render(html`<${App} releases=${(window.__DATA__ || {}).releases || []} />`, document.getElementById("app"))
</script>
```

### Editable amounts — grouped on screen, a number in the save

A report that takes amounts from the reader (a PM adjustment, pending change
orders, a budget override) shows them the way it shows every other figure:
`1,000,000`, not `1000000`. The separators appear while the reader types, and
the value the page saves is still a plain number.

- Use `<input type="text" inputmode="decimal">`. Never `type="number"` for an
  amount: the browser cannot show a separator in it, and a pasted `1,000`
  reads as empty. In a table, put the input inside the cell rather than making
  the cell `contenteditable`, which has no caret position to keep.
- Render the stored value with `fmtAmt`, regroup on every keystroke, and on
  `change` (Enter or leaving the field) save the number `parseAmt` returns —
  never the field's text.
- Format in the template, not in `main.mjs`: the server sandbox's
  `toLocaleString` drops the separators. `main()` and the store keep numbers.
- The grouping is `en-US`: `,` thousands, `.` decimal.

```html
<input class="amt" type="text" inputmode="decimal" autocomplete="off" data-key="pending_cos">
<script>
  // Display: grouped, up to two decimals, negatives in parentheses.
  // Save: a number, or null when empty.
  const fmtAmt = (n) => {
    if (n == null || !Number.isFinite(n)) return "";
    const s = Math.abs(n).toLocaleString("en-US", { maximumFractionDigits: 2 });
    return n < 0 ? "(" + s + ")" : s;
  };
  function parseAmt(s) {
    const t = String(s ?? "").replace(/[\s,$]/g, "");
    if (t === "" || t === "-" || t === "()") return null;
    const neg = t.startsWith("-") || /^\(.*\)$/.test(t);
    const v = Number(t.replace(/[()-]/g, ""));
    return Number.isFinite(v) ? (neg ? -v : v) : NaN;
  }
  // Regroup the whole-number part and put the caret back beside the same digit.
  function groupWhileTyping(el) {
    const counted = (s) => s.replace(/[^0-9.(-]/g, "").length; // "(" becomes "-"
    const before = counted(el.value.slice(0, el.selectionStart ?? el.value.length));
    const neg = /^\s*[-(]/.test(el.value);
    const digits = el.value.replace(/[^0-9.]/g, "");
    const dot = digits.indexOf(".");
    const whole = dot < 0 ? digits : digits.slice(0, dot);
    const frac = dot < 0 ? "" : "." + digits.slice(dot + 1).replace(/\./g, "");
    const out = (neg ? "-" : "") + whole.replace(/\B(?=(\d{3})+(?!\d))/g, ",") + frac;
    el.value = out;
    let pos = 0;
    for (let seen = 0; pos < out.length && seen < before; pos++) if (/[0-9.-]/.test(out[pos])) seen++;
    el.setSelectionRange(pos, pos);
  }
  // Step over a separator, so Backspace / Delete removes the digit beside it.
  document.addEventListener("keydown", (e) => {
    const el = e.target;
    if (!el.matches?.("input.amt") || el.selectionStart !== el.selectionEnd) return;
    const i = el.selectionStart;
    if (e.key === "Backspace" && el.value[i - 1] === ",") el.setSelectionRange(i - 1, i - 1);
    if (e.key === "Delete" && el.value[i] === ",") el.setSelectionRange(i + 1, i + 1);
  });
  document.addEventListener("input", (e) => {
    if (e.target.matches?.("input.amt")) groupWhileTyping(e.target);
  });
  document.addEventListener("change", (e) => {
    if (!e.target.matches?.("input.amt")) return;
    const value = parseAmt(e.target.value);
    if (Number.isNaN(value)) return; // leave the text and say it is not an amount
    e.target.value = fmtAmt(value);
    save(e.target.dataset.key, value); // the number, never e.target.value
  });
</script>
```

`save` is the page's own write — for a saved adjustment, a call to the bundle's
`Database/jsonb` store (the `reports` skill).

### Report copy — tables, not commentary

Financial reports are tables, KPIs, and charts. Do **not** add explanatory footnotes,
methodology notes, or "how to read this table" paragraphs under (or above) tables
**unless the user explicitly asks**.

Omit by default:

- How a figure is computed ("Budgeted gross profit is the division's pro-rated
  budget revenue at its budgeted gross profit rate…")
- How to interpret variance signs ("Variance is shown favorable /
  (unfavorable)…")
- Accounting-basis asides ("Divisional actuals are stated on the
  work-in-progress basis…")
- Any other caption, legend, or yellow-box note that restates the table

Keep: report title, period subtitle, section headings, column headers, and the
numbers. Put a definition in a column header or a one-line subtitle only when
it is required to identify the figure. Do not add unused `notes` / `commentary`
fields to `main()` JSON just to narrate the table.
