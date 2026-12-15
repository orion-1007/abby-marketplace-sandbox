## metadata

A bundle's `metadata.yaml` (`metadata.yml` and `metadata.json` are the other
accepted filenames) is a **ResourceDoc**. A new Script declares the same
document in its TypeScript entry file instead, as `export const metadata` (see
script), and the keys below mean the same there. The YAML spelling shown in this
chapter is what an existing v1 project, an App container and every non-code
resource use. Its top-level keys are `kind`,
`version`, `metadata`, `policy`, `settings`, `spec`, `render` (legacy spelling `output`),
and — on a bundle root — `children`. The four root contracts (`spec`, `policy`,
`render`, and `metadata`'s presentation tail) are siblings on purpose: `spec`
is how a resource RUNS (`entry`, `params`, `output` = the JSON `main()` returns,
`methods`), `policy` is what may be DONE with it, `render` is how that JSON is
ASKED FOR as html/pdf/excel, `metadata` is its identity.

```yaml
version: 1.0.0
kind: Script                 # resource family — Script for a report/logic, App for a container/landing page
metadata:
  type: javascript           # level 2 is the engine, never the purpose
  name: job-cost-summary     # URL-safe slug, unique per tenant — also the ref name segment
  title: Job Cost Summary
  version: 1.0.0
  tags: [is:report]          # purpose is a TAG, never a type; declared formats control host export chrome
  formats: [json, html, pdf, xlsx]  # pdf/xlsx turn on the viewer's Print and Excel controls; do not draw those in the template
policy:
  exports: tenant             # how far this resource may be injected as a dependency
spec:
  entry: main.mjs
  params:
    type: object
    properties:
      end_date: { type: string, title: As of, format: date, default: "$today" }
  output: { asOf: string, rows: array }
  dependencies:
    - { ref: database:sqlserver:sqlserver, as: db, permission: read }
render:
  html: templates/report.html
  excel: templates/report.html   # an is:report must declare pdf + excel (check: ABBY_REPORT_PDF_MISSING / ABBY_REPORT_EXCEL_MISSING)
```

`metadata.name`, `metadata.version` and `metadata.type` are the required
identity fields — `title` is documentation and a document without one passes
`check`.

`metadata.name` is also the resource's **address**: the readable link is built
from the chain of names and never changes after publish (a rename changes the
title only). Take it from what the user asked for. Never carry over the name of
a sample you read under `~/.abby/examples` — `check` refuses one with
`ABBY_RESOURCE_NAME_SAMPLE`, and `init` refuses it as a project name. Which keys `metadata` and `spec` may carry, and which of them are
required per kind, are the **`metadata`** and **`spec`** tables in the Contract
section above.

`spec`'s shape is fixed by `kind`: Script takes the JS contract
(`entry`/`output`/`params`/`methods`/`dependencies`/…; `returns` is the
deprecated alias of `output`), while Database, Network, Folder, File and
Constants have driver-specific fields. The CLI's local spec key sets can be
narrower than the platform's typed schemas; see Platform compatibility. An App is a container
and must not declare those executable fields.

### `policy` — permissions and exports

```yaml
policy:
  permissions: [read, write]   # verbs this resource offers for granting — omit for the kind's default
  exports: tenant               # how far this may be injected as a dependency — app (default) | tenant
```

`policy` is a **closed object**: only `permissions` and `exports`, nothing
else. The platform also treats `metadata` as closed. An unknown metadata key
only warns in this CLI because its local field catalog may lag the server.

**`metadata.permissions` and `metadata.exports` are the legacy address for
the same two fields.** They still publish — a bundle written before `policy:`
existed keeps working unchanged — but declaring the *same half* in both
places is `ABBY_POLICY_DUPLICATED`. Write new bundles under `policy:`; leave
an existing `metadata.permissions`/`metadata.exports` alone rather than
duplicating it. Neither address raises a check warning today — moving to
`policy:` is a silent improvement, not something the tool will prompt.

A `permissions` entry is one of three shapes:

- a bare string naming one of the base verbs (`contract.md` lists the set
  the platform enforces);
- an object with no `grants` — a **custom verb** (`{ name, title, description }`),
  legal only on `App:external` (the platform enforces the base verbs itself;
  a vendor's own app defines what its own verbs mean);
- an object **with** `grants` — an **aggregate** (`{ name: "<noun>:<verb>", grants: [...] }`),
  e.g. `{ name: report:read, grants: [read] }`. The last segment of `name`
  must be a verb — with one carve-out: on a container (App, Folder) an
  aggregate named a **bare base verb** is a cascade redefinition (below). A
  non-mutating aggregate may never grant a mutating one (see `contract.md`
  for which is which) — that is the one mistake in this field expensive
  enough to check for offline.

`key:` is accepted as an alias for `name:` on an object entry (an
external-app descriptor may author either). `default:` has been retired — it
was never read by any grant writer — and declaring it is an error; assign the
permission to a group from the install wizard instead.

**Cascade redefinition — narrowing inheritance.** A container's verbs are
implicitly aggregates over its contents (`read` is `*:read`, and expansion
recurses, so a grant on the container reaches the whole subtree). An
aggregate whose `name` IS a base verb replaces that definition, which is how
a container passes a verb to only some of its children:

```yaml
policy:
  permissions:
    - { name: read, grants: ["*:tag=visibility=public:read"] }  # read reaches only children tagged public
```

Grants equal to the default `*:<verb>` restate the default rather than
narrow it. Either way, declaring any `permissions` list REPLACES the kind's
whole verb offer, never merges with it: the container above now offers only
`read` — and a resource that no longer offers `delete` cannot be deleted,
even by an administrator. `check` warns about exactly this — declare the
missing verbs alongside the redefinition to keep offering them.

### Which kind actually reaches My Apps

**`kind: App` is a container, not a runnable resource**: this CLI permits only
`auth` in its `spec` — an externally
hosted App's OAuth client. Every field that would make it run is forbidden:
entry, cache, params, and the rest of the executable set. The rule is the
same across every declared App type (see the Kinds table above) except
`app:site`, whose spec is its own four keys (below), and it does
not relax just because the document has no children — an App with zero
children is still checked as a container, so hand-writing `kind: App` on a
single-resource project and giving it `spec.entry` fails `check` (and would
fail publish the same way) with `ABBY_CONTAINER_NOT_EXECUTABLE`. The
executable half belongs on a child Script that `metadata.home` points at —
see `spec` above.

A native App must have `metadata.home` pointing at an openable descendant —
a Script or a File, never another container. `check` enforces this: a missing
home is `ABBY_HOME_REQUIRED`, and a value that is not a canonical ref, names a
resource the bundle does not package, or names a container is
`ABBY_HOME_NOT_A_DESCENDANT`. Both are errors, not warnings.
A childless native App is the one exception, and not a reprieve: it is stored
as `script:javascript` at install, which `check` warns about separately — add
a child, or author it as a Script. Do not rely on an old staging fallback that
served the metadata page when no home was declared; it is gone.
An external App requires `metadata.launchUrl` instead of a home, and may not
declare both.

| project shape | authored kind | stored ref after publish |
| --- | --- | --- |
| `abbycli init <name>` / `--v2` (new work) | `Script`, declared in code | `app:native:<name>`, whose home is `script:javascript:<name>` |
| `abbycli init <name> --kind=script` | `Script` + `is:extension` | `script:javascript:<name>` |
| `abbycli init <name> --kind=script --tags is:report` | `Script` + `is:extension, is:report` | `script:javascript:<name>` |
| `abbycli init <name> --v1` / `--kind=app` | `App` | `app:native:<name>` |
| `abbycli init <name> --kind=app --type=site` | `App`, `type: site` | `app:site:<name>` |
| `abbycli init <name> --kind=folder` | `Folder` | `folder:native:<name>` |

Use `kind: Script` for executable logic. `abbycli init <name>` scaffolds
one TypeScript Script that declares itself in code. `--v1` or `--kind=app`
scaffolds the v1 form:
an App/native root with a child Script and a home pointing at that child.
`init --kind=script` scaffolds a standalone extension to install under an App.

This matters because the Abby web UI's **My Apps** list shows `app` resources.
A published Script is a real, runnable, addressable resource — it just is not
what that list renders, so it looks to the author like the publish did nothing.

**If the user should be able to open it from My Apps, scaffold
`abbycli init <name> --v2`** for new work: one TypeScript Script declared in code
with no `metadata.yaml` (see script). `preview` and `publish` package it inside an
App the build generates, whose `home` is that Script, so it is listed in My Apps.
The generated App takes the Script's name, title, description, icon and version.
To give the App its own, or a second child, write the App root yourself
(`metadata.yaml`, `kind: App`) and keep the Script under `src/<name>/`. An
existing v1 app already has that layout (`abbycli init <name> --kind=app`): keep
it, and do not convert it unless asked.

`--kind=script` is an **extension** — always tagged `is:extension` —
that you install onto an existing App with `abbycli resources install
~/.abby/apps/<name> --parentId <app>` (or the website's
Install extension dialog). Do not pass `--scope` — the parent app's cabinet
is used. `--kind=folder` installs the same way.
`preview` and `publish` refuse both, and any Script tagged `is:extension`
however it is declared; they install an App.

A DEV-2802 Script extension can declare its own `children` while retaining
`spec.entry` and its report render files. The host placement does not make those
children members of the host's install unit. See the dependencies chapter for
extension-owned JSONB stores and the compatibility chapter for version limits.

### `app:site` — a public website

`abbycli init <name> --kind=app --type=site` scaffolds a website: an App with
`type: site`, `site/index.html`, `site/404.html` and no child Script. Every file
under `site/` is published as it is, at the path it has under `site/`; nothing
in the App runs on Abby. `check` enforces the same rules the server does:

- `spec` takes only `index` (default `index.html`), `notFound`, `fallback`
  (page paths relative to `site/`) and `login` (boolean). `auth`, `sidebar`
  and every executable field are refused, and `index`, `notFound` and
  `fallback` must name files that exist under `site/`.
- `site/` must hold at least one file and at most 10000; one file may be at
  most 64 MiB.
- no `.mjs` module anywhere in the App, and no `spec.dependencies`.
- nothing under `site/api/` or `site/_abby/`: the website's hostname answers
  `/api` with 404 and owns `/_abby` itself.
- the report-template rules (serve CSP, design-system lints) do not apply to
  files under `site/`, and `site/` files are packed whatever their names.

`--type site` takes no `--tags` and no `--with`. A site needs no `metadata.home`.
`spec.login` is accepted, but site sign-in is not served yet. A website
becomes public only when an FDE binds a hostname to the organization App on
its Custom Domain card; publishing the personal App does not deploy it.
Building it for a hostname (base path, single-page fallback, stale chunks) is
in abby-api's `docs/platform/site-hosting.md`.

### `metadata.home` — what a container opens

A container (`App`, `Folder`) has nothing to run. What it shows when opened
is **`metadata.home`** — required for App/native and optional for Folder.
App/external requires `metadata.launchUrl` instead and cannot declare home.
Point home at an openable descendant Script or File, never another container.
A home that is not an
openable descendant fails with `ABBY_HOME_NOT_A_DESCENDANT`. Do not put
`spec.entry` on the App itself (`ABBY_CONTAINER_NOT_EXECUTABLE`).

### `spec.auth.scopes` — the other apps an App calls

An App whose code calls another installed app with `ctx.resources.call` asks
for it the way an External App does: one OAuth scope per app,
`at:<app>:exec`, in `spec.auth.scopes` (the app name is the first segment of
its address):

```yaml
kind: App
metadata: { name: timecard, type: native, version: 1.0.0 }
spec:
  auth:
    scopes: ["at:people:exec", "at:pm:exec"]
```

Installing or upgrading the App asks for each one. When the person installing
manages that app's access, the App may call every API the app declares, for
the whole organization; otherwise it installs without it, and its calls to
that app are refused until someone who does upgrades it. An upgrade that drops
a scope takes that access away. A native App's `spec.auth` takes `scopes`
only. `check` refuses anything but `at:<app>:exec` (an address such as
`at:people:people-api:exec`, another verb, a sign-in scope), a repeat, the
App's own name and more than 20 scopes.

### Root `settings:`

Admin-supplied config is the document's root **`settings:`** block (a JSON
Schema), not `spec.settingsSchema`. Declaring the old address is
`ABBY_SETTINGS_SCHEMA_IN_SPEC`. Secrets never live here — they go in the
encrypted settings blob after install.

### `spec.cache` — output caching

```yaml
spec:
  entry: main.mjs
  cache:
    enabled: true   # default true — false disables cache read AND write
    ttl: 24h        # default 24h — a Go duration
```

The cache key is **per tenant by default, not per user** — `main()` must not
read `ctx.user` unless `spec.scope: user` says so (below). Filter by a
declared `param`, never by the caller's identity, unless the output is
genuinely per-user.

> Runtime behaviour, enforced by the server rather than by `abbycli check`:
> a bundle with a wrong `cache` assumption still passes offline validation.

### `spec.scope` — output that depends on WHO asked

```yaml
spec:
  entry: main.mjs
  scope: user      # tenant (default) | user
  cache: { enabled: true, ttl: 10m }
```

Declare `scope: user` the moment `main()` reads `ctx.user` (below) —
`ctx.user.id`, `.email`, `.groups`, `.permissions`, any of it. This is what
puts the signed-in principal into the output-cache key; without it, the
first viewer's rows are cached and served to every other viewer for the
whole TTL.

The declaration is an author's promise, not the only mechanism: the sandbox
records every actual read of `ctx.user`, and a request that touched it
without the declaration has its cache write **refused** rather than served to
the wrong viewer — you lose the cache hit, never correctness. Reading
`ctx.user` from a `scope: tenant` (or undeclared) resource is exactly the
mistake this tripwire exists to catch.

### Website sidebar (`metadata.categories`)

`metadata.categories` is the category list that controls the **Abby website
left sidebar**. Each string is a nav group label (e.g. `Job Reports`,
`Financial Reports`). A resource can appear under more than one group.

**Only organization-scoped published resources appear in that left menu.**
Personal / My Apps never show there, even when `categories` is set. To appear:

1. `tags: [is:report]` (or whatever purpose tag fits)
2. set `metadata.categories` to the desired group label(s)
3. share to the org (`abbycli publish` is personal only;
   `abbycli publish_org` has no CLI surface yet)

Omit `categories` and an org resource still lists, grouped by a name
heuristic. Personal resources stay on Apps → My Apps.

#### Extensions under an installed App

On deployments with DEV-2975, a Script tagged `is:extension` stays under its
host App, but its sidebar category follows the tenant's display override
when present, otherwise the authored `metadata.categories`. An empty
effective category list falls back to **Extensions**, rather than the name
heuristic above. The `extension-report` example declares
`categories: [Job Cost]`; verify that installation retained this authored list.

Known installation limitation, verified on abby-api `b92f1a15`: CLI child
installation (`resources install --parentId`) did not persist the example's
authored categories, so it initially appeared under Extensions. Assigning a
category in the website worked and survived reinstalling the same extension.
Offline validation of the local declaration does not prove server persistence.

**Extensions is an ordinary category**: it sorts A–Z with other categories,
accepts report drops, and can be renamed. Reports can be dragged into or out
of it. Renaming it also assigns the new category to its uncategorised
extensions; a new uncategorised install still falls back to Extensions.
Deleting a category clears its members' category assignments; extensions
with an empty effective category list then fall back to Extensions. Delete
is disabled when every member would fall back to the same category.

Website category changes survive reinstalling the same extension.
**Properties → Reset display** clears the tenant's display overrides and
restores the authored category, or Extensions when none was authored.
These actions do not move the extension to another App or change its
`is:extension` tag. Installation has no category-selection step, and the CLI
has no `--category` flag.

> Runtime behaviour, not checked offline.

### `children` — the directory layout is what counts

**Children are discovered by scanning the directory layout, not by reading
`children:`.** The rule the builder applies:

- one level of **directories** — under `src/` when that directory exists,
  otherwise under the bundle root;
- each containing a metadata file named exactly `metadata.yaml`,
  `metadata.yml` or `metadata.json`.

Nested paths (`children/sub/metadata.yaml`) and dotted filenames
(`sub.metadata.yaml`) are **not** found — a bundle whose children are laid out
that way fails with `ABBY_ARTIFACT_INVALID_PROJECT: no resource directories
with a metadata file`.

```
metadata.yaml                      # kind: App / type: native — the root install unit
src/<child-a>/metadata.yaml        # any Kind — one packaged sibling
src/<child-b>/metadata.yaml        # any Kind — another packaged sibling
src/<child-b>/main.mjs
```

A root may still carry a `children:` list, and `abbycli init --kind=app`
writes one, but **`abbycli build` / `abbycli preview` reconcile it from the
scan**: an authored list that disagrees with the layout is silently replaced,
and the built artifact's root metadata carries the reconciled result. Do not
rely on `children:` to include a resource — put the directory in the right
place.

One install call creates parent and children; re-installs reconcile by stable
key so IDs and permissions survive (server behaviour, not checked offline).

### Child path validation

An authored `children[].path` must identify an existing resource metadata file
(`metadata.yaml`, `metadata.yml`, or `metadata.json`). Empty, absolute, escaping,
and non-metadata paths fail with `ABBY_RESOURCE_PATH_INVALID`. Directory builds
check the original parent declarations before accepting the rewritten package
layout, and check nested declarations too. A bundle parent may name a discovered
child by its source path (`src/<name>/metadata.yaml`) or its packaged path
(`<name>/metadata.yaml`). Selecting only some resources does not invalidate a
parent declaration of an existing, intentionally unselected sibling.
