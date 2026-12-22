---
title: "Codes"
description: "Every answer of a FlowMCP component carries codes: for failures, for warnings, for notes and for success. A code is the pivot of the whole application. Tests are attached to codes, the answer of the..."
family: "specification"
spec_version: "4.4.0"
spec_file: "30-codes.md"
order: 30
section: "specification"
normative: true
generated_at: "2026-12-22T06:01:40.193Z"
generated_from: "specification/4.4.0/draft/spec/30-codes.md"
generator: "scripts/generate-docs-payload.mjs"
edit_warning: "This file is auto-generated. Source: specification/4.4.0/draft/spec/30-codes.md."
---


Every answer of a FlowMCP component carries codes: for failures, for warnings, for notes and for success. A code is the pivot of the whole application. Tests are attached to codes, the answer of the CLI is built from codes, and a reader — human or agent — must be able to tell from the code alone where it comes from and what it means.

This chapter is the general standard. It is not part of the workflows; chapters 05, 09 and 27 name their code families and point here for the form.

---

## The Full Form

```
FMC : R-CLI : CAL - E 010
 │    │ │     │     │ └ number
 │    │ │     │     └ kind of the code (E, W, I, S)
 │    │ │     └ class
 │    │ └ id of the origin
 │    └ kind of the origin (R own, X loaded)
 └ project
```

