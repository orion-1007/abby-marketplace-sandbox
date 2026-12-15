## script

**New Scripts are written in TypeScript, the v2 form.** The entry is `main.ts` or
`main.tsx`. It declares the Script with `export const metadata`, so there is no
`metadata.yaml`, and its default export takes ctx first:

```ts
"use server"
import type { Ctx, Params } from "abby"

export const metadata = {
  kind: "Script",
  type: "javascript",
  name: "job-cost",
  title: "Job Cost",
  version: "1.0.0",
  formats: ["json", "html"],
  dependencies: [{ ref: "database:sqlserver:foundation", as: "db", permission: "read" }],
} as const

export default async function main(ctx: Ctx, params: Params) {
  const { rows } = await ctx.db({ query: "select 1 as n", params })
  return { rows }                                            // JSON
}
```

**An existing v1 Script stays v1**: a `main.mjs` that takes `(params, ctx)` beside
a `metadata.yaml`. Edit it as it is; do not convert it unless asked. The rest of
this chapter describes `ctx`, `params` and the return value in the v1 spelling,
and they mean the same in v2: only the argument order and where the declaration
lives differ. The TypeScript rules (declaration, `"use server"`, pages, npm
packages) are in the paragraphs after "Callable API".

`spec.entry` (e.g. `main.mjs`) exports `main(params, ctx)` and **always returns
JSON**. Named or default export both work. The entry is ESM; `import` of other
local `.mjs` files in the bundle is allowed and esbuild flattens everything into
one `main.mjs` at build time. There is **no npm/module loader in the sandbox** —
keep the runtime code self-contained.

To bundle npm dependencies, make the project a vite project: add a
`vite.config.mjs` (`.js`/`.ts` also work) or list `vite` in `package.json`.
`abbycli` detects either and compiles entries with vite instead of plain
esbuild. There is no `--vite` flag.

```js
export async function main(params, ctx) {
  const { db } = ctx;                                        // a declared dependency handle
  const sql = ctx.resources.assets({ path: "sql/q.sql" });   // own bundle; prefer this over ctx.fs
  const { rows } = await db({ query: sql, params });
  return { asOf: params.end_date, rows };                    // JSON
}
```

> `abbycli check` parses the entry but does **not** verify that it exports
> `main` — a file that merely compiles passes. Run `abbycli test` to execute it.

### The two arguments

- **`params`** — the resolved filter-bar values (see params). Values the caller
  omitted are filled from each property's `default`, and the `$`-tokens are
  resolved to concrete dates/values before `main` runs:
  `$today`, `$year_start`, `$ytd_start`, `$month_start`, `$current_year`,
  `$current_month`. So `params.period` is always concrete inside `main`.
