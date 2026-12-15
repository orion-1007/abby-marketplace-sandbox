---
description: "Write, check, install and run Abby browser scripts — script:puppeteer, standard Puppeteer on an Abby Studio machine. Use for websites without an API: export a report from Spectrum, download certified payroll from LCPtracker, fill a web form, or search Google. Check organization and personal browsers, reuse an existing script when possible, otherwise create and install one, then follow its task through to the result."
---

**Bundled executable (Bash):** `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli"`.
Use this exact path for every Abby command, including login. Reference chapters
use `abbycli` as shorthand for this executable; keep their arguments unchanged.
Do not depend on PATH, aliases, or variables set in a previous shell call.
After a plugin reload, load this skill again to get the current executable path.
If it is missing or cannot run, report a plugin installation failure.
Do not fall back to a separately installed CLI.

# Browser scripts (script:puppeteer)

Browser scripts run in a real browser on an **Abby Studio** machine, never on the
Abby server. Studio keeps the website's sign-in. Use standard Puppeteer with
`import puppeteer from "puppeteer"`; declared dependencies are `ctx.<as>` handles,
never `abby/<as>` imports. The retired `spec.runtime: browser` spelling is invalid:
use `kind: Script` and `metadata.type: puppeteer`.

Load the `cli` skill first and use its resolved executable path for every command
below. `abbycli` is shorthand for that path, including the PowerShell invocation
on Windows. Confirm the intended environment and CLI session there. Run acceptance
checks on local or dev; staging and production require the user's confirmation.

## Find the app, a usable browser and an existing script

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources find --selector app:native:browser --scope organization --json
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" browser status --json
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources find --type puppeteer --json
```

1. Confirm the requested website and whether the operation reads or changes data.
   Use a browser tagged `with:<system>`, such as `with:google` or `with:spectrum`.
2. Inspect `browser status`: JSON contains `app: {visible,id?,message?}` plus
   `organization` and `personal` arrays. Each row has `id`, `name`, `title?`,
   `online`, `usable`, `tags`, `runtimeStatus?`, `studioVersion?`, `lastSeenAt?`.
   Choose a matching row with `usable: true` (the caller has `exec`) and
   `online: true`. Command success alone does not establish browser availability.
3. Organization browsers require access to the Browser Automation app; personal
   browsers belong to the caller. Another user's personal browsers never appear.
   If the app is missing or inaccessible, inspect `app.message`; personal browsers
   can still be used. Ask an admin about the app when organization installation
   is required, rather than treating a missing app as no personal browsers.
4. Read a candidate script with `resources get <target> --json` and check its
   purpose, parameters, effect and browser dependency. Reuse it when it already
   does the job. Only create a script when none is suitable. Do not overwrite an
   existing script of the same name without checking it first.

A `with:` tag is assigned in Abby after signing in to that site in Studio; Studio
cannot detect sign-ins. Do not silently fall back to an untagged browser.

Use `browser status --test --json` only when a self-test is needed. It requires
workspace and resource write access. Inspect `test.checks`, warnings and
`testError`; a pending test task is not a completed check. Follow a pending task
with `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" task get <taskId> --resource <browserId>`. Report data, including
unhealthy or pending checks, exits 0; HTTP errors exit 1 while retaining other
results. Missing login exits 4. An older API reports an unsupported server rather
than false offline.

## Create and check when needed

This complete example searches Google. From an empty working directory:

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" init google-search --type puppeteer --with browser:studio:tag=with:google --dir .
```

Edit `google-search/metadata.yaml` and `google-search/main.mjs` to match the
examples below. Adapt the name, website hosts, parameters and browser tag for the
user's task. Every example here addresses the same `google-search` script.

The scaffold is a placeholder: its only parameter is `url`, it allows only
`example.com`, and its `main.mjs` returns a page title. Do not install or call it
unchanged. A call may pass only parameters declared in `spec.params`; any other
key, such as `query` sent to the unedited scaffold, is refused with
`invalid params: … unexpected additional properties` before a task is queued.
Declare every input the call sends, as the example below declares `query`.

```yaml
version: 1.0.0
kind: Script
metadata:
  type: puppeteer
  name: google-search
  title: Google Search
  version: 1.0.0
  tags: [is:extension]
