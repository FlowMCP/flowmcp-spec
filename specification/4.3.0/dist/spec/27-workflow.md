---
title: "Workflow and Login (Experimental)"
description: "This chapter describes two experimental parts of the FlowMCP CLI: **workflows**, files of steps that run as their own process next to an agent, and **logins**, a special workflow that signs in at a..."
family: "specification"
spec_version: "4.3.0"
spec_file: "27-workflow.md"
order: 27
section: "specification"
normative: true
generated_at: "2026-12-20T14:50:52.805Z"
generated_from: "specification/4.3.0/draft/spec/27-workflow.md"
generator: "scripts/generate-docs-payload.mjs"
edit_warning: "This file is auto-generated. Source: specification/4.3.0/draft/spec/27-workflow.md."
---


This chapter describes two experimental parts of the FlowMCP CLI: **workflows**, files of steps that run as their own process next to an agent, and **logins**, a special workflow that signs in at a provider and keeps the token in an encrypted store. Both are switched off until the user turns them on. They carry the experimental version `4.4`; the file format is `flowmcp-workflow` in format version `0.2.0-experimental`. Everything on this page may change before it becomes normative.

Neither part changes the schema format. A schema that needs a token still names only the key in `requiredServerParams` (see [01-schema-format.md](/specification/schema-format/)); it does not know whether the value comes from the `.env` or from a login.

---

## Switching It On

Workflows and logins are enabled by one `experimental` block in the CLI config (`~/.flowmcp/config.json`). Without it every `workflow` command fails with `WFL-001`.

```json
"experimental": {
    "version": "4.4",
    "workflows": { "enabled": true },
    "tokenStore": { "file": "experimental/tokens.db", "keySource": "env:FLOWMCP_DB_KEY" },
    "harnessSessionDirs": { "claude-code": "~/.claude/projects" },
    "oauth": { "enabled": true, "logins": { "<name>": { "template": "oauth2", "params": { } } } }
}
```

| Field | Meaning |
|---|---|
| `workflows.enabled` | Allows `flowmcp workflow …`. |
| `tokenStore.file` | The encrypted token store, relative to `~/.flowmcp`. |
| `tokenStore.keySource` | Where the key of the store comes from: `env:<NAME>`, a value the user enters into the `.env`. |
| `harnessSessionDirs` | Where the agent harness writes its session files; needed for verified workflows. |
| `oauth.logins` | One entry per login, each built from a template. |

Rules:

1. The CLI MUST NOT create, change or delete a `.env` file. The key of the token store and every client secret are entered by the user; the CLI only reads them.
2. A token received by a login MUST NOT be written to the `.env`. It lives only in the token store.

---

## The Workflow File

A workflow is an `.mjs` file in `~/.flowmcp/experimental/workflows/` that exports one object `workflow` with four parts.

```javascript
export const workflow = {
    header: {
        format: 'flowmcp-workflow',
        formatVersion: '0.2.0-experimental',
        name: 'sample-bench',
        version: '0.1.0',
        description: 'Two subagents describe one item.',
        type: 'benchmark',
        verification: true,
        tokenAccess: [],
        harness: { name: 'claude-code' },
        resumable: true,
        limits: { runMinutes: 5, maxParallelSubagents: 2 }
    },
    input: [
        { key: 'item', type: 'string', required: true, description: 'Thing to describe' }
    ],
    steps: [ /* see Step Kinds */ ],
    result: { step: 'ask' }
}
```

### Header

| Field | Rule |
|---|---|
| `format`, `formatVersion` | `flowmcp-workflow`, `0.2.0-experimental`. |
| `name` | Lower case, digits and `-`; the file is found by this name. |
| `type` | `workflow`, `benchmark` or `login`. Logins come only from templates (see Login). |
| `verification` | `true` binds the run to the agent session that started it. A `benchmark` MUST verify (`WFL-006`). |
| `tokenAccess` | Every key or token the workflow's tool calls use, as `{ name, access: 'use' }`. `write` is reserved for login templates (`WFL-009`). A tool that needs an undeclared key is refused (`WFL-021`). |
| `harness` | The agent harness whose session files are read, today `claude-code`. |
| `resumable` | Whether a stopped run may continue with `workflow resume`. |
| `limits` | `runMinutes` 1 to 30, `maxParallelSubagents` 1 to 10, `maxUsd` 0 to 100. |

`input` lists the values the run is started with (`boolean`, `number` or `string`). A start with input that does not fit fails with `WFL-010`. `result.step` names the step whose output is the result of the run; without it the last step is used.

### Step Kinds

Every step has `id`, `kind`, `progress` (`lines` or `silent`), `resumable` and `verification: { checks }`. A step MAY carry `when: { value, equals }` and is skipped when the referenced value differs.

