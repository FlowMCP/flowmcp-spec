---
title: "Security Model"
description: "FlowMCP enforces a layered security model that prevents schema files from accessing the network, filesystem, or process environment. All potentially dangerous operations are restricted to the trusted..."
family: "specification"
spec_version: "4.4.0"
spec_file: "05-security.md"
order: 5
section: "specification"
normative: true
generated_at: "2026-12-22T05:56:44.066Z"
generated_from: "specification/4.4.0/draft/spec/05-security.md"
generator: "scripts/generate-docs-payload.mjs"
edit_warning: "This file is auto-generated. Source: specification/4.4.0/draft/spec/05-security.md."
---


FlowMCP enforces a layered security model that prevents schema files from accessing the network, filesystem, or process environment. All potentially dangerous operations are restricted to the trusted core runtime. Dependencies are injected through a factory function pattern: packages come only from the operator's allowed-libraries folder, and Node built-in modules only from a fixed list owned by core.

---

## Trust Boundary

FlowMCP enforces a strict trust boundary between the core runtime and schema handlers:

```mermaid
flowchart LR
    subgraph trusted ["TRUSTED ZONE — flowmcp-core"]
        A[Static scan — ban all imports]
        B[Load and validate main block]
        C[Resolve shared lists]
        D[Load libraries from allowlist]
        E[Execute fetch]
        F[Validate input/output]
    end

    subgraph restricted ["RESTRICTED ZONE — Schema Handlers"]
        G["Receives: struct, payload (per-call)"]
        H["Receives: sharedLists, libraries (via factory)"]
        I[sharedLists is frozen — read-only]
        J[libraries are approved packages only]
        K["NO: import, require, eval, fs, process"]
        L[CAN: use injected libraries and sharedLists]
    end

    A --> B --> C --> D --> E --> F
    D --> H
    E --> G
```

**Trusted Zone (flowmcp-core):**
- Reads every file it is about to import — schema, skill, prompt, selection, shared list — as a raw string and runs the static security scan before `import()`
- Loads and validates the `main` export (JSON-serializable, required fields, constraints)
- Resolves shared list references and deep-freezes the data
- Loads libraries from the allowlist and injects them into the factory function
- Executes HTTP fetch (handlers never fetch directly)
- Validates input parameters and output schema

**Restricted Zone (schema handlers):**
- Receives `sharedLists` and `libraries` through the factory function (once at load time)
- Receives `struct`, `payload`, and `response` per-call through handler parameters
- Transforms data (restructure, filter, compute)
- Returns modified data
- Cannot access network, filesystem, process, or global scope
- Cannot import or require any module

---

## Static Security Scan

Before a file is loaded, its **raw content** (as a string) is scanned for forbidden patterns. This happens before `import()`, because `import()` executes the file.

