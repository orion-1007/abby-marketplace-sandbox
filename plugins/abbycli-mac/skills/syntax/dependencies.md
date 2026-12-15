## Choosing a dependency

`spec.dependencies` refs name a resource that must exist and be accessible on
the **server** once the app is installed. The CLI's ref grammar and its
whole-name wildcard form are in the **Dependency ref rule** in contract.md — a bare `kind:type`
proves nothing about the server: if no matching resource is provisioned for
your tenant, the pushed app fails with `data source not configured: "<ref>" not
found — connect it first`.

**Rule: before writing a ref, find one you can use — or package the resource
with the app. Never assume a resource exists server-side.**

```sh
abbycli login                                       # once; resource lookup needs a session
abbycli resources find --selector database:sqlserver
abbycli resources find -q "stripe"
abbycli resources get <target>
```

`abbycli resources find` / `get` return only resources *you* can read or
depend on. For the ref form abbycli requires, and what the deployment itself
accepts, see the **Dependency ref rule** in `contract.md`.

```yaml
spec:
  entry: main.mjs
  dependencies:
    - { ref: database:sqlserver:sqlserver,  as: db,    permission: read, version: "^1.4.0" }  # optional SemVer range
    - { ref: network:http:rates,            as: rates, permission: read }
    - { ref: folder:native:tenant-docs,     as: docs,  permission: read }
    - { ref: script:javascript:wip,         as: wip }              # permission defaults to read
    - { ref: file:rpt:*,                    as: snaps, permission: read }   # full-name wildcard; file:snapshot is legacy
```

| Field | Role |
| --- | --- |
| `ref` | the resource address — see the ref rule above. A wildcard ref makes `as` mandatory, since no name segment is left to derive the handle from |
| `as` | local name the dependency is bound to, as `ctx.<as>`. Defaults to the resource name |
| `permission` | the verb this bundle may use on that resource; defaults to `read`. The legal verbs are the ones the Contract lists — there is no `admin` |
| `version` | optional npm-style SemVer **range** over the target's `metadata.version` — `^1.4.0`, `~2.0`, `>=1.4.0`, or an exact `1.4.0`. Omit it for no constraint. A target the range excludes leaves the dependency unsatisfied at publish/run rather than silently binding to whatever is installed; a provider outside the range can still answer if it declares `metadata.compatibleWith` reaching back to the range's floor, except against an exact version, which is a pin and is never moved. Not accepted on a wildcard ref — a wildcard names a set, not a release. `abbycli check` validates the range *grammar* offline, never whether any installed resource satisfies it |

The CLI accepts tag scopes (for example `file:json:tag=with:demo`) and the
whole-name wildcard. Both select sets, not a particular bundle's same-named
resource. Name-prefix scopes remain unsupported locally. A cloned report's
`test` preserves its source position separately; changing a concrete dependency
to a set selector is not a substitute for that context.
The published bundle JSON Schema also lags runtime support for `version`.
See Platform compatibility for both distinctions; do not treat the local
whole-name-only rule as the deployment's complete selector grammar.

An External App can declare its HTTP API as a `network:http` child. If you
have the parent App, list `resources children <app-target> --selector network:http`;
otherwise search readable connections. Use the child ID/ref returned by that
discovery, not the App's launch URL. Read its declared routes before writing a
client (the Sonar ref below is an example):

```sh
abbycli resources find --selector network:http --q sonar
abbycli resources get network:http:sonar-pd-compat
abbycli resources call network:http:sonar-pd-compat --request 'GET /v1/deals?status=open&limit=5'
```

`call` samples the API through Abby as the signed-in user (GET only for
`network:http`, on deployments that support its content lane). In the report,
declare `{ ref: network:http:sonar-pd-compat, as: crm, permission: read }` and
call the dependency handle with a request object:

```js
const response = await ctx.crm({
  method: 'GET',
  path: '/v1/deals',
  params: { status: 'open' },
});
```

On servers with DEV-2982, `resources get <child-target> --json` exposes declared
routes in `methods[].addresses`, their descriptions in `summary`, and query
schemas in `params`. A route with an empty `name` does not declare a `.get`
helper: the Network handle is callable as shown above. Choose the path and
parameters from the child's declaration. A missing route table can mean an
older server or an unsynced descriptor; it is not proof that no upstream API
exists. Keep endpoints and credentials in the connection, not in the script.