- **`ctx`** — the capability object. There is no `ctx.caller` and no
  `ctx.resourceRepo`.

  - **`this` / `ctx.this`** — the owning App (a Resource), even when the
    entry is `metadata.home` (a Script). Same object as the JS `this`.
  - **`ctx.<as>`** — one callable handle per `spec.dependencies` entry,
    keyed by `as` (defaults to the resource name). Invoke
    `await ctx.<as>(input)`; the shape is in `contract.md` / `kinds.md`.
    `ctx.<as>.settings` exposes that resource's **non-secret** settings.
    On a Script or App handle, **`ctx.<as>.render(format, params)`** returns
    the rendered artifact (`html` / `pdf` / `excel`) and needs `permission:
    exec`. `.output()` is a compatibility alias. `render("json")` is refused;
    call the handle for `main()` JSON.
    Declared target methods can be called as `ctx.<as>.<method>(params)`;
    the dependency names the resource, not a method ref.
  - **`ctx.resources`** — tree + this bundle. Identity arguments take
    **exactly one** of `id`, `ref`, or `path` (a bare `path` resolves in the
    caller's workspace; a path plus anything else needs `scope`).
    Read-tier: `get`, `find`, `children`, `parents`, `resolve`, `load`,
    `assets`. Write-tier: `update`, `install`, `upload`. Delete-tier:
    `delete`, `uninstall`, `grant`.
    - `assets({ path })` reads this bundle. **Prefer it over `ctx.fs`.**
    - `load` returns the **body**, not the archive zip. `format: "raw"` is
      the stored blob. Loading an executable needs `exec` and a declared
      format — for a rendered report use `ctx.<dep>.render` instead.
    - `resolve` returns `{ id }` only.
    - **`find` returns `{ items, total, limit, offset }`, not an array.**
      `find(...)[0]` is `undefined` — index `items`.
    - `update` may set `title`, `description`, `readonly`, `listable`,
      `tags: { add, remove }`, `parentId` (a move), `icon`. It does **not**
      touch permissions — that is `grant`.
    - `grant(target, access)` makes one subject's access to one target exactly
      what the call says:
      `grant({ id }, { userId | groupId, verbs: ["read","exec"] })`, or
      `grant({ permission: "<aggregate>" }, { groupId, granted: true })` for a
      declared aggregate. **`verbs` is the complete set, not a delta** — an
      explicit `[]` revokes, an absent one is an error, and granting `write`
      stores `read` with it. The actor is the **signed-in user**, who must be
      able to govern and must already hold every verb being handed out, so a
      screen that grants is a screen only an admin can usefully save. A
      personal target and an unoffered verb are refused, and a read-only
      (rendering) run cannot call it at all.
  - **`ctx.resources.call(address, route, params, { as })`** — call ANOTHER
    installed app's declared method by its resource address (DEV-4328):
    `await ctx.resources.call("people:people-api", "GET /employees", { changed_since }, { as: "app" })`.
    `as` is required: `"app"` calls as this app (a scheduled sync with no one
    online — the provider sees `ctx.user` as `null`), `"user"` as the person
    this run is for, and then this app's grant and the person's own access
    must both allow it. The route must be one the provider declared in
    `spec.methods`; anything else is `method_not_declared`. Ask for the provider
    app in this App's `spec.auth.scopes` as `at:<app>:exec` (see the metadata
    chapter): installing this
    App lets it call every API that app declares when the installer manages
    that app's access, and the organization must have app-to-app calls turned
    on. Not for this app's own resources — declare those as
    dependencies. A non-GET call is refused in a read-only (rendering) run.
    An External App's declared API takes the same call
    (`ctx.resources.call("pm:pm-jobs", "POST /v1/jobs/42/notes", { text }, { as: "app" })`):
    params go in the query for GET/HEAD/DELETE and as the JSON body otherwise.
    Abby authenticates the call with this app's own OAuth client; no secret
    or token is ever visible to the script.
  - **`ctx.fs`** — compatibility wrapper over the same files as
    `ctx.resources.assets`. A dependency declared `as: fs` replaces it with
    that Folder handle. Folder reads/listing are supported; writes/deletes
    must use `ctx.resources.install` / `ctx.resources.delete`, authorized
    against the caller. A write-tier Folder dependency does not enable
    handle write/delete operations.
  - **`ctx.req`** — the incoming HTTP request, always present. Off HTTP it
    defaults to `{ method: "GET", path: "/", query: {}, headers: {}, body:
    null }`. Callable Scripts match on it via `spec.methods`.
  - **`ctx.user`** — the signed-in principal, or `null` when a run has none
    (cron, snapshot, export): `{ id, username, email, name, position,
    department, phone, timezone, locale, groups: [{ id, name }],
    permissions: string[] }`. `permissions` is fully resolved. Guard every
    read: `null` is not "signed in, holds nothing". **Reading `ctx.user`
    requires `spec.scope: user`** (see metadata).
  - **`ctx.tenant`** — `{ id, name, companyName, locale, timezone,
    fiscalYearStart }`. Always present in a tenant run. Not access-tracked.

### Rules & errors

Everything in this subsection is **runtime** behaviour — the server raises it
when the report runs. `abbycli check` is offline and shape-only, so none of it
is caught before `abbycli test`.

- A handle you did not declare in `spec.dependencies` is never bound onto `ctx`,
  so calling it throws a plain `TypeError: not a function` — no typed error, and
  nothing in the message names the missing declaration. `abbycli test` exits 3.
- `PermissionError: permission denied [ref: …]` is the *declared* case: the
  handle exists but the call is refused — most often the target's
  `policy.exports: app` (the default), which keeps it importable only inside its
  own bundle.
- A declared ref that does not resolve server-side is rejected before the
  sandbox starts, by the server's dependency preflight:
  `data source not configured: "<ref>" not found — connect it first`. That
  wording is the server's, and calls every kind of resource a "data source".
  `NotFoundError` is the sandbox's typed class for a ref that reaches it
  unresolved — a wildcard member, which the preflight skips — not what a plain
  missing ref shows you.
