---
title: "Workflows (Experimental)"
description: "The workflow is the engine of the FlowMCP CLI that runs a fixed sequence of steps as its own process next to an agent. It does as much as possible deterministically; where it needs the agent, it..."
family: "specification"
spec_version: "4.4.0"
spec_file: "27-workflow.md"
order: 27
section: "specification"
normative: true
generated_at: "2026-12-22T05:56:44.066Z"
generated_from: "specification/4.4.0/draft/spec/27-workflow.md"
generator: "scripts/generate-docs-payload.mjs"
edit_warning: "This file is auto-generated. Source: specification/4.4.0/draft/spec/27-workflow.md."
---


The workflow is the engine of the FlowMCP CLI that runs a fixed sequence of steps as its own process next to an agent. It does as much as possible deterministically; where it needs the agent, it hands the ball back with a clear instruction — ask the user, start a subagent — and continues once the answer is in. This ping-pong between the agent and the engine is the method: a skill shows steps but leaves the agent free, and wherever the agent can decide differently, results stop being comparable. A workflow fixes the method.

Two things run on the engine:

| | What it is | Where it comes from | Chapter |
|---|---|---|---|
| Benchmark | A folder with a sequence of steps, an expectation of its output, a converter and a report | `benchmarks/<namespace>/<name>/` in a schema folder | [28-benchmarks.md](/specification/benchmarks/) |
| Login | A sign-in at a provider that keeps the token in an encrypted store | a template in the CLI config | [29-login.md](/specification/login/) |

There are no loose workflow files. Whoever only wants a sequence of steps writes a benchmark with a plain expectation.

The engine is switched off until the user turns it on. It carries the experimental version `4.4`; the step file format is `flowmcp-workflow` in format version `0.3.0-experimental`. Everything on this page may change before it becomes normative. No part of it changes the schema format.

---

## Switching It On

The engine is enabled by one `experimental` block in the CLI config (`~/.flowmcp/config.json`). Without it every `workflow` command fails with `FMC:R-CLI:WFL-E001`.

```json
"experimental": {
    "version": "4.4",
    "workflows": { "enabled": true },
    "tokenStore": { "file": "experimental/tokens.db", "keySource": "env:FLOWMCP_DB_KEY" },
    "harnessSessionDirs": { "claude-code": "~/.claude/projects" },
    "oauth": { "enabled": true, "logins": { } }
}
```

