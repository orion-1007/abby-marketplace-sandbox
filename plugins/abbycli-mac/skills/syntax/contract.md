# Abby Syntax Contract

This reference combines the pinned Contract manifest, CLI validation overlays and maintained runtime descriptions. It is an offline reference, not a live deployment schema. The Platform compatibility chapter identifies known differences; a clean local check does not establish server acceptance or runtime behavior.

Contract version `1.0.0` — syntax range `>=1.0.0 <2.0.0` (default `1.0.0`).

**Kinds** — the closed set. `kind` is the interface, `type` is the engine behind it:

| Kind | ref | types | what it is |
| --- | --- | --- | --- |
| `App` | `app` | `native` · `external` · `site` | container and install unit. App/native requires `metadata.home`; App/external requires `metadata.launchUrl`. Executable fields belong on child Scripts. |
| `Script` | `script` | `javascript` · `puppeteer` | executable logic. A report is a Script (purpose is a tag, not a kind — see below). Script/puppeteer is a browser script: standard Puppeteer that runs in a real browser on an Abby Studio machine, never on the server. |
| `Folder` | `folder` | `native` · `dynamic` | container, and the unit permissions are granted on at any depth |
| `File` | `file` | `md` · `txt` · `html` · `json` · `csv` · `pdf` · `xlsx` · `image` · `snapshot` · `rpt` | stored bytes; the type is the format |
| `Database` | `database` | `sqlserver` · `postgres` · `jsonb` · `excel` | a data source you query |
| `Network` | `network` | `http` · `sse` | a network endpoint; the type names the protocol and the direction |
| `Constants` | `constants` | `yaml` · `json` · `javascript` | a queryable `{label, value}` set |
| `Job` | `job` | `cron` | scheduled execution of another resource |
| `Link` | `link` | `external` | a destination — a URL the reader's browser opens; the platform never fetches it and never runs it |
| `Browser` | `browser` | `studio` | one registered Abby Studio machine — created by Studio signing in, never authored. A script:puppeteer declares one browser:studio:* dependency (all, a name, or tag=with:<system>) to say WHERE it runs |
| `Model` | `model` | `text` | the platform's own LLM — seeded by the platform, never authored: a bundle declares it as a dependency, it never ships one |

**Calling a dependency** — `await ctx.<as>(input)`; the shape is fixed by the resource's `kind:type`:

| ref | input → output |
| --- | --- |
| `app:*` | composition may resolve its home Script; this does not permit `spec.entry` on the App |
| `script:javascript` | `(params, ctx)` → JSON |
| `script:puppeteer` | not called synchronously: a run is queued to an Abby Studio machine and answers `202 { taskId }` |
| `folder:*` | `{ action: read\|list, path?, encoding? }` → `{ content, encoding }` / `{ paths }`; `.retrieve(query, options)` on a corpus. Mutations use `ctx.resources.install` / `delete`, not the Folder handle |
| `file:*` | `()` → raw content, or `{ ref }` for a scoped/wildcard dependency |
| `database:excel` | `{ sheet, filter?, columns?, sort?, limit?, skip?, headerRow? }` → `{ rows }`; `{ op: "list_sheets" }` / `{ op: "describe_sheet", sheet }` — not SQL |
| `database:jsonb` | named `.find/.get/.count/.save/.delete/.listCollections` methods, or `{ action, collection?, filter?, sort?, fields?, limit?, skip?, doc?, id?, ifMatch? }` (`op` is compatible). `find` and `listCollections` return `{items}`, `get`→`doc\|null`, `count`→`{count}`, `save`→`doc`, `delete`→`{deleted}` |
| `database:postgres` | `{ query, params? }` → `{ rows, truncated? }`; params bind `@name` placeholders. Read-only whatever the declared permission |
| `database:sqlserver` | `{ query, params? }` → `{ rows }` |
| `network:http` | `{ method?, path, params?, headers?, body? }` → `{ status, body }` — outbound, SSRF-guarded |
| `network:sse` | `.send({ topic, event?, data, userId? })` → `{ delivered }`; `.clients({ topic? })` → `{ clients, count }`. Send needs write; delivery is best-effort |
| `constants:*` | the resource's option set — used to back an `x-type` control |
| `job:*` | not called from a script — the schedule invokes its target |
| `link:*` | not called from a script: a link has nothing callable, so no dependency handle resolves to one (that is network:http's job, with the SSRF guard that implies) |
| `browser:*` | not called: a dependency on a Browser is a scheduling target, not a handle |
| `model:text` | `{ system?, prompt, maxOutputTokens?, responseFormat? }` → `{ text, model, usage, truncated }` — one-shot completion, exec tier, rate-limited and metered per tenant |

**`spec` — key set per kind/type** *(current CLI validation limits: the platform publishes its own bundle JSON Schema, and typed driver specs may accept more. See the Platform compatibility chapter for known gaps)*:

| kind / type | spec may hold | required |
| --- | --- | --- |
| `App` / `external` | `auth` · `sidebar` | — |
| `App` / `native` | `auth` · `sidebar` | — |
| `App` / `site` | `index` · `notFound` · `fallback` · `login` | — |
| `Script` / `javascript` | `entry` · `tier` · `params` · `output` · `returns` · `methods` · `dependencies` · `timeout` · `cache` · `scope` · `schedule` · `index` · `rag` · `checks` | — |
| `Script` / `puppeteer` | `entry` · `params` · `output` · `returns` · `methods` · `dependencies` · `timeout` · `cache` · `scope` · `checks` · `effect` · `browser` | `effect` + `browser` |
| `Folder` / `native` | `index` · `rag` | — |
| `File` / `*` | `mimeType` · `fileRef` · `entry` · `index` | — |
| `Database` / `excel` | `dependencies` · `sync` · `backup` | — |
| `Database` / `jsonb` | `dependencies` · `sync` · `backup` | — |
| `Database` / `sqlserver` | `server` · `database` · `defaultSchema` | `server` + `database` |
| `Network` / `http` | `dependencies` | — |
| `Network` / `sse` | `heartbeat` · `retry` · `maxConnectionsPerUser` · `maxConnectionAge` · `methods` · `dependencies` | — |
| `Constants` / `javascript` | `entry` · `dependencies` | `entry` |
| `Constants` / `json` | `file` · `fileRef` | exactly one of `file` / `fileRef` |
| `Constants` / `yaml` | `values` | `values` |
| `Link` / `external` | `url` · `target` | `url` |

**`metadata` — known authored fields.** The platform's set is closed. This CLI warns on an unknown key because its catalog may lag the deployment; a local warning is not proof that publish accepts it. The requirements below describe the platform:

| Field | Req | Type / values | Meaning |
| --- | --- | --- | --- |
| `type` | yes | from the kind's type list | → the engine/driver (required for every kind that declares types) |
| `name` | yes | slug | stable identity; renaming is a new resource |
| `version` | yes | semver | the publish version |
| `compatibleWith` | no | semver lower bound (`>=X.Y.Z`) | the oldest version this release still behaves like, so it keeps satisfying a `spec.dependencies[].version` range written against an older one. Author-declared, never proven; may not start above this release's own `version` |
| `title` | no | string | the human label — documentation, not enforced |
| `description` | no | string | shown in the catalogue / card |
| `icon` | no | emoji or 32×32 URL | tree + card icon |
| `iconColor` | no | CSS color | icon tint |
| `tags` | no | string[] | search keywords and classification (`is:report`, `is:api`, `is:extension`, …) — see the tags table below |
| `scope` | no | `organization` \| `personal` | locks which workspace this bundle may install into; checked once at install then discarded — not a stored value, and not `spec.scope` (which keys output by user) |
| `order` | no | int | display order |
| `exports` | no | `app` \| `tenant`, default `app` | LEGACY address for `policy.exports` (below) — still accepted, but declaring both is an error |
| `listable` | no | bool, default `true` | discoverability only, never authorization: `false` hides it from listings — it stays exactly as readable/servable/dependable |
| `formats` | no | see the output formats above | output formats this resource supports |
| `permissions` | no | verbs, or custom verbs / aggregates | LEGACY address for `policy.permissions` (below) — still accepted, but declaring both is an error |
| `categories` | no | string[] | Abby website left-sidebar nav group(s) |
| `vendor` | no | string | attribution |
| `author` | no | string | attribution |
| `websiteUrl` | no | url | attribution |
| `launchUrl` | App/external | url | required vendor URL for an external App |
| `privacyUrl` | no | url | attribution |
| `changelog` | no | string | housekeeping |
| `home` | App/native | canonical `kind:type:name` ref | required front page for a native App; optional on Folder. Must name an openable descendant and grants no access. Not valid on App/external |
| `browsable` | no | bool | LEGACY and inert — was a hand-maintained write/read-lane exemption, since removed server-side; still accepted for old content only, do not author it in a new bundle |
| `packageMultiMonth` | no | bool | opts a report's PDF/Excel package export into rendering one column per prior ISSUED month |
| `standaloneMultiMonth` | no | bool | opts a report's interactive render and standalone export into one column per month from its own prior-month captures, independently of `packageMultiMonth` |
| `carryForward` | no | bool | marks a cumulative statement whose open-month YTD rebuilds from the issued prior month's frozen base plus the live delta, instead of a fresh full-year recompute |
| `frozenSplit` | no | bool | marks a forecast report whose actuals/forecast divider follows the reporting-root close line, not the calendar, so only issued months render as actual |
| `frozenActualsPin` | no | bool | pins a forecast statement's actual (frozen-month) columns to each month's issued financial package instead of recomputing from the live ledger |
| `forecastScenario` | no | string[] | names the saved forecast-scenario scopes whose stored document is injected as the `forecastScenario` run param at render time |
| `invoiceControls` | no | string[] (`ar` \| `ap`) | names the AR/AP sides whose per-invoice hold / estimated-date overrides are injected as the `invoiceControls` run param at render time |
| `invoiceAnnotations` | no | string[] (`ar` \| `ap`) | names the AR/AP sides whose per-invoice note text and confirmed flag are injected as the `invoiceAnnotations` run param at render time |

**Reserved — the platform owns these.** The field is real and live; it is just not the document's to set. Authoring one fails with `ABBY_METADATA_KEY_RESERVED`:

- `metadata.id` — the resource's own UUID, assigned by the platform; a document does not name it
- `metadata.callable` — derived at install from spec — a callable JSON API is recognised, not declared
- `metadata.writes` — derived at install from the declared dependency permissions
- `metadata.mime` — a File's format is spec.mimeType
- `metadata.settings` — declare the settings JSON Schema as the document's root settings: block
- `metadata.params` — declare filter-bar parameters as spec.params
- `metadata.cache` — declare the output-cache policy as spec.cache: { enabled, ttl }
- `metadata.dependencies` — declare reachable resources as spec.dependencies
- `metadata.base` — the bundle-relative sibling-resolution root, resolved at install
- `metadata.bundlePath` — the bundle-relative serving path, resolved at install
- `metadata.distFolderId` — the materialized dist folder's id; the server records it as state.distFolderId
- `metadata.homeId` — the default view's resource id; the server resolves metadata.home into state.homeId
- `metadata.excluded` — remove it; listing is declared with listable: false
- `metadata.status` — the server-owned publish lifecycle, moved by the install and publish paths; a resource's own version goes in metadata.version
- `metadata.auth` — an external App's OAuth client is spec.auth
- `metadata.entry` — stamped at install from spec.entry
- `metadata.file` — stamped at install from the Constants spec
- `metadata.fileRef` — stamped at install from spec.fileRef
- `metadata.values` — stamped at install from spec.values

**Retired — the concept is gone.** Something else carries the fact now. Authoring one fails with `ABBY_METADATA_KEY_RETIRED`:

- `metadata.dist` — removed — declare dependencies: [{ ref: folder:native:<name>, as: out, permission: write }] and write through the handle
- `metadata.packages` — removed — membership and order are now set in Report Settings
- `metadata.packageOrder` — removed — order is now set in Report Settings alongside membership
- `metadata.visibility` — removed — use listable: false to keep a resource out of listings (it is not an access control)
- `metadata.cacheEnabled` — moved — declare spec.cache: { enabled, ttl } instead
- `metadata.ttl` — moved — declare spec.cache: { enabled, ttl } instead
- `metadata.analysis` — removed — the reporting period reaches a report as injected run params, not a per-report adapter declaration
- `metadata.editable` — removed — persist adjustments in a database:jsonb collection the bundle declares as a dependency
- `metadata.periodRole` — removed — period and package identity is a tag: is:period / is:package
- `metadata.routes` — removed — v1 has no routes table; author each extra page as its own <name>.html file

`runtime_status` (active|missing_settings|missing_dependency) is computed too. Secrets never live in this document — they live in the encrypted settings blob.

**`metadata.tags` — classification.** Purpose is a tag, never a kind or a type. Write `is:report` with no space after the colon, or quote `"is:report"` — YAML `is: report` is a mapping. Selectors use `kind:type:tag=is:report` (AND several with `&`). `abbycli init --tags` accepts the authored `is:` values, `for:<value>`, and bare search keywords.

| Tag | On | Meaning | Authored? |
| --- | --- | --- | --- |
| `is:report` | Script | a report, with host Print/PDF + Excel for declared formats. Default `init` Script tag; untagged renderable Scripts can also use the viewer fallback | yes |
| `is:api` | Script | callable, non-rendering API (`init --tags is:api`; declare spec.methods) | yes |
| `is:extension` | Script | tenant Script hung under an installed `app:native`. `abbycli init --kind=script` always writes this; required for the website's Install extension dialog. Combine with `is:report` (`--kind=script --tags is:report`) for a tenant report the App's Report Settings can put in a package | yes |
| `is:external` | App | externally hosted app (`app:external`) | yes |
| `is:corpus` | Folder | searchable knowledge folder | yes |
| `is:coa` | File | chart of accounts (`file:json`) | yes |
| `is:folder` | App | App that declared folder/file members — Documents treats it as a cabinet | platform stamps |
| `is:period` | Folder | reporting month in an archive | platform stamps |
| `is:package` | Folder | capture / scenario folder — the close unit | platform stamps |
| `is:issued` | Folder | the month's official copy (added by the issue action, never at capture) | platform stamps |
| `is:snapshot` | File | frozen report capture (legacy; new filings are `file:rpt`) | platform stamps |
| `is:manual` | File | manually saved knowledge fact | platform stamps |
| `is:extracted` | File | knowledge fact extracted from a document | platform stamps |

Reserved prefixes besides `is:`: `for:<value>` (purpose, e.g. `for:wip`) and `period:YYYY-MM` (on a filed statement row — not on a folder). A filed statement also carries `is:<report-name>` (`is:wip`, `is:balance-sheet`). A bare name (`financials`) is a search keyword.

**`policy` — the closed root block.** An unlisted key fails validation; declaring the same field here and at its legacy `metadata.*` address is `ABBY_POLICY_DUPLICATED`:

| Field | Type / values | Meaning |
| --- | --- | --- |
| `permissions` | verbs, or custom verbs / aggregates | what may be done to this resource; omit → the kind's default. Canonical address for the legacy metadata.permissions |
| `exports` | `app` \| `tenant`, default `app` | how far this resource may be injected as a dependency — the provider-side dual of `spec.dependencies`. Canonical address for the legacy metadata.exports |

**`spec.params` vocabulary** — root must be `type: object`. Both lists are closed; an unregistered keyword or `x-*` annotation is a validation error, **not** an ignored annotation:

- keywords: `$comment` `additionalProperties` `const` `default` `description` `enum` `exclusiveMaximum` `exclusiveMinimum` `format` `items` `maxItems` `maxLength` `maximum` `minItems` `minLength` `minimum` `not` `oneOf` `pattern` `properties` `required` `title` `type`
- annotations: `x-filter-by` `x-hidden` `x-order` `x-type` `x-view`

**Output formats:**

- root `render` keys: `html` `pdf` `excel` (legacy root `output` is accepted with a warning)
- `metadata.formats` accepts: `json` `table` `html` `pdf` `excel` `xlsx`
- `xlsx` and `excel` are the same format; `metadata.formats` takes either, but the `render` key must be `excel`.

**Dependency ref rule:** the pinned manifest lists `kind:name` or `kind:type:name` (wildcards: name-or-tag-scoped). **`abbycli check` requires the full `kind:type:name`**, with only a whole-name `*` scope. This explicit-type convention avoids ambiguous two-part resolution. Current platform releases also support name-prefix and tag scopes that this CLI does not yet accept.

**Canonical spellings** — replace the legacy form with the canonical one:

- `kind: HTTP` / `type: restful` is legacy — use `kind: Network` / `type: http`.
- `kind: Document` / `type: folder` is legacy — use `kind: Folder` / `type: native`.
- `kind: Document` / `type: period` is legacy — use `kind: Folder` / `type: native`.
- `kind: Document` / `type: package` is legacy — use `kind: Folder` / `type: native`.
- `kind: Document` / `type: report` is legacy — use `kind: File` / `type: snapshot`.
- `kind: Document` / `type: ` is legacy — use `kind: File` / `type: `.
- `kind: FS` / `type: folder` is legacy — use `kind: Folder` / `type: native`.
- `kind: FS` / `type: file` is legacy — use `kind: File` / `type: `.
- `kind: Memory` / `type: corpus` is legacy — use `kind: Folder` / `type: native`.
- `kind: Memory` / `type: manual` is legacy — use `kind: File` / `type: md`.
- `kind: Memory` / `type: extracted` is legacy — use `kind: File` / `type: md`.
- `kind: Memory` / `type: ` is legacy — use `kind: Folder` / `type: native`.
- `kind: Integration` / `type: external` is legacy — use `kind: App` / `type: external`.
- `kind: Integration` / `type: ` is legacy — use `kind: App` / `type: native`.
- `kind: Report` / `type: ` is legacy — use `kind: Script` / `type: javascript`.

**Contract error codes:**

These are the pinned manifest's codes, with obsolete meanings corrected below. They are not an exhaustive list of CLI findings or newer server codes. Use the actual finding's code, path, message and hint; local template, params and method checks may emit additional codes.

- `ABBY_APP_ROUTES_REMOVED` (error): An App declares spec.routes.
- `ABBY_BROWSER_DEP_COUNT` (error): A script:puppeteer declares other than exactly one browser:* dependency, which picks the Studio it runs on.
- `ABBY_BROWSER_EFFECT_MISSING` (error): A script:puppeteer declares no spec.effect, or one other than read or write.
- `ABBY_BROWSER_NESTED` (error): A script:puppeteer depends on another script:puppeteer. A browser script cannot call a browser script.
- `ABBY_BROWSER_NETWORK_EMPTY` (error): A script:puppeteer declares no spec.browser.network.allow, an empty one, or the site `*`. It must list the sites it loads.
- `ABBY_BROWSER_SECRET_SETTING` (error): A script:puppeteer declares a format: password setting. Settings travel to the Studio machine in the clear until sealed secrets exist.
- `ABBY_BROWSER_SYNC_CALL` (error): A server Script calls a script:puppeteer dependency directly or asks it for output. A browser script runs on an Abby Studio machine: use start, then status.
- `ABBY_BROWSER_WRITE_DEP_READ_EFFECT` (error): A script:puppeteer declares effect: read but holds a write or delete dependency. Declare effect: write.
- `ABBY_CAPABILITY_REGISTRY_MISMATCH` (error): A V1Published Runtime Registry registration and Manifest capability differ. Server startup fails.
- `ABBY_CAPABILITY_UNAVAILABLE` (error): The selected resource's actual Kind/Type lacks a callable Runtime resolver at the v1 api location.
- `ABBY_CONTAINER_NOT_EXECUTABLE` (error): A container (App, Folder) declares an executable field — spec.entry, returns, params, cache, dependencies, or a root output block. Move the executable half into a child Script and point metadata.home at it.
- `ABBY_CONTRACT_INVALID` (error): The server's compiled Contract is internally invalid, including an invalid capability location set. Server startup fails.
- `ABBY_DEPENDENCY_ALIAS_DUPLICATE` (error): Two dependencies in one App use the same as handle name.
- `ABBY_DEPENDENCY_AS_RESERVED` (warning): A dependency's as handle is a name ctx already defines (req, params, tenant, user, resources, this, fs).
- `ABBY_DEPENDENCY_MUST_BE_CONCRETE` (error): A dependency is wildcard, selector-shaped, empty, or otherwise not kind:name / kind:type:name.
- `ABBY_DOCUMENT_KEY_UNKNOWN` (warning): An unknown document root key warns locally because the CLI snapshot can lag the platform; the platform rejects unknown root keys as errors.
- `ABBY_HOME_NOT_A_DESCENDANT` (error): metadata.home does not name an openable descendant of the container: not a canonical ref, naming another container, resolving outside the container's own subtree, or authored on a kind that has no home.
- `ABBY_HOME_REQUIRED` (error): A native App with two or more reports or pages declares no metadata.home. With several, which one opens is the author's choice; with one Abby opens it, with none it shows the App home.
- `ABBY_KIND_NON_CANONICAL` (error): v1 metadata authors legacy HTTP/restful rather than Network/http; the explicit migrate command can rewrite it.
- `ABBY_KIND_UNSUPPORTED` (error): A ResourceDoc Kind is not declared by the v1 Contract.
- `ABBY_LAUNCH_URL_REQUIRED` (error): An external App declares no metadata.launchUrl. An external app is reached at the vendor, and that URL is the only entry it can declare.
- `ABBY_LEGACY_HTTP_REWRITTEN` (warning): Emitted only by explicit source migration after HTTP/restful has been rewritten.
- `ABBY_LINK_URL_INVALID` (error): A Link's spec.url is not an absolute https URL with a host and no embedded credentials.
- `ABBY_LINK_URL_REQUIRED` (error): A link:external declares no spec.url. A Link is its destination; without one there is nothing to open.
- `ABBY_METADATA_KEY_RESERVED` (error): The document authors a metadata key the platform owns — an install-time stamp or a server-assigned value. The message names the real source.
- `ABBY_METADATA_KEY_RETIRED` (error): The document authors a metadata key that no longer exists. The message names what carries the fact instead.
- `ABBY_METHOD_KEY_RETIRED` (error): A method authors name: or file:, both retired by entry:.
- `ABBY_METHOD_KEY_UNKNOWN` (error): A method authors a key the entry shape does not declare.
- `ABBY_METHOD_NAME_INVALID` (error): A spec.methods key is not a usable export name.
- `ABBY_METHOD_NOT_EXPORTED` (error): A declared method has no top-level export in the file it resolves to.
- `ABBY_METHOD_PAGE_SLUG_COLLISION` (error): A method slug collides with a bundle page slug, so the method would shadow the page at serve time.
- `ABBY_METHOD_PARAM_RESERVED` (error): A declared or route-bound parameter uses a name the host owns (_route, or a credential-shaped key).
- `ABBY_METHOD_ROUTE_DUPLICATE` (error): Two method routes have the same shape, so one address would mean two entry points.
- `ABBY_METHOD_ROUTE_INVALID` (error): A method route does not parse as `VERB /path`.
- `ABBY_METHOD_ROUTE_WILDCARD_POSITION` (error): A route wildcard appears somewhere other than the last segment.
- `ABBY_METHOD_SLUG_INVALID` (error): A method's key does not derive to a legal address segment.
- `ABBY_METHOD_SPEC_KEY_REFUSED` (error): A method declares an executable spec key that cannot mean anything on an entry point.
- `ABBY_OUTPUT_DUPLICATED` (error): The document declares both root `render:` and the legacy root `output:`.
- `ABBY_OUTPUT_IN_SPEC` (error): Historical code, no longer emitted by this CLI. spec.output is legal and describes main() JSON; the render mapping belongs at root render.
- `ABBY_OUTPUT_RENAMED_RENDER` (warning): Root `output:` was renamed `render:`; the old spelling is still accepted and folded onto render.
- `ABBY_PARAMS_KEYWORD_UNSUPPORTED` (error): Params uses an unregistered JSON Schema keyword or x-* annotation.
- `ABBY_PARAMS_ROOT_NOT_OBJECT` (error): The Params Schema root does not declare type: object.
- `ABBY_PARAM_TWO_OPTION_SOURCES` (warning): A params property declares x-type and enum/oneOf; x-type wins.
- `ABBY_PARAM_X_MULTIPLE_REMOVED` (error): x-multiple was removed; type: array is a multi-select.
- `ABBY_PERMISSION_AGGREGATE_INVALID` (error): A declared aggregate is not named <noun>:<verb> (a bare base verb is legal only when it redefines a container's own cascade), grants something that does not end in a verb or lies outside the declaring bundle, expands into itself, or is named for a non-mutating verb while granting write/delete.
- `ABBY_PERMISSION_DECL_INVALID` (error): A policy.permissions entry is malformed: an empty or non-lower-case name, a duplicate, a custom verb on a native resource, or wording declared for a base verb.
- `ABBY_PERMISSION_INVALID` (error): A dependency permission is not one of read, write, delete, exec. There is no admin dependency verb.
- `ABBY_PERMISSION_NAME_COLLISION` (error): An aggregate's noun is also the name of a child resource, so one string would address two different things.
- `ABBY_POLICY_DUPLICATED` (error): The same access half is declared both as policy.permissions/policy.exports and at its legacy metadata address. The legacy spelling is still accepted; declaring both is not.
- `ABBY_REF_AMBIGUOUS` (error): More than one artifact-local or caller-visible current resource matches (kind,name) for either a two- or three-part Ref.
- `ABBY_REF_NOT_FOUND` (error): No artifact-local or caller-visible remote resource matches a Concrete Ref; forbidden resources also map here.
- `ABBY_REF_TYPE_MISMATCH` (error): A three-part Ref's declared type differs from the one uniquely selected (kind,name) resource.
- `ABBY_RESOURCE_NAME_DUPLICATE` (error): Two siblings under the same parent share a slug, including across kinds. Address segments are kind-agnostic, so rename one of them.
- `ABBY_RESOURCE_PATH_DUPLICATE` (error): Multiple declarations resolve to the same metadata/resource path.
- `ABBY_RESOURCE_PATH_INVALID` (error): A child, entry, or Document route path is missing, unsafe, escapes its bundle directory, or does not identify the required file.
- `ABBY_RESOURCE_SCHEMA_INVALID` (error): A required field, field type, or other Contract-defined resource-shape rule is invalid and no more specific code applies.
- `ABBY_RESOURCE_TREE_CYCLE` (error): children[].path creates a cycle in the resource tree.
- `ABBY_SCOPE_INVALID` (error): spec.scope must be `tenant` (the default) or `user`. It decides whether the signed-in principal is part of the output-cache key, so an unrecognised value is rejected rather than defaulted to the wider cache.
- `ABBY_SCRIPT_SYNTAX_INVALID` (error): A declared App JavaScript entry cannot be parsed or compiled.
- `ABBY_SETTINGS_SCHEMA_IN_SPEC` (error): The settings JSON Schema is declared as spec.settingsSchema; in v1 it is the document's root settings: block.
- `ABBY_SPEC_METHODS_UNSUPPORTED` (error): spec.methods was authored on a Kind whose operations are the platform's: they are the capability's published action table, implemented once for every instance, not a per-document declaration.
- `ABBY_SPEC_RETURNS_RENAMED` (warning): `spec.returns` was renamed `spec.output`; the old spelling is still accepted and folded onto spec.output.
- `ABBY_SYNTAX_VERSION_UNSUPPORTED` (error): A root or child ResourceDoc top-level version is outside the target syntax.supported range.
- `ABBY_TARGET_CONTRACT_UNSUPPORTED` (error): The target contractVersion is outside the client's supported wire-protocol range.
- `ABBY_TARGET_MANIFEST_INVALID` (error): The target responds but its Manifest is absent, malformed, or fails its declared JSON Schema.
- `ABBY_TARGET_UNREACHABLE` (error): DNS/TLS/timeout/transport failure while contacting the target API.
- `ABBY_TIMEOUT_RANGE` (error): A Script's spec.timeout is outside its type's range: 1s to 120s on script:javascript (the QuickJS cap), 1s to 3600s on script:puppeteer (the task's whole deadline, waiting and running).