**The list is the ceiling.** A script may reach a resource iff it is
declared, and only within that entry's permission. Effective access is
`min(declared, tenant grant)`: the bundle declares the maximum, the tenant
grants a subset at install. Undeclared → `TypeError: not a function`, since the
handle is never bound onto `ctx` at all; declared but refused (over-permission,
or the target's `policy.exports: app`) → `PermissionError`; declared but
unresolvable → `data source not configured: "<ref>" not found — connect it
first`, raised by a server-side preflight before the script runs. All three are
**runtime** outcomes — `abbycli check` validates ref *grammar* offline, never
whether the resource exists.

### If nothing matches — package the resource as a sibling child

Do **not** put the data source at the zip root and nest the runnable resource
under it. For a standalone application, ship an **App:native** root whose children are the data-source
resource and the Script — two sibling directories under one install unit (the
layout rule is in the metadata topic):

```
metadata.yaml                      # kind: App / type: native — root install unit
src/<data-source>/metadata.yaml    # kind: Network / type: http — the data source
src/<report>/metadata.yaml         # kind: Script — depends on network:http:<data-source>
src/<report>/main.mjs
```

Scaffold the App root, then hand-author any sibling data source under `src/`:

```sh
abbycli init my-suite --kind=app --with database:sqlserver:sqlserver,script:javascript:wip
# → metadata.yaml (App:native) + src/<child>/ (Script depending on the existing server db)
# add a new Network sibling under src/ by hand
```

`--with <ref>` declares an EXISTING server resource as a dependency — `init`-time
only. Legal refs include `database:<type>:<name>` (its types are in the Kinds
table), `network:http:<name>`, `folder:native:<name>`, `file:<type>:<name>`, and
`script:javascript:<name>`.
There is no `abbycli add`, and `init` has no `--parent`. To package a NEW
data source, add a directory under `src/` with its own `metadata.yaml`.
`abbycli build` / `abbycli preview` rewrite the root `children:` to match every
packaged sibling under `src/`, so the install tree is always root + N children.

Only leave a dependency unprovisioned if a tenant admin will create it
post-install — document that; `abbycli check`/`abbycli preview` cannot catch
local/server provisioning mismatches.

### A store owned by an extension under an installed App

Use this layout only when the target server includes DEV-2802. Keep the root
`Script/javascript` tagged `is:extension`; add `is:report` for a report. Declare
children explicitly and keep the root entry and render files at the root:

```text
metadata.yaml                     # Script/javascript + is:extension
main.mjs                          # report reads Foundation and its own store
templates/report.html
store/metadata.yaml               # Database/jsonb, name: forecast-store
save/metadata.yaml                # Script/javascript + is:api, name: forecast-save
save/main.mjs                     # writes forecast-store
```

Add to the extension root document:

```yaml
children:
  - path: store/metadata.yaml
  - path: save/metadata.yaml
spec:
  entry: main.mjs
  dependencies:
    - { ref: database:sqlserver:sqlserver, as: db, permission: read }
    - { ref: database:jsonb:forecast-store, as: store, permission: read }
```

Declare the store with `kind: Database`, `metadata: {type: jsonb, name:
forecast-store, version: 1.0.0}`, and `policy: {exports: app}`. Declare the save
Script's dependency on that same store with `permission: write`. Choose names
unique in the target workspace; private exports do not relax resource identity
constraints. Discover the host SQL Server before declaring its ref.

Install using `abbycli resources install <path> --parentId <app>` or the App's
**Install extension…** menu. Installation provisions the logical JSONB store,
not a new PostgreSQL database. The extension owns both children independently
of the host manifest. Members can import their own private store and the
verified host's private members; the host and other extensions cannot import
the extension store. Own-unit matches take precedence over host matches.

Use `spec.methods` for additional entry points on the same Script. A method
shares its Script's grants and creates no resource or store. Use a child save
Script when write access needs a distinct resource grant; do not add `is:api`
to an `is:report` root. A declared method dependency list replaces the root
list, so include every dependency that method calls.

`abbycli test --parentId` can check host dependencies but does not provision
new children or verify saved data. Install in local or dev, invoke the writer,
reload the report, reinstall identical bytes, and verify the IDs and saved data.
Read Platform compatibility for version and removal limits. If local check or
build rejects the shape, report the compatibility finding; do not turn the
extension into a separate App or weaken exports to hide the failure.

### Being depended on — `policy.exports`

`dependencies` is the consumer side; `policy.exports` is the provider
side — how far a resource lets others inject it: `app` (only inside its own
install unit — the default) · `tenant` (any consumer in the org). This is a
hard gate a running app's trust cannot bypass — you can't import what wasn't
exported. DEV-2802 also permits a verified extension to import its native
host's private members in the same workspace; access does not flow back to
the extension's private store. (`metadata.exports` is the same field's legacy address — still
accepted, but see `policy` in the metadata chapter for why declaring both is
an error.)

`policy.exports` and `metadata.listable` are two separate fields on
purpose: exports answers "who may import me", listable answers "who sees me
in a list". The common shape is hidden-but-exported — a feed resource that
should not clutter anyone's tree but is meant to be depended on.