- Other typed errors: `ResourceError` (the source failed), `TimeoutError`
  (CPU/wall/memory cap hit — applies to the whole run). Default budget is
  **10s wall** and a **32 MB** heap; `spec.timeout` may raise wall time up
  to a **120s** hard ceiling. Pending I/O counts against the clock.
- A close script may return `{ render: "export", options }` instead of a
  dataset — the platform files the captures afterwards. How to issue a
  month is the `reports` skill, not this file.
- The return value must be JSON-serializable, and its shape is declared as
  `spec.output` (`spec.returns` is the deprecated alias). Non-JSON formats are
  derived from it via the root `render` block (legacy spelling `output` — see
  templates). `spec.methods` declares named entry points beyond `main`.
- Never string-concatenate untrusted values into SQL — pass them as the `params`
  object to `ctx.db({ query, params })` and reference them as named binds
  (`@name`).
- An empty `chunks` array from a corpus dependency is a normal outcome,
  deliberately indistinguishable from "no access" — handle it as expected,
  not as an error.

### Multi-page — the sibling convention

There is no route table (`spec.routes` is removed — declaring it is
`ABBY_APP_ROUTES_REMOVED`). `spec.entry` + the root `render` block are the
index page at `/`; any `<name>.html` in the bundle is served at `/<name>`, and its loader is
the sibling `<name>.mjs` (same basename) exporting the same
`main(params, ctx)`. A page with no sibling renders with
`window.__DATA__ = {}`. `ctx` is app-level: every page sees the same declared
dependencies.

### Callable API — `is:api`

`abbycli init <name> --tags is:api` scaffolds a callable Script with a
starter `spec.methods` table. `metadata.callable` is derived (entry, no
renderable format), not authored. Exercise a route with
`abbycli test --request`. Do not also stamp `is:report` on an API.

Each `spec.methods` entry declares one export, its own `params`/`output`,
and where it answers:

```yaml
spec:
  entry: main.mjs
  methods:
    listInvoices: { route: GET /invoices }
    getInvoice:   { route: GET /invoices/:id }
    voidInvoice:  { route: DELETE /invoices/:id }
```

`route` is `VERB /path` (verb optional, meaning ANY); `:name` binds a required
string into `params`; `*name` binds the remainder as the last segment only.
Omit `route` and the method answers at `ANY /<method-key-kebab-cased>`.
For example, the key `details` with `entry.method: getInvoice` still answers
at `/details`; changing the executing function does not rename the address. `entry: <file>` or
`entry: { method, file }` names the export and its module — `name:` and `file:`
are retired and now fail validation. A file whose first statement is
`"use server"` does not have to write `entry`: every exported function except `main`
becomes a method; exported values remain private to the module graph, and a method key you already wrote keeps its route,
params, and dependency list. The build fills only a missing `entry.method`
or `entry.file`. `"use client"` marks a browser module. Its named import of
a server function becomes a `fetch` against that method's route, relative to
`<base data-abby-method-base>` when the API supplies it, falling back to
`<base href>` on older servers. The method base names the executing Script even
when the page is opened through an App container; asset resolution keeps its own
base. The server function's body stays out of the browser bundle. A client file is a classic script, so `<script src="client/app.mjs">`
can load it. Abby compilation supports declarations in `.mjs`, `.js`, `.ts`, `.tsx` and
`.jsx` files. TypeScript and JSX compile to `.mjs` next to where they were
written (`main.ts` becomes `main.mjs`, and `spec.entry: main.ts` is rewritten in
the bundle); the sources and `tsconfig.json` do not ship. `preview` sends them
separately, as a zip of the project as written that abby-api keeps beside the staged
version and never serves; it follows the version through `publish`, and
`abbycli download` and `abbycli init --from` return it, instead of the compiled
bundle, to a caller who may change the app. `resources install` keeps no source. A function defined in
a `.ts`/`.tsx` file is written `(ctx, params)`; one defined in `.mjs`/`.js` stays
`(params, ctx)`, wherever it is re-exported from. In a TypeScript entry the
export form decides: `export default function main(ctx, params)`, while a named
`export function main(params, ctx)` keeps the JavaScript order, so renaming
`main.mjs` to `main.ts` changes nothing. In a `.mjs`/`.js` entry the default
export is called `(ctx, params)` only when the entry itself starts with
`"use server"`. Without that explicit opt-in it keeps `(params, ctx)`, regardless
of parameter names, declaration carrier, or directives in other modules. Named
`main`, other JavaScript methods and JavaScript formatting scripts keep
`(params, ctx)`. The compiled module records the entry order, and `check --against`
reports changes to it. If named `main` and a default export coexist during
migration, named `main` remains the entry in either language. A TypeScript function with
more than one argument after ctx, `adjust(ctx, jobId: string, amount: number)`,
takes them by position: the request body is still one object,
`{ "jobId": …, "amount": … }`, each argument filled by its parameter's name, and
a client calls it as `adjust("J1", 1000)`. One argument after ctx always
receives the full params object: write `getInvoice(ctx, params: { id: string })`
and call `getInvoice({ id: "I-1" })`. Primitive annotations, aliases, comments and
local parameter names never change that protocol. Every positional parameter needs a plain
name (`ABBY_POSITIONAL_PARAM_INVALID` for a destructured or rest parameter). The
entry always takes the params object. In the entry file,
`export default function` is the entry. Import types with
`import type { Ctx } from "abby"`: `"abby"` carries types only, and a value
import is `ABBY_TYPE_ONLY_MODULE`. Client code calls a server function with
`import { fn } from "#server/main"`. JSX is client code (`ABBY_JSX_ON_SERVER`
where server code writes or imports it) and needs no import for `h` or
`Fragment`. The extension only allows JSX: a server `.tsx` without any is plain
TypeScript. A formatting script
may be `.ts`: like any function defined in TypeScript it takes ctx first,
`main(ctx, output)`, and compiles to `.mjs`; a `.tsx`/`.jsx` one is
`ABBY_FORMAT_SCRIPT_LANG`. A `.sql` or `.txt` file imports as
its text (`import wipSql from "./sql/wip.sql"`), so a mistyped path fails the
build; the file still ships, so `ctx.resources.assets` keeps working. In client
code an image (`.svg`, `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`) imports as its
self-contained data URL, `import logo from "./img/logo.svg"`, so it also works
when the rendered HTML is filed away from the live bundle. The original image
also ships at its own path. Server code
cannot import an image (`ABBY_ASSET_ON_SERVER`).

