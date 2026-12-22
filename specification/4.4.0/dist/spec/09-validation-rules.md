---
title: "Validation Rules"
description: "Every validation rule that `flowmcp schema-check` enforces carries a code, a severity, and a one-line description. Rather than collect those rules into a single distant list, the specification keeps..."
family: "specification"
spec_version: "4.4.0"
spec_file: "09-validation-rules.md"
order: 9
section: "specification"
normative: true
generated_at: "2026-12-22T05:56:44.066Z"
generated_from: "specification/4.4.0/draft/spec/09-validation-rules.md"
generator: "scripts/generate-docs-payload.mjs"
edit_warning: "This file is auto-generated. Source: specification/4.4.0/draft/spec/09-validation-rules.md."
---


Every validation rule that `flowmcp schema-check` enforces carries a code, a severity, and a one-line description. Rather than collect those rules into a single distant list, the specification keeps each family of rules next to the feature it governs — resource rules live with the resource spec, skill rules with the skill spec, and so on. This page is the wayfinder for that arrangement: it names each rule family, explains its code prefix, and links straight to the section where the rules are defined and explained.

A rule is defined in exactly one place. The page below it in the table is the authoritative home for that code prefix; nothing on this page duplicates those tables. What remains here is the cross-cutting material that belongs to the validation system as a whole — the meaning of each severity level and the shape of the CLI output.

---

## Rule Families

Each rule family is owned by one topic page. Follow the link to read the rules, their severities, and the rationale behind them.

| Rule family | Code prefix | Defined in |
|-------------|-------------|------------|
| Schema structure, `main` block, tools, parameters, output | `VAL` | [Schema Format → Constraints](/specification/schema-format/#constraints) |
| Parameters, `z` validation, placeholders | `VAL`, `PH` | [Parameters → Z Block (Validation)](/specification/parameters/#z-block-validation) |
| Output schema | `VAL` | [Output Schema → Validation Rules](/specification/output-schema/#validation-rules) |
| Static security scan, library allowlist | `SEC` | [Security → Static Security Scan](/specification/security/#static-security-scan) |
| Agents | `AGT` | [Agents → Validation Rules](/specification/agents/#validation-rules) |
| Tests | `TST` | [Tests → Validation Rules](/specification/tests/#validation-rules) |
| Caching / preload | `VAL` | [Preload & Caching → Validation Rules](/specification/preload/#validation-rules) |
| Prompts | `PRM` | [Prompt Architecture → Validation Rules](/specification/prompt-architecture/#validation-rules) |
| Resources | `RES` | [Resources → Validation Rules](/specification/resources/#validation-rules) |
| Skills, dependency cross-checks | `SKL`, `DEP` | [Skills → Validation Rules](/specification/skills/#validation-rules) |
| Catalog / registry | `CAT` | [Catalog → Validation Rules](/specification/catalog/#validation-rules) |
| IDs and namespaces | `ID` | [ID Schema → Validation Rules](/specification/id-schema/#validation-rules) |
| Selections | `SEL` | [Selections → Validation Rules](/specification/selections/#validation-rules) |
| Shared lists | `LST` | [Validation Strategy](/specification/validation-strategy/) |

---

## CLI Runtime Codes

The families above are **schema-check** rules — rule identifiers of this specification, reported when `flowmcp schema-check` validates a schema file. The `flowmcp` CLI *also* answers every command (`call`, `serve`, `list`, `grading`, …) with **codes**: for failures, warnings, notes and success. Their form, the answer `status`, `codes`, `result` and the rules for passing a code on are the general standard of [30-codes.md](/specification/codes/); a runtime code is written in full form, for example `FMC:R-CLI:CAL-E010`. The authoritative list with message and fix is the code config of `flowmcp-cli` (`src/config/codes.mjs`). The classes are:

| Class | Area of the CLI |
|-------|-----------------|
| `ALW` | allowed-libraries folder |
| `BEN` | benchmark folders, expectation, output, report ([28-benchmarks.md](/specification/benchmarks/#codes)) |
| `CAL` | `call`: tool id, parameters, keys, the API call |
| `CAT` | catalogs and `registry.json` |
| `CCH` | response cache |
| `CMD` | command tree, arguments, flags, values |
| `COD` | the code manager itself: code config, placeholders, texts |
| `DOC` | `doctor` |
| `ENV` | config, folders, files, `.env` lookup |
| `GCO`, `GDE`, `GEM`, `GRA`, `GST`, `GTA` | grading: consume, deterministic, emit, context, state, target |
| `HLP`, `INI`, `LIS`, `SRH`, `STA` | help, init, list, search, status |
| `KEY` | `env` commands |
| `MIG` | `migrate` |
| `OAU`, `TOK`, `RED` | logins, token store, redaction ([29-login.md](/specification/login/#codes)) |
| `PRO` | prompts |
| `PRV` | private schemas |
| `RSC` | resources |
| `SCH` | loading schemas from `schemaFolders[]` |
| `SKC` | skills |
| `SLC`, `SLS` | selections, shared lists |
| `VLD` | `schema-check` |
| `WFL` | the workflow engine ([27-workflow.md](/specification/workflow/#codes)) |

A code of Core, of a toolkit or of a schema that reaches the CLI keeps its own origin and arrives as the `cause` of a CLI code ([30-codes.md](/specification/codes/#passing-on)).

---

## Severity Levels

The severities of schema-check rules:

| Severity | Description | Effect |
|----------|-------------|--------|
| `error` | Must fix before use | Schema cannot be loaded |
| `warning` | Should fix | Schema loads with warnings |
| `info` | Nice to have | Informational only |

Runtime codes carry their kind in the code itself (`E`, `W`, `I`, `S`, see [30-codes.md](/specification/codes/#kinds-of-codes)).

---

## Validation Output Format

The CLI displays results grouped by severity with the rule code, severity, location, and description:

```
flowmcp schema-check etherscan/contracts.mjs

  VAL014 error   main.version: Must match ^4\.\d+\.\d+$ (found "1.2.0")
  VAL031 error   tools: Maximum 8 tools exceeded (found 10)
  VAL036 warning getContractAbi: output schema is recommended
  TST001 warning getContractAbi: No tests found

  2 errors, 2 warnings
  Schema cannot be loaded (has errors)
```

When all rules pass:

```
flowmcp schema-check etherscan/contracts.mjs

  0 errors, 0 warnings
  Schema is valid
```

With security flag:

```
flowmcp schema-check --security etherscan/contracts.mjs

  SEC001 error   Line 3: Forbidden pattern "import" detected
  SEC017 error   main.handlers.preRequest: Non-serializable value (function)

  2 errors, 0 warnings
  Schema cannot be loaded (has errors)
```


<!-- IMPLEMENTED-BY — rendered backlink lives in the dist (generated/bridge/<family>/<stem>.backlink.md); source stays authored-only (F2 Dist-Split) -->
## Related

- [./00-overview.md](/specification/overview/) — see chapter 00.
- [./01-schema-format.md](/specification/schema-format/) — see chapter 01.
- [./02-parameters.md](/specification/parameters/) — see chapter 02.
- [./05-security.md](/specification/security/) — see chapter 05.
- [./06-agents.md](/specification/agents/) — see chapter 06.
- [./13-resources.md](/specification/resources/) — see chapter 13.
- [./14-skills.md](/specification/skills/) — see chapter 14.
- [./16-id-schema.md](/specification/id-schema/) — see chapter 16.
- [./17-selections.md](/specification/selections/) — see chapter 17.
- [./20-validation-strategy.md](/specification/validation-strategy/) — see chapter 20.
