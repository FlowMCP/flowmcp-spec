---
title: "Benchmarks (Experimental)"
description: "A benchmark is a structured way to reach a judgement with a verified method. It runs on the workflow engine ([27-workflow.md](./27-workflow.md)), measures a subject — for example one repository at..."
family: "specification"
spec_version: "4.4.0"
spec_file: "28-benchmarks.md"
order: 28
section: "specification"
normative: true
generated_at: "2026-12-22T06:01:40.193Z"
generated_from: "specification/4.4.0/draft/spec/28-benchmarks.md"
generator: "scripts/generate-docs-payload.mjs"
edit_warning: "This file is auto-generated. Source: specification/4.4.0/draft/spec/28-benchmarks.md."
---


A benchmark is a structured way to reach a judgement with a verified method. It runs on the workflow engine ([27-workflow.md](/specification/workflow/)), measures a subject — for example one repository at one git hash — and returns numbers that stay comparable over time: not only the same content, but the same way it was measured. A run today and a run in three months end up in one chart. That is what makes hill climbing possible: repeated measurements show whether the subject gets better.

A wrongly measured benchmark is expensive: work that follows it goes in the wrong direction. Therefore a benchmark MUST be verifiable — it can be checked whether it was carried out as declared — and it MUST prove what it did: its output, its expectation of that output and its report belong to it.

The folder is called `benchmarks` because the benchmark is the hardest of the things that run on the engine. Whoever only wants a sequence of steps writes a benchmark with a plain expectation.

---

## Terms

| Term | Meaning | Example |
|---|---|---|
| Benchmark | The fixed method with a version: which metrics, which rules (each with "valid since"), which questions, which steps. | `code/cli` version `0.4.0` |
| Subject state | What is measured at one point, for a repository the repository at one git hash. | `flowmcp-cli@672ce47` |
| Change | What differs between two states (`git diff a..b`); decides what is looked at again. | `5626d78..672ce47` |
| Measurement | One run of a benchmark against one state; verified; input, cost and output stored. | measurement of `code/cli` 0.4.0 at `672ce47` |
| Output | A value per metric, the scores of the state, and the findings with file and line. | `output.json` |
| Series | All measurements of the same benchmark version at different states. Only a series is comparable. | month ends February to December |

A measurement carries: the subject state and the benchmark version, every metric with its kind and stage, the change to the previous state, the cost (time, money) and the verification. An invalid measurement does not enter the series.

---

## The Folder

A benchmark is a folder in a schema folder, next to `providers/`. The CLI reads every folder below `benchmarks/` of every entry of `schemaFolders[]`; there is no registration step.

```
<schema folder>/
├── providers/
└── benchmarks/
    └── <namespace>/
        └── <name>/
            ├── index.mjs          entry point for the CLI, names every part
            ├── workflow.mjs       the steps (header, input, steps)
            ├── benchmark.mjs      metrics, chapters, goals, versions, expectation, scoring
            ├── converter.mjs      output to chart data
            ├── report/            template and chart code of the report
            └── skills/            start skill and report skill
```

Every part is mandatory. A folder that misses one is not loaded (`FMC:R-CLI:BEN-E002`). Namespace and name follow the rules of schema namespaces: lower case letters, digits and `-`. Benchmarks about code live in the namespace `code`; the benchmark of the FlowMCP CLI is `benchmarks/code/cli/`.

Every `.mjs` file of the folder is loaded through the security scan of schemas ([05-security.md](/specification/security/)). A benchmark reads nothing on its own: what it measures comes in as input of its run, as the output of an earlier step or through a tool call.

### `index.mjs`

```javascript
export const benchmark = {
    format: 'flowmcp-benchmark',
    formatVersion: '0.1.0-experimental',
    namespace: 'code',
    name: 'cli',
    version: '0.4.0',
    description: 'Structure, tests and codes of the FlowMCP CLI.',
    parts: {
        workflow: 'workflow.mjs',
        benchmark: 'benchmark.mjs',
        converter: 'converter.mjs',
        report: 'report/report.mjs',
        skills: [ 'start', 'report' ]
    }
}
```