Code may import npm packages by name, `import { startOfMonth } from "date-fns"`.
The package must be listed in the project root's `package.json` and installed
with npm, with one `package-lock.json` (`ABBY_NPM_UNDECLARED`,
`ABBY_NPM_LOCKFILE`; pnpm and yarn lockfiles are not supported yet). The build
reads the files it needs from `node_modules` once, checks each package's version
against the lockfile (`ABBY_NPM_LOCK_MISMATCH`), and bundles them in: nothing
from `node_modules` ships. Server code is bundled without Node, so a package that
needs Node's built-in modules is `ABBY_NPM_NODE_BUILTIN`; client code takes each
package's browser build. A package that loads compiled native code (`.node`) is
`ABBY_NPM_NATIVE`, and one whose files do not resolve is `ABBY_NPM_UNRESOLVED`.
`preact` and `htm` stay the runtime every page already
has. `--verify-packages` on `build` or `check` also compares the files with the
published tarballs (a download per package), which catches a package edited in
place.

A Script may declare itself in its entry file (`main.ts`, `main.tsx` or
`main.mjs`) instead of `metadata.yaml`: `export const metadata = { … }`, with
the keys written flat (`kind`, `name`, `title`, `version`, `tags`, `formats`,
`dependencies`, `params`, `render`, `policy`, …) or nested under `metadata:` and
`spec:`. A key that is legal in two sections (`scope`, `exports`, `permissions`,
`output`) must be nested (`ABBY_METADATA_KEY_AMBIGUOUS`), and a flat `version`
is the resource's version. `spec.entry` defaults to the file the declaration is
in. The value is read, never run, so it must be a literal: no identifiers,
spreads, calls, computed keys or template strings with expressions
(`ABBY_METADATA_NOT_LITERAL`); arithmetic on literals such as `"a" + "b"` is
folded first and accepted. A resource has one declaration:
a `metadata.yaml` beside it is `ABBY_METADATA_DUPLICATED`, and one in another
file is `ABBY_METADATA_MISPLACED`. The build folds it into the same
`metadata.yaml` the server already reads. A Script written the v2 way that
still declares itself in YAML draws the warning `ABBY_METADATA_YAML_DEPRECATED`:
a TypeScript entry, or a `main.mjs` with `"use server"`, `"use client"` or
`app/` pages (a v1 `main.mjs` does not);
`abbycli migrate` moves it (`--dry-run` to look first, `--to-yaml` to reverse),
checking on copies that the bundle builds the same before and after. App
containers and other non-code resources keep their `metadata.yaml`.

