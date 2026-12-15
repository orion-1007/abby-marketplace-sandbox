---
description: "Run abbycli, the command surface for Abby App/Report bundles — signing in, the init/check/test/preview/publish loop, every command and flag, and what each exit code means. Use whenever you need to run abbycli, or the user asks to scaffold, validate, test, preview or publish an Abby report or app (\"build me a new WIP report that expands these subtotaled rows\", \"make a report like our AR aging but grouped by project\"), or to change one already in the organization (\"add a column to the People app\") — even in an empty project directory with no local file to reference, which is the normal starting state, not a reason to ask the user for one."
---

**Bundled executable (Bash):** `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli"`.
Use this exact path for every Abby command, including login. Reference chapters
use `abbycli` as shorthand for this executable; keep their arguments unchanged.
Do not depend on PATH, aliases, or variables set in a previous shell call.
After a plugin reload, load this skill again to get the current executable path.
If it is missing or cannot run, report a plugin installation failure.
Do not fall back to a separately installed CLI.

# Driving abbycli

An Abby App/Report is a bundle that renders as a report or an app inside Abby.
New work is written in the v2 form: TypeScript, a `main.ts` / `main.tsx` that
declares itself with `export const metadata` and has no `metadata.yaml`. An
existing project in the v1 form (`metadata.yaml` + `main.mjs`) is edited as it
is; "Which form" below is the rule. You build it by running **`abbycli`**, which ships inside this
plugin. Use the bundled executable path and shell tool supplied by this skill.
Do not tell the user to install anything.

`abbycli` is a single binary: no companion app, no background process. It parses the
command, runs it in-process, streams progress to stderr and prints the result. Run it
from the project directory, or pass `--dir` to name one.

**The complete command surface is at the bottom of this file.** Read it there instead
of running `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" --help` or `<command> --help` — that costs a round trip and tells
you less. The one thing it defers is `resource find`'s full filter set, which the
`resources` skill owns.

## Before anything else: the session

Every server-touching command needs a signed-in session. **Exit code `4` means not
signed in**, and the command says so: `abbycli: not signed in: run abbycli login`.
Sign the user in yourself, then re-run whatever returned the `4`:

```
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" login
```

On a desktop with a browser, `login` opens the user's browser and waits up to
4m30s for the callback. Tell the user to finish signing in there and give the
command a five-minute timeout.

In Cowork, remote shells, or a sandbox without a browser, `login` prints a link
and returns immediately. With `--json`, `{ "status": "pending", "url": ... }`
means authorization is still needed, not that the user is signed in:

1. Give the link to the user. Ask them to open it in their own browser and finish
   Abby sign-in and authorization. Never ask them to paste a password.
2. The Abby page shows a single-use `code#state`. Ask the user to copy it back
   into this conversation. It is bound to this sandbox's PKCE verifier and
   expires ten minutes after authorization.
3. Submit it through the same bundled executable:
   `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" login --code '<code>#<state>'`.
4. On successful completion, re-run the original command. Verify the reported
   identity and deployment before reading resources.

Use `login --no-browser` to force this flow when automatic browser detection is
wrong. Keep the complete `code#state` in one quoted argument. A missing pending
login (for example, after the sandbox restarts), an expired request, or a code
from another sign-in requires starting `login` again. When the clipboard is
unavailable, the user can select and copy the full code manually.

Automatic sign-in from `test`, `preview`, or `publish` can also return exit code
4 with a pending sign-in link. Complete that flow, then retry the original
command. Saved credentials are reusable only while the same sandbox home and
machine identity remain available; do not promise persistence across Cowork
sessions until verified in that host.

Do not pass `--base-url` unless the user explicitly names the environment. The
plugin's binary already targets its intended deployment. Never use or suggest
`--headless` for this workflow: it prompts for a password. `--json` is available
for machine-readable results.

Signing in does not require authoring access on current deployments. **Creator
Access** is a separate grant checked on the publication path; its internal slug
remains `developer_access`. A `creator_access_required` refusal needs an
administrator to grant that access. Resource permissions and OAuth scopes still
apply separately. Do not diagnose a read or login failure as missing Creator Access.

**`test`, `preview` and `publish` can start this same sign-in themselves** when no
session exists — they wait on the same 4m30s browser redirect. Give any of them the
5-minute timeout too, or make sure the session is live before you run them.

**Never run `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" update`** — this binary is the plugin's own copy;
the plugin decides its version, and replacing it in place leaves the two disagreeing
until the next plugin update overwrites it.

## Which form: v2 for new work, v1 where it already is

- **A new project is v2.** `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --v2` writes one TypeScript
  Script: `main.tsx` with the declaration (`export const metadata`),
  `main(ctx, params)` and its root `Page`. `--v2 --tags is:report` writes a
  report instead, as an App root: the report (`src/<name>/main.ts` plus a template
  page at `app/page.html`) beside the Constants resource its `division` param takes
  its options from (`src/<name>-divisions/`, placeholder options to replace). v2 is also
  what `init` writes with no form flag, where a bare `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name>` is the
  report; pass `--v2` anyway, because `ABBY_INIT_SYNTAX=v1` or
  `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" settings set init-syntax v1` on the user's machine turns the default
  back to v1.
- **A project that is already v1 stays v1.** A Script with a `metadata.yaml`
  beside a `main.mjs` that takes `(params, ctx)` is v1, and so is whatever
  `init --from` cloned in that form, which is most of what a deployment holds
  today. Change it in place, `metadata.yaml` keys and `.mjs` code, and ship it the
  way it shipped before. Do not rewrite it in TypeScript or move its declaration
  unless the user asks. `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" migrate` only moves a declaration between
  `metadata.yaml` and the entry file; it does not turn `.mjs` into TypeScript.
