# Issuing a month-end capture

This file is how a report **writes** a frozen month. Finding and opening
captures that already exist is the `resources` skill (`file:rpt`, lineage
`--origin-id`). Bundle syntax for `{ render: "export" }` lives in
`syntax/script.md`.

A snapshot is one rendered statement, frozen and filed. It is not
`resource_cache` (a 24-hour TTL on a live run).

**Do not close the books unless the user asked to.** Capture files a draft.
Issue marks one capture as the official copy. Close (`readonly` on the month)
refuses further captures. Those are three different acts.

## One writer

A capture script produces **no bytes**. It returns a directive; the platform
renders each member afterwards, under that member's own `spec.timeout`. Eleven
statements against a live ERP cannot fit inside one sandbox run (10s default,
120s ceiling, wall-clock including host I/O).

```js
const period = "2026-07";
return {
  render: "export",
  options: {
    views: [
      { name: "Cover", order: 0, template: "templates/cover.html", data: { period } },
      {
        name: "Balance Sheet",
        order: 1,
        report: "script:javascript:balance-sheet",
        params: { as_of_date: "2026-07-31" },
      },
    ],
    format: ["json", "html", "pdf", "excel"],
    target: `${ctx.snapshots.path}/2026/July/baseline`,
    export: {
      period,
      name: "financial-reports",
      title: "Financial Reports",
      scenario: "baseline",
      scenarioName: "Baseline",
    },
  },
};
```

`target` starts with the tree path read from a declared Folder dependency with
`permission: write` (`{ ref: folder:native:snapshots, as: snapshots, permission: write }`),
followed by exactly three slugs: year/month/scenario. A bare alias such as
`"snapshots"` is refused. `options.export.period` is required as `YYYY-MM`;
the period, target month and scenario must describe the same capture. Build
these from the requested period, using an English month-name table.

Each view has **exactly one** source:

| source | when |
| --- | --- |
| `report` + `params` | render-at-filing — the default. The ref needs `permission: exec`. |
| `report` + `params` + `page` | one of that report's pages (`"print"` for `/print`), rendered as it is served. |
| `template` + `data` | this bundle's own template (the cover). |

A `report` view may add `page` to file one of the report's pages instead of its
root: `{ name: "WIP (print)", report: "script:javascript:wip", params, page: "print" }`
files `/print`. It is rendered the way `/print?format=…` is served. `report.json` is
the page's loader data, the workbook is the page's table, and the html is made
self-contained (its scripts, stylesheets and images are moved inside). Use it when the
report's screen is drawn in the browser (a `page.tsx`) and a template page next to it
is what prints.
- A page drawn in the browser cannot be filed and fails the capture.
- A page with no table has no workbook; narrow the view with `produce`.
- A filed page keeps the report's lineage but takes no `is:<report>` tag, so it never
  stands in for the statement in a later month's comparison.
- `page` with `template` is refused.

`content` and `renders` are retired inputs and explicitly refused. Do not
prerender members with `ctx.<dep>.render()` or its `.output()` alias: the
platform renders each referenced member after the script returns.

The capture script is **not** `is:report`. It decides and returns; it does
not open in the report viewer. Scaffold it as a sibling Script on the App
(`--kind=script` / `is:extension`, or a child under `--kind=app`).

## Where it lands

```
folder:native:snapshots                  archive — no classification tag
└── 2026                                 year — no tag
    └── July                             month  [is:period]   readonly once closed
        ├── wip-july                     capture [is:package, is:issued]
        │   ├── 00-cover-2607.rpt        file:rpt
        │   ├── 01-balance-sheet-2607.rpt
        │   ├── financial-reports_202607.pdf
        │   └── financial-reports_202607.xlsx
        └── midmonth-wip                 capture [is:package]  — a draft
```

The scenario folder **is** the package. There is no manifest node beside it.

| Segment | Tag |
| --- | --- |
| archive / year | none |
| month (English name, from a table — QuickJS has no `Intl`) | `is:period` |
| capture (WIP-basis slug) | `is:package`, plus `is:issued` once issued |

Month folders do **not** carry `period:`. The year segment plus the English
month reconstruct `YYYY-MM`. Filed **rows** do carry `period:YYYY-MM`.

Each statement is **`file:rpt`** — one ZIP holding `report.json` / `.html` /
`.pdf` / `.xlsx` (and `report.drill.json`, which is not a format). Tags:
`is:<report>` and `period:YYYY-MM`. No `is:snapshot`. No `is:report` copied
from the source (that tag means runnable). The book is two plain sibling
files, `.pdf` and `.xlsx`, with `period:YYYY-MM` only.

Older rows may still be `file:snapshot`. Prefer `file:rpt` when writing;
accept the legacy type when reading. The `resources` skill has the find
lines.

## Issue is not close

| | Issue | Close |
| --- | --- | --- |
| Says | this capture is the copy of record | this month is finished |
| Writes | `is:issued` on the **capture** folder | `readonly` on the **month** folder |
| From a script | `ctx.resources.update({ id }, { tags: { add: ["is:issued"] } })` | `ctx.resources.update({ id }, { readonly: true })` |
| Undo | `{ tags: { remove: ["is:issued"] } }` | `{ readonly: false }` |

A month may hold an issued capture and stay open for a re-capture. A closed
month refuses a capture whether or not anything in it was issued.

**Issuing is a second call, never a side effect of capturing.** When
`main()` returns, nothing has been filed yet — the platform renders
afterwards — so issuing in the same return would mark an empty folder
official.

Default when the user says "snapshot this month" / "file July":

1. Return the export directive.
2. Stop.
3. **Do not** add `is:issued`. **Do not** set `readonly`.

Issue only when they asked to make this the official copy. Close only when
they asked to close the month.

A draft capture is overwritten in place. An issued capture is never
overwritten — a correction files as `-r<N>` beside it. A closed month
refuses both (`409`).

Issuing / unissuing a capture goes through the period lock. Casual tag
edits on `is:package` / `is:issued` are refused; `tags: { add/remove:
["is:issued"] }` on that folder is the exception.

## Finding what you just filed

```
abbycli resources find --selector folder:native:tag=is:period
abbycli resources find --selector folder:native:tag=is:package
abbycli resources find --selector 'folder:native:tag=is:package&tag=is:issued'
abbycli resources find --selector file:rpt
```

Read those files with `abbycli resources load`. Do not re-run the live
report to "confirm" a capture you just issued — the capture is the record.