| Field | Rule |
|---|---|
| `format`, `formatVersion` | `flowmcp-benchmark` and a format version the CLI knows; every field of the example is present and of its kind (`FMC:R-CLI:BEN-E008`). |
| `namespace`, `name` | Equal the folder names (`FMC:R-CLI:BEN-E003`). |
| `version` | Three-part version of the benchmark; equal to `header.version` of `workflow.mjs` (`FMC:R-CLI:BEN-E004`). |
| `parts` | Every file named here exists in the folder (`FMC:R-CLI:BEN-E002`). `skills` names the skill files in `skills/` without `.mjs`; `start` and `report` are mandatory. |

### `benchmark.mjs`

```javascript
export const rules = {
    goals: [ { id: 'sicherheit', label: 'Sicherheit', question: '…', minScore: 3.5 } ],
    chapters: [ { id: 'rueckgrat', label: 'Rückgrat', goal: 'sicherheit', question: '…', maxPoints: 20 } ],
    metrics: [
        { id: 'R1', chapter: 'rueckgrat', question: 'Codes with at least one test case', mark: 'D', stage: 2,
          measureRule: 1, scoreRule: 1, state: 'counts', since: '0.1.0', threshold: 0.95, target: 1 }
    ],
    versions: [ { version: '0.4.0', kind: 'minor', change: '…' } ],
    expectation: { /* JSON schema of the raw output of the last step */ }
}

export const handlers = {
    score: ( { raw, rules } ) => ( { output } )
}
```