Pages live under `app/`, and the directory is the router: `app/page.html` or
`app/page.tsx` is `/`, and `app/<route>/page.*` is `/<route>` (one level only,
`ABBY_PAGE_NESTED`; two page files in one directory, `ABBY_PAGE_KIND_CONFLICT`).
A `page.html` template is copied to `<route>.html`; a `page.tsx` is a Preact page
rendered in the browser, client code by where it sits (`"use server"` in it is
`ABBY_PAGE_SERVER_DIRECTIVE`), whose default export gets the loaded data as its
`{ data }` prop and may call server functions with `#server/<file>`. A route's
data comes from `app/<route>/data.ts` (one default function, nothing else —
`ABBY_LOADER_EXPORTS`) or, for a `page.tsx` without one, from `main()`; the root
page is always loaded by the entry. The build writes the files abby-api serves:
`index.html` or `<route>.html`, `<route>.mjs` for the data, and
`_client/<route>.mjs` for a Preact page, and infers `render.html: index.html`
only when no `render` or legacy `output` block is authored. An explicit block
keeps its templates and formats; the inferred root is emitted only when that
block selects `index.html`, and a root page it leaves out draws the warning
`ABBY_PAGE_ROOT_CONFLICT`. Subpages remain available.
A template page at `/` also gets `render.excel: index.html` unless the
declaration names one, and when `metadata.formats` is not written it is derived
from the root page: `json, html, pdf, excel` for a template, `json, html` for a
Preact page. Explicit output declarations are never extended automatically.
Page sources do not ship. A page address must not be an endpoint's: abby-api
answers from the method table first, whatever the verb, so `app/adjust/page.tsx`
beside an `adjust()` method is `ABBY_PAGE_ROUTE_CONFLICT`. And a Script that has
an entry but renders nothing at its root (no `app/page.*`, and no html, pdf,
excel or table in `metadata.formats` or the root render) is a callable API that
sends every sub-path to `main()`, so pages under it are `ABBY_PAGE_ON_CALLABLE_API`.
A Preact page is promised as json and html only.

A small app can be one file. An entry written in `.tsx` that exports a function
named `Page` has its root page in it: `Page` gets `{ data }` like `app/page.tsx`
and runs in the browser, and it is not an endpoint. JSX may only appear in
`Page` and the functions it reaches (`ABBY_JSX_ON_SERVER` otherwise). `Page`
calls the file's own server functions through their stubs, with an alias since
the name is taken: `import { adjust as callAdjust } from "#server/main"`;
reaching `adjust` itself is `ABBY_PAGE_CALLS_SERVER_LOCAL`, and reaching a
dependency handle fails the build (`ABBY_CLIENT_TOUCHES_SERVER`). Only what
`Page` reaches goes into the browser bundle. The server bundle leaves `Page` out,
with every import that only `Page` and the functions it reaches read, so a
browser-only package or a module that touches `window` as it loads is neither
bundled nor run on the server. A module server code also reads, directly or
through a helper it shares with `Page`, stays and must load without a browser,
and so does an import with no binding (`import "./x"`). Server code that reads a
`Page` import where the build cannot see it is `ABBY_PAGE_IMPORT_ON_SERVER`. `Page` and an `app/page.*` together
are `ABBY_PAGE_KIND_CONFLICT`. To grow the app, move `Page` to `app/page.tsx` as
its default export.

`abbycli init <name> --v2` scaffolds that single `main.tsx` and no YAML (with
`--tags is:report` it scaffolds an App root instead, holding the report as
`main.ts` and `app/page.html` beside the Constants resource of its `division`
param). `check` and `build` take it as the Script it is; `preview` and `publish`
install an App, so they package a lone Script inside one that opens it as its
home. Which form `init` scaffolds without `--v1`/`--v2` comes from
`ABBY_INIT_SYNTAX`, then `abbycli settings set init-syntax v1|v2`, then v2: a
bare `abbycli init <name>` is the v2 report, and a shape only v1 scaffolds
(`--kind`, `--type`, `--with`, a tag other than `is:report`) is written in v1.
`~/.abby/examples/app-template-v2`, `app-dependencies-v2` and `app-jsonb-v2` are
three examples written this way, each beside its YAML original. Each pair builds
the same bundle: the same files and metadata documents, and the same results and
dependency calls from every entry point.

