## Platform compatibility

### Which source answers which question

- The target deployment's `/api/v1/schemas/abby/syntax` and linked bundle/params
  JSON Schemas describe its published syntax. Deployment versions can differ.
- The platform implementation determines runtime behavior. A schema accepting a
  document does not prove that its dependencies resolve or that its calls succeed.
- `contract.md` combines a pinned manifest, CLI overlays and maintained prose.
  `abbycli check` is offline. A local error can be a CLI limitation; a clean local
  check can still miss a server requirement. Use `test` for runtime feedback.
- `resources get` describes a particular resource's actual formats, params and
  settings. Discover those before invoking a published resource.

The Known limits table was checked on 2026-09-18 against abby-api release/v1.0.0
commit `9b40d17a5`, abby-web `5f372c93`, and dev/staging syntax endpoints. They
are versioned observations, not a guarantee that every deployment runs that code.

### Known limits of this CLI

| Area | Platform behavior | Current CLI behavior |
| --- | --- | --- |
| File types | The current frozen-report type is supported; the prior capture type remains readable | The pinned authored File type list lags the current frozen-report type. Reading published captures works; authoring that type fails local check |
| Data-source spec | JSONB `backup`, Excel `dependencies`/`sync`, and File `rag` are supported | The local closed spec tables reject these keys. Do not remove needed functionality merely to obtain a green check; report the compatibility blocker |
| Dependency scopes | Name-prefix and tag-scoped dependencies are supported | Concrete three-part refs, `kind:type:*`, and tag scopes pass local grammar checks; name-prefix scopes remain unsupported |
| App entry | Container Apps require `metadata.home`; vendor-hosted Apps require `metadata.launchUrl` | Enforced locally since DEV-2184: presence, ref form, openable kind, and whether the ref names a resource this bundle packages. Remaining gap: a home written in the two-part short form is warned about rather than resolved against the bundle, because its type segment is a fallback rather than a declaration |
| Metadata | The platform's authored key set is closed | Unknown local keys only warn, because the local catalog can be stale. The platform also has `priorPeriodSeam` and `standsFor`; `methods` and `backup` are server-owned metadata keys |
| Link | `Link/external` is a browser destination with `spec.url` and `target: blank|self|iframe`; framing depends on deployment policy | Locally supported, but staging declared it while dev did not at review time. Confirm the target supports it |
| Tool screens | The web viewer recognizes `is:page` and `editor`; untagged renderable Scripts can still open in ReportViewer | `init --tags none` does not guarantee a distinct dashboard viewer, and `init --tags is:page` is not in this CLI's tag catalog. Inspect the scaffold and target viewer behavior |

Do not bypass a failed validation or publish step. Explain whether it is a local
compatibility limit, a target-version difference, or an actual document error.

### Extension-owned resources (DEV-2802)

Confirm the target deployment includes DEV-2802 before authoring a Script
extension with declared children. Syntax acceptance alone does not prove that
installation materializes children or provisions stores. Older servers can
install only the extension root and leave its store dependency unresolved.

On the release/v1.0.0 backport (abby-api PR #1207), identical reinstall preserves
IDs and data; changing a store-owning version's contents is refused, so increment
the root version before an edit. Removing an existing JSONB store is refused.
Version activation, inactive-member retention, restore points, and coupled
code/data restore are outside that backport. The release/v1.0.1 implementation
(PR #1202) has additional lifecycle support; do not infer that capability from a
CLI version or from a successful install on another deployment.

`ABBY_EXTENSION_INSTALL_INCOMPLETE` reports a root saved before child registration
or provisioning failed. Retry the same artifact and root identity; it is not a
successful installation. Validate real persistence after installation in local
or dev, not solely with `test --parentId` or method-dispatch simulation.

### Published schema discrepancies

The reviewed bundle JSON Schema omits `dependencies[].version` although the
runtime validator supports version ranges. Its dependency description still says
selectors are forbidden, while the manifest and validator allow tag scopes.
Home/launchUrl requirements are enforced semantically even when the JSON Schema
does not express them. These differences need upstream schema alignment, not
different spellings invented in a bundle.

For error handling, read the finding's message and hint as well as its code.
The pinned code table does not include all local method, template, tag and
params diagnostics. Its historical `ABBY_OUTPUT_IN_SPEC` and
`ABBY_PERMISSION_INVALID` descriptions are corrected in the rendered reference.

### Offline diagnostic levels

`ABBY_DOCUMENT_KEY_UNKNOWN` is a warning in the CLI and an error on the
platform. The rendered contract table states the local level explicitly;
the pinned platform manifest remains unchanged. Unknown `render` or legacy
`output` format keys warn locally with `ABBY_RESOURCE_SCHEMA_INVALID`, because
the format catalog can also lag a newer deployment. The known invalid `json`
and `xlsx` render keys still fail validation.

The CLI emits the specific `ABBY_CONTAINER_NOT_EXECUTABLE`,
`ABBY_SCOPE_INVALID`, and `ABBY_SETTINGS_SCHEMA_IN_SPEC` codes for those
mistakes rather than only the generic resource schema code.