spec:
  entry: main.mjs
  effect: read
  timeout: 600
  browser:
    network:
      allow: ["www.google.com", "www.gstatic.com"]
  params:
    type: object
    required: [query]
    properties:
      query: { type: string, minLength: 1, title: Search query }
  dependencies:
    - { ref: "browser:studio:tag=with:google", as: browser, permission: exec, app: browser }
```

```js
import puppeteer from "puppeteer"

export async function main(params, ctx) {
  const browser = await puppeteer.launch()
  const page = await browser.newPage()
  try {
    const query = String(params.query || "").trim()
    if (!query) throw new Error("query_required")
    try {
      await page.goto("https://www.google.com/search?q=" + encodeURIComponent(query), {
        waitUntil: "domcontentloaded", timeout: 15000
      })
    } catch (error) {
      if (!/navigation timeout/i.test(String(error.message))) throw error
      // A site may replace its document during navigation. Verify real results below.
    }
    await page.waitForSelector("h3", { timeout: 10000 })
    ctx.progress(80, "Reading search results")
    const result = await page.evaluate(() => ({
      query: new URL(location.href).searchParams.get("q"),
      title: document.title,
      url: location.href,
      results: Array.from(document.querySelectorAll("h3"))
        .map(heading => {
          const link = heading.closest("a")
          return link ? { title: heading.textContent.trim(), url: link.href } : null
        })
        .filter(link => link && /^https?:/.test(link.url))
        .slice(0, 5)
    }))
    if (result.query !== query ||
        !result.url.startsWith("https://www.google.com/search?") ||
        result.results.length === 0) {
      throw new Error("search_results_unavailable")
    }
    return result
  } finally {
    await page.close()
  }
}
```

`puppeteer.launch()` returns this task's assigned browser; it starts no new
browser process and ignores launch options. Standard Puppeteer methods such as
`goto`, `waitForSelector`, `click`, `type`, `select`, `$eval`, `evaluate`,
`locator`, `screenshot` and `pdf` are available. Close the tabs you open.
A navigation timeout alone is not success: this example only recovers after
checking the actual search URL, query and non-empty result links.

For additional dependencies, declare an `as` alias and call `ctx.<as>`, for
example `await ctx.erp.query("SELECT TOP 10 Job_Number FROM Jobs")` for a declared
SQL Server dependency aliased `erp`. Calls run on the server as the caller;
never import `abby/erp` or put connection credentials in the script.

For sites that require a sign-in, detect the site's login page before reading
protected content and throw `new Error("login_required: <system>")` when the
session has expired. Tell the user to sign in in **Studio**, then re-run the
script. Never ask for or store passwords, MFA codes or CAPTCHA answers. Do not
use `ctx.human.request`: pausing, confirmation and resume are deferred. A website
sign-in failure is not a missing CLI session and must not trigger `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" login`.

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" check --dir ./google-search
```

Fix findings before installing. `check` validates and bundles locally; `test`,
`build`, `preview` and `publish` are not the browser-script execution path.

| Code | Rule |
|---|---|
| `ABBY_BROWSER_EFFECT_MISSING` | Set `spec.effect` to `read` or `write`; a write needs write permission and is never retried |
| `ABBY_BROWSER_NETWORK_EMPTY` | `spec.browser.network.allow` lists every permitted website host |
| `ABBY_BROWSER_DEP_COUNT` | Declare exactly one `browser:*` dependency |
| `ABBY_BROWSER_DEP_APP` | Warning: set `app: browser` on a browser dependency outside the Browser app |
| `ABBY_BROWSER_NESTED` | Do not depend on another `script:puppeteer` |
| `ABBY_BROWSER_WRITE_DEP_READ_EFFECT` | A dependency with `permission: write` requires `effect: write` |
| `ABBY_BROWSER_SECRET_SETTING` | Do not declare `format: password` settings |
| `ABBY_TIMEOUT_RANGE` | `spec.timeout` is 1–3600 seconds, default 600; it covers **queueing plus execution**, not just page automation |

`tier`, `index`, `rag` and `schedule` are not browser-script fields. Set enough
`spec.timeout` for the queue and the run. The browser dependency selects eligible
machines: prefer `browser:studio:tag=with:<system>`. One eligible online browser
is chosen at random; there is no broadcast. The organization/personal access
rules above still apply. An `effect: read` run may be retried once if its machine
is lost. Confirm with the user before installing or running `effect: write`.

## Install into the chosen scope

For the organization's Browser Automation app:

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources install ./google-search --browser-app --json
```