| Kind | Does | Fields | Wakes the agent |
|---|---|---|---|
| `toolCall` | Calls FlowMCP tools by their id (see [16-id-schema.md](/specification/id-schema/)). | `calls[]` with `id`, `tool`, `params`, optional `costUsdMax`; `onError` `fail` or `continue` | no |
| `compute` | Runs a handler `( { input, cache } )` over earlier results. | `handler` | no |
| `gate` | Stops the run with `WFL-023` when a check fails. | `require[]` of `equals`, `evaluate`, `money`, `present`; `onFail: 'stop-with-code'` | no |
| `user` | Asks the user a question with fixed options. | `question`, `options`, `timeoutMinutes` 1 to 30 | `ask-user` |
| `subagents` | Hands one task to several fresh subagents and collects their answers. | `task` with `template`, `answer` (a JSON schema), `compareField`; `calls[]` with `id`, `params`, `expect`, `timeoutMinutes` | `spawn-agent` |
| `evaluate` | Reads the session files and judges them with a handler. | `reads` (`session:main`, `session:subagents`), `handler`, `output` | no |

### References

Strings in params, templates and `when` may refer to values of the run:

| Form | Value |
|---|---|
| `{{input:<key>}}` | A start input. |
| `{{cache:<stepId>:<path>}}` | A field of the stored output of an earlier step. |
| `{{param:<key>}}` | A param of the current subagent call. |

A reference that cannot be resolved stops the step with `WFL-022`.

---

## Running a Workflow

| Command | Purpose |
|---|---|
| `flowmcp workflow list` | The workflow files and the configured logins. |
| `flowmcp workflow start <ref> [--input '<json>'] [--session <id>] [--foreground]` | Starts a run. `<ref>` is a file name without `.mjs`, or `login:<name>`. Without `--foreground` the run detaches and the answer names the run id `wf-YYYYMMDD-NNN`. |
| `flowmcp workflow watch <runId> [--next]` | Prints progress lines and ends at the first line that needs the agent. |
| `flowmcp workflow status [<runId>]` | All runs, or one run with its steps, open actions and verification. |
| `flowmcp workflow task <runId> <callId> --session <id>` | The prompt for one subagent. |
| `flowmcp workflow submit <runId> <id> '<json>' [--session <id>]` | Answers an open question (`a-NN`) or hands in a subagent's answer (`<callId>`). |
| `flowmcp workflow result <runId>` · `flowmcp workflow cache <runId> <stepId>` | The result of a finished run; the stored output of one step. |
| `flowmcp workflow resume <runId> --from <n\|next> [--force]` | Continues a stopped run; earlier steps come from their stored output. |
| `flowmcp workflow cancel <runId>` | Stops the run before its next step. |
| `flowmcp workflow store create` · `flowmcp workflow store status` | Creates the token store; lists stored tokens without values. |

`watch` wakes the agent with exactly three kinds of line:

| Line | Meaning |
|---|---|
| `ACTION a-NN <kind> <target>` | The run waits: `ask-user`, `spawn-agent` or `login`. |
| `DONE <runId>` | The run finished; read it with `workflow result`. |
| `FAILED <runId> <text>` | The run stopped with a code. |

### Agent Rules

1. An agent MUST follow a workflow run with a background watcher (in Claude Code: the Monitor tool on `flowmcp workflow watch <runId>`). Every other FlowMCP command runs without it.
2. On `ask-user` the agent MUST ask the user and submit the user's choice; it MUST NOT choose for the user.
3. On `spawn-agent` the agent MUST fetch the prompt with `workflow task` and start a fresh subagent with **exactly** that text. The subagent submits its own answer with the command at the end of the prompt.
4. On `login` the agent shows the user the sign-in address from `workflow status`; the run waits for the browser.
5. Each id takes one answer. A second submit fails with `WFL-017`.

### Run Store and Caching

Each run has its own folder `~/.flowmcp/experimental/runs/<runId>/` with `state.json`, `progress.log`, one file per finished step (`steps/NN-<stepId>.json`) and the answers in `inbox/`. Later steps read earlier outputs from there (`{{cache:…}}`), `resume` skips the stored steps, and `result` and `cache` read them after the run.

The cache lives inside one run only. A new run measures again; results are never shared between runs.

---

## Benchmark and Verification

A workflow with `verification: true` is bound to the agent session that starts it: `--session "$CLAUDE_CODE_SESSION_ID"` is required (`WFL-011`), and every later command from another session is refused (`WFL-019`). The CLI reads the harness session files under `harnessSessionDirs` and checks each subagent call:

| Check | Passes when |
|---|---|
| `prompt-as-declared` | The first message of the subagent equals the prompt the run gave out. |
| `protocol-as-expected` | The main session started exactly one subagent with this prompt, and its model equals `expect.model` when given. |
| `submit-from-same-agent` | The submit command for this call is in the subagent's own session file. |

Every prompt starts with `Benchmark task: <name>-<runId>-<callId>`, which makes each call findable and keeps runs apart.

