## params

`spec.params` is a **JSON Schema** describing the app's filter-bar. The frontend
renders one control per top-level property; on run the collected values become
the `params` object passed to `main(params, ctx)`. The schema is both the render
spec and the validation spec.

```yaml
spec:
  entry: main.mjs
  params:
    type: object
    required: [period]
    properties:
      period: { type: string, title: Period, format: date, default: "$month_start" }
      limit:  { type: integer, title: Rows, default: 100, minimum: 1, maximum: 1000 }
```

**The vocabulary is closed in both halves.** The keyword and annotation lists
are in `contract.md`; anything outside them —  a stock JSON Schema
keyword the Contract does not register, or an invented `x-*` key — fails
validation with `ABBY_PARAMS_KEYWORD_UNSUPPORTED`. `x-*` keys are **not**
ignored-if-unknown: `x-placeholder: "pick one"` is a hard `check` failure, not a
harmless annotation. The root must be `type: object`.

### Plain controls (stock JSON Schema)

| Schema | Control |
| --- | --- |
| `type: string` | text input |
| `type: string` + `format: date` | date picker |
| `type: integer` / `number` | number input (`minimum`/`maximum` bound it) |
| `type: boolean` | checkbox / toggle |
| `type: string` + `enum: [...]` | `<select>` over the values |
| `oneOf: [{ const, title }]` | `<select>` **with labels** (`const` = value, `title` = label) |
| `type: array` + `items` | one text box (a one-element list) |
| `type: array` + `x-type` | multi-select over the resource's options (see below) |

`enum`/`oneOf` on `type: integer`/`number` are ignored by the filter bar (it
draws a plain number input); for fixed numeric choices use `type: string` +
`oneOf` and convert in `main()`.

### Choosing a control

A free-text box makes the reader type a value that has to match exactly. Use one
only for a value that is genuinely open (a search string, a note).

- The values are a known, fixed set: `enum`, or `oneOf: [{ const, title }]`
  when the values need labels.
- The values come from data (jobs, cost codes, a prior capture): `x-type`.
  Several at once: the same with `type: array`.
- A date: `format: date`.

A bare `type: string` with none of these warns
`ABBY_PARAMS_STRING_NEEDS_ENUM_OR_FORMAT`.

### What `main()` receives

The filter bar sends every param on the query string, so **a value the caller
sent reaches `main()` as a string**: `type: integer` arrives as `"10"`, `type:
boolean` as `"false"` (truthy — never write `if (params.flag)`). The server
checks the string against the declared type but hands `main()` the original.
A param the caller omitted is filled from its `default` with the YAML type
(`10`, `false`), so the same param can arrive either way — convert each one
to accept both.

A multi-select (`type: array`) reaches `main()` as a list of the picked
values (`["labor","material"]`, elements as strings like any other sent
value), and is absent when nothing is picked. On the query string it is the key
repeated once per pick (`costClasses=labor&costClasses=material`), which is
also what `abbycli resources load --params '{"costClasses":["labor","material"]}'`
sends.

**Default tokens** (resolved before `main` runs): `$today`, `$year_start`,
`$ytd_start`, `$month_start`, `$current_year`, `$current_month`. `required`
fields without an applicable default must be supplied by the caller.

### Resource-backed controls — the `x-type` annotation

Stock `enum`/`oneOf` only cover **static** option sets. To source options from
data (a job list, cost codes, picking a prior capture), add `x-type`. It never
changes what `main` receives — only how the control is drawn.

| `x-type` kind | Control | Submitted value |
| --- | --- | --- |
| `constants:*` | combobox (typeahead + paging) | the chosen value scalar |
| `file:*` | file picker over the scope (e.g. `file:rpt:*` for captures) | the chosen file's ref |

```yaml
spec:
  entry: main.mjs
  params:
    type: object
    properties:
      job:
        type: string
        title: Job
        x-type: constants:javascript:jobs      # <select> sourced from the resource
      costClasses:
        type: array
        title: Cost Classes
        items: { type: string }
        x-type: constants:yaml:cost-class      # type: array = multi-select; params.costClasses is a list
      source:
        type: string
        title: Compare against
        x-type: file:rpt:*                     # file picker; value is the chosen file's ref
    x-order: [job, costClasses, source]        # filter-bar order (root, not per-property)
```