A prebuilt custom
entry stays untouched unless its entry, an explicit server module, or a `.mjs`
client module opts the resource into Abby compilation. Unrelated React `.tsx`,
`.jsx`, or client `.js` components do not activate a prebuilt resource.
Client imports of server functions must be direct. Reexporting a server function
through an intermediate module (including named and star reexports) is rejected
with `ABBY_CLIENT_TOUCHES_SERVER`; import it from the server module itself.
Each resource is analyzed within its own source boundary; independent child
Script exports do not become methods of a runnable parent. Explicit helper imports
still use the full bundling graph. In client bundles the actual esbuild resolver
refuses any server entry or method module without generated call stubs, including
dynamic imports and CommonJS edges. Unsupported import forms fail before packaging.
Server implementations are enclosed in a private scope; only declared runtime
exports are promoted, so imported action names cannot replace author validation.
A dependency is reached as `ctx.<as>` in server code: call the handle,
`ctx.wip(params)`, or one of its actions, `ctx.store.find("runs", {})`. Pass
`ctx` to the helpers that need a dependency. The actions a handle carries are
the ones in the dependency's table, read from the deployment you are signed in
to (`check`, `build`, `types`, `test`, `preview`, `publish` and `migrate` fetch
its Contract), or from abbycli's built-in copy when you are not. A deployment
that publishes them answers `get/head/post/put/patch/delete` on `network:http`
(`ctx.api.post("/deals", body, { headers })` sends a POST; a fixed field such as
`method` cannot be given in the options), `read`/`write` on a File,
`read/list/retrieve` on a folder, `generate` on `model:text`, `query` on
`database:sqlserver` (`ctx.foundation.query(sql, { period })` sends the statement
with its `@name` parameters, the same call as `ctx.foundation({ query, params })`),
and `render`/`output` on another Script or an `app:native`. Another Script's own
methods are not callable from a handle: call its `main()`. Importing a dependency
handle, `import db from "abby/<as>"` or `import { find } from "abby/<as>"`, a
re-export of one, or `import("abby/<as>")`, fails with
`ABBY_DEP_IMPORT_UNSUPPORTED` (a `script:puppeteer` is not checked for this). A
request whose HTTP method is a literal is checked against the declared
permission: `ctx.api({ method: "POST" })` needs write, `DELETE` needs delete.
Every other use of a handle keeps the declared tier, since that code may write,
so check does not ask to lower it. An omitted method `dependencies` key
inherits the resource list; an explicit list, including `dependencies: []`,
replaces it. `abbycli check` prints the resolved table and compares it with
the version this project last published to the current environment, when it
was published from this machine and you are signed in; otherwise it prints
`published endpoints: not compared (<why>)`. `check --against <zip>` compares
with that ZIP instead, without writing `dist` or replacing the supplied ZIP, so
repeated checks preserve the same baseline. `abbycli publish` prints the same
comparison for the draft it is about to publish, and asks before publishing new
endpoints unless you pass `--yes`. Use `build` explicitly to write a new ZIP.
`abbycli test --request "GET /invoices/1042"` exercises one route.

On current platform releases, declared routes dispatch on any executable
Script, including one with `render.html`. `metadata.callable` describes the
fallback API shape; it does not disable declared routes. A declared path with
the wrong verb returns 405 with `Allow`. An unmatched path follows its original
lane: main for a callable API, page serving for a rendering Script. DELETE/PATCH
subpaths have no main fallback; an undeclared route is 404, and the bare resource
URL remains the platform's delete/update surface.

A method is not separately grantable. The owning Script's permissions and the
HTTP read/write lane still apply. GET/HEAD/OPTIONS runs are read-only; methods
do not bypass those guards. `abbycli test --request` simulates dispatch with
write dependencies clamped, so it is not an end-to-end mutation test.

Automatic permission reduction requires a target action contract that explicitly
marks the action permission as fixed. SQL `query` is request-dependent and is never
automatically reduced. Module initializers and side-effect imports participate in
this check; an opaque handle use prevents reduction. Older contracts without this
information remain usable but cannot authorize an automatic reduction.