The checks run once when the answer is submitted, as an early hint, and again at the end of the run against the final session files; the result at the end decides. A harness may write the record of parallel subagent calls only after they return, so a check at submit time can report a call as missing that the end check finds. Each call is counted once by its tool-call id, so repeated records of the same message do not count twice, while two separate starts do.

An `evaluate` step adds own judgements, for example that each subagent of this run appears exactly once (`custom` check). The run is `valid` only when every check passed at the end. `resume --force` continues in another session, and the run then stays without a valid verification.

---

## Login

A login is a workflow of type `login` built from a template. The config names the template and fills its params; the steps are fixed.

```json
"logins": {
    "example": {
        "template": "oauth2",
        "params": {
            "provides": "EXAMPLE_ACCESS_TOKEN",
            "authorizeUrl": "https://auth.example.com/authorize",
            "tokenUrl": "https://auth.example.com/token",
            "clientId": "<client-id>",
            "clientAuth": "body",
            "clientSecret": "{{env:EXAMPLE_CLIENT_SECRET}}",
            "scopes": [ "read" ],
            "probe": "example/tool/whoAmI"
        }
    }
}
```

`flowmcp workflow start login:example` runs four steps:

| Step | Does |
|---|---|
| `receive` | Opens a receiver on the loopback address, wakes the agent with `ACTION a-NN login example` and waits for the browser (`receiveSeconds`, 30 to 600). |
| `exchange` | Trades the code for a token at `tokenUrl`, with PKCE (`S256`). |
| `verify` | Calls the `probe` tool with the new token; a token that fails is not kept (`OAU-009`). |
| `commit` | Writes the token, its refresh token and expiry into the token store. |

### Template `oauth2`

| Param | Required | Meaning |
|---|---|---|
| `provides` | yes | The server param the token fills. |
| `authorizeUrl`, `tokenUrl` | yes | Endpoints of the provider (`https`, or `http` on `127.0.0.1` for tests). |
| `clientId` | yes | Client id of the app; may be `{{env:NAME}}`. |
| `clientAuth` | yes | `body`, `basic` or `none` (public client with PKCE). `body` and `basic` need `clientSecret`; `none` forbids it. |
| `scopes` | yes | As narrow as possible. |
| `probe` | yes | A cheap tool call that needs the token. |
| `clientSecret` | no | Only as `{{env:NAME}}`. |
| `pkce` | no | `S256` (default) or `none`. |
| `redirect`, `port`, `redirectUrl` | no | `loopback-any-port` (default), `loopback-registered-port` or `https`. |
| `refresh` | no | Renew an expired token with the refresh token, without the browser (default `true`). |
| `quirks` | no | Fixed extra parameters of the sign-in address: `access_type`, `include_granted_scopes`, `prompt`. |

Unknown or missing params fail before the run starts (`OAU-002`, `OAU-003`). The templates `oauth2-discovery` and `atproto` are planned.

### Token Store and Use

| Rule | |
|---|---|
| Store | One encrypted SQLite file; its key is read from the `.env` through `keySource` (`TOK-006` when it is missing). |
| Counting | A stored token counts like a key from the `.env` for `requiredServerParams`: in `call`, in workflows and in `grading … --with-keys`; `search`, `list` and `doctor` show the tool as enabled. |
| Conflict | The same name in the `.env` and in the store fails with `TOK-001`. |
| Expiry | An expired token is renewed with its refresh token when the template allows it; otherwise `TOK-005`, and the login has to run again. |
| Redaction | Values of stored tokens and secrets are replaced by `[redacted:<NAME>]` in every answer and every run file. Values shorter than 8 characters cannot be searched for and are named with `RED-002`. |

---

## Error Codes

| Family | Covers |
|---|---|
| `WFL-001`..`WFL-037`, `WFL-099` | Config, workflow file, input, session, actions, answers, limits, resume, engine process. |
| `TOK-001`..`TOK-007` | Token store and key lookup: conflict, missing, expired, not renewable. |
| `OAU-001`..`OAU-012` | Login templates, params, sign-in, token exchange, probe. |
| `RED-001`..`RED-002` | Redaction in run files. |

Every code arrives in the `errors[]` of the CLI answer together with its fix. `flowmcp help workflow` lists the commands.

---

<!-- IMPLEMENTED-BY — rendered backlink lives in the dist (generated/bridge/<family>/<stem>.backlink.md); source stays authored-only (F2 Dist-Split) -->
## Related

- [./00-overview.md](/specification/overview/) — see chapter 00.
- [./01-schema-format.md](/specification/schema-format/) — see chapter 01.
- [./05-security.md](/specification/security/) — see chapter 05.
- [./07-tasks.md](/specification/tasks/) — see chapter 07.
- [./16-id-schema.md](/specification/id-schema/) — see chapter 16.
- [./26-agent-cli-usage.md](/specification/agent-cli-usage/) — see chapter 26.