| Part | Field | Form | Meaning |
|---|---|---|---|
| Project | `project` | three upper-case letters | The project that owns the origin. Unique across all projects of one workbench (see [Uniqueness](#uniqueness)). FlowMCP is `FMC`. |
| Kind of the origin | `originKind` | `R` or `X` | `R`: code the project builds itself (repositories, toolkits). `X`: content that comes in from outside and is only loaded (schemas in FlowMCP). Every project has exactly these two kinds. |
| Origin | `origin` | `[A-Z][A-Z0-9]{1,31}` | What defines and ships the codes: a repository, a toolkit or a schema namespace, in upper case. |
| Class | `class` | `[A-Z][A-Z0-9]{1,11}` | The area inside the origin, for example one manager or one command family. |
| Kind of the code | `kind` | `E`, `W`, `I` or `S` | Error, warning, info, success. |
| Number | `number` | three digits | Counted per class; a number is used once in its class, whatever the kind. |

The full form is one string with every part at a fixed place:

```
^[A-Z]{3}:[RX]-[A-Z][A-Z0-9]{1,31}:[A-Z][A-Z0-9]{1,11}-[EWIS][0-9]{3}$
```

The **short form** is class, kind and number (`CAL-E010`). It is used only inside its own origin, for example as the key in the origin's code config. Every answer that leaves an origin carries the full form.

Rules:

1. A code MUST have all six parts. There are no optional parts, also not in a project that has only own origins. A code that does not match the pattern is an error and is not interpreted.
2. Codes are written in upper case. Uniqueness is checked without regard to case: search, file systems and reading aloud do not keep the difference.
3. The kind is part of the code, but it does not make a number free again: a number is used once per class, whatever the kind. `CAL-E010` and `CAL-S010` MUST NOT both exist, so that a code read aloud without its kind letter still names one thing.
4. The number `099` of kind `E` is reserved per class for the unexpected failure of that class (the catch-all of the class). Every class of an `R` origin SHOULD have it.

---

## Kinds of Codes

| Kind | Name | `status` of the answer | Meaning in FlowMCP |
|---|---|---|---|
| `E` | error | `false` | The command did not do what it was asked. |
| `W` | warning | unchanged | The command did it, but something needs attention. |
| `I` | info | unchanged | A note on how the command did it, for example a default that was filled in. |
| `S` | success | unchanged | The command did what it was asked. Each good exit of a handler has its own success code (for example "cache cleared" and "nothing to clear"). |

Success codes stand in the same list as all other codes. There is no second table for them.

---

## The Code Config of an Origin

Each origin declares its identity and its codes itself, in one config:

```javascript
export const codes = {
    'entries': {
        'CAL-E010': { 'action': null, 'detail': " '{tool}': {reason}", 'message': 'API call failed' },
        'LIS-W001': { 'action': 'See the cause; the other schemas are listed', 'detail': " '{ref}'", 'message': 'schema skipped' }
    },
    'origin': { 'id': 'CLI', 'kind': 'R', 'project': 'FMC' }
}
```

| Field | Rule |
|---|---|
| `origin.project`, `origin.kind`, `origin.id` | The first three parts of the full form. A public repository carries them in its own config; it does not depend on a file of the workbench. |
| `entries` | Keys in short form. Each entry has exactly `action`, `detail` and `message`, in this order. |
| `message` | A non-empty text without placeholders. |
| `detail` | `null` or a text with placeholders `{name}` that are filled from the values of the call. |
| `action` | `null` or a text for the reader: the next sensible step. For an agent it is the hint that helps it on. |

The kind (E, W, I, S) comes from the code itself; an entry has no separate severity field.

Rules:

1. A call that names an unknown code, leaves a placeholder unfilled or hands a value without a placeholder is itself an error of the origin's code manager.
2. Values filled into a text pass a redaction: the home folder and folders of the local layout are replaced (`~`, `<resources>`), stored tokens and secrets become `[redacted:<NAME>]`.
3. Each origin of kind `R` SHOULD have one code manager that owns its code config. In the CLI and in Core it is the `CodeManager`.

---

## The Answer

Every answer of the CLI has three fields:

```json
{
    "status": true,
    "codes": [
        {
            "code": "FMC:R-CLI:LIS-W001", "kind": "W", "text": "FMC:R-CLI:LIS-W001: schema skipped 'sample/sample'", "fix": "See the cause; the other schemas are listed",
            "cause": { "code": "FMC:R-CLI:SCH-E009", "kind": "E", "text": "FMC:R-CLI:SCH-E009: …", "fix": null, "cause": null }
        },
        { "code": "FMC:R-CLI:LIS-S003", "kind": "S", "text": "FMC:R-CLI:LIS-S003: …", "fix": null, "cause": null }
    ],
    "result": { "tools": [ ] }
}
```

The warning carries an error as its cause, and the answer is still a success: `status` looks only at the codes of the list itself, never at a cause.

| Field | Rule |
|---|---|
| `status` | `false` exactly when at least one code of kind `E` is in `codes`. |
| `codes` | Every code of the answer in one list, in the order they arose. An answer MUST carry at least one code; a command that succeeded carries at least one `S` code. |
| `codes[].code` | Full form. |
| `codes[].kind` | The kind letter, repeated for readers that do not parse the code. |
| `codes[].text` | The full form, the message and the filled detail. |
| `codes[].fix` | The filled `action`, or `null`. |
| `codes[].cause` | `null`, or the code of the inner shell that caused this one, with the same fields (see [Passing On](#passing-on)). |
| `result` | The payload of the command. A failed command carries the payload it still has (for example the checks of `doctor` or the example call that would have worked), or `null` when it has none. |

The exit code of the process is `1` when `status` is `false`, otherwise `0`.

---

## Passing On

A code that crosses from an inner shell to an outer one keeps its identity.

1. Passing on MUST NOT rewrite a code. The outer shell gives its own code and attaches the inner one unchanged as `cause`. The chain may be as deep as the shells: `FMC:X-GEO:STATION-E002` ← `FMC:R-IDB:IDB-E002`.
2. A code MUST NOT be hidden inside free text. A text like `ENVM-001: config must be a plain object` inside the detail of another code loses its origin.
3. Whoever checks a foreign code checks its full form, never the bare text (`ABT-002` alone says nothing about where it came from).
4. An inner error that does not stop the command — one schema of many could not be loaded, one file was skipped — is passed on as a warning of the outer shell with the error as its `cause`. A successful answer carries no code of kind `E`.

---

## Branches

Every exit of a public method ends in a code: each error path, each warning and each good exit. A branch without a code is invisible to the tests and to the answer.

1. An origin of kind `R` MUST have a code for every exit of a public method of its modules and managers.
2. Every code MUST have at least one test case that produces it. The tests count per class which codes they reach; a code without a test is a gap, a code that is never raised in the source is dead and is removed.

The benchmark of the CLI measures both (see [28-benchmarks.md](/specification/benchmarks/)): codes with a test case, and codes with the full origin.

---

## The Standard of a Project

What counts as an error, a warning, a note and a success may differ between projects. Each project makes its standard known, so that a code can be judged correctly:

| Part | Content |
|---|---|
| Project id | The three letters, set once in the project's own config (`codePrefix`, next to `projectPrefix` in `.memo/config.json` of the workbench). |
| Origins | Each origin with its id and kind. |
| Meaning of the kinds | One sentence per kind. |

### FlowMCP (`FMC`)

| Origin | Kind | What it is |
|---|---|---|
| `CLI` | R | `flowmcp-cli` |
| `COR` | R | `flowmcp-core` |
| `GRD` | R | `flowmcp-grading` |
| `MAS` | R | `mcp-agent-server` |
| `IDB` | R | `geo-idbridge-toolkit`; every further toolkit takes its own id when it is migrated |
| `<NAMESPACE>` | X | A schema namespace in upper case, for example `GEO`. The id is the namespace, never `COR`: a schema is its own origin, not part of Core. |

| Kind | Meaning in FlowMCP |
|---|---|
| `E` | The handler did not do what the command asked; nothing that would have been written was written. |
| `W` | The handler did it; the reader should look at something (a deprecated field, a skipped file). |
| `I` | The handler did it and says how (a default filled in, a cache entry used). |
| `S` | The handler did what the command asked. |

---

## Codes of a Schema

A schema is loaded, not built by the project, so its codes are of kind `X`. The schema does not set its own origin: the loader sets it. The project comes from the source the schema was loaded from (`schemaFolders[]`), the id from the namespace. A schema therefore cannot pose as Core, and schemas of different sources stay apart.

Today (4.3) a schema handler declares its codes in the `config.errorCodes` of its handler and creates its managers once through Core's `EnvironmentManager`:

```javascript
const config = {
    'errorCodes': {
        'GEO-FWD-001': { 'severity': 'ERROR', 'message': 'query missing', 'detail': " for '{tool}'", 'action': 'Pass a place name' }
    },
    'resources': { },
    'settings': { }
}
const { errorManager, resourcesManager, settingsManager } = environmentManager.createManagers( { config } )
```

| Rule (4.3) | Code |
|---|---|
| `errorCodes` is a non-empty plain object | `ENVM-010` |
| keys are `{PREFIX}-NNN` or `{PREFIX}-GROUP-NNN` with the schema's prefix | `ENVM-011` |
| an entry has `severity` (`ERROR`, `WARNING`, `INFO`), `message`, optional `detail` and `action`, nothing else | `ENVM-012` to `ENVM-016` |
| `message` has no placeholders | `ENVM-017` |
| an unknown code, a placeholder without a value or a value without a placeholder fails | `ENVM-050` to `ENVM-052` |

With version 5 of this specification the codes of schemas are renewed to the full form of this chapter (`FMC:X-GEO:FWD-E001`): the kind moves into the code, `severity` disappears, and the loader adds project, kind and origin. Until then a schema code reaches the CLI as the reason of a CLI code.

---

## Rule Identifiers of this Specification

The identifiers of validation rules (`VAL014`, `SEC001`, `SKL003` …, see [09-validation-rules.md](/specification/validation-rules/)) name rules of this specification. They are not codes in the sense of this chapter: a checker that finds a rule broken reports its own code and names the rule in the detail. Version 5 maps the rule identifiers onto the full form.

---

## Uniqueness

1. The project id is unique across all projects of one workbench. The workbench keeps a register of all projects and their origins and checks that no id is used twice, without regard to case.
2. An origin id is unique inside its project. Two origins of different projects may share an id; the project part keeps them apart.
3. Inside one origin the short form is unique.

---

## Migration

The existing codes are converted from the inside out: first the form and the register, then the CLI, then Core, `flowmcp-grading`, the toolkits and, with version 5, the schemas.

| Origin | Today | After |
|---|---|---|
| `flowmcp-cli` | `CAL-010`, severity in the entry, answer `status`, `errors[]`, `messages[]` | `FMC:R-CLI:CAL-E010`, answer `status`, `codes`, `result`, success codes |
| `flowmcp-core` | three forms: `ENVM-001` (object), `SEC013` (rule identifier), `RES033: …` (inside text) | full form with origin `COR` |
| `flowmcp-grading` | `ABT-WARN-001` (severity in the code) | full form with origin `GRD` |
| schemas | `GEO-FWD-001` | full form with kind `X`, set by the loader (version 5) |

Until an inner origin is migrated, its codes have no full form that could stand as a `cause`. In that time, and only for such codes, the outer code takes the inner text into its detail (for example the reason of `SCH-E009` names `ENVM-001: …`). This is the one exception to rule 2 of [Passing On](#passing-on); it ends for each origin with its migration.

---

<!-- IMPLEMENTED-BY — rendered backlink lives in the dist (generated/bridge/<family>/<stem>.backlink.md); source stays authored-only (F2 Dist-Split) -->
## Related

- [./00-overview.md](/specification/overview/) — see chapter 00.
- [./05-security.md](/specification/security/) — see chapter 05.
- [./09-validation-rules.md](/specification/validation-rules/) — see chapter 09.
- [./26-agent-cli-usage.md](/specification/agent-cli-usage/) — see chapter 26.
- [./27-workflow.md](/specification/workflow/) — see chapter 27.
- [./28-benchmarks.md](/specification/benchmarks/) — see chapter 28.