- **Never both in one resource.** A `metadata.yaml` beside `export const
  metadata` is `ABBY_METADATA_DUPLICATED`. An App container and non-code
  resources (a database, a file) keep their `metadata.yaml` in either form.
- **Shapes `--v2` does not scaffold** are an extension (`--kind=script`), a
  Folder (`--kind=folder`), a browser script or site (`--type`) and an API
  (`--tags is:api`). `init` writes those in v1; keep the form it wrote.
- **A v1 example read for a v2 project** (most of `~/.abby/examples/`, and what
  you download, is v1) carries over: the keys and the `ctx` calls are the same.
  Write the `metadata.yaml` keys in `export const metadata` and the functions as
  `(ctx, params)`.

## The loop

```
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --v2                                 # new project: one main.tsx under ~/.abby/apps/<name>
# "${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --v2 --tags is:report              # …or a report: an App root, src/<name>/main.ts + app/page.html
# "${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --v2 --dir .                       # or create ./<name> in the current folder
# an existing project: no init — edit it in the form it is in
…edit the project…
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check           # offline: metadata, dependencies, bundling, JS syntax
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" test            # run against live data, no draft, no browser
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" preview --open  # stage a personal draft, open it in the browser
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" publish         # activate that draft into the user's My Apps
```

**`preview` and `publish` install an App.** They take a project that is one
Script declared in code with no `metadata.yaml` (what `init --v2` writes without
`--tags is:report`): it is packaged inside an App that opens it as its home, so it
lands in My Apps. They also take an App project: an existing v1 app
(`--kind=app`: an App root with a child Script), and the v2 report, whose App root
holds the report and the options of its `division` param. `--kind=script` and
`--kind=folder` have no draft lane, and neither does any Script tagged
`is:extension`, however it is declared — install them onto an existing App:

```
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources install ~/.abby/apps/<name> --parentId <app>
```

Do not pass `--scope`. The extension inherits the target app's workspace;
its declared resources belong to the extension, not the host manifest. `--scope` with `--parentId` is a usage error.

**Scaffold `--v2` whenever the user should be able to open the result from My
Apps.** When it later needs a second resource (a store, another Script), give
it an App root as `~/.abby/examples/app-jsonb-v2` does: `metadata.yaml`
(`kind: App`) with the Script under `src/<name>/`. `--kind=script` is an
`is:extension` Script hung under another App. The website's Install extension dialog refuses a zip that is not tagged
`is:extension`.

- **An extension is `--kind=script`**, always tagged `is:extension`. Do not
  preview or publish it. Install it with the command above.
- **An extension report is `--kind=script --tags is:report`** →
  `tags: [is:extension, is:report]` with the report formats. It opens in the
  report viewer and, because it declares `pdf` and `excel`, the App's Report
  Settings can put it in a close package. Copy
  `~/.abby/examples/extension-report`.
- **A report is `is:report`.** The viewer supplies Print/PDF and Excel for the
  declared formats. Untagged renderable Scripts can also use its fallback;
  see `reports` for tool-screen behavior. Do not build export controls in the script.
- **`init` defaults to `~/.abby/apps/<name>`.** Pass `--dir` to create
  elsewhere. `check` / `test` / `preview` / `publish` find a project by name
  (`~/.abby/apps/<name>`), by `--dir`, or by walking up from the working
  directory for `metadata.yaml` or an entry file that declares itself in code.
- **`check` is offline and fast — run it after every edit.** Its errors carry a
  file, line and column. Read them instead of guessing.
- **`test` before `preview`** when the report reads real data: it executes against
  the live source without persisting anything.
- **Always run `preview --open`.** Without the flag it only prints the link and the
  user has to open it themselves. See below — the flag is not optional politeness.

Two steps sit outside this file, and both are a command you run rather than a
document you go find:

