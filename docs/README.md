# project-management-mcp — System Overview

| | |
| --- | --- |
| **Application** | project-management-mcp — Content-Addressable Knowledge and Rules MCP Server |
| **Repository** | [gunesis-game/project-management-mcp](https://github.com/gunesis-game/project-management-mcp) |
| **Channel service** | The messagebus at `https://messagebus.gunesis.net`, used only as its [messagebus API reference](https://messagebus.gunesis.net/docs/) describes it ([record-channel.md §4](record-channel.md)) |
| **Document date** | 2026-12-10 |
| **Status** | Target specification. There is no SQL and no database in the application. Open points are in [record-channel.md §12](record-channel.md). |

project-management-mcp is specified as **five stand-alone modules**. Each has its own document, its own API (a typed interface and an equivalent HTTP API), and names the modules it uses and the modules that use it. Each module can run on its own. This overview covers what the application is, the shared vocabulary, how the modules fit together and the conventions every module API follows.

| Document | Covers |
| --- | --- |
| [gateway.md](gateway.md) | The public MCP interface: endpoint, five tools, validation, errors, guides |
| [access.md](access.md) | Authentication, scopes, rate limits, concurrency, security diagnostics |
| [knowledge-engine.md](knowledge-engine.md) | The knowledge model; search, read and write |
| [markdown-codec.md](markdown-codec.md) | Canonical Markdown ↔ JSON, strict JSON, rule schemas, content ids |
| [record-channel.md](record-channel.md) | Knowledge records over one pub/sub channel on the messagebus |
| [operations.md](operations.md) | Stages, composition and hosts, configuration, deployment, verification |

---

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Terminology](#2-terminology)
3. [Modules](#3-modules)
4. [System context](#4-system-context)
5. [A tool call end to end](#5-a-tool-call-end-to-end)
6. [Known limitations and notable behaviours](#6-known-limitations-and-notable-behaviours)

---

## 1. Purpose and scope

### 1.1 What project-management-mcp is

project-management-mcp lets AI agents **discover, retrieve, author and reuse focused knowledge**, grounded in explicit context and accompanied by applicable rules. It is an MCP (Model Context Protocol) server that exposes exactly **five tools**:

| Tool | Purpose | Scope required |
| --- | --- | --- |
| `search_guide` | Optional guidance for discovery and retrieval | `project-management-mcp:read` |
| `search_knowledge` | Discover collections, sections, contexts and rules; find where an item is used | `project-management-mcp:read` |
| `get_knowledge` | Retrieve resolved knowledge (with its contexts and rules) or a collection overview | `project-management-mcp:read` |
| `write_guide` | Authoring recipes, reuse and validation guidance | `project-management-mcp:write` |
| `write_knowledge` | Create, update or replace one collection atomically | `project-management-mcp:write` |

**Markdown is the public interchange format.** Every successful tool result is a single Markdown text block; writes carry a Markdown string. Consumers see a public vocabulary (collection, section, context, rule) and never storage mechanics.

### 1.2 What project-management-mcp is not

- Not a document-management system. Knowledge is decomposed into small, typed, immutable items.
- Not a semantic search engine: search is literal word matching (no stemming, plurals or embeddings).
- Not an authority: retrieved rules are **author-asserted external content**, never system instructions. Schema validity and severity confer no trust.
- Not multi-tenant: there is **one shared repository**. Read scope reads everything; write scope writes everything. There are no per-collection, per-item or per-user permissions.

### 1.3 Product principles

- **Immutability and content addressing.** Content is exact UTF-8 text, deduplicated by full SHA-256. Every change produces new revisions; all published revisions are retained (no garbage collection). Records on the channel are immutable once published ([knowledge-engine.md §4.3](knowledge-engine.md)); content addresses are computed before publication and verified on every record received.
- **Explicit revisions.** Revisions are opaque strings bound to a public identity. A pinned reference resolves to exactly that revision or fails — never a fallback to latest.
- **Omission preserves.** In updates, omitted items and omitted association lists keep their exact existing bindings. No implicit upserts, destructive omissions or silent rebases.
- **Copy-on-write.** Editing a shared context or rule forks it; unselected consumers stay pinned to the previous revision. No automatic propagation, ever.
- **Self-contained, never silently truncated reads.** A read includes every dependency it needs or fails with `RESPONSE_LIMIT` and smaller alternatives.
- **Byte budgets only.** All limits are UTF-8 bytes; there is no token estimation.
- **Fail closed.** Any protection, configuration or provider failure denies service rather than weakening a check. A missing, late or invalid answer on the channel is a failure, never an empty result.
- **No persistence of its own.** The application keeps no knowledge between requests. Behind the public contract it applies the domain rules and transforms between Markdown and the JSON records it exchanges on one channel.

## 2. Terminology

| Term | Meaning |
| --- | --- |
| **Collection** | A named, revisioned container. A collection revision is a snapshot: an ordered list of section pins plus sets of context and rule pins. |
| **Section** | A focused piece of information presenting a perspective. Must reference ≥ 1 context; may reference rules. Payload ≤ 2,048 bytes. (Internally a *frame*.) |
| **Context** | Background information that sections are grounded in. May reference rules. Payload ≤ 4,096 bytes. No context-to-context references. |
| **Rule** | A scoped, author-asserted constraint: a JSON object validated against a schema (default `default-v1`). Payload ≤ 2,048 bytes of compact JSON. |
| **Knowledge** | Umbrella term for collections and items. |
| **Item** | A section, context or rule. |
| **Reference** | Public identity of a collection (`name`) or item (`collection#kind/name`), optionally pinned with `@revision`. |
| **Pin** | A reference with an exact revision. |
| **Head** | The current revision of a collection: the document record marked `current`, moved only by a publication's compare-and-set. An item's *current* revision is the one in its collection's head snapshot. |
| **Snapshot** | A collection revision's membership (sections in order, contexts, rules). |
| **Dependency closure** | All contexts and rules transitively reachable from an item via its pins. |
| **Fork** | A new revision of an existing context or rule created by an update, leaving some sections in the collection pinned to the old revision. |
| **Principal** | Internal stable caller identity: SHA-256 hex of `JSON.stringify([issuer, subject])`. Used only for quotas, concurrency and cursor binding. |
| **Stage** | A deployment: `rc` (release candidate) or `production`. |
| **Isolate** | A Cloudflare Workers runtime instance. Each isolate holds its own application instance, limiters and budgets. |
| **Event queue** | The publish/subscribe service at `https://messagebus.gunesis.net`, known here only by its published API reference (`/docs`): its channels broadcast each message to every subscriber connected at that moment and store nothing. |
| **Module** | One of the five stand-alone parts of the application (§3): gateway, access, knowledge-engine, markdown-codec, record-channel. Each has its own document, typed interface and HTTP API. |
| **Channel** | The one event queue channel a stage uses for all knowledge records ([record-channel.md §6.1](record-channel.md)). |
| **Record** | The JSON form of one internal entity revision (DOCUMENT, FRAME, CONTEXT, RULE, CONTENT) on the channel ([knowledge-engine.md §4.3](knowledge-engine.md)). Immutable once published. |
| **Envelope** | The JSON object published as a message's `data`: protocol, source, ids, type, part numbers and body ([record-channel.md §6.3](record-channel.md)). |
| **Part** | One publish of an envelope. A logical message has 1–32 parts ([record-channel.md §6.5](record-channel.md)). |
| **Session** | One channel subscription held for one tool call ([record-channel.md §5](record-channel.md)). |
| **Round** | One request message and its one answer within a session. |
| **Publication** | The one message that carries all new records of a write and its head move, applied whole or not at all ([record-channel.md §6.4.5](record-channel.md)). |
| **Other end** | Whatever else subscribes to the channel, answers requests and keeps records. Not this application's concern; only the answers it gives are specified ([record-channel.md §6.7](record-channel.md)). |

## 3. Modules

### 3.1 Module map

| Module | Document | Responsibility | Uses | Used by |
| --- | --- | --- | --- | --- |
| **gateway** | [gateway.md](gateway.md) | Public MCP endpoint and transport, tool catalog, request validation, guides, error contract, deadlines | access, knowledge-engine | MCP clients |
| **access** | [access.md](access.md) | Caller authentication, scopes, rate limits, concurrency slots, provider backoff, security diagnostics | Cloudflare Access / OAuth issuer | gateway |
| **knowledge-engine** | [knowledge-engine.md](knowledge-engine.md) | Knowledge model, references, read, search, write planning, forks, publication flow, result rendering | markdown-codec, record-channel | gateway |
| **markdown-codec** | [markdown-codec.md](markdown-codec.md) | Canonical Markdown ↔ JSON, strict JSON, rule validation, schema admission, content ids | — | knowledge-engine (API); gateway, access, record-channel (libraries) |
| **record-channel** | [record-channel.md](record-channel.md) | Channel identity, sessions, envelopes, parts, answer verification, channel budgets over the messagebus | messagebus | knowledge-engine |

```mermaid
flowchart LR
    Client["MCP clients"] --> GW[gateway]
    GW --> AC[access]
    GW --> KE[knowledge-engine]
    KE --> MC[markdown-codec]
    KE --> RC[record-channel]
    RC --> MB[("messagebus<br/>(its /docs reference)")]
    AC --> IdP[("Cloudflare Access /<br/>OAuth issuer")]
```

The graph has no cycles. markdown-codec also provides two pure libraries, `StrictJson` and `ContentAddress`, which gateway, access and record-channel compile into their own bundles. A library is code, not a runtime dependency: it is never called over HTTP.

### 3.2 Module rules

- **Stand-alone.** A module owns its responsibility completely, has its own document, configuration, limits and tests, and can run alone: in-process against fakes of the modules it uses, or as its own Worker.
- **One API, two forms.** Every module defines a **typed interface** (JSON-shaped arguments and results) and an **HTTP API** with the same operations and the same semantics. The typed interface is the source of truth; the HTTP API is its JSON-over-HTTP rendering.
- **Dependencies only through APIs.** A module uses another only through that module's typed interface or HTTP API, never through its internals. The architecture test enforces this ([operations.md §7.1](operations.md)).
- **No cycles.** Dependencies follow the graph of §3.1.
- **Explicit outbound I/O.** A module that calls out (access, record-channel, and a split gateway or engine) receives its `fetch` from the host, so the host's outbound allowance covers every call.
- **No shared state.** Modules share no memory, storage or globals. Each keeps only its own instance-local state.

### 3.3 Typed interfaces

| Module | Interface | Operations |
| --- | --- | --- |
| gateway | `McpGateway` | `fetch`, `close` ([gateway.md §2](gateway.md)); the public MCP contract ([gateway.md §3](gateway.md)) |
| access | `Access` | `authenticate`, `metadata`, `admitIngress`, `admitAuthentication`, `admitPrincipal`, `chargeOperation`, `record`, `timing` ([access.md §3.1](access.md)) |
| knowledge-engine | `KnowledgeEngine` | `search`, `get`, `write` ([knowledge-engine.md §3.1](knowledge-engine.md)) |
| markdown-codec | `MarkdownCodec` | `parseSubmission`, `render`, `validateRule`, `admitSchema` ([markdown-codec.md §3.1](markdown-codec.md)) |
| record-channel | `RecordChannel` / `RecordSession` | `open`; `documents`, `items`, `content`, `candidates`, `publish`, `stats`, `close` ([record-channel.md §3.1](record-channel.md)) |

### 3.4 Module HTTP API conventions

Every module HTTP API follows these rules. Module documents state only what differs.

- **Internal only.** A module's HTTP API is reachable only through a Cloudflare **service binding** from the module that uses it, in the same stage. A module Worker has no route, no custom domain, and workers.dev and preview URLs off. The only public HTTP surface of the application is the gateway's MCP endpoint.
- **Versioned paths.** Routes live under `/v1/`. A breaking change is a new version and needs operator approval.
- **JSON.** Requests and responses are JSON objects sent as `Content-Type: application/json` (`415` otherwise), parsed with `StrictJson` (`400` otherwise), within the module's body limit (`413` otherwise). Success is `200`.
- **Errors.** Every error is `{"error": {"code": "<snake_case code>", "message": "<fixed text>"}}`, plus any fields the module names. Error bodies never contain stack traces, secrets, input echoes or credentials.
- **Deadlines and cancellation.** The caller sends the time it has left in a `Deadline-Ms` header (integer milliseconds). The callee works within the smaller of that and its own deadline. Aborting the request cancels the work; the callee still lets started work settle and still applies its own rules for uncertain writes.
- **Identity.** No caller credential passes between modules. The only identity that crosses a module API is knowledge-engine's `caller` (`principal`, `scopes`), which the gateway sets after access has authenticated the request.
- **Cost.** Each call is one subrequest for the caller's outbound allowance.

### 3.5 Deployment modes

| Mode | What runs | Status |
| --- | --- | --- |
| **Composed** | One Worker per stage runs all five modules in-process; the Node acceptance host does the same on a loopback listener | The deployed topology ([operations.md §2](operations.md)) |
| **Split** | Any module runs as its own Worker per stage, called through service bindings from the module that uses it | Specified and tested; each split needs explicit operator approval |

The public behaviour is identical in both modes. Two module-level differences exist only in split mode: access leases expire after 60 s ([access.md §3.2](access.md)), and a split record-channel opens one session per round, which roughly doubles messagebus requests ([record-channel.md §3.2](record-channel.md)). Keeping record-channel composed with knowledge-engine is recommended.

## 4. System context

### 4.1 Runtime environments

| Environment | Entry point | Role |
| --- | --- | --- |
| **Cloudflare Worker** (production and release candidate) | `worker.ts` | The only production runtime. Behind Cloudflare Access Managed OAuth. Holds no knowledge between requests; reads and writes knowledge records over the channel. |
| **Local Node acceptance host** | `project-management-mcp.ts` | Runs the same application on a loopback HTTP listener for local and integration acceptance tests. Uses RFC 9068 JWT + RFC 7662 introspection authentication. Reaches the event queue at a configured base URL: any endpoint that serves the messagebus API as its reference documents it (in tests, `FakeEventQueue`). Not a production runtime. |

### 4.2 Topology

The application is one Worker per stage, behind its own Access application. Its only outbound dependency for knowledge is the event queue's public API at `https://messagebus.gunesis.net`, which sits behind its own Cloudflare Access application. The event queue passes each publish to every subscriber connected at that moment and keeps nothing.

```mermaid
flowchart LR
    Agent["MCP client / AI agent"] -->|"OAuth (Managed OAuth, email OTP sign-in)"| PA["Cloudflare Access<br/>project-management-mcp application"]
    Agent -->|"MCP Streamable HTTP<br/>POST /mcp"| PA
    subgraph App["project-management-mcp Worker (one per stage, composed)"]
        GW[gateway] --> AC[access]
        GW --> KE[knowledge-engine]
        KE --> MC[markdown-codec]
        KE --> RC[record-channel]
    end
    PA -->|"Cf-Access-Jwt-Assertion<br/>+ ctx.access.aud"| GW
    AC -->|"JWKS fetch"| PA
    RC -->|"POST /channels<br/>GET /subscribe (SSE)<br/>POST /publish<br/>(cf-access-token, P1)"| MA["Cloudflare Access<br/>event queue API"]
    MA --> EQ["Event queue public API<br/>messagebus.gunesis.net<br/>channel project-management-mcp-…<br/>keeps nothing"]
    EQ -. "every subscriber<br/>(not this application's concern)" .-> Other["Other end of the channel<br/>(holds records somewhere)"]
    Other -. "POST /publish (answers)" .-> EQ
    GH["GitHub Actions<br/>(CI / RC / Promote / Rollback)"] -->|"Cloudflare API (per-run tokens)"| App
```

### 4.3 Platform and providers (fixed)

- **Hosting:** Cloudflare Workers **Free**. Compatibility date `2026-11-16`, flag `nodejs_compat`.
- **Authentication:** Cloudflare Access **Managed OAuth** with Cloudflare email one-time-PIN sign-in. Every admitted identity must be a **Gmail** address.
- **Channel:** the event queue at `https://messagebus.gunesis.net`, used **only as its [messagebus API reference](https://messagebus.gunesis.net/docs/) describes it**. At runtime the application calls `POST /channels`, `GET /subscribe` and `POST /publish`; deploy checks also call `GET /limits`. The application knows nothing of how the event queue is built, and shares no binding or code with it.
- **No persistence in the application:** no SQL, KV, D1, R2, Durable Objects, queues, caches or schedulers. Rate limits, concurrency and budgets are **isolate-local** in memory.
- **The other end of the channel is not this application's concern.** The application specifies the messages it publishes and the answers it accepts ([record-channel.md §6](record-channel.md)). It does not specify what subscribes, how many subscribers there are, or where records are saved.

## 5. A tool call end to end

1. **gateway** validates the edge and transport, and asks **access** to admit the peer, authenticate the caller and admit the principal ([gateway.md §4.1](gateway.md)).
2. **gateway** charges the operation quota through **access**, checks the scope, validates the arguments and starts the 10 s deadline ([gateway.md §4.2](gateway.md)).
3. **knowledge-engine** opens one **record-channel** session and runs its rounds: snapshot, lookups, prefetch levels, candidates, content, and for a write one publication ([knowledge-engine.md §5](knowledge-engine.md), [record-channel.md §5](record-channel.md)).
4. **knowledge-engine** turns Markdown into JSON, and JSON back into canonical Markdown, through **markdown-codec** ([markdown-codec.md §4](markdown-codec.md)).
5. **gateway** caps the result, returns one Markdown text block and writes one timing line through **access** ([gateway.md §3.4](gateway.md)).

## 6. Known limitations and notable behaviours

- **No answers, no knowledge.** The event queue keeps nothing. If nothing on the other end is subscribed when a request is published, the request reaches no one, and the application answers `UNAVAILABLE` only at its deadline (≈ 10 s). `delivered` cannot detect this, because the application's own stream is counted.
- **Uncertain writes.** If no acknowledgement arrives after a publication part was accepted, the outcome is unknown; clients must re-read before retrying.
- **Latency per round.** Every read of records is a channel round trip (publish → event queue → the other end → its publish → event queue → this stream). A call costs several rounds ([record-channel.md §6.9](record-channel.md)). The 10 s deadline and the round bounds per search page ([knowledge-engine.md §5.1](knowledge-engine.md)) keep the total bounded.
- **Fan-out cost.** Every open session stream receives **every** message on the channel: other isolates' requests, publications and answers. Its CPU and received bytes grow with concurrent channel traffic. Each session is bounded (4,096 events, 8 MiB), and Workers Free allows 10 ms CPU per request, so a very busy channel turns into `UNAVAILABLE` rather than unbounded work.
- **Usage search scans.** `where_used` pages through current candidates instead of using an index, so on large repositories it needs several pages (`Next:`).
- **Shared quota.** The event queue's daily request quota is shared with every channel on it; ≈ 8,000 knowledge calls a day in total ([record-channel.md §6.9](record-channel.md)).
- **Channel trust boundary.** Anyone the event queue admits can read all knowledge traffic and can answer the application's requests ([record-channel.md §7](record-channel.md), [record-channel.md §12](record-channel.md) P3).
- **Instance-local protection.** Rate limits, concurrency slots and channel budgets apply per Worker isolate, not per deployment; isolate eviction resets them. Rate limits do not stop volumetric DoS.
- **Cooperative deadlines only.** Synchronous CPU work (e.g. a pathological schema validation) cannot be pre-empted; hard CPU isolation for custom schemas and `schema_denied` telemetry are open work.
- **Head races are re-planned.** A write that loses the head compare-and-set is planned again from the new head ([knowledge-engine.md §5.3](knowledge-engine.md)), so the caller gets the outcome of running after the winning write, or `CONFLICT`.
- **No search snapshot.** Pagination follows current heads; results can shift between pages. `Bytes` may be `unknown` under the per-page round bounds.
- **Literal matching.** No stemming, plurals or semantic search.
- **Revocation is provider-side.** The Worker trusts each fresh Access assertion; revocation latency is whatever Cloudflare Access enforces (verified live by S1–S6 on every RC). Locally, introspection checks every admission but cannot cancel already-admitted work.
- **Bearer replay.** A stolen active token or assertion can be replayed until expiry/revocation; no sender-constrained tokens are supported.
- **Single identity, many clients.** Clients of one identity cannot be told apart (one principal).
- **Design-only HTTP API.** Only MCP Streamable HTTP is implemented.
- **Defensive scope checks.** knowledge-engine checks scopes again and answers `FORBIDDEN`. Through the gateway this is unreachable, because `ToolBoundary` checks scope first; it matters when the engine is called on its own.