| Field | Meaning |
|---|---|
| `workflows.enabled` | Allows `flowmcp workflow …`. |
| `harnessSessionDirs` | Where the agent harness writes its session files; needed for verified runs ([28-benchmarks.md](/specification/benchmarks/#session-verification)). |
| `tokenStore`, `oauth` | See [29-login.md](/specification/login/). |

The CLI MUST NOT create, change or delete a `.env` file.

---

## The Step File

A step file exports one object `workflow` with four parts. In a benchmark it is the file `workflow.mjs`; a login builds it from its template.

```javascript
export const workflow = {
    header: {
        format: 'flowmcp-workflow',
        formatVersion: '0.3.0-experimental',
        name: 'cli',
        version: '0.4.0',
        description: 'Measures the structure of the FlowMCP CLI.',
        verification: true,
        tokenAccess: [],
        harness: { name: 'claude-code' },
        resumable: true,
        limits: { runMinutes: 30, maxParallelSubagents: 3 }
    },
    input: [
        { key: 'patch', type: 'string', required: true, description: 'git format-patch output from the start hash to now' }
    ],
    steps: [ /* see Step Kinds */ ],
    result: { step: 'score' }
}
```

The file is loaded through the same security scan as a schema ([05-security.md](/specification/security/)): no imports, no file system, no process access. Everything a step needs comes in through the input, the cache of earlier steps or a tool call.

### Header

| Field | Rule |
|---|---|
| `format`, `formatVersion` | `flowmcp-workflow`, `0.3.0-experimental`. |
| `name` | Lower case, digits and `-`. In a benchmark it equals the folder name. |
| `version` | Three-part version of the step file. In a benchmark it equals the benchmark version. |
| `verification` | `true` binds the run to the agent session that started it. A benchmark MUST verify (`FMC:R-CLI:WFL-E006`). |
| `tokenAccess` | Every key or token the step file's tool calls use, as `{ name, access: 'use' }`. `write` is reserved for login templates (`FMC:R-CLI:WFL-E009`). A tool that needs an undeclared key is refused (`FMC:R-CLI:WFL-E021`). |
| `harness` | The agent harness whose session files are read, today `claude-code`. |
| `resumable` | Whether a stopped run may continue with `workflow resume`. |
| `limits` | `runMinutes` 1 to 30, `maxParallelSubagents` 1 to 10, `maxUsd` 0 to 100. |

`input` lists the values the run is started with (`boolean`, `number` or `string`). A start with input that does not fit fails with `FMC:R-CLI:WFL-E010`. The first step checks the form of a string; a string that is not what it should be stops the run with the code of that step. `result.step` names the step whose output is the result of the run; without it the last step is used.

### Step Kinds

Every step has `id`, `kind`, `progress` (`lines` or `silent`), `resumable` and `verification: { checks }`. A step MAY carry `when: { value, equals }` and is skipped when the referenced value differs.

| Kind | Does | Fields | Wakes the agent |
|---|---|---|---|
| `toolCall` | Calls FlowMCP tools by their id (see [16-id-schema.md](/specification/id-schema/)). | `calls[]` with `id`, `tool`, `params`, optional `costUsdMax`; `onError` `fail` or `continue` | no |
| `compute` | Runs a handler `( { input, cache } )` over earlier results. | `handler` | no |
| `gate` | Stops the run with `FMC:R-CLI:WFL-E023` when a check fails. | `require[]` of `equals`, `evaluate`, `money`, `present`; `onFail: 'stop-with-code'` | no |
| `user` | Asks the user a question with fixed options. | `question`, `options`, `timeoutMinutes` 1 to 30 | `ask-user` |
| `subagents` | Hands one task to several fresh subagents and collects their answers (System 2, see [28-benchmarks.md](/specification/benchmarks/#system-1-and-system-2)). | `task` with `template`, `answer` (a JSON schema), `compareField`; `calls[]` with `id`, `params`, `expect`, `timeoutMinutes` | `spawn-agent` |
| `evaluate` | Reads the session files and judges them with a handler. | `reads` (`session:main`, `session:subagents`), `handler`, `output` | no |

The kinds above belong to benchmarks; the kinds `receive`, `exchange`, `verify` and `commit` belong to login templates ([29-login.md](/specification/login/)). A kind in the wrong place fails with `FMC:R-CLI:WFL-E008`.

An answer schema (`answer` of `subagents`, the expectation of a benchmark) names per field its `type`; a field that may be `null` carries `nullable: true`.

A new kind is added when a benchmark needs a building block the engine does not have; it is added here first.

### References

Strings in params, templates and `when` may refer to values of the run:

| Form | Value |
|---|---|
| `{{input:<key>}}` | A start input. |
| `{{cache:<stepId>:<path>}}` | A field of the stored output of an earlier step. |
| `{{param:<key>}}` | A param of the current subagent call. The params of a call are resolved first (they may refer to input and cache), then the template is rendered once per call, so each call gets its own prompt. |

A reference that cannot be resolved stops the step with `FMC:R-CLI:WFL-E022`.

---

## Running

| Command | Purpose |
|---|---|
| `flowmcp workflow list` | The benchmarks of all schema folders and the configured logins. |
| `flowmcp workflow start <ref> [--input '<json>'] [--input-stdin <key>] [--session <id>] [--foreground]` | Starts a run. `--input-stdin <key>` reads the text piped to the command as the string input `<key>`; this is how an input longer than the command line arrives, for example a whole repository as `git diff` (`FMC:R-CLI:ENV-E040` when nothing can be read). `<ref>` is `benchmark:[<source>:]<namespace>/<name>` or `login:<name>`. Without `--foreground` the run detaches and the answer names the run id `wf-YYYYMMDD-NNN`. |
| `flowmcp workflow watch <runId> [--next]` | Prints progress lines and ends at the first line that needs the agent. |
| `flowmcp workflow status [<runId>]` | All runs, or one run with its steps, open actions and verification. |
| `flowmcp workflow task <runId> <callId> --session <id>` | The prompt for one subagent. |
| `flowmcp workflow submit <runId> <id> '<json>' [--session <id>]` | Answers an open question (`a-NN`) or hands in a subagent's answer (`<callId>`). |
| `flowmcp workflow result <runId>` · `flowmcp workflow cache <runId> <stepId>` | The result of a finished run; the stored output of one step. |
| `flowmcp workflow resume <runId> --from <n\|next> [--force]` | Continues a stopped run; earlier steps come from their stored output. |
| `flowmcp workflow cancel <runId>` | Stops the run before its next step. |
| `flowmcp workflow rebuild benchmark:<namespace>/<name>` | Scores every stored measurement of the benchmark again with its current version ([28-benchmarks.md](/specification/benchmarks/#where-the-output-lives)). |

The `<source>:` part is needed only when two schema folders carry a benchmark of the same namespace and name; without it such a start fails with `FMC:R-CLI:BEN-E007`.

`watch` wakes the agent with exactly three kinds of line:

| Line | Meaning |
|---|---|
| `ACTION a-NN <kind> <target>` | The run waits: `ask-user`, `spawn-agent` or `login`. |
| `DONE <runId>` | The run finished; read it with `workflow result`. |
| `FAILED <runId> <text>` | The run stopped with a code. |

### Agent Rules

1. An agent MUST follow a run with a background watcher (in Claude Code: the Monitor tool on `flowmcp workflow watch <runId>`). Every other FlowMCP command runs without it.
2. On `ask-user` the agent MUST ask the user and submit the user's choice; it MUST NOT choose for the user.
3. On `spawn-agent` the agent MUST fetch the prompt with `workflow task` and start a fresh subagent with **exactly** that text. The subagent submits its own answer with the command at the end of the prompt.
4. On `login` the agent shows the user the sign-in address from `workflow status`; the run waits for the browser.
5. Each id takes one answer. A second submit fails with `FMC:R-CLI:WFL-E017`.

### Run Store and Caching

Runs live in the grading folder of the CLI (`--grading-data`, else `FLOWMCP_GRADING_DATA`, else `gradingDataDir` in the config, else `~/.flowmcp/grading`):

| Run of | Folder |
|---|---|
| a benchmark | `<grading folder>/benchmarks/<namespace>/<name>/runs/<runId>/` |
| a login | `<grading folder>/logins/<name>/runs/<runId>/` |

Each run folder holds `state.json` (with the whole input, so every run can be checked against what it was given), `progress.log`, one file per finished step (`steps/NN-<stepId>.json`) and the answers in `inbox/`. Later steps read earlier outputs from there (`{{cache:…}}`), `resume` skips the stored steps, and `result` and `cache` read them after the run. A run id is unique across all run folders.

`state.json` also keeps the times of each step and of each subagent task (given out, answer read). A verified run adds what the end check read from the session files: the tokens of each subagent and the commands of the main session during the run, without their text. A benchmark measurement copies these into its `run` ([28-benchmarks.md](/specification/benchmarks/#raw-output-and-outputjson)).

The cache lives inside one run only. A new run measures again; results are never shared between runs.

---

## Codes

The engine's codes belong to the origin `FMC:R-CLI` (see [30-codes.md](/specification/codes/)).

| Class | Covers |
|---|---|
| `WFL` | Config, step file, input, session, actions, answers, limits, resume, engine process. |
| `BEN` | Benchmark folders, expectation, output, report ([28-benchmarks.md](/specification/benchmarks/#codes)). |
| `TOK`, `OAU`, `RED` | Token store, logins, redaction ([29-login.md](/specification/login/)). |

Every code arrives in the `codes` of the CLI answer together with its fix. `flowmcp help workflow` lists the commands.

---

<!-- IMPLEMENTED-BY — rendered backlink lives in the dist (generated/bridge/<family>/<stem>.backlink.md); source stays authored-only (F2 Dist-Split) -->
## Related

- [./00-overview.md](/specification/overview/) — see chapter 00.
- [./05-security.md](/specification/security/) — see chapter 05.
- [./07-tasks.md](/specification/tasks/) — see chapter 07.
- [./16-id-schema.md](/specification/id-schema/) — see chapter 16.
- [./26-agent-cli-usage.md](/specification/agent-cli-usage/) — see chapter 26.
- [./28-benchmarks.md](/specification/benchmarks/) — see chapter 28.
- [./29-login.md](/specification/login/) — see chapter 29.
- [./30-codes.md](/specification/codes/) — see chapter 30.