The annotations listed in `contract.md` are the **whole registered set**. Any other `x-*` key —
including **`x-component`** (the website reads it; the contract does not) —
fails validation with `ABBY_PARAMS_KEYWORD_UNSUPPORTED` and is refused at
publish. Do not author `x-component`.

What each registered annotation means:

- `x-type: <ref>` — source the control's options from that resource. On a
  `type: array` property the control is a multi-select. Do not also write
  `enum` or `oneOf`: x-type wins and they are ignored
  (`ABBY_PARAM_TWO_OPTION_SOURCES`, a warning).
- `x-multiple` — **removed**. `type: array` is the multi-select; `x-multiple`
  anywhere in a params schema fails check and publish with
  `ABBY_PARAM_X_MULTIPLE_REMOVED`. Delete it.
- `x-filter-by: {arg: field}` — cascading selects; forwards sibling params into
  the backing call and re-fetches on change.
- `x-hidden: true` — do not render a control. The schema `default` still
  applies, so `main()` receives the value; the reader cannot change it. A
  report whose params are *all* hidden has no filter bar.
- `x-order: [key, …]` — **on the params root**, beside `properties`, not on
  a property. Explicit filter-bar order. Keys the list omits are appended in
  schema order; hidden or absent names are ignored.
- `x-view: true` — marks a property as view state, such as sorting or column
  filters. The viewer remembers it for that report in the reader's browser.
  The API keeps it available to the renderer but excludes it from report
  execution inputs and the data cache key. Use a boolean; `false` leaves the
  property as an ordinary parameter. Preserve this annotation when cloning a
  report. A non-boolean value fails with `ABBY_RESOURCE_SCHEMA_INVALID`.

`x-type` value meaning by kind: `constants:*` submits the chosen pair's opaque
`value`; `file:*` submits the chosen file's **ref**
(e.g. a frozen-report ref). The older capture type remains readable for legacy data.
`folder:*` passes check but has no picker yet — the bar draws a text input.

`~/.abby/examples/app-params/` is a working report with one param of every
usable shape and a README listing what `main()` receives for each.

#### The dependency an `x-type` needs is derived

The control reads its options through a read dependency on the resource it
names. You do not write that dependency. For each top-level property of
`spec.params`, in name order, an `x-type` of kind `constants` / `file` /
`folder` that no `spec.dependencies` entry covers (the same ref, or a
`kind:type:*` of the same kind and type; a `tag=` scope never covers) gets

```
{ ref: <the x-type>, as: <the property name>, permission: read }
```

appended to `spec.dependencies`. Two properties with the same `x-type` derive
one entry, named after the first. `abbycli build` (and so `preview` and
`publish`) writes the entries into the packaged copy of the metadata document;
your `metadata.yaml` is not changed. The server derives the same entries for a
document that did not come through abbycli.

The same rule applies to `spec.methods.<name>.params`. A method with its own
`dependencies` list gets the entry appended to it. A method without one
inherits the parent's list; if that list does not cover the `x-type`, the
method gets its own list: the parent's entries, then the derived one.

`as` is always the property name, so the entry becomes `ctx.<property>`. It
fails check and publish with `ABBY_DEPENDENCY_ALIAS_DUPLICATE`, at the
property's `x-type`, when that name is already a handle in the list (another
dependency's `as`, or its ref's name segment when it has no `as`) or is one of
ctx's own names: `req`, `params`, `tenant`, `user`, `resources`, `this`, `fs`.
Write the dependency yourself, with an `as` of your choice, when:

- the derived name clashes, or
- `main()` should reach the resource as something other than
  `ctx.<property>`.

A declared entry that covers the `x-type` is used as written and nothing is
derived. A declared dependency whose handle is one of ctx's own names is
shadowed at run time and warns `ABBY_DEPENDENCY_AS_RESERVED`.

Only top-level properties derive. An `x-type` nested inside an object
property, or in a method's `output` schema, still needs a covering
`spec.dependencies` entry. Root `settings:` x-type never derives either (see
the metadata topic).

`abbycli check` also checks the `x-type` itself (`ABBY_PARAMS_XTYPE_INVALID`):
it must be a three-part ref (the Dependency ref rule in `contract.md`, a
`kind:type:*` scope included) of kind `constants` / `file` / `folder`. A broken
one fails check before publish rather than at page load.