This resolves `app:native:browser` in organization scope and installs an extension.
Its scope is inherited from the app; do not ask personal versus organization or
pass `--scope` alongside `--browser-app`. An explicit `--parentId <browser-app-id>`
also works and inherits the parent's scope.

Alternatively, when the user wants a personal script:

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources install ./google-search --scope personal --json
```

Personal scripts can use eligible organization browsers and the caller's personal
browsers. Install again to update the same script; there is no draft or publish
lane. Inspect the returned resource ID, `runtimeStatus` and `statusDetail`.
Installation can succeed as `missing_dependency` before a tagged browser exists;
that does not establish that the script can run.

## Submit, wait in the background, then retrieve the result

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" resources call script:puppeteer:google-search --params '{"query":"abby"}' --show --json
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" task wait <task-id> --json
"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" task result <task-id>
```

Use the resource ID returned by install, or `find`, when multiple accessible
scripts have the same ref. Replace `<task-id>` with the returned `taskId`. Browser
calls are always asynchronous, including without `--async`. `--show` asks Studio
to bring the task's tab forward; the CLI does not connect to local Studio. JSON
submission output is `{taskId,status,next}` and its resource address is remembered
in `~/.abby/tasks.json`; submitting successfully is not completing successfully.

Run `task wait` with Claude Code's `run_in_background`, then inspect its final
snapshot and exit code. Events go to stderr; the snapshot goes to stdout. Retrieve
the result only after `succeeded` and report the actual returned data. For a file,
use `"${CLAUDE_PLUGIN_ROOT}/scripts/abbycli" task result <task-id> --out report.xlsx`; `--artifact <name>` selects
one artifact. A Google result must show the requested query, a Google search
URL/title and actual result links; a consent, login or CAPTCHA page is not a successful search result.

Use an explicit `--idempotency-key <key>` to retry the same submission across
invocations. Write methods generate a key when omitted and retain it for HTTP
retries within that invocation. Do not reuse a previous key after signing in to
retry a failed website run: start a new task. `resources call --wait N` is a
QuickJS hybrid preference and is ignored by browser scripts. `task wait --timeout
10m` controls only the local wait; expiry leaves the server task running, so wait
again rather than resubmit. The server's `spec.timeout` includes queueing.

| Outcome | Next step |
|---|---|
| `missing_dependency` | No browser satisfies the declared dependency. Register/tag a browser with `with:<system>` in Abby, then inspect `resources get <target>` until active |
| `no_browser_with_tag` | Dispatch refused; no task was queued. Check the exact tag and the caller's access, then retry after an eligible browser exists |
| `timed_out` / `no_browser_online` | A match existed but none came online before the whole deadline. Start/reconnect Studio, check matching online/usable rows, then submit a new run |
| `browser_app_not_installed` | Ask an admin to install Browser Automation for organization use, or use personal installation with an eligible personal browser |
| `login_required: <system>` | Sign in to that website in Studio and re-run; do not request a password or resume a paused task |

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Command succeeded; for `task wait`, task succeeded |
| `1` | Runtime/HTTP error or local wait expiry; a local expiry does not cancel the task |
| `2` | Usage error |
| `3` | Validation failure or failed task; inspect the task error |
| `4` | CLI not signed in; follow the `cli` skill's sign-in guidance |
| `6` | Task canceled or server deadline expired |
| `8` | Task reported `needs_action`; reserved for deferred human-action support (DEV-2886/DEV-2895) |

Human-action tasks are not supported in this release. If a server reports
`needs_action`, report that unsupported state; do not request human confirmation,
wait for an in-task action, or attempt resume. Exit `4` always refers to the CLI
session, never to a website sign-in or an action inside a task.