Since all dependencies are injected through the factory function, schema files MUST have **zero import statements**. A schema that needs a package or a Node built-in declares it in `main.requiredLibraries` and receives it through the factory (see [Libraries](#libraries)).

### Forbidden Patterns (Entire File)

| Pattern | Code | Reason |
|---------|------|--------|
| `import` keyword — static `import … from`, dynamic `import()`, `import.meta` | SEC001 | No imports — all dependencies are injected |
| `require(` | SEC002 | No CommonJS imports |
| `eval(` | SEC003 | Code injection |
| `Function(` | SEC004 | Code injection |
| `new Function` | SEC005 | Code injection |
| `process.`, `process[` | SEC006 | Process access |
| `child_process` | SEC007 | Shell execution |
| `fs.` | SEC008 | Filesystem access |
| `node:fs` | SEC009 | Filesystem access |
| `fs/promises` | SEC010 | Filesystem access |
| `globalThis.`, `globalThis[` | SEC011 | Global scope access |
| `global.`, `global[` | SEC012 | Global scope access |
| `__dirname` | SEC013 | Path leaking |
| `__filename` | SEC014 | Path leaking |

A member named `import` after a dot is a method call, not the import keyword, and is allowed: `settingsManager.import()`, `sharedListsManager?.import()`, also across a line break. Timers (`setTimeout`, `setInterval`) are allowed; they are timing primitives used for rate limits, not an escape vector.

### Scan Implementation

The scan runs in four sequential steps before the file is dynamically imported:

```
1. Read file as raw string (before import)
2. Blank the content of comments and string literals, keep line breaks
3. Scan the remaining code for all forbidden patterns
4. Any match -> reject the file with all messages; clean -> proceed with import()
```

Step 2 keeps URLs and descriptions from producing false positives (`gbfs.example.com` is not `fs.`, a description mentioning "import" is not an import). The **expressions** inside a template literal — the part in `${ … }` — are code and are scanned like code, including nested templates. Only the literal text of the template is blanked. Otherwise `` `${ await import( 'node:child_process' ) }` `` would run at import time without the scan seeing it.

Because schema files have zero import statements and all dependencies are injected, there is no need to distinguish between "main block region" and "handler block region". The entire file is scanned uniformly against the same forbidden pattern list.

---

## Where the Scan Runs — Every Load Path

The scan runs on **every** path that imports a file, without exception and without a switch to turn it off:

| File | Loaded by | Scan |
|------|-----------|------|
| Schema | schema loader (catalog, `private call`, grading, server) | schema scan |
| Skill, prompt, selection | their loaders, when a schema brings them along | schema scan |
| Shared list | shared list resolver | stricter list scan (SEC200–SEC204) |

A file with a forbidden pattern is rejected and **never imported**, so none of its code runs. There is no trusted path that skips the scan: a schema registered in `schemaFolders[]` is code, `import()` executes it, and a folder can change after it was registered.

The private ad-hoc path (`private call <schema-path> <tool> '{json}'`) differs from the catalog only in visibility. The schema is never written into `schemaFolders[]` nor merged into the shared catalog, so it cannot appear in `search`, `list`, or an MCP `serve` session. This is invisibility by construction, not a visibility filter. The scan is the same on both paths.

---

## Libraries

A schema never loads a module itself. It declares what it needs in `main.requiredLibraries`; the runtime loads it under control and injects it into the `handlers()` factory function. Two kinds of entries exist, and each has exactly one owner:

| Kind | Examples | Who decides | Where it comes from |
|------|----------|-------------|---------------------|
| Package | `ethers`, `canvas`, `better-sqlite3` | the operator, by installing it | the operator's **allowed-libraries folder** only |
| Node built-in | `zlib`, `crypto` | **core**, by a fixed name list | the Node runtime |

### Packages — the allowed-libraries folder

A package is approved when the operator has installed it into the allowed-libraries folder (`~/.flowmcp/allowed-libraries` by default). The host — for example the CLI — passes that folder to core as the resolution base; core reads no configuration of its own. A package resolves **only** from the bases the host passes:

- Core never falls back to its own dependencies, to the host's dependencies, or to the working directory. A package that is installed elsewhere does not count.
- When packages are required and no base is passed, loading fails with **LIB-003**.
- When no base resolves a package, loading fails with **LIB-001**, and the message names the exact install command for the allowed-libraries folder.

### Node built-ins — the core list

A Node built-in is present in every Node process, so "installed" cannot gate it. Core decides by name, on every load path, and the name list cannot be widened by a host or a schema:

```javascript
const ALLOWED_BUILTINS = [
    'buffer', 'crypto', 'path', 'querystring',
    'stream', 'url', 'util', 'zlib'
]
```

`zlib` and `node:zlib` name the same module. Every other built-in — among them `fs`, `child_process`, `net`, `vm`, `worker_threads`, `https`, `tls` — is rejected with **SEC020**, even when a host allowlist names it. An allowed built-in needs no resolution base.

### Library Loading Sequence

```mermaid
flowchart TD
    A[Read main.requiredLibraries] --> B{Node built-in?}
    B -->|Yes| C{On core list?}
    C -->|No| D[Reject — SEC020]
    C -->|Yes| E[Load from Node runtime]
    B -->|No| F{Base passed?}
    F -->|No| G[Reject — LIB-003]
    F -->|Yes| H{Resolves from a base?}
    H -->|No| I[Reject — LIB-001]
    H -->|Yes| J[Load from that base]
    E --> K["Inject into handlers( { sharedLists, libraries } )"]
    J --> K
```

A host may pass an explicit name allowlist to narrow this further (SEC020 for a name not on it). It can never widen it: a built-in that core rejects stays rejected.

### Why this split

- **No arbitrary code execution.** A schema cannot declare a module that hands it the filesystem, a shell, or its own network stack.
- **One owner per decision.** Packages are the operator's choice and visible as installed folders; built-ins are core's choice and visible as one list.
- **Fail-closed.** Anything not explicitly admitted is rejected with a code before a handler runs.

---

## Forbidden Patterns in Shared List Files

Shared list files have an **even stricter** scan. They must only export a plain data object:

| Allowed | Forbidden |
|---------|-----------|
| `export const list = { meta: {...}, entries: [...] }` | Any function definition |
| String/number/boolean/null values | `async`, `await`, `function`, `=>` |
| Arrays and objects | Any of the schema forbidden patterns |
| Comments (`//`, `/* */`) | Template literals with expressions |

Shared lists are pure data. They contain no logic, no transformations, and no computed values. The shared list resolver runs the stricter list scan on every list file before `import()`: function definitions (SEC200), arrows (SEC201), `async`/`await` (SEC202) and template expressions (SEC203) are rejected, and any schema pattern is reported as SEC204 with the schema code in the message. Plain template text without an expression is data and allowed. Words inside strings and comments do not count.

---

## Handler Security Constraints

Even after passing the static scan, handlers are constrained at runtime:

1. **No `fetch` access**: Handlers cannot call `fetch()`. The runtime executes fetch and passes the response to `postRequest`.
2. **No side effects**: Handlers receive data and return data. No logging, no file writes, no timers.
3. **`sharedLists` is read-only**: Shared list data is deep-frozen via `Object.freeze()`. Mutations throw a `TypeError`.
4. **`libraries` contains only allowlisted packages**: Even if a handler tries to access a non-injected package, it is not available in scope.
5. **Return value required**: Handlers MUST return the expected shape or the runtime throws.

### Handler Function Signatures

Handlers receive exactly the parameters they need. Per-call parameters are passed directly — no `userParams` or `context` wrapper:

```javascript
// preRequest — modify the request before fetch
preRequest: async ( { struct, payload } ) => {
    // struct: the request structure (url, headers, body)
    // payload: resolved route parameters
    // sharedLists + libraries: available via factory closure
    return { struct, payload }
}

// postRequest — transform the response after fetch
postRequest: async ( { response, struct, payload } ) => {
    // response: parsed JSON from the API
    // struct + payload: same as preRequest
    // sharedLists + libraries: available via factory closure
    return { response }
}
```

Handlers cannot:
- Call `fetch()` or any network function
- Access `process`, `global`, or `globalThis`
- Import or require other modules
- Create timers or async side effects
- Modify `sharedLists` (frozen)
- Access server parameters / API keys (injected by runtime into URL/headers only)

---

## API Key Protection

API keys are never exposed to handler code:

```mermaid
flowchart LR
    A[".env: ETHERSCAN_API_KEY=abc123"] --> B[Core Runtime]
    B --> C["URL: ?apikey=abc123"]
    B -.->|NOT passed| D[Handler Factory]
    D --> E["Only sharedLists + libraries"]
    B -.->|NOT passed| F[Handler Per-Call]
    F --> G["Only struct + payload + response"]
```

- `requiredServerParams` values are injected into URL/headers by the runtime
- The `handlers()` factory function receives `sharedLists` and `libraries` only — no server parameters
- Per-call handler parameters contain `struct`, `payload`, and `response` only — no server parameters
- Actual key values are substituted by the runtime during URL construction

### Key Injection Flow

```
1. Schema declares requiredServerParams: [ 'ETHERSCAN_API_KEY' ]
2. Runtime reads ETHERSCAN_API_KEY from .env
3. Parameter template: '{{SERVER_PARAM:ETHERSCAN_API_KEY}}'
4. Runtime substitutes into URL: 'https://api.etherscan.io/api?apikey=abc123'
5. Handler receives response — never sees the key value
6. Factory function receives sharedLists + libraries — never sees the key value
```

This ensures that even a compromised handler (one that somehow bypasses the static scan) cannot extract API keys from the execution context.

---

## Threat Model

| Threat | Mitigation |
|--------|------------|
| Schema imports a module | Static scan blocks `import`/`require` on every load path — schema files have zero imports |
| Schema requests a package that is not installed in allowed-libraries | Not resolvable — LIB-001, schema rejected |
| Schema requests a dangerous Node built-in (`fs`, `child_process`, `https` …) | Core built-in list — SEC020 on every load path |
| Library resolves from the host's or core's own dependencies | Packages resolve only from the passed bases; no base — LIB-003 |
| Skill, prompt, selection or list file carries code | Scanned before `import()` like a schema; lists get the stricter list scan |
| Schema reads filesystem | Static scan blocks `fs`, `node:fs`, `fs/promises` |
| Schema executes shell commands | Static scan blocks `child_process` |
| Schema accesses environment | Static scan blocks `process.` |
| Schema exfiltrates data via fetch | Handlers cannot call `fetch()` — runtime owns all network access |
| Schema modifies global state | Static scan blocks `globalThis`/`global.` |
| Handler mutates shared list data | `sharedLists` is deep-frozen — mutations throw `TypeError` |
| Handler accesses non-injected library | Not available in scope — only `libraries` object contents are accessible |
| Shared list contains executable code | Stricter scan blocks all functions, arrows, async/await |
| Schema leaks API keys | Keys injected by runtime into URL/headers, never passed to factory or handlers |
| Schema uses eval or Function constructor | Static scan blocks `eval(`, `Function(`, `new Function` |
| Schema accesses file paths | Static scan blocks `__dirname`/`__filename` |
| Schema hides code in a template expression | `${ … }` is scanned as code, also when nested |
| Schema hides code in a string or comment | Not executable there; the scan blanks strings and comments so their words cause no false positives |

---

## Security Scan Error Format

When a scan fails, the error message follows the standard format:

```
SEC001 etherscan/SmartContractExplorer.mjs: Forbidden pattern "import" found at line 3
SEC006 etherscan/SmartContractExplorer.mjs: Forbidden pattern "process access" found at line 47
SEC201 _lists/evm-chains.mjs: Arrow function found in shared list at line 12
```

All violations in a single file are reported together (the scan does not stop at the first match). This allows schema authors to fix all issues in one pass.

### Error Codes

| Code | Category |
|------|----------|
| SEC001-SEC099 | Static scan failures |
| SEC100-SEC199 | Runtime constraint violations |
| SEC200-SEC299 | Shared list scan failures |

### Error Code Details

**SEC001-SEC099 — Static Scan Failures**

| Code | Description |
|------|-------------|
| SEC001 | Forbidden `import` keyword found (static, `import()`, `import.meta`); `.import` after a dot is allowed |
| SEC002 | Forbidden `require()` call found |
| SEC003 | Forbidden `eval()` call found |
| SEC004 | Forbidden `Function()` constructor found |
| SEC005 | Forbidden `new Function` found |
| SEC006 | Forbidden `process.` or `process[` access found |
| SEC007 | Forbidden `child_process` access found |
| SEC008 | Forbidden `fs.` access found |
| SEC009 | Forbidden `node:fs` import found |
| SEC010 | Forbidden `fs/promises` import found |
| SEC011 | Forbidden `globalThis.` or `globalThis[` access found |
| SEC012 | Forbidden `global.` or `global[` access found |
| SEC013 | Forbidden `__dirname` path variable found |
| SEC014 | Forbidden `__filename` path variable found |
| SEC015 | Retired — timers are allowed |
| SEC016 | Retired — timers are allowed |
| SEC020 | Library not admitted in `requiredLibraries` — a Node built-in outside the core list (every path), or a name not on an explicit host allowlist |

**LIB — Library Resolution**

| Code | Description |
|------|-------------|
| LIB-001 | Package not resolvable from any passed base; the message names the install command for the allowed-libraries folder |
| LIB-002 | One base could not resolve the package (reported per base, informational) |
| LIB-003 | Packages are required but no resolution base was passed; core does not fall back to the working directory |

> `SEC017`–`SEC019` are pipeline-level checks defined in [09-validation-rules.md](/specification/validation-rules/).

**SEC100-SEC199 — Runtime Constraint Violations**

| Code | Description |
|------|-------------|
| SEC100 | Handler attempted to call `fetch()` |
| SEC101 | Handler returned invalid shape |
| SEC102 | Handler attempted to mutate frozen `sharedLists` |
| SEC103 | Library loading failed for approved package |
| SEC104 | Factory function `handlers()` threw during initialization |

**SEC200-SEC299 — Shared List Scan Failures**

| Code | Description |
|------|-------------|
| SEC200 | Function definition found in shared list |
| SEC201 | Arrow function found in shared list |
| SEC202 | Async/await keyword found in shared list |
| SEC203 | Template literal with expression found in shared list |
| SEC204 | Forbidden schema pattern (SEC001-SEC014) found in shared list; the message names the schema code |


<!-- IMPLEMENTED-BY — rendered backlink lives in the dist (generated/bridge/<family>/<stem>.backlink.md); source stays authored-only (F2 Dist-Split) -->
## Related

- [./00-overview.md](/specification/overview/) — see chapter 00.
- [./01-schema-format.md](/specification/schema-format/) — see chapter 01.
- [./09-validation-rules.md](/specification/validation-rules/) — see chapter 09.
- [./13-resources.md](/specification/resources/) — see chapter 13.
- [./23-license-and-tos.md](/specification/license-and-tos/) — see chapter 23.
