---
title: "Login and Token Store (Experimental)"
description: "A login signs in at a provider and keeps the token in an encrypted store. It runs on the workflow engine ([27-workflow.md](./27-workflow.md)) with fixed steps built from a template; the CLI config..."
family: "specification"
spec_version: "4.4.0"
spec_file: "29-login.md"
order: 29
section: "specification"
normative: true
generated_at: "2026-12-22T03:45:10.747Z"
generated_from: "specification/4.4.0/draft/spec/29-login.md"
generator: "scripts/generate-docs-payload.mjs"
edit_warning: "This file is auto-generated. Source: specification/4.4.0/draft/spec/29-login.md."
---


A login signs in at a provider and keeps the token in an encrypted store. It runs on the workflow engine ([27-workflow.md](/specification/workflow/)) with fixed steps built from a template; the CLI config names the template and fills its params. A schema that needs a token still names only the key in `requiredServerParams` (see [01-schema-format.md](/specification/schema-format/)); it does not know whether the value comes from the `.env` or from a login.

Logins are switched off until the user turns them on, with the same `experimental` block as the engine.

---

## Config

```json
"experimental": {
    "version": "4.4",
    "workflows": { "enabled": true },
    "tokenStore": { "file": "experimental/tokens.db", "keySource": "env:FLOWMCP_DB_KEY" },
    "oauth": {
        "enabled": true,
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
    }
}
```

| Field | Meaning |
|---|---|
| `tokenStore.file` | The encrypted token store, relative to `~/.flowmcp`. |
| `tokenStore.keySource` | Where the key of the store comes from: `env:<NAME>`, a value the user enters into the `.env`. |
| `oauth.logins` | One entry per login, each built from a template. |

Rules:

1. The CLI MUST NOT create, change or delete a `.env` file. The key of the token store and every client secret are entered by the user; the CLI only reads them.
2. A token received by a login MUST NOT be written to the `.env`. It lives only in the token store.

---

## Running a Login

`flowmcp workflow start login:example` runs four steps; the run folder is `<grading folder>/logins/example/runs/<runId>/` ([27-workflow.md](/specification/workflow/#run-store-and-caching)).

| Step | Does |
|---|---|
| `receive` | Opens a receiver on the loopback address, wakes the agent with `ACTION a-NN login example` and waits for the browser (`receiveSeconds`, 30 to 600). |
| `exchange` | Trades the code for a token at `tokenUrl`, with PKCE (`S256`). |
| `verify` | Calls the `probe` tool with the new token; a token that fails is not kept (`FMC:R-CLI:OAU-E009`). |
| `commit` | Writes the token, its refresh token and expiry into the token store. |

| Command | Purpose |
|---|---|
| `flowmcp workflow store create` | Creates the token store. |
| `flowmcp workflow store status` | Lists stored tokens without values. |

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

Unknown or missing params fail before the run starts (`FMC:R-CLI:OAU-E002`, `FMC:R-CLI:OAU-E003`). The templates `oauth2-discovery` and `atproto` are planned.

---

## Token Store and Use

| Rule | |
|---|---|
| Store | One encrypted SQLite file; its key is read from the `.env` through `keySource` (`FMC:R-CLI:TOK-E006` when it is missing). |
| Counting | A stored token counts like a key from the `.env` for `requiredServerParams`: in `call`, in workflows and in `grading … --with-keys`; `search`, `list` and `doctor` show the tool as enabled. |
| Conflict | The same name in the `.env` and in the store fails with `FMC:R-CLI:TOK-E001`. |
| Expiry | An expired token is renewed with its refresh token when the template allows it; otherwise `FMC:R-CLI:TOK-E005`, and the login has to run again. |
| Redaction | Values of stored tokens and secrets are replaced by `[redacted:<NAME>]` in every answer and every run file. Values shorter than 8 characters cannot be searched for and are named with `FMC:R-CLI:RED-W002`. |

---

## Codes

| Class | Covers |
|---|---|
| `TOK` | Token store and key lookup: conflict, missing, expired, not renewable. |
| `OAU` | Login templates, params, sign-in, token exchange, probe. |
| `RED` | Redaction in run files. |

All belong to the origin `FMC:R-CLI` ([30-codes.md](/specification/codes/)).

---

<!-- IMPLEMENTED-BY — rendered backlink lives in the dist (generated/bridge/<family>/<stem>.backlink.md); source stays authored-only (F2 Dist-Split) -->
## Related

- [./01-schema-format.md](/specification/schema-format/) — see chapter 01.
- [./05-security.md](/specification/security/) — see chapter 05.
- [./27-workflow.md](/specification/workflow/) — see chapter 27.
- [./30-codes.md](/specification/codes/) — see chapter 30.
