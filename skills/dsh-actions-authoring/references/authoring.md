# Authoring `actions.json` — full schema reference

Read this when your task is writing or editing action definitions. For running and managing actions, see [operating.md](operating.md) instead.

## Contents

- [Where definitions live](#where-definitions-live)
- [Minimal example](#minimal-example)
- [Selecting repository-local Actions (`folders`)](#selecting-repository-local-actions-folders)
- [Field reference](#field-reference)
- [Variable substitution](#variable-substitution-minimal-set)
- [Parameters (`inputs`)](#parameters-inputs)
- [Approval requirement (`approval`)](#approval-requirement-approval)
- [Inheritance (`extends`)](#inheritance-extends)
- [Independent sources across layers](#independent-sources-across-layers)
- [Choosing the layer](#choosing-the-layer)
- [Verify before you finalize](#verify-before-you-finalize)
- [Write complex commands as scripts](#write-complex-commands-as-scripts)
- [Not supported](#not-supported-do-not-author-these)
- [Authoring workflow](#authoring-workflow)

## Where definitions live

Three independent layers, all **JSONC** (comments and trailing commas allowed, like VS Code tasks.json):

- `~/.dsh/actions.json` — global layer (`DSH_HOME` overrides the root). Personal, applies to every workspace.
- `<workspace>/.dsh/actions.json` — workspace layer. Shared with everyone who opens this repository; the right default for project tasks.
- Session layer: `<dshHome>/sessions/<projectKey>/<sessionId>/actions.json` — lives in the session's own directory, visible only to that session, and managed with `actions_configure` (see [operating.md](operating.md)); you rarely edit it by hand. Its file may legitimately not exist yet — an empty session layer is normal, not an error.

Every file must declare `"version": "1.0.0"` — an enum whitelist gate, not semver: any other value degrades the whole file with an `unsupported-version` source error.

Only the session layer may also declare top-level `folders` — see [Selecting repository-local Actions](#selecting-repository-local-actions-folders). It is not an Action field, it never takes part in layer merging, and declaring it in a global or workspace file is an error rather than a fallback.

## Minimal example

```jsonc
{
  "version": "1.0.0",
  "actions": [
    {
      "label": "check",
      "icon": "lucide:circle-check",
      "command": "pnpm check",
      "detail": "Typecheck + lint + tests"
    },
    {
      "label": "dev",
      "icon": "lucide:eye",
      "command": "pnpm run dev",
      "runOptions": { "instancePolicy": "reject" }  // exclusive: one watcher at a time
    },
    {
      "label": "test",
      "command": "pnpm test",
      "presentation": { "panel": "append" }  // re-run output appends below previous runs
    },
    {
      "label": "deploy",
      "command": "./scripts/deploy.sh ${input:env}",
      "detail": "Deploy to the chosen environment",
      "approval": "always",                 // destructive: explicit human confirmation
      "inputs": [
        { "id": "env", "type": "select", "options": ["staging", "production"], "default": "staging" }
      ]
    }
  ]
}
```

## Selecting repository-local Actions (`folders`)

Use this only when the session workspace is an aggregate directory above several repositories. Keep each repository's reusable Actions in its own `<folder>/.dsh/actions.json`, then put the directories needed for the current work in the **session-layer** file:

```jsonc
{
  "version": "1.0.0",
  "folders": ["frontend", "services/api"],
  "actions": []
}
```

Rules:

- `folders` is accepted only at the session layer. A global or workspace file that sets it is ignored and gets a source error — never "copy it up" to make it work.
- Each entry is a directory relative to the session workspace and loads `<folder>/.dsh/actions.json`; absolute paths are used as written.
- The array is the complete set of extra directories for this session. It is not merged, unioned, or inherited across layers, and entries resolving to the same directory collapse into one source.
- Omitted `folders` and `folders: []` both mean no extra directories. Global Actions, the root workspace's Actions, and the session's own `actions` remain available.
- The workspace root itself is refused (it already loads as the workspace layer), and a selected directory's own config cannot declare `folders` — selection never recurses.
- Do not copy selected definitions into the session file and do not rewrite repository configs. Change `folders` when the session's repository set changes.

How a selected directory behaves once loaded:

- Its Actions keep an independent identity: `folder:<path relative to the workspace>:<label>` (e.g. `folder:services/api:build`). Two repositories may both define `build` — neither overrides the other, and neither merges with a same-label Action in global/workspace/session config.
- Inside such an Action `${workspaceFolder}` / `${workspaceFolderBasename}` are **that directory**, and `options.cwd` resolves against it (default: the directory itself). Write paths relative to the repository, not to the aggregate parent.
- `extends` may cross sources: a folder Action can extend a `workspace:`/`global:` base, and a session entry can extend `folder:<path>:<label>`.
- A directory without `.dsh/actions.json` is a normal empty source, not an error — selecting a repository does not require it to have Actions yet.
- The panel offers no delete entry for these Actions: the repository owns its file.

To change the selection, edit the session-layer file; host plugins can also call the `dshActions` Service's `setSessionFolders(sessionId, workspace, folders)`, which replaces the array while preserving session Actions.

## Field reference

| Field | Required | Meaning |
| --- | --- | --- |
| `label` | yes | Display name; unique within its source file and the basis of the stable id (`<layer>:<label>`). |
| `command` | yes | Shell command, executed via `shell -c` under the workspace sandbox boundary. May reference `${input:id}` for declared parameters. |
| `detail` | no | One-line description shown in the panel and in `actions_query` catalog results. Always write one — it is what an agent reads when deciding whether this action fits its goal. |
| `agentVisible` | no | Boolean, default true; false excludes Agent discovery/execution but never hides the Action from the panel. |
| `favorite` | no | UI-only favorite flag, default false; never inherited through `extends`. Normal Agent projections omit it and `icon`. |
| `visibility` | no | Deprecated compatibility: `ui` maps to false, `all`/`agent` to true; explicit `agentVisible` wins. Load emits migration warnings. |
| `approval` | no | `never` (default) / `agent` / `always` — see [Approval requirement](#approval-requirement-approval). |
| `options.cwd` | no | Working directory, relative to the workspace root (default: workspace root). |
| `options.env` | no | Extra environment variables for the run. |
| `runOptions.instanceLimit` | no | Max concurrent instances, clamped to ≥ 1 (default 1). |
| `runOptions.instancePolicy` | no | `reuse` (default): a duplicate run request returns the existing instance (`already-running`). `reject`: returns `rejected` — for high-risk or exclusive actions. |
| `presentation.panel` | no | How runs appear in the panel's run-tab workspace. `new` (default): every run opens its own tab; older runs stay as tabs. `dedicated`: the action owns a single tab — re-running replaces its content in place (previous output is discarded from view; the run record is kept). `append`: like `dedicated`, but new output appends below the previous runs' output with a boundary line (VS Code shared-terminal style). Presentation-only — runs stay separate internally and `actions_query` still inspects each run independently. |
| `inputs` | no | Declared parameters — see [Parameters](#parameters-inputs). |
| `extends` | no | Inherit another action's definition (`"<layer>:<label>"`) as this entry's base — see [Inheritance](#inheritance-extends). |
| `icon` | no | Panel icon as an Iconify code (`collection:name`, `lucide:` recommended). Add one to commonly used panel-visible Actions so they are easier to scan. UI-only — agent-facing surfaces are a whitelisted field set that structurally excludes it, so never expect an agent to see it. |

### Choosing icons

For Actions shown in the panel (all Actions), prefer a simple semantic icon. Keep icons consistent across Actions with the same purpose, and use `lucide:` unless the project already has a coherent Iconify collection. Useful defaults:

| Purpose | Recommended icon |
| --- | --- |
| Check / validate | `lucide:circle-check` |
| Build / package | `lucide:package` |
| Test | `lucide:flask-conical` |
| Development watcher | `lucide:eye` |
| Lint / format | `lucide:paintbrush` |
| Deploy / publish | `lucide:upload` |

An icon supplements the text; it never replaces a short stable `label` or an informative `detail`. Agent-facing surfaces do not receive the field; it never controls visibility.

## Variable substitution (minimal set)

`${workspaceFolder}`, `${workspaceFolderBasename}`, `${userHome}`, `${env:NAME}`, and `${input:id}` for declared parameters. Re-evaluated on every rerun.

## Parameters (`inputs`)

Declare parameters in the `inputs` array; reference them as `${input:id}` inside `command`, `options.cwd`, `options.env` values, and `detail`.

| Input field | Required | Meaning |
| --- | --- | --- |
| `id` | yes | Identifier referenced as `${input:id}`. Must not contain `}`. |
| `type` | yes | `string` (free text) or `select` (one of `options`). |
| `description` | no | Shown in the panel form and helps agents pick sensible values. |
| `required` | no | When true, running without a value and no `default` fails with a `missing required input` error naming the ids. |
| `default` | no | Fallback when the run provides no explicit value; for `select` it must be one of `options`. Explicit call params outrank the declared default, and there is no session-level parameter memory. |
| `options` | for `select` | Allowed values; non-empty when `type` is `select`. |

Two rules that matter:

- **Substitution is verbatim** — values are inserted without quoting or escaping (VS Code `${input:*}` semantics). If a value may contain spaces or shell metacharacters, quote the placeholder yourself (`"${input:name}"`), and never feed untrusted text into a placeholder.
- **Parameters join the conflict key** — runs of the same action with *different* parameter values do not conflict; `already-running` / `rejected` only trigger for the same (session, action, params) combination.

In the panel, declared inputs render as a run form prefilled by (last run's params > declared `default`); `select` renders as a dropdown. Agent parameters are explicit per run and are never secretly pinned.

## Approval requirement (`approval`)

- `never` (default): no asking, zero behavior change.
- `agent`: Agent tool calls (`actions_run`) ask the user through the host approval channel first; the human panel is unaffected.
- `always`: Agent calls ask; the Web entry additionally demands an explicit confirmation (a risk dialog with an acknowledge checkbox) before the run starts.

**Curation guidance**: mark actions that delete data, deploy, publish, or write to external systems with `agent` or `always` — an agent then needs confirmation unless the DSH session already has full access and explicitly disables prompts. Read-only or local build/check actions need no approval.

A declined approval returns `approval-declined` (with outcome `rejected` / `cancelled` / `unavailable`) and starts nothing — this is distinct from the conflict protocol's `rejected`, where an instance already exists. `unavailable` means the deployment has no approval channel: the action fails closed rather than skipping the gate.

A normal Agent run with `approval: agent/always` inherits existing full access without prompting when the DSH session explicitly disables prompts. Otherwise, Agent execution with `approval: agent/always` combines run confirmation with explicit one-time `danger-full-access` authorization. `never` inherits the session sandbox. Approval never changes session policy. For permission recovery, see operating.md: `actions_run` accepts `retryRunId` and `justification` for an approved replay of the original failed snapshot.

## Inheritance (`extends`)

An entry may carry `extends: "<layer>:<label>"` to inherit another action's definition as its base: the base's `command`, `options`, `inputs`, `runOptions`, etc. apply, and fields the entry writes itself win (an extends entry may even omit `command` — it inherits the base's). Typical use: a session-layer variant that pins a workspace action's behavior without copying it.

Resolution rules worth knowing:

- References resolve against **source-qualified raw entries**: `extends: "global:build"` always means the global file's own definition. Same-label entries in other sources are independent.
- Explicit inheritance merges `options.env` by key and `inputs` by id; the derived entry wins for fields it writes. `favorite` is the exception: it never inherits, so the derived entry must set its own flag.
- Chains (`a` extends `b` extends `c`) resolve regardless of declaration order.
- An unresolvable or cyclic reference is not silently dropped: the entry keeps its `extends` marker and running it fails with `unknown-extends` naming the missing reference — fix by defining or correcting the target.

## Independent sources across layers

Same `label` in several layers produces independent Actions (`global:build`, `workspace:build`, `session:build`). There is no automatic precedence, override, or field inheritance. Reuse requires explicit `extends`. Within one file, **every occurrence** of a duplicate label is excluded with source errors, while other labels still load. Configuration inspection/writes reject ambiguous duplicate-label files with `invalid-file`, never silently selecting one occurrence.

Fault tolerance is per entry: an entry missing `label`/`command` (and not inheriting `command` via `extends`) or carrying an invalid field value is skipped with a source-level error message; the rest of the file still loads. Validation errors are field-precise — the source banner's error details carry strings of the form `actions[<index>].<path>: <message>` (e.g. `actions[0].inputs[0].options: …`), so locate and fix exactly what is named. After editing, check the panel's source banner (or `actions_query`) for degradation errors.

## Choosing the layer

- **Workspace** (`.dsh/actions.json`): anything the project shares — build/check/dev/test commands, codegen, local CI. Commit it with the repo.
- **Global** (`~/.dsh/actions.json`): personal conveniences that should exist in every workspace. Use it sparingly; a workspace entry with the same label is independent.
- **Session**: use `actions_configure` with the explicit session layer for session-only actions (see [operating.md](operating.md)); when it proves useful, ask the Agent to create an equivalent definition in the workspace or global layer. The panel has no promotion control.

## Verify before you finalize

An action you just authored has never run — a typo in `command` or a wrong `cwd` means the human's first click fails. How to close that gap depends on side effects:

- **Side-effect-free commands** (queries, checks, listings — anything that only reads): run it once yourself with `actions_run`, confirm the output is what the action promises, and only then consider the job done.
- **Commands with side effects** (builds, deploys, file writes, anything mutating): do **not** run them on the user's behalf just to "verify". Finish the definition, then explicitly tell the user the action is in place and suggest they try it when convenient — the first real run is theirs to choose.

## Write complex commands as scripts

When a command grows multi-step logic, conditionals, or non-trivial quoting, do not cram it into one `command` line. Write a script in the workspace (e.g. `scripts/deploy.mjs` — Node is available) and let the action just run the script:

```jsonc
{
  "label": "deploy",
  "command": "node scripts/deploy.mjs --env ${input:env}",
  "detail": "Build, pack, and deploy to the chosen environment",
  "inputs": [
    { "id": "env", "type": "select", "options": ["staging", "production"], "default": "staging" }
  ]
}
```

```js
// scripts/deploy.mjs
#!/usr/bin/env node
const env = process.argv[process.argv.indexOf('--env') + 1] ?? 'staging';
// …multi-step logic lives here, testable on its own: node scripts/deploy.mjs --env staging
```

Why: JSON string + shell quoting is a double-escaping trap that produces commands nobody can read or review; a script file is versioned with the repo, reviewable in a diff, and debuggable standalone (`node scripts/deploy.mjs …`) without touching the action at all. Keep `command` itself a single boring invocation.

## Not supported (do not author these)

`type: "process"`, `command`-type inputs (the V1 subset is `string`/`select` only), `problemMatcher`, `isBackground`, `dependsOn` / `dependsOrder`, `group`, platform override blocks (`windows`/`osx`/`linux`), `customExecution`, and all other `presentation` fields (`reveal`/`focus`/`clear`/…). They are ignored or rejected — keep definitions inside the supported subset above.

## Authoring workflow

1. Edit (or create) the appropriate layer's `actions.json`. In the panel, each layer header's edit button opens the exact file in DSH's file viewer.
2. Keep `label` short and stable — it is unique within the file and the stable-id basis. Put the explanation in `detail`.
3. For commonly used panel-visible Actions, add a semantic Iconify `icon` (prefer `lucide:` and reuse the same icon for the same purpose). It remains UI-only.
4. Set `runOptions.instancePolicy: "reject"` for actions that must never overlap (watchers, migrators, anything stateful); set `approval` for destructive ones.
5. Verify: `actions_query` shows the new/changed entry (respecting `agentVisible`), or the panel updates automatically — saving a configuration file takes effect without a manual refresh. If an entry is missing, check the source banner for a per-entry validation error.