- **Before `init`, look for work that already exists** — `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources find -q
  "<topic>"`, then `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources get <target>` or `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" download <id>`. Starting
  from the deployment's own report beats starting from a blank project, because it
  carries their real cost codes and table names. Run this search **before** asking
  the user where an "existing" report lives or telling them the project directory
  is empty — a new project starting empty is normal, not a sign there is nothing to
  build from, and a request phrased in spreadsheet terms ("expand the hidden
  subtotaled rows") is still a request to search the deployment, not to locate a
  local file.
- **While editing, the bundle syntax is the specification** — `metadata.yaml` keys
  (the same keys in `export const metadata`), dependency refs, parameter schemas,
  output formats. See "Where the syntax contract
  lives" below.

Add `--json` to any command when you want to parse the result rather than read it.

Exit codes: `0` ok · `1` runtime · `2` usage · `3` validation/task failed ·
`4` not signed in · `6` task canceled/server timeout · `8` deferred `needs_action`.

Exit code `8` is reserved for a task's `needs_action` status; human-action tasks
remain deferred (DEV-2895). A server-reported `needs_action` exits 8 without a
resume flow. Code `4` always means the CLI is not signed in. A task needing human action must never use `4`, and
must not trigger CLI login as its recovery action (DEV-2886).

## Uninstall: obtain user confirmation before execution

**Never add `--yes` to uninstall by default.** Before invoking
`resources uninstall`, resolve the intended targets and show the user the
current environment, scope, resource names, types, IDs, and total target count.
Include the subtree resource count (selected roots plus all descendants, including
unlisted resources) in the confirmation.
Ask whether to uninstall those specific resources, then stop and wait for a
separate user reply confirming that list. The initial delete request is not
this confirmation, including a request to create a test resource and delete it
or to clean up resources created during this task.

Only after the user confirms the displayed targets may you run uninstall with
`--yes`. Approval covers that list only; if the targets or environment change,
show the revised list and ask again. If the user declines, do not uninstall.

`--yes` carries the user's confirmation into a non-interactive tool call; it
is not a convenience flag for the agent to choose. Stdin and `--json` require
`--yes`, so obtain user confirmation in the conversation before using either.
If a CLI prompt or refusal is encountered, show it and wait for the user; never
automatically retry with `--yes`, pipe `yes`/`y`, or answer the prompt yourself.

## Script/Folder extensions: a separate lifecycle

For `script:puppeteer`, load the `browser` skill: check locally, install into the
Browser app or personal space, call it, then follow its task to the result.
Browser scripts have no local `test`, `build`, `preview` or `publish` step.
The local test loop below is for QuickJS scripts.

`--kind=script` and `--kind=folder` do not shrink the App loop — they replace
it entirely. There is no draft, no `preview`, no `publish`; `resources
install` is the whole lifecycle, from first ship to every edit after.

```
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --kind=script                     # always tagged is:extension
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --kind=script --tags is:report    # …or an extension REPORT (package-eligible)
…edit the project…
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check                                         # offline
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" test [--parentId <app>]                       # see below — often required
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources install <path> --parentId <app>     # ships it — this IS the publish step
…edit more…
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" test [--parentId <app>]
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources install <path> --parentId <app>     # same command again — this is how you iterate
…done with it…
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources uninstall <extensionId> --yes       # only after the user confirms this target
```

- **Placement and ownership are separate.** Install a root `Script` under
  `app:native` with `--parentId`; keep its `is:extension` tag for the website.
  The server stamps that tag and host origin. On deployments with DEV-2802,
  the extension is an independent install unit: its declared children carry
  the extension ID as `bundleId`, although the root itself keeps `bundleId:
  null`. The host owns placement, not the extension's data. Never author these
  server-owned IDs. `--scope` with `--parentId` is a usage error.
- **A Script extension may declare children on a supported server.** Put its
  `database:jsonb` store and optional save Script beneath the extension root;
  declare each in root `children`. Do not change the root to App merely to add
  storage: App creates a separate application. Read the extension-store layout
  in the `syntax` skill's dependencies chapter and confirm the target has
  DEV-2802 before relying on provisioning.
- **A directory install sends source text, not a package.** `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli"
  resources install <dir> --parentId <app>` reads every file as text; a
  binary asset anywhere in the project (a `.png`, an `.xlsx`) fails the whole
  install instead of silently mangling it. Run `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" build` first and
  install the zip it writes (`"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources install <dir>.zip --parentId
  <app>`) whenever the project has one.
- **Reinstall identical bytes to retain IDs and data.** On DEV-2802 servers,
  changed bytes under the same version are refused when the extension owns or
  declares a store, including an incomplete first install. Increment
  `metadata.version` before shipping an edit. Do not rename the extension or
  store to bypass a refusal: that changes identity and can orphan saved data.
  The release/v1.0.0 backport refuses removing an existing JSONB store from the
  manifest. It does not supply version/data restoration; do not promise that
  activating an old version restores the database.
- **`test --parentId` exercises host imports, not store installation.** Use it
  to simulate access to the host's private dependencies. It does not provision
  newly declared children or establish durable writes; method writes are
  clamped in the test lane. Validate persistence after installation in local
  or dev: call the save endpoint, load the result, reinstall identical bytes,
  and load again. If a local store cannot resolve during `test`, do not move
  it into the host or broaden `exports` merely to make that test pass.
- **Own stores stay private by default.** Declare `policy.exports: app` on
  the store. The extension and its children can import it and the verified
  host's members; host and sibling extensions cannot import the store. Own
  matches precede host matches. Resource grants and declared verbs still
  apply. Use a separate save Script when it needs a separate resource grant;
  `spec.methods` only adds endpoints and does not create resources.
- **An incomplete install is a failure with a saved root.** If the server
  returns `ABBY_EXTENSION_INSTALL_INCOMPLETE` and `resource.id`, record the ID
  and retry the identical artifact to finish provisioning. Do not count it
  as accepted, mint another identity, or replace the artifact under that version.
- **Starting from an existing resource (`init --from`) keeps its name.**
  Developing the clone as your own personal Script is fine — different scope,
  never a collision. But installing it **as an extension of the same app the
  source lives in** (or anywhere already holding that identity) is refused —
  an extension may not adopt an identity that already belongs to an installed
  bundle. Edit `metadata.yaml`'s `name` first if that is genuinely what you're
  building; `init` has no flag for this.

## Start from a worked example

When one is close to what the user wants, read it first: `app-foundation`,
`app-jsonb`, `app-sqlserver`, `app-template`,
`extension-report`, `todo`. They are synced to `~/.abby/examples/` on every `abbycli` invocation —
content-hash checked, so it never blocks a command.

`app-template-v2`, `app-dependencies-v2` and `app-jsonb-v2` are the same three
bundles in the Syntax v2 form: TypeScript, the declaration in the entry file, ctx
first. Each builds the same bundle as its original. For a new project read the
`-v2` one; read the original when the project you are editing is v1.

`~/.abby/examples/balance-sheet/` is different: it is the signed-in deployment's
**own Balance Sheet report**, downloaded after `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" login` and re-checked once
a day against the server's bundle hash. It appears after the first login and goes
away on `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" logout`. Start any
financial statement from it — it is the exact computation the deployed statements
use, so a derivative ties to them — and run `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" examples refresh` when you
need it re-pulled now. Never edit it in place; the next sync replaces it.

One dependency does not travel: its `file:json:coa` (the account → statement-line
mapping) is exported to its own bundle only (`exports: app`), so a report outside
that bundle passes `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check` and then fails `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" test` with
`permission denied: file:json:coa`. Package the user's own mapping file in the new
project (a `File` child, declared as a dependency) or have an administrator export
the deployment's CoA tenant-wide. `script:javascript:wipadj` and the database are
tenant-exported and resolve as declared.

A resource downloaded with `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" download <id>` lands under
`~/.abby/cache/<slug>/`. When its live version was previewed from TypeScript and
you may change it, that is the project source as its author wrote it; otherwise it
is the compiled bundle, and the download says which modules were compiled. Read
access is enough for the compiled bundle; you do not need to be able to run it, except
for an app inside a multi-app bundle. `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --from <id>` takes the source
the same way. Open
both kinds of path as references. **Do not copy one wholesale into a new project.**
When the user wants that resource itself changed, not a new one built from it,
follow the next section instead.

## Changing an app that is already in the organization

The CLI never writes to an organization app. That is deliberate: an AI edit
cannot reach everyone before a person has looked at it. Changing one is still a
normal, supported request: build the change as a personal working copy, publish
it to My Apps, and the user publishes it to the organization on the Abby
website. Do not tell the user it cannot be done, and do not rename it into a
separate app.

1. Find it: `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources find -q "<name>"` → its id.
2. Clone it: `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --from <id>`. Keep `metadata.name` exactly as
   cloned. The organization matches the update to its app by that name; a
   renamed copy becomes a second app.
3. Edit, then raise `metadata.version` (equal reinstalls, higher upgrades,
   lower is refused).
4. `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check` → `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" test`. A clone made with `--from` tests at the
   organization app's own position with its real data. Check the numbers here.
5. `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" preview --open` → `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" publish` (My Apps).
6. Tell the user the last step is theirs, on the website: open the app from
   My Apps, then the **⋮** menu at its top right → **Publish to organization…**.
   Not the **⋯** on the My Apps list: that only offers **Share to
   organization…**, which makes a second copy. The organization already has
   an app of that name, so this updates it in place (its id, data and access
   stay) and removes the personal copy. It needs organization write access
   (`organization_resources:write`) and Creator Access; a user without them
   asks an administrator, or hands the project to someone who has them.

Expect the personal copy in My Apps to show little or no data: it cannot reach
what the organization app keeps to itself (its own stores, `exports: app`
dependencies). That is not a failure; step 4 already checked the numbers. Do
not enter data into the personal copy: publishing over the organization app
refuses a copy that holds data of its own.

Not a way to change it: installing the clone as an extension of the same app
(refused, same identity).

## What is the user's call, not yours

Publishing is staged deliberately:

- `preview` only stages a draft in the user's personal space — safe, reversible.
- `publish` puts it in their own My Apps — at an address fixed by `metadata.name`
  the first time, which is why a first publish waits for them to confirm it.
- Reaching the **organization** is a separate, separately-gated step the user
  takes on the website (open the app from My Apps → **⋮** at its top right →
  **Publish to organization…**).
  `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" publish_org` only prints a warning — there is no CLI surface for it.
  For an app already in the organization, see the section above.

Prepare all of it and show them the preview. **Let them decide what goes live.** You
act as that user and can never exceed their permissions.

## Where the syntax contract lives

Resource kinds, dependency refs, parameter schemas, output formats, HTML templates —
that is the **`syntax` skill**, in this same plugin. It combines the pinned
contract, local checker limits and maintained runtime guidance. The target can
be newer than this CLI. Read its `compatibility.md` for known differences;
neither generated guidance nor a clean offline check proves server acceptance.

This skill is how to drive the tool. That one is what a bundle may contain.
How a report is *shown* — report classification, viewer fallback and host PDF/Excel
controls; do not put Print/Export in the script — is the `reports`
skill.

---

# Command reference

## Output & scripting

- Human output by default; pass **`--json`** for a machine-readable result on
  stdout (progress logs always go to stderr, so `--json` stdout stays clean).
- **Exit codes:** `0` ok · `1` runtime error · `2` usage error · `3` validation
  failed (`check` / `test` / `preview` / `publish`) · `4` not logged in · `6`
  task canceled/server timeout · `8` task `needs_action` (human-action support deferred).

## Global flags (accepted by every command, in any position)

| Flag | Meaning |
| --- | --- |
| `--json` | machine-readable output |
| `--base-url <url>` | override the compiled-in API base — **do not pass this** unless the user named a server |
| `--dir <path>` | project directory (`init`: parent of the new project). Omit to detect from cwd or `~/.abby/apps/<name>` |

`-h`/`--help` and `-v`/`--version` are **not** position-independent like the three
above: they only work as the very first argument (`"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" --help`, `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" -v`).
Placed after a command they are not a recognized flag — Go's flag parser rejects
them and the command exits `2` as a usage error, not usage/version output.

## Commands

### Scaffold

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> --v2 [--tags is:report]             # new work
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name> [--kind=app|folder|script] [--from <resource>]
                    [--v1|--v2] [--tags <tag>[,<tag>]|none]
                    [--with <ref>[,<ref>]] [--dir DIR] [--force]
```

| flag | |
| --- | --- |
| `--kind` | v1 scaffolds: `app` (default, App:native root + children — My Apps) · `folder` (Folder:native) · `script` (always tagged `is:extension` — install onto another App). Not accepted with `--v2` |
| `--from <id\|url>` | clone a published resource instead of scaffolding |
| `--v1` / `--v2` | which form to scaffold; v2 is the default, and you pass `--v2` for new work so a saved v1 preference cannot change it. `--v2` writes a TypeScript Script: `main.tsx` with its root `Page` and no YAML, or, with `--tags is:report`, an App root holding the report (`main.ts` plus `app/page.html`) and a Constants resource for its `division` param; `preview` and `publish` install a lone Script inside an App that opens it as its home; it takes no `--kind`, `--type`, `--with` or `--sample`. Without either flag the form comes from `ABBY_INIT_SYNTAX=v1\|v2`, then `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" settings set init-syntax v1\|v2`, then v2. `init` prints which form it used and why |
| `--with <ref>` | declare EXISTING server resources as dependencies (comma-separated `kind:type:name`). Includes `script:javascript:<name>`, `database:sqlserver:<name>`, `database:postgres:<name>`, `folder:native:<name>`, `file:<type>:<name>` |
| `--tags` | extra `metadata.tags` (comma-separated). `none` explicitly requests no purpose tag — see below. A `--kind=script` always includes `is:extension` (add `is:report` for an extension report; `is:report` with `is:api` is refused). Full catalog is in the `syntax` skill. A callable Script is `--tags is:api` (declare `spec.methods`). |
| `--dir DIR` | parent directory (default `~/.abby/apps`). `--dir .` creates `./<name>` |

### Before you scaffold: ask the purpose

If the user hasn't said report, dashboard, or API/endpoint — or it isn't
obvious from the request — ask whether they need a report with exports, an
interactive screen, or an API. The answer picks a scaffold:

| purpose | how to scaffold it | form | tags | formats | export chrome | drill-down |
| --- | --- | --- | --- | --- | --- | --- |
| report | `--v2 --tags is:report` | v2, an App root with the report and its options resource | `is:report` | `json, html, pdf, excel` | Print + Excel, from the shell — see the `reports` skill; package-eligible | not scaffolded |
| screen/dashboard starting point | `--v2` | v2 | *(none)* | `json, html` | no PDF/Excel formats; inspect viewer fallback; **never** package-eligible | not scaffolded |
| report on an installed App | `--kind=script --tags is:report` | v1 | `is:extension, is:report` | `json, html, pdf, excel, table` | same as report; package-eligible; install with `--parentId` | on by default |
| api | `--tags is:api` | v1 | `is:api` | — | — | — |

`--v2` takes no other shape flag (`--kind`, `--type`, `--with`, `--sample`, or a
tag other than `is:report`); declare dependencies in `export const metadata`
after scaffolding.

With no form flag `init` writes the same two: a bare `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init <name>` or
`--tags is:report` is the report, and `--tags none` is the screen. `--v1`
scaffolds the first two purposes in v1: omit `--tags` or pass `--tags is:report`
for a report (formats add `table`), and `--tags none` for a screen. Use `--v1`
only when the user asks for the v1 form. The next two paragraphs describe the v1
scaffolds.

`formats` and drill-down aren't separate flags — they follow whichever tag
the Script ends up with, so there's nothing to keep in sync by hand: any
`is:report` scaffold gets the full export list; the untagged screen scaffold keeps
`json, html`, while `is:api` has no render formats. New reports and dashboards drill down by default (the
template's drill trigger, `main()`'s `drill_*` param handling, and the
`{ drill: … }` return branch are all wired already) — turning that off
takes an explicit change to the scaffolded template, not a flag. These are
scaffold defaults, not automatic synchronization after hand-editing metadata.

`--tags none` does not select a dedicated dashboard viewer: the web fallback may
still use ReportViewer for HTML. Current tool screens use `is:page` or `editor`;
this CLI does not accept `is:page` in `init --tags`. Inspect the target behavior
and author the appropriate classification explicitly; see syntax/compatibility.md.

Omitting `--tags` and the form flag on a TTY asks this same question
interactively; a scripted caller (CI, an agent
driving this CLI as a subprocess) is never blocked on it — no answer means report.
An explicit `--v2` never asks: without `--tags is:report` it is the screen.

**A param whose choices come from data isn't a purpose — any row above can
have one.** A job list, cost codes, or picking a prior capture is `x-type:
constants:javascript:<name>` on the param, plus a sibling `kind: Constants`
resource that resolves it — see the `params` topic in the `syntax` skill for
the annotation grammar. Copy `~/.abby/examples/app-dynamic-options` for the
worked shape: a Constants resolver next to the report that uses it.

**This is the only scaffolding command — `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" add` is gone**, and it never
worked: every subcommand returned "not implemented yet". `--with` declares existing
server resources at `init` time. There is no `init --parent` — hang a Script or
Folder under an App with `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources install … --parentId`. To grow an
App bundle afterwards, add a directory under `src/` with its own `metadata.yaml`
(or, for a Script written in TypeScript, a `main.ts` that declares itself);
`build` and `preview` rewrite the root `children:` to match. For a Script
extension with its own store, use the explicit extension layout in the syntax
dependencies chapter; it retains the Script root and has no preview lane.

### Discover — one command

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources find [--scope] [--selector --parent-id --depth --q]
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources resolve <target> [--scope]
```

`<target>` is exactly one of id, ref (`kind:type:name`), or path (path needs `--scope`).

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources find -q "balance sheet"
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources find --selector script:javascript:balance-sheet
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources find --origin-id <reportId> --selector file:rpt
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources resolve script:javascript:balance-sheet
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" download <id> [--name <slug>] [--force]
```

Documents are `file` resources: `resources find` searches their catalog metadata.
Use `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" knowledge search -q "..."` for cited excerpts from indexed content;
the `resources` skill documents that separate retrieval surface.

### Read one resource

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources get <target>                    # formats, params, tags, methods/routes, index, settingsSchema
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources children <target> [--selector]  # direct children
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources parents <target> [--selector]   # what contains it
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources settings <target>               # configured values (secrets redacted)
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources settings <target> --set '{…}'
```

### Read a published resource's data

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources load <target>… [--format json|html|excel|pdf|raw] [--params '<json>']
                                [--out FILE|DIR] [--reload] [--version V]
                                [--concurrency N]
```

Runs the live report, or opens a frozen capture, and prints the payload — `--format
json` (the default) is the report's own `main()` output with no envelope, and it goes
to stdout while the provenance line goes to stderr. **Run `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources get <target>`
first**: it is what tells you which formats and params this resource accepts, and a
wrong guess can be rejected before execution. Binary formats (`excel`, `pdf`,
`raw`) require `--out`.

### Call one route a resource declares

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources call <target> --request 'GET /invoices'
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources call <target> --request '{"method":"POST","path":"/invoices","body":{…}}'
```

`load` always issues GET at the resource's own address, so it reaches only a declared
`GET /`. Use `call` for every other row of a bundle's `spec.methods` table — a verb,
a subpath, path parameters, a body. `--request` takes the same two spellings as
`"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" test --request`: the route notation `spec.methods` itself declares, or the
full JSON envelope (which is how you send a body).

The difference from `test --request` is which bundle runs. `test` uploads the LOCAL
project and runs that; `call` runs the resource already installed on the deployment —
the published version, its configured settings, its resolved dependencies. Reach for
`call` when the question is "does the deployed thing work", or when you only have an
id and no source at hand.


Omit `--request` to call `GET /` on the resource itself. `--params '<json>'`
sends an object as query parameters for GET or as the JSON body for POST. It
cannot overwrite a query key or body supplied by `--request`; other verbs keep
using the request envelope for their inputs.

`--async` sends `Prefer: respond-async`. `--wait N` implies async and sends
`Prefer: respond-async, wait=N`, with N in non-negative seconds. QuickJS may
return the ordinary result within that interval (or from cache); otherwise it
returns a task receipt. The server currently caps its hybrid wait at 25 seconds.
Browser scripts always return task receipts and ignore the wait preference.
`--show` asks Studio to bring the task's browser tab to the foreground.

`--idempotency-key KEY` reuses a submission. Write methods (POST, PUT, PATCH,
DELETE) generate a fresh key when omitted and reuse it across HTTP retries
within that invocation. To deduplicate separate invocations, supply the same
explicit key. Browser submissions accept opaque keys; the current QuickJS
async API requires a UUID key.

Task receipts, including a completed browser task returned as HTTP 200, print
`{taskId,status,next}` in JSON mode; human output shows the same task and next
command. Ordinary synchronous data and file output are unchanged. `--out`
only writes a completed payload, never a task receipt. Accepted tasks are
indexed in `~/.abby/tasks.json` by server and task ID so their resource address
is available to task commands. A local index failure prints a warning while
still returning the accepted task ID.

Follow `next` with `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" task wait <id> --json`, using Claude Code's
`run_in_background` for long waits. Events go to stderr; stdout is one final
snapshot. Default timeout is 10m; local expiry leaves the task running. Exit 0
means success, 3 failure, 8 deferred needs_action, 6 cancellation/server timeout; 4 remains
not signed in. Use `task result <id> --out report.xlsx` to fetch the artifact,
`task cancel <id>` to cancel, and `task open <id>` for its web link. A task absent
from the local index needs `--resource <target>`. `task list` shows local last
known records; `task list --resource <target>` queries the server.

On a server with DEV-2883, `task result <id> --format excel --out report.xlsx`
exports a completed JSON task as a workbook when the report explicitly declares
Excel. It uses saved data without rerunning the report. Reports without that
declaration return an unsupported-format error. New tasks retain their render
parameters and bundle reference; legacy tasks use the current published template
and cannot supply missing original parameters. Creating the task with
`resources call <target> --async --format excel` also remains supported.
If the server returns JSON for a requested non-JSON format, the CLI exits 1 and
leaves the destination untouched. PDF conversion at download is not supported.
Browser tasks expose saved artifacts selected with `--artifact <name>`; a name
alone permits JSON and disables suffix inference. Ordinary report tasks do not
select artifacts by name.

A 405 means the path is declared but not for that verb; the refusal names the verbs it
does answer (`/invoices/1042 answers DELETE, GET, HEAD, PATCH`). Exit 2 — pick one of
those. `ANY` is declarable on a route but is not an HTTP method, so name a real verb.

For an External App's API, discover its `network:http` child first. Use
`resources children <app-target> --selector network:http` when you have the
parent App; use `resources find --selector network:http` to search readable
connections. `resources get <child-target>` shows the child's declared GET
routes, summaries and query schemas on servers with DEV-2982. `--json` carries
the same information in `methods`: choose an `addresses` verb/pattern and read
its `params`. The App's launch URL is not the API child's ref.

`network:http` connections also accept `call`, with GET only. Replace the
example ref below with one returned by discovery:

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources get network:http:sonar-pd-compat
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources call network:http:sonar-pd-compat --request 'GET /v1/deals?status=open&limit=5'
```

Abby checks your access and supplies the connection's authentication on the server.
The CLI sends its session to Abby, never directly to the external API. Non-GET
Network calls exit 2 before sending the content request. The deployment must
support HTTP Network calls through its resource content endpoint.

This is a different command from `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" test`, which runs the **local project** you
are editing. `load` runs what is already published. The `resources` skill has the
full picture, including when to prefer a frozen month-end capture over re-running the
live report, and — for `--format html` — opening the saved file directly instead of
republishing it as a separate artifact/canvas copy.

### Several targets at once

`load`, `upload`, `move`, and `uninstall` take more than one target. There is
no `batch` command. `-` reads the list from stdin (one target per line; blank
lines and `#` comments are ignored) and cannot be mixed with positional
targets. `--concurrency` defaults to 1. A 429 is retried with backoff. One
failure does not stop the rest; any failure exits `1`. `--json` prints an
array of per-target results (`status` is `ok` / `skipped` / `failed`).
In `load --out DIR`, two resources that would write the same file both keep
their payload: each is written as `name.<first 8 characters of its resource
id>.ext` instead (the whole id if those collide), and `--json` rows carry the
`path` each target was written to. The same resource listed twice is not a
clash.
`load`, `move`, and `uninstall` report `resourceId`; `upload` reports `tempFileId`, because
it only stages bytes for a later install. A temp file id cannot be used as
a resource target. Batch uploads formerly mislabeled this field as
`resourceId`; scripts must read `tempFileId` instead. Single positional
targets retain their command-specific output (a single target read through
`-` still uses the batch array). JSON mode omits retry progress and summaries.

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources load - --out ./dump
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources upload a.pdf b.pdf
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources move id-1 id-2 --to archive --yes
# Only after the user confirms the displayed uninstall targets:
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources uninstall id-1 id-2 --yes
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources uninstall - --yes < targets.txt
```

`move` and `uninstall` require `--yes` when the list comes
from stdin (the prompt has nowhere to read). Uninstall confirms every positional
list, even one target, unless `--yes` is supplied. Obtain the user confirmation
described above before supplying that flag. Move confirms lists of more
than 20 positional targets. Each confirmation shows the total and resource kind
counts once, not per item. Uninstall also reports the distinct subtree total
(including selected roots) and the additional descendant count, including
unlisted descendants and without counting overlapping subtrees twice. Unknown
types and unresolved targets are listed explicitly. `--json` cannot prompt: uninstall always needs `--yes`, and move
needs it for more than 20 targets. The confirmation resolves identities before any mutation;
failed resolutions are reported per item and do not stop the other targets.
Uninstall reports `action: "deleted"` on success. A dependency conflict fails
that target and preserves its dependency tree in human output; it does not
force removal or reorder the list. A batch uninstall reads every target's
ancestors before the first removal and reports per-target lines only after
the whole list has run. A target that failed is reported `skipped` with
`removed with ancestor <target>` only when that selected ancestor's own
uninstall succeeded in the same batch and the target is not found afterwards;
it does not count as a failure. This is an attribution from the containment
read beforehand, not a server record of how the target was removed.

Upload accepts file paths, including paths in subdirectories, but does not
walk directories (`-r` is unsupported) or install/version resources. Use a
shell-generated file list with `upload -` for a directory of files. To save a
changed file back to an existing File, use `resources files versions upload`
below; `upload` alone only stages a temporary file.

### Save a local file as a new version of an existing File

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources files versions upload <target> <file> [--note "…"] [--expected-hash <hash>] [--scope] [--json]
```

This is what to run when the user says "save it back", "update that file" or
"upload a new version", for a file they edited locally (a workbook, a PDF, a CSV).
It does the same thing as the web's same-name upload with "save as a new version".

- **It changes what everyone sees.** The new version becomes the current one
  right away; earlier versions stay in the file's history. There is no "save
  without making it current". Say so before you run it.
- **Only for a File.** One `<target>` (id, ref, or path with `--scope`) and one
  `<file>`, up to 128 MiB. A report or App is published with `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" publish`;
  a title or tags change with `resources update`. A File that belongs to an App
  or Report is refused: edit it in that project and publish.
- **"Upload this to Abby" is not this command.** That means a new file
  (`resources install`). Use `versions upload` only when the user means an
  existing file.
- **Record the hash before you edit.** `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources get <target> --json`
  and keep `bundleHash`, then pass it as `--expected-hash`. The save is refused
  if the file changed after you read it (someone else's edit, a scheduled
  refresh). It does not stop another write that arrives at almost the same
  moment; the later write becomes current.
- **Same content again changes nothing.** The output says no new version was
  created (`created: false`).
- **A refusal is the answer.** On a 409 (file changed, closed period, issued
  capture) or a permission error, stop and tell the user the reason. Do not
  create a same-name file, and do not delete and re-upload.
- **`outcome: "unconfirmed"` means do not run it again.** With `--json` the
  failure object carries `"outcome": "unconfirmed"` when the request was sent but
  the answer was lost (a timeout, a dropped connection, a 5xx). The new version
  may have been saved. Ask the user to look at the file's version history on the
  web before any retry. A failure without `outcome` did not save anything.
- If the file is rebuilt by a scheduled refresh, tell the user the version they
  saved will become an earlier version after the next refresh. It stays in the
  history and can be downloaded or restored there.

`--json` prints `{resourceId, version, bundleHash, created, address}`; progress
goes to stderr.

### Build & ship

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check [name] [--dir DIR] [--explain <ref>]
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" build [name] [--dir DIR] [--out DIR]
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" test  [name] [--dir DIR] [--params '<json>'] [--request '<json>|VERB /path'] [--explain <ref>] [--parentId <app>]
                      # run against live data, no draft, no browser
                      # --request simulates ctx.req for callable Scripts, e.g.
                      # --request '{"method":"GET","path":"/jobs/26005"}' (default: GET /)
                      # --explain <ref> resolves a prior run's redacted [ref: <id>]
                      # and exits — skips check/test entirely
                      # --parentId simulates this bundle already installed under
                      # <app> — needed to resolve that app's exports:app deps
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" preview [name] [--dir DIR] --open     # one Script declared in code, or an App — stage personal draft, open it
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" publish [name] [--dir DIR] [--force] [--yes]  # same projects — draft → published My Apps
# Script / Folder with a metadata.yaml: abbycli resources install ~/.abby/apps/<name> --parentId <app>
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" publish_org                           # warns: no CLI surface yet
```

`init --from` records the source resource's server and tenant locally. `test`
automatically preserves its dependency position (including nested folders) and
runs the edited local code. The API must advertise `test.sourceContext`; the
caller needs write access to the source and its containing App. Explicit
`--parentId` overrides the recorded source. Another server/tenant is refused;
clone there or choose the parent explicitly. This context does not set a publish
identity or install destination. Older clones and copied folders need a fresh
clone to recover context, or `--parentId` for a direct App child.

**`publish` promotes the draft the server already holds — it never re-uploads.**
So it first rebuilds locally (cheap, offline) and compares against the content
hash `preview` recorded. If the project has changed since, publishing would ship
what `preview` saw rather than what is on disk, so it stops and asks. The fix is
almost always to run `preview` again. `--force` publishes the stale draft anyway
— pass it only when the user has said to. Under `--json` the question cannot be
asked, so it declines and `--force` is the only way through.

The server also checks that its draft still holds what this project previewed. If
the draft was staged again from somewhere else since, publish exits `3` with
"run abbycli preview again" and nothing goes live; `--force` does not get past it.
Preview again from this project, then publish. Publish also exits `3` when
another project directory records the same published app; it names that
directory — ask the user which project should own the app.

**A first publish stops to confirm its address.** The readable link
(`…/u/personal/<name>`) is built from `metadata.name` and never changes after
publish — a later rename changes the title only. So the first publish of a
project shows that address and asks; off a terminal (which is how you run it) it
refuses with `ABBY_PUBLISH_ADDRESS_UNCONFIRMED`, exit `2`, and the address in
the message. Show the user that address. Re-run with `--yes` only once they have
said it is right; if it is not, change `metadata.name`, run `preview` again, then
`publish`. Never pass `--yes` on a first publish the user has not seen the
address for. A republish keeps its address and does not ask.

**Name, `--dir`, or the directory you are `cd`'d into.** A bare name still
means `~/.abby/apps/<name>`. `--dir` is how a path is spelled — `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check .`
is still a usage error (exit 2); `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check --dir .` works. Omit both to
walk up from the working directory for `metadata.yaml` or an entry file that
declares itself in code, including a project that does not live under `~/.abby/apps`.

For check/build/test/preview/publish, a name and `--dir` are mutually exclusive.
An explicit directory must itself contain `metadata.yaml`, `metadata.yml`,
`metadata.json`, or an entry file (`main.ts`, `main.tsx`, `main.mjs`) that declares
`export const metadata`; it does not search ancestors, promote a child to its parent,
or accept a parentless bundle. Cwd detection still walks upward. `init` keeps
its separate contract: `init <name> --dir <parent>` creates `<parent>/<name>`.
User-owned `.claude` directories and links are preserved when reinitializing.

Deployment history is matched by local project path. Old rows without a path
are not inherited: preview the intended project again before publishing.

**`preview` takes `--open` and you should always pass it.** It opens the user's own
browser at the staged draft, the same way `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" login` does. Without the flag the
command only prints the URL, and handing that URL back for the user to open is the
wrong move twice over: it costs a round trip, and the link is a **15-minute
single-resource ticket with the token in its query string** — pasting it through
their clipboard puts a live credential somewhere neither of you can clear. Open it
for them, and say in one line that their browser is opening.

Local ship loop for one **Script declared in code** with no `metadata.yaml`
(a v2 project), and for an **App**: **`check` → `test` → `preview --open` → `publish`**.
For a **QuickJS Script or Folder with its own `metadata.yaml`**: **`check` → `test`
(Script only) → `resources install --parentId <app>`** — `preview` and `publish`
refuse those. Never org-publish
from the CLI. `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" publish` is personal (My Apps). The Abby website left sidebar
lists **org** reports only; `metadata.categories` sets the nav group.

### Settings

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" settings get     # which deployment this binary talks to; read-only
```

Per-resource settings are addressed through the resource — see "Read one resource"
above.

### Session

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" login      # browser flow — see "Before anything else: the session"
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" logout     # revokes the session token; keeps this machine's registration
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" logout --full  # also clears the registration — use on invalid_client
```
