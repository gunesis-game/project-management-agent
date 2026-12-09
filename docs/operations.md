# project-management-mcp — Operations

| | |
| --- | --- |
| **Covers** | Stages, how the modules are composed and hosted, dependencies, engineering rules, configuration, deployment, release and verification |
| **Part of** | project-management-mcp ([overview](README.md)) |

The modules are specified in their own documents ([README.md §3](README.md)). This document is about running them together.

---

## Contents

1. [Stages](#1-stages)
2. [Composition and runtime hosts](#2-composition-and-runtime-hosts)
3. [Third-party dependencies](#3-third-party-dependencies)
4. [Engineering and governance](#4-engineering-and-governance)
5. [Configuration](#5-configuration)
6. [Deployment, release and operations](#6-deployment-release-and-operations)
7. [Verification and acceptance](#7-verification-and-acceptance)
8. [Source layout](#8-source-layout)

---

## 1. Stages

| | Production | Release candidate |
| --- | --- | --- |
| Public endpoint | `https://project-management-mcp.gunesis.net/mcp` | `https://project-management-mcp-rc.gunesis.net/mcp` |
| Worker name | `project-management-mcp` | `project-management-mcp-rc` |
| Channel name | `project-management-mcp` | `project-management-mcp-rc` |
| Channel id | `project-management-mcp-<schema hash>` | `project-management-mcp-rc-<schema hash>` |
| Event queue | `https://messagebus.gunesis.net` (one deployment, shared by both stages) | same |
| Access application / Allow policy | `project-management-mcp` / `project-management-mcp Access` | `project-management-mcp RC` / `project-management-mcp RC Access` (+ test identity only during `e2e-oauth2` runs) |
| Deployed by | Manual **Promote** / **Rollback** workflows only | CI on every qualifying push to `main` |

The stages use the same bundled channel schema, so the schema hash is the same and only the channel name differs. Different names give different channel ids, so the stages never see each other's messages. Hostnames, Worker names, Access application names and channel names all carry the application name.

## 2. Composition and runtime hosts

### 2.1 Composition

The deployed topology is the **composed** mode of [README.md §3.5](README.md): one Worker per stage runs all five modules in-process, and the modules call each other through their typed interfaces.

```mermaid
flowchart TB
    subgraph Worker["Cloudflare Worker (worker.ts)"]
        WI[WorkerInstance] -->|"lazy create"| WA[WorkerApplication]
        WA --> WOB[WorkerOutboundBudget]
    end
    subgraph Node["Node host (project-management-mcp.ts)"]
        PP[ProjectManagementMcpProcess]
    end
    WA --> APP[ProjectManagementMcpApplication]
    PP --> APP
    APP --> GW["gateway (McpGateway)"]
    APP --> AC["access (Access)"]
    APP --> KE["knowledge-engine (KnowledgeEngine)"]
    APP --> MC["markdown-codec (MarkdownCodec)"]
    APP --> RC["record-channel (RecordChannel)"]
    GW --> AC
    GW --> KE
    KE --> MC
    KE --> RC
    RC -->|"POST /channels, GET /subscribe, POST /publish"| EQ[("messagebus")]
```

`ProjectManagementMcpApplication` is the **single composition root**. Per application instance it builds one access, one markdown-codec, one record-channel, one knowledge-engine over those two, and one gateway over access and knowledge-engine. It gives every module that makes outbound calls the host's `fetch`, wrapped in `WorkerOutboundBudget` (47 subrequests per Worker request). The MCP SDK `Server`, the `ToolBoundary` and each record session are created **per request** (stateless).

In split mode, each split module has its own entry under `workers/` and its own `wrangler.<module>.json`, and the depending module receives a service binding in place of the in-process object. A split needs explicit operator approval (§4.2).

### 2.2 Cloudflare Worker lifecycle

1. **Module evaluation** (`worker.ts`): constructs `CloudflareIngress(new WorkerInstance(create))`. **No network I/O** at module scope. Exports `default.fetch(request, env, ctx)`, which passes `ctx.access.aud` (the invocation-local Access audience) as `edgeAudience`.
2. **First request on an isolate** (`WorkerInstance.fetch`): if no application exists, exactly one request creates it via `WorkerApplication.create(env, request.signal)`:
   - `DeploymentConfig.readWorker(env)` validates configuration (§5). Missing or invalid values throw.
   - `ChannelBudgetConfig.read(env)` builds the hourly `ChannelBudget`.
   - `ChannelIdentity` computes `<channel name>-<hash>` from `BundledChannelSchema` with WebCrypto SHA-256, using the event queue's documented hash rule ([record-channel.md §6.1](record-channel.md)). The result must equal the configured channel id. Otherwise creation fails, which catches drift between the deployed schema and the configured channel.
   - A `WorkerOutboundBudget`, `EventQueueClient` and `ProjectManagementMcpApplication.forWorker(...)` are constructed. These are **local objects only, with no I/O**.
   - Requests that arrive while another request is creating the application get **503 "Service unavailable."** (startup work is never shared across requests). If creation fails, the request gets 503 and the next request retries creation. If the creating request was aborted, the new application is closed and discarded.
3. **No readiness gate.** A knowledge call's own session is its first contact with the event queue. A wrong credential or an unreachable event queue shows up as `UNAVAILABLE` on that call ([record-channel.md §6.2](record-channel.md)). Anonymous or rejected requests never contact the event queue. Guides and `tools/list` never do.
4. **Steady state:** each request runs through the request pipeline ([gateway.md §4.1](gateway.md)) inside `WorkerOutboundBudget.run` (47 subrequests per request).
5. **Eviction:** Cloudflare may evict an isolate at any time. All in-memory state (rate counters, concurrency slots, channel budget) is lost. This resets limits but never grants authorization. An in-flight session ends with its request: its stream closes. The application holds no knowledge between requests, so eviction cannot lose any. Search cursors survive because they are self-contained and signed with the deployment `PROJECT_MANAGEMENT_MCP_CURSOR_KEY`.

### 2.3 Node acceptance host lifecycle (`project-management-mcp.ts`)

1. Read configuration: `DeploymentConfig.read(process.env)` (Node variant: OAuth issuer, JWKS, introspection, channel URL), `PROJECT_MANAGEMENT_MCP_PORT` (`^[1-9][0-9]{0,4}$`, ≤ 65535), `ChannelBudgetConfig.read`.
2. Construct the `EventQueueClient` over the configured event queue base URL.
3. `ProjectManagementMcpProcess.run(config, port)`:
   - Registers `SIGINT`/`SIGTERM` handlers that abort startup and trigger shutdown.
   - `ProjectManagementMcpApplication.listen` → `ProjectManagementMcpApplication.create`: validates configuration and channel identity (no I/O), then binds `NodeHttpListener` on **127.0.0.1** only.
   - Waits for a stop signal.
4. **Shutdown:** `NodeHttpListener.close()` stops accepting connections and waits for all dispatched requests to settle. Then `ProjectManagementMcpApplication.close()` marks the app closed (new requests → 503) and waits for all pending endpoint work, including open sessions, whose streams are closed by the abort. Signal handlers are removed.
5. The process exits **0** after a clean drain (explicitly, so abandoned sockets cannot keep it alive). Any startup or shutdown failure writes one fixed sanitized line to stderr, `project-management-mcp startup or shutdown failed. Verify deployment configuration and channel settings.`, and exits **1**. Exceptions, URLs, credentials and environment values are never printed.

## 3. Third-party dependencies

| Package | Version | Use |
| --- | --- | --- |
| `@modelcontextprotocol/server` | 2.4.0 | MCP protocol, Streamable HTTP handler (`createMcpHandler`), low-level `Server`, host/origin validation, OAuth helpers (`requireBearerAuth`, metadata, challenges) |
| `@cfworker/json-schema` | 4.1.6 | JSON Schema 2020-12 validation (requests, rules, channel envelopes); also the SDK's validator. |
| `jose` | 6.2.18 | JWT verification, remote JWKS |
| `mdast-util-from-markdown` | 2.1.0 | CommonMark AST with source positions (micromark) |
| `wrangler` (dev) | 4.163.0 | Worker bundling / local runtime in tests |

Toolchain: Node.js **26.13.1**, pnpm **12.24.0** (`engines`, `.node-version`, `packageManager`). Dependency policy: ≥ 10 days old (pnpm `minimumReleaseAge: 14400` minutes, strict), no build scripts, exact versions, `pnpm audit --audit-level high` must pass in CI.

## 4. Engineering and governance

### 4.1 Structural principles

- **One repository, five modules**, one `package.json`, one lockfile. Modules are source directories (`src/<module>/`), never packages, and each can still be deployed alone ([README.md §3.5](README.md)).
- **ESM, ES classes, one exported implementation class per file** (type-only files allowed). No re-export barrels, service locators or circular imports.
- **TypeScript executed natively** by Node.js type stripping (no `tsc`, transpiler or type checker). Explicit `.ts` imports and `import type`.
- **One application, one HTTP path, one stateless MCP SDK handling path, one tool catalog.** The official MCP SDK owns protocol, JSON-RPC and Streamable HTTP. The application never implements protocol code itself.
- **Stand-alone modules.** Each module has a typed interface and an HTTP API and is used only through them ([README.md §3.2](README.md)).
- **Core independent of storage and transport.** knowledge-engine depends on record-channel's `RecordSession` interface, not on the messagebus. Tests implement that interface over in-memory records.
- **No knowledge state between requests.** Everything knowledge-engine reads lives only in the current tool call's session ([record-channel.md §5](record-channel.md)).

### 4.2 Engineering and governance constraints

These binding rules shape the application and constrain any change:

- **Fixed providers, no contact:** Cloudflare only, plus the event queue through its public API. Never contact a provider for support. Blockers are resolved by independent research within the existing architecture.
- **Free tier only:** no paid resources, overages or upgrades.
- **Production changes only by Promote/Rollback**, dispatched by the operator, gated mechanically on evidence.
- **No persistence in the application.** No database, SQL, cache or stored state of any kind. Knowledge is read and written only as records over the channel.
- **One channel per stage.** No second channel, transport or provider for knowledge.
- **The other end of the channel is not a dependency.** The application specifies only its messages and the answers it accepts ([record-channel.md §6](record-channel.md)). It never depends on what subscribes or where records are kept.
- **No speculative features, persistence, compatibility modes or infrastructure.** No scheduled jobs except the approved token sweeper.
- **Simplicity with completeness:** keep necessary abstractions, validation, bounds and tests; remove only accidental complexity; consolidate continuously within each change.
- **One shared knowledge repository.** Never introduce per-collection access control, or any security or identity data in channel messages.
- **Rate limiting inside the application**, instance-local, fail closed; no shared counter infrastructure.
- **Official MCP SDK** for protocol; Markdown public payloads.
- **Channel schema changes** need explicit approval ([record-channel.md §6.1](record-channel.md)).
- **Direct-to-`main` commits**, dependency age ≥ 10 days, audits block CI, lockfile generated only by its maintenance workflow.
- **Product policies (initial release):** empty collections allowed, all revisions retained, exact origins preserved.
- **Accepted risks:** abandoned-session availability risk; financial risk within Free plans; one acceptance-test OAuth client and one short-lived PKCE code may remain; the channel trust boundary of [record-channel.md §7](record-channel.md), pending [record-channel.md §12](record-channel.md) P3.

## 5. Configuration

### 5.1 Environment variables

| Variable | Worker | Node host | Rules |
| --- | :---: | :---: | --- |
| `PROJECT_MANAGEMENT_MCP_RESOURCE_URL` | required | required | `https://<host>/mcp`; no credentials, query or fragment. Defines the only served origin and path; host allowlist = its host. |
| `PROJECT_MANAGEMENT_MCP_ALLOWED_ORIGINS` | optional | optional | Comma-separated exact HTTPS origins (≤ 32). Unset in both stages. |
| `PROJECT_MANAGEMENT_MCP_CHANNEL_URL` | required | required | Event queue origin, canonical HTTPS (`https://messagebus.gunesis.net`). The Node host may use `http://127.0.0.1:<port>`. |
| `PROJECT_MANAGEMENT_MCP_CHANNEL_NAME` | required | required | `project-management-mcp` / `project-management-mcp-rc`; the reference's `ChannelName` rule |
| `PROJECT_MANAGEMENT_MCP_CHANNEL_ID` | required | required | Expected channel id; must equal `<name>-<hash of the bundled schema>` or creation fails |
| `PROJECT_MANAGEMENT_MCP_CHANNEL_ACCESS_TOKEN` | secret, required | optional | Access token sent as `cf-access-token` to the event queue ([record-channel.md §7](record-channel.md), [record-channel.md §12](record-channel.md) P1); must differ from `PROJECT_MANAGEMENT_MCP_CURSOR_KEY` |
| `PROJECT_MANAGEMENT_MCP_CURSOR_KEY` | secret, **required** | optional | base64url of 32–64 random bytes; must differ from the channel secret. Rotating it only invalidates open cursors. |
| `PROJECT_MANAGEMENT_MCP_ACCESS_ISSUER` | required | — | `https://<team>.cloudflareaccess.com` |
| `PROJECT_MANAGEMENT_MCP_ACCESS_AUDIENCE` | required | — | The application's Access AUD (64 hex) |
| `PROJECT_MANAGEMENT_MCP_OAUTH_ISSUER` | — | required | HTTPS issuer |
| `PROJECT_MANAGEMENT_MCP_OAUTH_JWKS_URL` | — | required | HTTPS JWKS URL |
| `PROJECT_MANAGEMENT_MCP_OAUTH_INTROSPECTION_URL` | — | required | HTTPS RFC 7662 endpoint |
| `PROJECT_MANAGEMENT_MCP_OAUTH_INTROSPECTION_CLIENT_ID` | — | required | ≤ 1,024 chars |
| `PROJECT_MANAGEMENT_MCP_OAUTH_INTROSPECTION_CLIENT_SECRET` | — | required | ≤ 4,096 chars |
| `PROJECT_MANAGEMENT_MCP_PORT` | — | required | 1–65535 |
| `PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_ROUNDS` | required | required | Positive integer (≤ 15 digits, ≤ 2^52), per instance per hour |
| `PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_PUBLISHES` | required | required | ditto (published parts) |
| `PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_SENT_BYTES` | required | required | ditto |
| `PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_RECEIVED_BYTES` | required | required | ditto |

All required string values must be non-blank, untrimmed-equal and ≤ 4,096 chars. Configuration values are never logged. In the Worker, `CloudflareIngress` also validates `PROJECT_MANAGEMENT_MCP_RESOURCE_URL` on every request (503 if invalid).

### 5.2 `wrangler.json` (shared by both stages)

```json
{
  "name": "project-management-mcp", "main": "worker.ts",
  "compatibility_date": "2026-11-16", "compatibility_flags": ["nodejs_compat"],
  "observability": { "logs": { "enabled": true, "invocation_logs": false }, "traces": { "enabled": false }, "redact_query_string": true },
  "vars": { "PROJECT_MANAGEMENT_MCP_CHANNEL_URL": "https://messagebus.gunesis.net",
            "PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_ROUNDS": "2048", "PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_PUBLISHES": "4096",
            "PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_SENT_BYTES": "33554432", "PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_RECEIVED_BYTES": "134217728" }
}
```

No bindings. Stage-specific values (channel name and id, Access settings) come from `cicd/cloudflare.json` and the stage's Access application. The deploy writes every Worker setting: workers.dev and previews off, custom domain attached. A unit test refuses stage values in `wrangler.json`.

### 5.3 `cicd/cloudflare.json` (desired Cloudflare state)

This file declares, per account:

- the Access organization settings;
- the identity providers (one-time PIN; Cloudflare account members);
- the operator member list;
- Bot Fight Mode on;
- the MCP server definition (`path: /mcp`, `auth_type: oauth`, shared OAuth callback enabled);
- the Access application template: `type: mcp`, OTP only, 24 h sessions, HTTP-only cookies, permissive CORS headers, and Managed OAuth with dynamic client registration and the allowed redirect URIs listed in [gateway.md §3.3](gateway.md).

Per stage it declares: Worker name, hostname, **channel name and id**, MCP server id/name, and Access application and policy names.

**Temporary** settings exist only during a run and are restored by an `always()` job or the token sweeper. They are the test Gmail identity in the rc Allow policy, and Bot Fight Mode off during smoke checks.

Token profiles (`cloudflare-config`, `deploy`, `oauth-arm`, `oauth-recovery`) define the permissions of short-lived per-run tokens (prefix `project-management-mcp-run-`) minted from the single master token. The application's credential for the event queue is declared according to [record-channel.md §12](record-channel.md) P1. The event queue's own access control is not managed here.

## 6. Deployment, release and operations

### 6.1 Versioning

- `package.json` `version` is the **only** application version (served as `serverInfo.version` and in `search_guide`).
- After a fully successful CI run on `main`, CI commits the next **patch** version (`chore: increment application patch version`, by `project-management-mcp-version-bot`) for qualifying application changes. The version commit's own run becomes the release candidate. Retries never double-increment.
- Documentation-only paths (`README.md`, `AGENTS.md`, `CLAUDE.md`, `docs/**`, the four `spec/*.md`, `tests/docs/*.md`) trigger neither CI nor a version increment. `guides/`, `schemas/` (including `channel-v1.schema.json`) and `spec/*.json` are **application inputs** and do.
- Promote tags the promoted commit `v<version>` (refuses a tag pointing elsewhere).

### 6.2 Workflows

| Workflow | Trigger | Summary |
| --- | --- | --- |
| **CI** (`ci.yml`) | push to `main`, PR (non-doc paths) | Build (frozen install, audit, Worker bundle dry run; on `main` store bundle by commit) → Unit tests → Integration tests (Linux with local Worker runtime and the in-process `FakeEventQueue`; Windows browser-callback/PowerShell handoff) → Record evidence and version (`main`) → Release candidate |
| **Release candidate** (reusable) | called by CI | Apply `cicd/cloudflare.json` to `rc` → deploy rc → integration + `e2e-channel` + `e2e-oauth2` (normal) + `e2e-oauth2` (S2 drill) → append release-candidate evidence, verify promotion gate. One RC at a time. There is no database to reset. |
| **Deploy** (reusable) | called | Restore stored bundle (never rebuild) → **channel identity check**: `POST /channels {name, schema}` must answer `201` with the stage's channel id (creating a channel stores nothing), and `GET /limits` must report `schema_draft` `2020-12`, `max_body_bytes` ≥ 120,000 and `max_channel_name_length` ≥ the channel name's length → per-run token → upload Worker with settings and secrets → workers.dev off, attach hostname, verify DNS → read-only smoke check (Access in front, discovery metadata names the stage resource, the commit's version active alone at 100%) → restore Bot Fight Mode → delete token. With a digest (promotion), refuses any other bundle. |
| **Promote** | manual (operator only) | Gate: commit's evidence note must hold CI, RC and both `e2e-oauth2` records with every check observed → apply config to production → deploy the RC's exact bundle (same sha256) → smoke check → promotion record → tag `v<version>` |
| **Rollback** | manual (operator only) | Redeploy an earlier promoted production Worker version (exact bundle + bindings) after verifying that its bundled channel schema produces production's channel id (a rollback across a channel schema change would use a channel whose records are elsewhere); never changes Cloudflare config |
| **Cloudflare config** (reusable) | rc / Promote only | Apply and re-plan declared settings; fail on drift; never deletes unnamed settings |
| **E2E · OAuth2** | called (normal, s2-drill) | Real sign-in as the test Gmail identity via email PIN read from Gmail; discovery, DCR, consent, code exchange, Gmail email claim, real `initialize` / `tools/list` / `tools/call`, refresh, revocation and rejection (S1–S6) |
| **E2E · Channel** | called | Runs the test record store (§7.1) on the **rc** channel through the event queue's public API and drives the contract acceptance cases through the deployed rc Worker. Also checks: no answer → `UNAVAILABLE` within the deadline; the application's own messages are never consumed; a forged content id is rejected. Records round timings. |
| **Integration** | called | Functional regression against rc with the test record store |
| **Maintenance · Token sweeper** | every 15 min, manual | Delete finished/expired per-run tokens; end temporary settings |
| **Maintenance · Dependency lockfile update** | push to `package.json`/workspace | The only lockfile generator; audit at `info` level must be clean |
| **Maintenance · Workflow history cleanup** | final job of every workflow | Keep the calling workflow's 4 newest completed runs |

Only the release candidate channel is ever used by live tests. Scripts refuse any other channel name.

### 6.3 Evidence

Each tested `main` commit gets an append-only git note on `refs/notes/ci-evidence` (`project-management-mcp CI evidence v2`: commit, run, attempt, UTC time, Node/pnpm versions, test counts, audit line, stages), later extended with `project-management-mcp e2e-oauth2 evidence v1`, `project-management-mcp e2e-channel evidence v1`, `project-management-mcp release-candidate evidence v1`, `project-management-mcp promotion evidence v1` and `project-management-mcp rollback evidence v1` records. The promotion gate reads these mechanically. Run URLs are not durable evidence (only 4 runs are kept).

### 6.4 Secrets

GitHub secrets only: `CLOUDFLARE_MASTER_TOKEN`, `PROJECT_MANAGEMENT_MCP_REPO_WRITE_TOKEN`, `PROJECT_MANAGEMENT_MCP_CHANNEL_ACCESS_TOKEN`, `PROJECT_MANAGEMENT_MCP_GMAIL_APP_PASSWORD`, `PROJECT_MANAGEMENT_MCP_CURSOR_KEY`, and the test record store's event queue credential for `e2e-channel`. No GitHub variables or environments. No long-lived Cloudflare token other than the master.

### 6.5 Operational notes

- Deploy smoke checks are read-only (no sign-in, no knowledge calls).
- The bundle cache keeps a release candidate's bundle 7 days after last use; older RCs cannot be promoted.
- **No answers, no knowledge.** If nothing on a stage's channel answers, every `search_knowledge`, `get_knowledge` and `write_knowledge` call returns `UNAVAILABLE` after its deadline. `tools/list`, `search_guide` and `write_guide` keep working.
- If the hourly per-isolate channel budget is exhausted, callers get `RESOURCE_LIMIT` naming the reset time. The event queue's shared daily quota is published at `GET /limits` ([record-channel.md §6.9](record-channel.md)); the application cannot see how much of it is used.

## 7. Verification and acceptance

### 7.1 Test suites

- `pnpm test` = `node --test tests/unit/*.test.mjs tests/integration/*.test.mjs`.
- **Per module:** each module's own tests are listed in its document ([gateway.md §8](gateway.md), [access.md §8](access.md), [knowledge-engine.md §9](knowledge-engine.md), [markdown-codec.md §8](markdown-codec.md), [record-channel.md §11](record-channel.md)). Every module is also tested **alone** against fakes of the modules it uses, through both its typed interface and its HTTP API.
- **Test support:** `FakeEventQueue` and `TestRecordStore` ([record-channel.md §11](record-channel.md)), test-only and never imported by `src/`.
- **Cross-module:**
  - An **architecture test**: literal relative imports, one exported class per file, no runtime import cycles, a module imports another module only through its typed interface file (or the bundled `StrictJson` / `ContentAddress` libraries), and no import of `tests/support` from `src/`.
  - Worker instance and outbound budget; production config; CI/CD scripts and every workflow's cleanup-plugin rule.
- **Integration** (child processes, sockets, temp git repos):
  - Application startup and channel identity; Node listener; process lifecycle (signals, drain, exit codes); production entry.
  - Security acceptance: real loopback listener, signed ES256 JWTs, mocked JWKS and introspection, the official SDK, and `FakeEventQueue` + `TestRecordStore`.
  - Split mode: every module Worker under the local Worker runtime with service bindings, running the contract cases end to end.
  - Acknowledgement mutations, versioning.
- **Fixtures:** `tests/fixtures/contract-cases.md` (contract acceptance scenarios, e.g. unchanged round trip, partial read safety, atomic composition change), `request-cases.json`, channel envelope cases, Worker fixtures (`wrangler.*.local.json`), OAuth E2E fixtures.

### 7.2 Live OAuth revocation acceptance (S1–S6, every release candidate)

| | Requirement |
| --- | --- |
| **S1** Identification | Each credential belongs to exactly one admitted identity; sessions observed before/after issuance; no other Access app admits the test identity. |
| **S2** Recovery from unknown grant | On ambiguous issuance: stop, `revoke_user` once, verify no session after the 1-minute bound; on failure app-wide `revoke_tokens`. Exercised by the S2 drill. |
| **S3** Revocation | `revoke_user` for the test identity; other identities' sessions as non-interference control. |
| **S4** Access token rejection | The original access token is rejected at every probe after revocation. |
| **S5** Refresh token rejection | The single redemption of the unused original refresh token is rejected. |
| **S6** Evidence | Reduced, approved field list to run summary and evidence note; no emails or raw credentials. |

Genuine provider responses are required; synthetic success is not acceptance. Promotion requires both `e2e-oauth2` modes.

## 8. Source layout

| Path | Contents |
| --- | --- |
| `src/gateway/`, `src/access/`, `src/engine/`, `src/codec/`, `src/channel/` | The five modules; each has one typed interface file and one HTTP API file ([README.md §3](README.md)) |
| `src/hosts/ProjectManagementMcpApplication.ts` | Composition root; `create` (configuration and channel identity, no I/O), `forWorker`, `listen`, `fetch`, `close` drain |
| `src/hosts/WorkerApplication.ts` | Builds the Worker composition from env; wraps fetch in the outbound budget |
| `src/hosts/WorkerInstance.ts` | One application per isolate; single-flight startup; 503 on failure |
| `src/hosts/ProjectManagementMcpProcess.ts` | Node process lifecycle and signals |
| `src/hosts/DeploymentConfig.ts` | Env validation (Node and Worker variants), handing each module its own variables |
| `src/hosts/WorkerOutboundBudget.ts` | Per-request subrequest allowance (47) |
| `worker.ts` | Composed Cloudflare Worker entry: `CloudflareIngress` → `WorkerInstance` → `WorkerApplication` |
| `project-management-mcp.ts` | Node acceptance host entry; sanitized startup failure, explicit exit |
| `workers/<module>.ts` | Split-mode Worker entries, one per module |
| `cicd/cloudflare.json`, `wrangler.json`, `wrangler.<module>.json` | Deployment configuration |
| `scripts/cicd/*`, `scripts/ci/*`, `scripts/e2e-oauth2/*`, `scripts/e2e-channel/*`, `.github/workflows/*` | Build, deploy, channel identity check, promotion, rollback, evidence, OAuth and channel acceptance |
| `tests/support/*` | Test-only fakes; never imported by `src/` |