| Part | Rule |
|---|---|
| all | Every field of the example is present with its kind; ids are unique, every chapter names a known goal and every metric a known chapter, `mark`, `stage`, `state` and `kind` take only the values below. A rule that breaks this is not loaded (`FMC:R-CLI:BEN-E009`). |
| `goals` | The big aims, without technique, in their order. Each has a question and a minimum score. |
| `chapters` | Each chapter belongs to exactly one goal, asks one question and has a maximum of points; the maximum is its weight in the total. |
| `metrics` | The smallest unit. See [Metrics](#metrics). |
| `versions` | The history of the benchmark, newest first. |
| `expectation` | What the last step of the run MUST return, in the form of the expectation of a step ([27-workflow.md](/specification/workflow/)); a field that may be `null` (a pending value) carries `nullable: true`. A run whose raw output does not fit is not stored as a measurement (`FMC:R-CLI:BEN-E010`). |
| `handlers.score` | A pure function from the raw values and the rules to the scored output. It is called after every run and again on every rebuild. |

### `converter.mjs` and `report/`

```javascript
export const handlers = {
    convert: ( { output, series, history } ) => ( { charts: { K0: { }, V2: { } } } )
}
```

The converter refines; it never scores again. Each chart has exactly one converter function, and each is a pure function versioned with the benchmark. The report reads only what the converter wrote.

```javascript
export const handlers = {
    render: ( { output, charts } ) => ( { html } )
}
```

`convert` gets the scored output, the series of its version and the history; `charts` maps chart ids to objects or lists.

The history lists every stored measurement of the benchmark, of every version and of both types, as one score header each. The header has the same shape in every version, so a report can show calibration and final measurements of all versions side by side even when the output of a version changed:

| Field | Content |
|---|---|
| `version`, `measurement` | The version folder and the measurement folder. |
| `readable` | `false` when `output.json` cannot be read; all fields below are then `null`. |
| `runId`, `type`, `occasion`, `finishedAt`, `hash` | From `run`, `measurement` and `subject`. |
| `valid` | The verification of the run passed. |
| `score`, `releasable` | From `total`. |
| `below` | The number of metrics below their threshold. |

A measurement scored again by `rebuild` appears once per version folder with the same `runId`. `history` is `null` when the grading folder cannot be listed. `render` returns the page as non-empty text. A handler that throws or returns something else fails with `FMC:R-CLI:BEN-E012`.

`report/report.mjs` builds the report of one measurement as one HTML page; further `.css` files in `report/` are copied next to it. The page holds two views: the report of this measurement and the overview over time.

### Skills

The skills of a benchmark are skills of scope `benchmark` ([14-skills.md](/specification/skills/#skill-types-v430)) in `skills/` of its folder. The start skill tells an agent what to gather and how to start the run; the report skill tells it how to read the result. An agent begins with `flowmcp skill show benchmark:code/cli/start`.

---

## Metrics

A metric is a share from 0 to 1: part divided by whole. It has two parts with a version of their own:

| Part | Holds | Field |
|---|---|---|
| Measure rule | What is counted: part and whole. | `measureRule` |
| Score rule | Threshold, target, chapter, points. | `scoreRule` |

| Field | Rule |
|---|---|
| `mark` | `D` deterministic: a fixed rule computes the value; every measurement of the same state gives the same value. `S1` System 1: one calibrated decision per item. `S2` System 2: a reasoned judgement by subagents. See [System 1 and System 2](#system-1-and-system-2). |
| `stage` | `1` correctable automatically, `2` detectable, correction needs a decision, `3` only by judgement. The output counts the stages apart, so that an automatic smoothing does not lift the score without anything essential having changed. |
| `state` | `observed` (measured and shown, does not count and takes no points), `counts`, `replaced` (an older measure rule, kept in the series). |
| `since` | The benchmark version from which the metric counts. Measured backwards, a rule counts only from the day it existed. |
| `threshold`, `target` | The lower bound and the expected value, shares from 0 to 1 with `threshold <= target`; equal when anything below the target already misses. Both `null` only for an `observed` metric that has no bounds yet. |

As much as possible is measured deterministically; what remains is broken into many small questions.

### Score

The score runs continuously from 1 to 5; higher is better, intermediate values such as 4.75 exist.

| Share | Score |
|---|---|
| below the threshold | `1 + share / threshold` |
| at the threshold | `2` |
| between threshold and target | `2 + 3 × (share − threshold) / (target − threshold)` |
| at or above the target | `5` |

A metric below its threshold does not cap anything; it marks its chapter as "threshold missed". The score of a chapter comes from the points of its counting metrics; the total is the weighted mean of the chapters, weighted by their maximum points.

| Statement | Holds when |
|---|---|
| passed | No counting metric is below its threshold. |
| releasable | The measurement passed, and every goal reaches its minimum score. A goal also fails when most of its measured chapters missed their threshold, whatever its score. A failed goal makes the measurement not releasable, however good the others are. A goal whose metrics are still pending makes the statement unknown. |

What is only embarrassing (a misspelling) costs points but does not exclude a release.

### Versions

A benchmark changes without making everything invalid. Each measurement stores only raw values; new metrics are appended, existing raw values never change. Every old measurement can therefore be scored again under every newer version, and a new measure rule can be measured again at every state from git.

| Place | When | What happens to old measurements |
|---|---|---|
| Patch | Texts, questions, charts, converter; a new metric in state `observed`. | Nothing; all outputs stay valid. |
| Minor | The scoring changes (threshold, target, weight, formula); an observed metric starts to count; a metric gets a new measure rule that was measured again at every point. | Scored again from their raw values; the series stays continuous. |
| Major | A new measure rule that cannot be measured again (for example one that needs System 1 or 2), or goals and chapters are cut anew. | Only the affected metric starts a new series; all others continue. |

The report shows per chapter where the version changed something.

---

## Measurements

| | Calibration measurement | Final measurement |
|---|---|---|
| Occasion | in between, for example after each phase | at the very end of a memo; at a release; backwards at month ends |
| Purpose | steer | counts |
| Cost | low | higher |
| Scope | from the hash of the phase: changed files and files that depend on them | the whole subject, plus the change since the last final measurement |
| Stages | everything deterministic; the questionnaire to one agent | all stages; the questionnaire to several agents, the median per question counts |
| Series | its own series per memo; not in the chart of scores | enters the series |

Both use the same benchmark version; a calibration measurement only leaves parts out. At the end one can compare how well the calibration predicted the final score.

Occasions are recognised from git: a month end is the last commit before the first of the month (`git rev-list --before`), a release is a tag, a memo end is the hash at which the memo is booked as finished.

### Raw Output and `output.json`

The last step of the run returns the raw output, checked against `expectation`:

| Field | Content |
|---|---|
| `subject` | `repo`, `hash` (hex, 7 to 40 characters), `from` (the start hash of the change, or `null`) |
| `measurement` | `type` (`calibration` or `final`), `occasion` (`phase`, `memo-end`, `release`, `month-end`, `manual`) |
| `values` | per metric id: `part`, `whole`, or `null` when pending |
| `findings` | per deviation: `metric`, `file`, `line`, `rule` |
| `questions` | the questions of System 1 and System 2 with their answers |
| `upkeep` | see [Upkeep](#upkeep) |

`handlers.score` turns it into `output.json`: the raw output unchanged plus `benchmark` (namespace, name, version), `run`, `metrics`, `chapters`, `goals` and `total` (share, score, points, possible, passed, releasable).

`run` is written by the CLI, not by the benchmark. It describes how the measurement came about, so that a report can show who did what and what it cost:

| Field | Content |
|---|---|
| `runId`, `session` | The run and the id of the agent session that started it. |
| `valid` | Every check of the [session verification](#session-verification) passed at the end. |
| `checks` | Every check of the session verification with its result at the end: `step`, `callId`, `check`, `passed` and `detail`; the check over the whole run has `step` and `callId` set to `null`. A report shows them one by one, so a reader sees what `valid` rests on. |
| `startedAt`, `finishedAt`, `seconds`, `verifiedAt` | When the run started and ended, its length, and when the end check ran. |
| `costUsd` | The price charged by tool calls that report one (for example Jev through OpenRouter), or `null`. |
| `steps` | Every step with `id`, `kind`, `status`, `startedAt`, `finishedAt` and `seconds`. |
| `tasks` | Every subagent task with `callId`, `step`, `status`, `openedAt` (the action was given out) and `submittedAt` (the answer was read). |
| `agents` | The tokens of the subagents from their session files: `agents` (count), `inputTokens`, `outputTokens`, `cacheReadTokens`, `cacheWriteTokens`, `models`; per step in `steps`, per task in `tasks` with `agentId` (the id of the subagent, taken from the name of its session file), `turns`, `startContext` (the context of the first request: what the agent loaded at start) and `endContext`. `null` when the session files cannot be read. |
| `commands` | The commands of the main session during the run: `before` (how many came before the run), `contextAtStart`, `during` and `shown`, a list of `number`, `at`, `tool` and `context`. The text of a command is never stored. `null` when the session file cannot be read. |

A price per token is not part of `run`; a report that estimates the cost of the agents keeps its own price table with its date.

---

## Where the Output Lives

The code of a benchmark lives in its folder; what it produces lives in the grading folder of the CLI ([27-workflow.md](/specification/workflow/#run-store-and-caching)):

```
<grading folder>/benchmarks/<namespace>/<name>/
├── runs/<runId>/                 the runs
├── <version>/
│   └── <measurement>/            YYYYMMDD-<hash>-<type>
│       ├── output.json           output of the run, names its run
│       ├── chartdata/<id>.json   from the converter
│       └── index.html            entry point of the report, opens directly
└── series.json                   every final measurement, raw values and scores per version
```

When a run of a benchmark finishes, the CLI checks the raw output against the expectation, scores it, runs the converter, renders the page, writes `output.json`, `chartdata/`, `index.html` and the report files, and appends the measurement to `series.json` when it is valid and final. The name of the measurement folder is the day the run ended, the first seven characters of `subject.hash` and `measurement.type`. Nothing is overwritten: a measurement folder that already exists fails with `FMC:R-CLI:BEN-E011`. A raw output or a handler that fails ends the run as failed before anything is written. The answer of the run names the folder and the page (`FMC:R-CLI:BEN-S013`).

Values of stored tokens in the raw output are redacted before the measurement, as in every run file. Handlers may be asynchronous. `output.json` is written last; a folder without it is not a measurement. A `series.json` of another shape is refused (`FMC:R-CLI:BEN-E017`). A run whose steps all completed and that failed only in its measurement keeps its steps: `flowmcp workflow resume <runId> --from next` measures again without running a step. Two runs that finish at the same moment can lose one entry of `series.json`; `rebuild` writes the series of the current version again from the measurement folders.

`flowmcp workflow rebuild benchmark:<namespace>/<name>` scores every stored measurement again with the current version from its raw values and writes the results into the folder of that version; the folders of earlier versions stay as they are. A measurement that already exists under the current version is kept (`FMC:R-CLI:BEN-I015`), one that cannot be read or scored is skipped with a warning (`FMC:R-CLI:BEN-W016`), and the part of `series.json` for the current version is written anew (`FMC:R-CLI:BEN-S014`).

`flowmcp workflow list` lists every benchmark it can load; a folder that breaks a rule is listed as a warning with its cause (`FMC:R-CLI:WFL-W053`), and the others stay usable.

---

## Session Verification

A benchmark is bound to the agent session that starts it: `--session "$CLAUDE_CODE_SESSION_ID"` is required (`FMC:R-CLI:WFL-E011`), and every later command from another session is refused (`FMC:R-CLI:WFL-E019`). The CLI reads the harness session files under `harnessSessionDirs` and checks each subagent call:

| Check | Passes when |
|---|---|
| `prompt-as-declared` | The first message of the subagent equals the prompt the run gave out. |
| `protocol-as-expected` | The main session started exactly one subagent with this prompt, and its model equals `expect.model` when given. |
| `submit-from-same-agent` | The submit command for this call is in the subagent's own session file. |

Every prompt starts with `Benchmark task: <name>-<runId>-<callId>`, which makes each call findable and keeps runs apart.

The checks run once when the answer is submitted, as an early hint, and again at the end of the run against the final session files; the result at the end decides. At the end the CLI reads the session files once and takes the checks, the tokens and the commands from that one read. A harness may write the record of parallel subagent calls only after they return, so a check at submit time can report a call as missing that the end check finds. Each call is counted once by its tool-call id.

An `evaluate` step adds own judgements; it gets the session file of each subagent through the placeholder of its `reads`. The run is `valid` only when every check passed at the end. `resume --force` continues in another session, and the run then stays without a valid verification.

---

## System 1 and System 2

Next to the deterministic metrics there are two probabilistic ways to judge. The names come from Kahneman: System 1 is fast and decides, System 2 thinks and gives reasons. Both belong in a benchmark.

| | System 1 (`S1`) | System 2 (`S2`) |
|---|---|---|
| Who | A calibrated classifier through a tool call, today Jev (`typesafe/jev-1.16` through OpenRouter) | Subagents through the step kind `subagents`, answer by schema; all questions of a measurement go to each agent as one questionnaire |
| Returns | A decision, not text: yes or no as a probability from 0 to 1, a choice among up to 255 options with probabilities, or a level from 2 to 10 with its certainty | A reasoned judgement per question |
| For | Many small, uniform questions: per code, per method, per file | Few questions that need context and reasons |
| Certainty | The probability itself | The agreement of the subagents |

Questions are asked without references to numbers of rules; each must be understandable on its own.

One questionnaire per agent is cheaper than one agent per question: the agent loads its start context once. Each question names its own material, and the agent answers each from that material only. With several agents the benchmark combines the answers itself, for example by the median of `part` per question; the step kind `subagents` only collects them.

---

## Upkeep

Next to the goals stands a second account: the upkeep, the effort the subject needs to keep itself. Every new function brings codes, therefore test cases, fixtures and text in the README, and all of that has to be maintained. The upkeep does not enter the score; it is measured per measurement and shown as the change in percent against the measurement before. It is counted per code: more functions may cost more, the same function should get cheaper.

| Part | Measured |
|---|---|
| Tests | time, CPU time and memory of the short test (each worker on each change) and of the full test |
| Stock | codes, codes with a test case, source files and lines, test files and lines, fixtures, README lines, branches |
| Per code | test cases, test lines and test time per code |

The comparison is valid only when every code has a test and every branch has a code ([30-codes.md](/specification/codes/#branches)). Removing tests therefore does not make the upkeep cheaper: codes without a test rise, the completeness falls below its threshold and the comparison becomes invalid.

---

## Codes

| Code | When |
|---|---|
| `FMC:R-CLI:BEN-E001` | The `benchmarks/` folder of a schema folder holds a file where a namespace folder is expected. |
| `FMC:R-CLI:BEN-E002` | A mandatory part of a benchmark folder is missing. |
| `FMC:R-CLI:BEN-E003` | `namespace` or `name` in `index.mjs` differ from the folder names. |
| `FMC:R-CLI:BEN-E004` | The version of `index.mjs` differs from `header.version` of `workflow.mjs`. |
| `FMC:R-CLI:BEN-E005` | A part does not export what it must (`benchmark`, `workflow`, `rules`, `handlers`). |
| `FMC:R-CLI:BEN-E006` | No benchmark with this namespace and name. |
| `FMC:R-CLI:BEN-E007` | Two schema folders carry the same benchmark; the start needs `<source>:`. |
| `FMC:R-CLI:BEN-E008` | `index.mjs` is not valid (format, format version, a field missing or of the wrong kind). |
| `FMC:R-CLI:BEN-E009` | The rules of `benchmark.mjs` are not valid. |
| `FMC:R-CLI:BEN-E010` | The raw output of the run does not fit the expectation. |
| `FMC:R-CLI:BEN-E011` | The measurement folder already exists. |
| `FMC:R-CLI:BEN-E012` | `score`, `convert` or `render` failed. |
| `FMC:R-CLI:BEN-S013` | The measurement was written. |
| `FMC:R-CLI:BEN-S014` | `rebuild` scored the stored measurements again. |
| `FMC:R-CLI:BEN-I015` | A measurement of the current version exists and is kept. |
| `FMC:R-CLI:BEN-W016` | A stored measurement was skipped; the others are scored. |
| `FMC:R-CLI:BEN-E017` | `series.json` does not have the shape `{ benchmark, versions }`. |
| `FMC:R-CLI:WFL-E006` | A benchmark does not set `verification: true`. |
| `FMC:R-CLI:WFL-W053` | A benchmark folder was skipped in the list. |

The full list with fixes is in the code config of the CLI.

---

<!-- IMPLEMENTED-BY — rendered backlink lives in the dist (generated/bridge/<family>/<stem>.backlink.md); source stays authored-only (F2 Dist-Split) -->
## Related

- [./05-security.md](/specification/security/) — see chapter 05.
- [./14-skills.md](/specification/skills/) — see chapter 14.
- [./16-id-schema.md](/specification/id-schema/) — see chapter 16.
- [./22-scoring-protocol.md](/specification/scoring-protocol/) — see chapter 22.
- [./27-workflow.md](/specification/workflow/) — see chapter 27.
- [./30-codes.md](/specification/codes/) — see chapter 30.
