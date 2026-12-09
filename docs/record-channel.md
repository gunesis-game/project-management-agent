# record-channel — Module Specification

| | |
| --- | --- |
| **Module** | record-channel: knowledge records over one pub/sub channel on the messagebus |
| **Part of** | project-management-mcp ([overview](README.md)) |
| **Uses** | The messagebus, only as its [messagebus API reference](https://messagebus.gunesis.net/docs/) describes it; the `StrictJson` and `ContentAddress` libraries of [markdown-codec](markdown-codec.md) |
| **Used by** | [knowledge-engine](knowledge-engine.md) |
| **Source** | `src/channel/` |

This module exchanges knowledge **records** (the JSON form of the internal entities) with whatever else is on the channel. It publishes requests and publications, and it accepts and verifies answers. It knows nothing about Markdown, tools, callers or the domain rules. Of the messagebus it relies only on the published reference; where this document and that reference differ, the reference wins.

---

## Contents

1. [Purpose and boundary](#1-purpose-and-boundary)
2. [Dependencies](#2-dependencies)
3. [API](#3-api)
4. [Messagebus contract relied on](#4-messagebus-contract-relied-on)
5. [Session lifecycle](#5-session-lifecycle)
6. [Channel contract](#6-channel-contract)
7. [Trust boundary](#7-trust-boundary)
8. [Configuration](#8-configuration)
9. [Limits](#9-limits)
10. [Running standalone](#10-running-standalone)
11. [Verification](#11-verification)
12. [Open decisions](#12-open-decisions)
13. [Source files](#13-source-files)
- [Appendix A — Channel schema](#appendix-a--channel-schema)

---

## 1. Purpose and boundary

**Does:** computes and checks the channel identity; opens one session per caller operation; publishes request messages and one atomic publication per write; reassembles, filters and verifies answers; enforces the session bounds and the hourly channel budget.

**Does not:** parse or render Markdown; decide what to ask for or what a write means; know who the caller is. No principal, email, scope, token or telemetry ever crosses the channel. What subscribes on the other end, and where records are kept, is not this module's concern (§6.7).

## 2. Dependencies

| Direction | Module or service | Through | What |
| --- | --- | --- | --- |
| Uses | messagebus | HTTPS, its reference (§4) | `POST /channels`, `GET /subscribe`, `POST /publish`; deploy checks also `GET /limits` |
| Uses | [markdown-codec](markdown-codec.md) | bundled library | `StrictJson` (parsing every event), `ContentAddress` (recomputing content ids) |
| Used by | [knowledge-engine](knowledge-engine.md) | typed interface or HTTP API (§3) | Records by key, candidate listings, publications |

## 3. API

### 3.1 Typed interface

```ts
interface RecordChannel {
  open(signal: AbortSignal): Promise<RecordSession>;   // creates the channel, subscribes, waits for ": connected"
}

interface RecordSession {
  documents(q: { current: string[]; exact: string[] }): Promise<{ documents: DocumentRecord[] }>;
  items(q: { pins: string[]; content: boolean }):
    Promise<{ frames: FrameRecord[]; contexts: ContextRecord[]; rules: RuleRecord[]; content: ContentRecord[] }>;
  content(q: { ids: string[] }): Promise<{ content: ContentRecord[] }>;
  candidates(q: { kinds: Kind[]; scope: string[] | null; after: string | null; limit: number }):
    Promise<{ candidates: string[] }>;
  publish(p: Publication): Promise<{ outcome: "applied" | "head_changed"; head: string }>;
  stats(): { subscribe_ms: number; rounds: number; round_ms: number; parts_out: number; parts_in: number; foreign_events: number };
  close(): Promise<void>;                               // aborts the stream; always called in finally
}
```

- Each method is one **round**: one request message and its one answer (§5). Query and answer bodies are exactly the message bodies of §6.4; records have the shapes of [knowledge-engine.md §4.3](knowledge-engine.md) and Appendix A.
- `Publication` is the body of `knowledge.published` (§6.4.5).
- A session holds at most 16 rounds and runs within the caller's `signal`.
- A key that is absent from an answer is not held. No answer at all is a failure, never an empty result.

Failures are thrown as `ChannelFailure { code, until? }`:

| `code` | Meaning | Diagnostic event |
| --- | --- | --- |
| `unavailable` | The messagebus or the other end could not be reached or did not answer (`request.failed` `unavailable` included) | `channel_unavailable` |
| `timeout` | The signal's deadline passed | `channel_timeout` |
| `invalid` | An answer failed verification (§6.6) | `channel_invalid` |
| `rejected` | The messagebus refused the credential (`401`/`403`) | `channel_rejected` |
| `configuration` | The answered channel id differs from the configured one, or the messagebus refused the schema | `channel_unavailable` |
| `too_large` | A message would exceed 32 parts, or `request.failed` `too_large` | `resource_limited` |
| `budget_exhausted` | The hourly channel budget is spent; `until` is the ISO time it clears | `resource_limited` |
| `outbound_exhausted` | The host's outbound allowance is spent | `resource_limited` |
| `uncertain` | Publication only: a part was accepted, then the round failed; the write may have been applied | `channel_unavailable` |

### 3.2 HTTP API

When record-channel runs as its own Worker, the same operations are served under `/v1/`, following the module API conventions of [README.md §3.4](README.md). **Each HTTP request is one session with one round:** the module creates the channel, subscribes, publishes the request, awaits the answer and closes.

| Route | Request body | `200` body |
| --- | --- | --- |
| `POST /v1/documents` | `{"current": [...], "exact": [...]}` | `{"documents": [...]}` |
| `POST /v1/items` | `{"pins": [...], "content": true}` | `{"frames": [...], "contexts": [...], "rules": [...], "content": [...]}` |
| `POST /v1/content` | `{"ids": [...]}` | `{"content": [...]}` |
| `POST /v1/candidates` | `{"kinds": [...], "scope": null, "after": null, "limit": 129}` | `{"candidates": [...]}` |
| `POST /v1/publications` | the `knowledge.published` body | `{"outcome": "applied" \| "head_changed", "head": "..."}` |

| Status | `error.code` |
| --- | --- |
| `400` | `invalid_request`: body is not strict JSON or breaks the body schema of Appendix A |
| `413` | `too_large` |
| `415` | `unsupported_media_type` |
| `429` + `Retry-After` | `budget_exhausted` (with `until`), `outbound_exhausted` |
| `503` | `unavailable`, `timeout`, `invalid`, `rejected`, `configuration`, `uncertain` |

A split record-channel pays for a channel creation and a subscribe on **every round**, which roughly doubles the messagebus requests of a knowledge call (§6.9). The composed deployment keeps one session for a whole caller operation.

## 4. Messagebus contract relied on

These are the properties of the event queue that the application depends on, each as the [messagebus API reference](https://messagebus.gunesis.net/docs/) states it. Nothing else about the event queue is assumed. The only thing the application needs that the reference does not offer is a non-interactive identity (§12 P1).

| Event queue property | Consequence for the application |
| --- | --- |
| A channel is a name bound to one JSON Schema (draft 2020-12). `channel_id` = `<name>-<first 32 hex chars of SHA-256 over the schema's canonical JSON>` (keys sorted at every level, no whitespace, arrays in order). Clients create channels at runtime with `POST /channels {name, schema}` → `201 {channel_id}`; nothing is stored, and creating the same channel again is harmless. | The application computes its channel id locally from the configured name and the bundled channel schema (§6.1), and creates the channel at the start of every session, checking that the answered id equals its own (§5). |
| Every publish is validated against the channel's schema. | Every message on the channel, from this application or from the other end, has the envelope shape of Appendix A. |
| A publish body is **only** `channel_id` and `data`; the schema is never sent with a publish, and any other property is refused with `400`. A publish may be answered `428` (the service no longer holds the channel's schema); the documented answer is to create the channel again with `POST /channels` (same name and schema) and publish again. A `428` publish reaches no one. | The application never sends `schema` with a publish. On `428` it does exactly what the reference says: `POST /channels`, then the same publish once more (§6.2). |
| **Broadcast:** every subscriber connected at publish time receives every message. That includes subscriptions held by the publisher itself. | The channel **does not deliver the application's own messages to it**: its subscription discards them (§6.3). The `delivered` count includes the application's own streams, so it is never evidence that anything else is listening. |
| **No storage, no replay:** a message published while nobody is subscribed reaches no one. | The application opens its subscription and waits for `: connected` **before** it publishes, so no answer can be missed (§5). |
| Order: each subscriber receives a channel's messages in the order the event queue received them. | Parts of one message arrive in order in practice. They are still reassembled by part number. |
| Request bodies are JSON objects sent as `Content-Type: application/json` (otherwise `415`), of at most `max_body_bytes` (120,000, from `GET /limits`; otherwise `413`). A body that breaks its operation's schema, or a missing or invalid parameter, is answered `400`. Every error answer is a JSON object with an `error` string. | Every request is sent as `application/json`. Envelopes are split into parts of ≤ 65,536 bytes (§6.5), so a publish body stays well under the limit. |
| `GET /subscribe?channel_id=…` is an SSE stream from the moment it is connected: it starts with `retry: 1000`, then `: connected` once it has joined (every publish after that reaches it), then events whose SSE `id` is the event id and whose `data` is `{"id","channel_id","time","data"}`; `: ping` every `heartbeat_interval_ms` while idle. Events published while a stream is not connected are missed. | The application reads the stream with a bounded SSE line reader and ignores `retry:`. It never reconnects within a session: a stream that ends ends the session (§5). |
| The host sits behind Cloudflare Access. Every API request carries the caller's Access token: the `CF_Authorization` cookie (browsers) or the `cf-access-token` header (scripts, token from `cloudflared access login`). The token must name an email address; service tokens are refused with `403`, and a missing or invalid token is `401` or is turned away by Access before it reaches the service. | The application sends its token in `cf-access-token`. A Worker has no email identity of its own, which is the one integration prerequisite (§12 P1). |
| Cost: a publish is 1 hub request (2 when the service has to look up the schema), opening a stream 1 (or 2), creating a channel 2; idle streams cost nothing. `GET /limits` reports the daily quota `hub_requests_per_day`. | Quota arithmetic in §6.9. |

## 5. Session lifecycle

A **session** is one subscription held for one tool call. It carries any number of **rounds**; a round is one request message and the one answer to it.

```mermaid
sequenceDiagram
    participant K as knowledge-engine
    participant S as ChannelSession
    participant B as ChannelBudget (hourly)
    participant E as EventQueueClient
    participant Q as Event queue API
    participant O as Other end (not our concern)
    K->>S: open(signal)
    S->>E: POST /channels {name, schema}
    E->>Q: fetch (1 subrequest)
    Q-->>E: 201 {channel_id} (must equal ours)
    S->>E: GET /subscribe?channel_id=…
    E->>Q: fetch (1 subrequest)
    Q-->>E: "retry: 1000", ": connected"
    loop each round (snapshot, lookups, prefetch levels, candidates, content, publication)
        K->>S: request(type, body)
        S->>B: admit(round, parts, bytes)
        loop each part, in order
            S->>E: POST /publish {channel_id, data: part}
            E->>Q: fetch (1 subrequest)
            Q-->>E: 200 {id, delivered}
            Note over S,Q: on 428: POST /channels, then this publish once more (§6.2)
        end
        Q-->>O: request parts
        Q-->>E: own request parts (discarded: own source)
        O->>Q: POST /publish answer parts (correlation_id)
        Q-->>E: answer parts
        E->>S: reassemble, verify (§6.6)
        S-->>K: records
    end
    K->>S: close()
    S->>E: abort stream
```

1. **Create the channel.** Clients create channels at runtime, so the session starts with `POST <channel URL>/channels {"name": <channel name>, "schema": <bundled schema>}`. The answered `channel_id` must equal the configured one; otherwise the session fails as a configuration fault. Creating the channel again is harmless and stores nothing.
2. **Subscribe before publishing.** `GET <channel URL>/subscribe?channel_id=<id>` with the channel credential. The session waits for the `: connected` comment for at most **3 s**. Only after it arrives is every later publish sure to reach this stream. The event queue keeps nothing, so an answer published before the stream joined would be lost. Non-200, timeout or a closed stream → `UNAVAILABLE` "Knowledge channel unavailable."
3. **Rounds.** `ChannelBudget` admits each round, its publishes and its sent bytes, all or none. Exhausted → `RESOURCE_LIMIT` naming the UTC hour it clears. Each request part is published in order, awaiting `200` before the next. A part is **never republished** after any outcome other than `428`: a failed publish may still have been delivered. A `428` publish reaches no one, so the reference's answer to it (create the channel again, publish again) is not a republish. Status handling is in §6.2.
4. **Receive.** SSE events are read with `SseLineReader` (bounded lines and events). Each event goes through the filters of §6.3 in order. The application's own messages and anything not answering the current round are discarded and counted as foreign events.
5. **First complete answer wins.** Parts of one answer `message_id` are collected until all `parts` are present (§6.5). The first answer that is complete and verified (§6.6) ends the round. Later answers to the same request are discarded.
6. **Per-session cache.** Records received are cached for the session (≤ 4,096 entries) so that no record is asked for twice.
7. **Consistency.** Item, document and content records are immutable once published: an exact pin or content id always names the same record. Only heads change. A read resolves heads in its first round and then follows exact pins only, so it sees one consistent state. A write is checked at publication by the head compare-and-set ([knowledge-engine.md §5.3](knowledge-engine.md)).
8. **Close.** The subscription fetch is aborted in `finally`. The session settles before its concurrency slot is released.
9. **Deadline.** The session runs inside the tool call's 10 s deadline. No complete answer in time → `UNAVAILABLE`.
10. **Uncertain outcome.** Once any part of a `knowledge.published` message has been accepted (`200`), the write may have been applied. From then on, a timeout, cancellation, transport loss or invalid acknowledgement returns `UNAVAILABLE` "Write outcome uncertain; verify current knowledge before retrying."

## 6. Channel contract

This section is everything that crosses the channel: the messages this module publishes, and the answers it accepts. Who answers, and where the records are kept, is left open.

### 6.1 Channel identity and schema

- **One channel per stage** ([operations.md §1](operations.md)): `project-management-mcp` or `project-management-mcp-rc`. Both meet the reference's `ChannelName` rule: 1–25 characters of `a-z`, `0-9` and `-`, not starting or ending with `-`.
- **Schema:** `schemas/channel-v1.schema.json` (Appendix A), an application input bundled byte-exact (`BundledChannelSchema`). Compact serialization ≤ 16,384 bytes (checked by test).
- **Channel id** = `<name>-<hash>`, where `hash` is the first 32 lowercase hex characters of SHA-256 over the schema's canonical JSON (object keys sorted at every level, no whitespace, arrays in their order). This is the rule the reference publishes. `ChannelIdentity` computes it at application creation and requires it to equal `PROJECT_MANAGEMENT_MCP_CHANNEL_ID`. Every session's `POST /channels` (§5) and the deploy workflow ([operations.md §6.2](operations.md)) confirm the same value.
- **Schema changes.** A different schema is a different channel, and whatever holds the records must follow it to the new id. Channel schema changes therefore need explicit operator approval.

### 6.2 Event queue calls the application makes

| Call | When | Request | Handling |
| --- | --- | --- | --- |
| `POST /channels` | Once per session, first; again after a `428` | `cf-access-token`; `Content-Type: application/json`; `{"name": <channel name>, "schema": <bundled schema>}` | `201 {channel_id}` equal to the configured id → continue. A different id, `400` or `422` (schema not loadable) → configuration fault. `401`/`403` → `channel_rejected`. `413`/`415` → encoding fault. `500`/network → channel unavailable. Every failure → `UNAVAILABLE` "Knowledge channel unavailable." |
| `GET /subscribe?channel_id=<id>` | Once per session, after `POST /channels` | `cf-access-token`; `Accept: text/event-stream` | `200` + SSE → skip `retry:`, wait for `: connected` (≤ 3 s). Anything else, or the stream ending before `: connected` → `UNAVAILABLE` "Knowledge channel unavailable." (`channel_unavailable`; 401/403 → `channel_rejected`) |
| `POST /publish` | Once per message part, after `: connected` | `cf-access-token`; `Content-Type: application/json`; `{"channel_id": <id>, "data": <envelope part>}` and nothing else | `200 {id, delivered}` → next part (`delivered` is ignored). `428` → the reference's answer: `POST /channels`, then the same publish once more; a second `428` → channel unavailable. `401`/`403` → `channel_rejected`. `400`/`413`/`415`/`422` → encoding fault. `500`/network → channel unavailable. Every failure → `UNAVAILABLE`, with the uncertain-write message once a publication part was accepted (§5 step 10). Never retried otherwise. |

Every fetch uses the `ExecutionDeadline` signal and counts against `WorkerOutboundBudget`. Access may turn a request away before it reaches the service; with `redirect: "error"` that is a fetch failure → channel unavailable. Any answer the reference does not document is treated as channel unavailable. `GET /limits` is never called at runtime.

### 6.3 Envelope

The event queue's `data` is one **envelope part**. The event queue wraps it as `{"id", "channel_id", "time", "data"}` on delivery.

| Field | Type | Rule |
| --- | --- | --- |
| `protocol` | string | `"project-management-mcp/1"` |
| `source` | string | Publisher identity, `^[a-z0-9]+(-[a-z0-9]+)*$`, ≤ 64. The application always publishes `"project-management-mcp"`. Anything answering on the other end uses another value. |
| `message_id` | UUID | Random per logical message; the same in every part of that message |
| `correlation_id` | UUID | Present on answers only: the `message_id` of the request answered |
| `type` | string | One of the message types of §6.4 |
| `part`, `parts` | integer | 1 ≤ `part` ≤ `parts` ≤ 32 |
| `body` | object | Part 1: the type's full body (arrays may be partial). Parts 2…n: only array continuations (§6.5). |

**Receive filters**, applied to every SSE event in this order. A discarded event is counted as foreign and costs only its bounded parse:

1. Event `data` parses with `StrictJson` and is ≤ 131,072 bytes. The event's `channel_id` equals the configured id.
2. `data.protocol` is `"project-management-mcp/1"`.
3. **The application's own messages are discarded:** `data.source` must not be `"project-management-mcp"`. The event queue delivers every publish to every subscriber, including the publisher's own subscription. This filter is how the channel does not deliver the application's own requests and publications back to it, nor another isolate's.
4. `data.correlation_id` equals the `message_id` of the session's current request.
5. `data.type` is the answer type for that request, or `request.failed`.
6. `(message_id, part)` is not a duplicate.

### 6.4 Message types

| Request (published by the application) | Answer (accepted by the application) | Used for |
| --- | --- | --- |
| `documents.requested` | `documents.answered` | Snapshots: current heads by collection name, exact collection revisions |
| `items.requested` | `items.answered` | Section, context and rule records by exact pin, with or without content |
| `content.requested` | `content.answered` | Content by id (deduplication and byte comparison before publication) |
| `candidates.requested` | `candidates.answered` | Ordered listing of current heads and current members (search, usage, collection listing) |
| `knowledge.published` | `publication.answered` | One write's new records and head move, applied atomically |
| any of the above | `request.failed` | The other end could not answer |

Entity records (`documents`, `frames`, `contexts`, `rules`, `content`) have the shapes of [knowledge-engine.md §4.3](knowledge-engine.md) wherever they appear. **A key that is not in an answer is not held.** Absence is how "not found" is expressed. **No answer at all is not absence:** it is `UNAVAILABLE`.

#### 6.4.1 Documents

```json
{ "protocol": "project-management-mcp/1", "source": "project-management-mcp", "message_id": "0b9d…",
  "type": "documents.requested", "part": 1, "parts": 1,
  "body": { "current": ["authentication"], "exact": ["authentication@r8"] } }
```

```json
{ "protocol": "project-management-mcp/1", "source": "records", "message_id": "6c51…", "correlation_id": "0b9d…",
  "type": "documents.answered", "part": 1, "parts": 1,
  "body": { "documents": [
    { "collection": "authentication", "revision": "r9", "current": true,
      "frames": ["authentication#section/google-login@r3", "authentication#section/github-login@r5"],
      "contexts": ["authentication#context/oauth2@r2"], "rules": ["authentication#rule/require-pkce@r1"] },
    { "collection": "authentication", "revision": "r8", "current": false, "frames": ["…"], "contexts": ["…"], "rules": [] } ] } }
```

`current` holds ≤ 64 collection names and asks for their heads. `exact` holds ≤ 64 collection pins. A document is `current: true` only if it is that collection's head.

#### 6.4.2 Items

```json
{ "type": "items.requested",
  "body": { "pins": ["authentication#context/oauth2@r2", "authentication#rule/require-pkce@r1"], "content": true } }
```

```json
{ "type": "items.answered",
  "body": { "frames": [],
            "contexts": [ { "ref": "authentication#context/oauth2@r2", "content_id": "c03f…",
                            "rules": ["authentication#rule/require-pkce@r1"] } ],
            "rules":    [ { "ref": "authentication#rule/require-pkce@r1", "content_id": "71d0…", "schema_content_id": "a9e4…" } ],
            "content":  [ { "id": "c03f…", "text": "OAuth2 enables delegated authorization." },
                          { "id": "71d0…", "text": "{\"condition\":\"Public OAuth2 clients\",\"directive\":\"Use PKCE.\",\"severity\":\"required\"}" },
                          { "id": "a9e4…", "text": "{…default-v1 schema…}" } ] } }
```

There are ≤ 256 pins per request. With `content: true`, the answer includes the content of every returned record (rule schemas included); with `false`, none.

#### 6.4.3 Content

`content.requested` `{"ids": [content id…]}` (≤ 256) → `content.answered` `{"content": [...]}`.

#### 6.4.4 Candidates

```json
{ "type": "candidates.requested",
  "body": { "kinds": ["collection", "section"], "scope": null, "after": "authentication#section/github-login@r5", "limit": 129 } }
```

```json
{ "type": "candidates.answered",
  "body": { "candidates": ["authentication#section/google-login@r3", "water-lab@r7", "water-lab#section/intake@r2"] } }
```

Candidates are the identities in **current heads only**: a head as a collection pin, and each member of a head as an item pin. They are ordered by `(collection, kind, name)` in binary code-point order, with a collection's own entry before its members. They resume strictly after `after` (compared by identity, ignoring its revision), and are limited to `kinds` and `scope` (≤ 50 names). An answer with fewer than `limit` candidates means the listing is finished.

#### 6.4.5 Publication

```json
{ "type": "knowledge.published",
  "body": {
    "head": { "collection": "authentication", "previous": "r9", "revision": "7f3e…" },
    "documents": [ { "collection": "authentication", "revision": "7f3e…", "current": true,
                     "frames": ["authentication#section/google-login@a41c…", "authentication#section/github-login@r5"],
                     "contexts": ["authentication#context/oauth2@d2b8…"], "rules": ["authentication#rule/require-pkce@r1"] } ],
    "frames":   [ { "ref": "authentication#section/google-login@a41c…", "content_id": "9b2c…",
                    "contexts": ["authentication#context/oauth2@d2b8…"], "rules": [] } ],
    "contexts": [ { "ref": "authentication#context/oauth2@d2b8…", "content_id": "e7a0…", "rules": ["authentication#rule/require-pkce@r1"] } ],
    "rules": [],
    "content":  [ { "id": "9b2c…", "text": "Use the authorization code flow." },
                  { "id": "e7a0…", "text": "OAuth2 enables delegated, scoped authorization." } ] } }
```

```json
{ "type": "publication.answered", "body": { "outcome": "applied", "head": "authentication@7f3e…" } }
```

- `head.previous` is `null` for `create`: the collection must not exist yet.
- The publication contains exactly one document (the new revision, `current: true`) and only new records and new content.
- `outcome` is `applied` (all records kept, head moved to `revision`) or `head_changed` (head was not `previous`; nothing kept). `head` names the head after the attempt.
- An `unchanged` write publishes nothing.

#### 6.4.6 Failure

`request.failed` `{"reason": "unavailable" | "too_large"}` → `UNAVAILABLE` "Knowledge channel unavailable." or `RESOURCE_LIMIT` "Knowledge answer exceeds channel limits." For a publication, `unavailable` means nothing was applied.

### 6.5 Parts and reassembly

- A serialized envelope part is ≤ **65,536 bytes**. With `channel_id`, a publish body stays well under the event queue's 120,000-byte body limit. The channel's schema (≤ 16,384 bytes) is sent only with `POST /channels`.
- A logical message has ≤ **32 parts**, so it is ≤ **2 MiB**.
- Part 1 carries every non-array field of the body plus the first slice of each array. Parts 2…n carry only array slices: `documents`, `frames`, `contexts`, `rules`, `content`, `candidates`, `pins`, `ids`.
- A record is never split. Every record fits in one part: payloads are ≤ 4,096 bytes before JSON escaping, and inline schemas ≤ 16 KiB.
- The receiver concatenates array slices in part order once all parts of a `message_id` are present. It does not rely on arrival order and drops duplicates.
- The application publishes its parts sequentially and discards an incomplete answer at the deadline. A partial `knowledge.published` must never be applied, so its parts are one atomic unit.
- A write whose publication would exceed 32 parts is rejected with `RESOURCE_LIMIT` before anything is published. Write input is ≤ 256 KiB of Markdown, so this does not happen in practice.

### 6.6 Answer verification (`RecordVerifier`)

Before the domain logic sees an answer:

1. Each part matches the bundled channel schema (the event queue validates every publish's `data` too).
2. All parts are present, and the answer type matches the request.
3. Every `content.id` equals SHA-256 of its `text`.
4. Every returned record answers a key that was asked for: a requested pin, id or collection, or a candidate within the requested `kinds`/`scope` that comes after `after` in order. Nothing else is accepted. At most one current document per collection.
5. **Immutability within the session:** a key already received in the session must come back as the identical record.
6. With `content: true`, every returned record's content is present. Sections have ≥ 1 context. Counts stay within the limits of §9.

A failed check → `UNAVAILABLE` "Knowledge channel returned an invalid answer." (`channel_invalid`), with the uncertain-write message for a publication. Verification cannot tell whether a record is **true** (§7).

### 6.7 What the application expects of answers

These expectations describe answers, not any particular subscriber. Whatever subscribes, and where it keeps records, is open.

1. A request whose `source` is `"project-management-mcp"` gets **one answer**: the matching `.answered` type or `request.failed`, with `correlation_id` = the request `message_id` and a `source` other than `"project-management-mcp"`.
2. **Answers are prompt.** A tool call may take up to 10 rounds in 10 s, so an answer should be published within a few hundred milliseconds.
3. **Answers reflect published records.** A record or content is returned exactly as it was published, for as long as anything asks for it. The model retains every revision forever ([knowledge-engine.md §4.2](knowledge-engine.md)). A key that was never published is absent.
4. **Publications are atomic and conditional.** All records of a `knowledge.published` message are kept, and the head is moved to `revision`, only if the head equals `previous` at that moment (`null` = the collection does not exist). Otherwise nothing is kept. Either way, it is acknowledged once.
5. **Idempotence:** a repeated `message_id` is never applied twice and is answered with the same outcome. The application never republishes, but this protects against duplicate deliveries.
6. **Size:** parts ≤ 65,536 bytes, ≤ 32 parts (§6.5). An answer that cannot fit is `request.failed` `too_large`.
7. If more than one party answers, the first complete valid answer is used and the others are discarded. Two parties that both apply publications would each have to apply the same compare-and-set, or they would disagree about heads.

### 6.8 Budgets and bounds

| Layer | Scope | Limits | On exhaustion |
| --- | --- | --- | --- |
| Session bounds | Per tool call | `: connected` within 3 s; ≤ 16 rounds; ≤ 32 parts per message; ≤ 2 MiB logical answer; ≤ 4,096 events read; ≤ 131,072 bytes per event; ≤ 8 MiB received bytes; ≤ 4,096 cached records; within the 10 s deadline | `UNAVAILABLE` (`RESOURCE_LIMIT` for a publication too large to send) |
| `WorkerOutboundBudget` | Per Worker request (AsyncLocalStorage) | 47 subrequests: 1 channel creation + 1 subscribe + 1 per published part (+ 2 per `428`) + key fetches | `RESOURCE_LIMIT` "Worker outbound operation allowance exhausted." |
| `ChannelBudget` | Per instance per **UTC clock hour** | From `PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_*` (deployed: 2,048 rounds, 4,096 published parts, 32 MiB sent, 128 MiB received) | `RESOURCE_LIMIT` "Aggregate channel budget exhausted until <ISO time>. Do not retry before then." |
| Concurrent sessions | Per instance | Bounded by the authenticated and per-principal concurrency slots (128 / 4) | 429 |

Sessions run concurrently; there is no transaction queue. Rounds and bytes of a failed session stay charged. Usage saturates rather than overflowing.

### 6.9 Event queue quota arithmetic

The event queue publishes its daily quota at `GET /limits` (`hub_requests_per_day`), and that quota is shared by **every** channel on it. By its reference, creating a channel costs 2 hub requests, opening a stream 1, and a publish 1 (each 1 more when the service has to look up the schema). The figures below count the application's side, plus one answer per round from the other end, at the lower cost:

| Call | Rounds (typical) | Event queue requests |
| --- | --- | --- |
| `get_knowledge` of one section | snapshot + 2–3 closure levels = 3–4 | 3 + 2 × rounds ≈ 9–11 |
| `search_knowledge` page | candidates + payloads (+ sizing) = 2–6 | ≈ 7–15 |
| `write_knowledge` edit | snapshot + 1–3 lookups + content + publication = 4–6 | ≈ 11–15 |

That is about 3 + 2 per round: the channel creation and the subscribe, then one publish by the application and at least one answer per round. With a published quota of 100,000 hub requests a day, roughly 12 per knowledge call allow about **8,000 knowledge calls a day** across everything on the event queue. Once the quota is spent, calls to the event queue fail and the application answers `UNAVAILABLE`. The hourly `ChannelBudget` keeps one isolate from consuming the shared quota.

## 7. Trust boundary

- **Endpoint.** The channel URL must be a canonical HTTPS origin with no credentials, path, query or fragment. The Node host may also use `http://127.0.0.1:<port>` for a local event queue. Every channel fetch goes only to that origin, with `redirect: "error"` and `cache: "no-store"`.
- **Credential.** The application authenticates to the event queue the way its reference documents for scripts: an Access token, naming an email address, in the `cf-access-token` header (`PROJECT_MANAGEMENT_MCP_CHANNEL_ACCESS_TOKEN`, subject to §12 P1). It never forwards a caller's assertion or token to the event queue.
- **Nothing about callers crosses the channel.** Messages carry knowledge records and record keys only: no principal, email, scope, token, peer or telemetry.
- **Who can read.** Channel ids are not secret; they are derived from a public name and schema. Every identity the event queue admits can subscribe to the channel, and so can see every request, every answer and every publication, which means all knowledge. The confidentiality boundary of the knowledge is therefore the event queue's allow list.
- **Who can answer.** Every identity the event queue admits can publish on the channel. An answer needs the request's `correlation_id`, which every subscriber sees. The authenticity of records received therefore also rests on the event queue's allow list (§12 P3).
- **What the application guarantees regardless of who answers.** Every event is parsed with `StrictJson`. Records must match the channel schema and pass the checks of §6.6: content ids are recomputed, keys must match what was asked, a key must never change its record within a session, and sizes are bounded. The domain logic then validates every record it uses. Knowledge text is rendered as untrusted external content (escaped, never executed or obeyed). A hostile answer can misstate knowledge. It cannot raise privileges, bypass limits, break the public Markdown format, or make the application publish anything other than what a caller's write planned.
- **Own messages.** The application discards every message whose `source` is `project-management-mcp`. It therefore never consumes its own requests or publications, nor another isolate's.

## 8. Configuration

Owned variables (rules in [operations.md §5.1](operations.md)): `PROJECT_MANAGEMENT_MCP_CHANNEL_URL`, `PROJECT_MANAGEMENT_MCP_CHANNEL_NAME`, `PROJECT_MANAGEMENT_MCP_CHANNEL_ID`, `PROJECT_MANAGEMENT_MCP_CHANNEL_ACCESS_TOKEN`, `PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_ROUNDS`, `PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_PUBLISHES`, `PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_SENT_BYTES`, `PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_RECEIVED_BYTES`.

At creation the module checks configuration and computes the channel id from the bundled schema (§6.1), with no I/O. A mismatch fails creation.

## 9. Limits

| Area | Limit | Value |
| --- | --- | --- |
| Channel | Envelope part / parts per message / logical message | 65,536 B / 32 / 2 MiB |
| Channel | Bundled channel schema | ≤ 16,384 B |
| Channel | Event queue body (theirs, `max_body_bytes`) | 120,000 B |
| Channel | Keys per request: documents / pins / content ids / candidates | 64 + 64 / 256 / 256 / 129 |
| Channel | `: connected` wait; rounds per session | 3 s; 16 |
| Channel | Events read / bytes per event / bytes received per session | 4,096 / 131,072 B / 8 MiB |
| Channel | Records cached per session | 4,096 |
| Channel | Subrequests per Worker request | 47 |
| Channel | Hourly per instance (deployed) | 2,048 rounds / 4,096 published parts / 32 MiB sent / 128 MiB received |

## 10. Running standalone

- **Composed:** constructed in-process by the host with `RecordChannel.create({config, fetch, clock})`. `fetch` is the host's outbound fetch, already wrapped in its outbound allowance.
- **Split:** `workers/record-channel.ts` serves §3.2. It is bound only to the knowledge-engine Worker of the same stage, with its own outbound allowance of 47 subrequests per request.
- **Alone, for tests:** against `FakeEventQueue` (§11), with no other module.

## 11. Verification

- **`FakeEventQueue`** is an in-process publish/subscribe that behaves as the messagebus reference documents: `POST /channels` answering the channel id, publish bodies of only `channel_id` and `data` (`400` otherwise), `415` without `application/json`, broadcast to every connected subscriber including the publisher's own, no storage or replay, `retry: 1000` then `: connected`, schema validation (`422`), the body limit (`413`), the `delivered` count, and an on-demand `428` for a channel whose schema it has been told to forget.
- **`TestRecordStore`** is an in-memory subscriber that answers `documents`, `items`, `content` and `candidates` requests and applies publications with the head compare-and-set (§6.7). It is test-only and never ships.
- Unit tests: envelope parts and reassembly; receive filters, including discarding the module's own messages; record verification; session ordering (`POST /channels`, then no publish before `: connected`), no republish, the `428` answer (create again, publish once more; a second `428` fails), timeouts; the bundled channel schema byte-equal to `schemas/` and ≤ 16 KiB; channel id computation against the reference's hash rule; the HTTP API of §3.2.

Channel acceptance:

- The application never consumes its own messages.
- Each session creates the channel first and checks the answered id; it publishes only after `: connected`.
- Late, partial, duplicate and second answers are ignored.
- A forged content id, an unrequested record or a changed record → `UNAVAILABLE`.
- No answer → `UNAVAILABLE` within 10 s, with the uncertain-write message after a publication.
- No publish body carries anything but `channel_id` and `data`. A `428` is answered by `POST /channels` and exactly one more publish.
- No principal, email or scope appears in any published message.

## 12. Open decisions

| # | Decision | Why it is open | Recommendation |
| --- | --- | --- | --- |
| **P1** | **The application's identity on the event queue (blocking).** | The event queue's reference documents two credentials, the `CF_Authorization` browser cookie and a `cf-access-token` from `cloudflared access login`, and requires the token to name an email address; service tokens get `403`. Both are obtained by an interactive sign-in by a person on the allow list. A Worker cannot sign in itself, and the application must not forward its callers' assertions. | The event queue's reference needs to document a non-interactive identity for services, with one credential per stage. Until it does, a deployed Worker cannot reach the channel. |
| **P2** | Reaching the event queue from the Worker | The application's Worker calls `https://messagebus.gunesis.net` on the same Cloudflare account and zone. It must be verified on rc that this call reaches the API through Access with the application's credential honoured. | Verify in the first release candidate before promotion. |
| **P3** | Authenticity and confidentiality on the channel | Every identity the event queue admits can read all traffic and answer requests (§7). Content is hash-checked, but document, item and head records are not. | Accept for now, with trust = the event queue's allow list. If needed later, add a `mac` envelope field (HMAC over the canonical envelope with a key shared with whatever holds the records). That is a new channel schema and needs approval. |
| **P4** | Nothing answers yet | By design, what subscribes on the other end and where records are saved is not this application's concern. Until something answers (§6.7), knowledge tools return `UNAVAILABLE`. `TestRecordStore` shows the smallest thing that answers correctly. | No decision needed for this application; noted so that "unavailable" is not mistaken for a defect. |
| **P5** | Hourly budget values | The deployed `PROJECT_MANAGEMENT_MCP_CHANNEL_MAX_*` values are first estimates. They must leave room for every other channel in the event queue's shared daily quota (§6.9). | Revisit after the first RC timings. |

## 13. Source files

| File | Role |
| --- | --- |
| `src/channel/RecordChannel.ts` | The typed interface (§3.1); `create` checks configuration and channel identity |
| `src/channel/ChannelIdentity.ts`, `BundledChannelSchema.ts` | Channel id from name + bundled schema; byte-exact schema |
| `src/channel/EnvelopeCodec.ts`, `PartAssembler.ts` | Envelope encoding, parts, reassembly, receive filters |
| `src/channel/ChannelSession.ts` | One channel creation and one subscription per session; rounds; per-session record cache (§5) |
| `src/channel/EventQueueClient.ts`, `SseLineReader.ts` | `POST /channels`, `GET /subscribe` and `POST /publish` exactly as the messagebus reference documents them, with the channel credential; the `428` answer; bounded SSE parsing |
| `src/channel/RecordVerifier.ts` | Answer checks (§6.6) |
| `src/channel/ChannelBudget.ts`, `ChannelBudgetConfig.ts` | Hourly per-instance channel allowances |
| `src/channel/RecordChannelHttp.ts` | The HTTP API (§3.2) |
| `workers/record-channel.ts` | Standalone Worker entry |
| `schemas/channel-v1.schema.json` | The channel schema (Appendix A) |
| `tests/support/FakeEventQueue.ts`, `tests/support/TestRecordStore.ts` | Test-only messagebus and record store; never imported by `src/` |

## Appendix A — Channel schema

`schemas/channel-v1.schema.json` (application input; bundled byte-exact; compact form ≤ 16,384 bytes). It is the JSON Schema of the channel. The event queue validates every publish against it, and the application validates every answer part against it again (§6.6). It defines the internal entities as record shapes (`document`, `frame`, `context`, `rule`, `content`). The channel id is derived from this file (§6.1), so any edit makes a new channel.

Part 1 of a message must match the body definition for its `type`. Parts 2…n must match `continuation` (array slices only, §6.5). Requests and publications must have `source` `"project-management-mcp"` and no `correlation_id`. Answers must have a `correlation_id` and any other `source`.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "project-management-mcp channel message v1",
  "type": "object",
  "required": ["protocol", "source", "message_id", "type", "part", "parts", "body"],
  "additionalProperties": false,
  "properties": {
    "protocol": { "const": "project-management-mcp/1" },
    "source": { "type": "string", "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$", "maxLength": 64 },
    "message_id": { "$ref": "#/$defs/uuid" },
    "correlation_id": { "$ref": "#/$defs/uuid" },
    "type": { "enum": ["documents.requested", "items.requested", "content.requested", "candidates.requested", "knowledge.published",
                       "documents.answered", "items.answered", "content.answered", "candidates.answered", "publication.answered",
                       "request.failed"] },
    "part": { "type": "integer", "minimum": 1, "maximum": 32 },
    "parts": { "type": "integer", "minimum": 1, "maximum": 32 },
    "body": { "type": "object" }
  },
  "allOf": [
    { "if": { "properties": { "type": { "enum": ["documents.requested", "items.requested", "content.requested", "candidates.requested", "knowledge.published"] } } },
      "then": { "properties": { "source": { "const": "project-management-mcp" } }, "not": { "required": ["correlation_id"] } },
      "else": { "required": ["correlation_id"], "properties": { "source": { "not": { "const": "project-management-mcp" } } } } },
    { "if": { "properties": { "part": { "const": 1 } } },
      "then": { "allOf": [
        { "if": { "properties": { "type": { "const": "documents.requested" } } },  "then": { "properties": { "body": { "$ref": "#/$defs/documentsRequested" } } } },
        { "if": { "properties": { "type": { "const": "documents.answered" } } },   "then": { "properties": { "body": { "$ref": "#/$defs/documentsAnswered" } } } },
        { "if": { "properties": { "type": { "const": "items.requested" } } },      "then": { "properties": { "body": { "$ref": "#/$defs/itemsRequested" } } } },
        { "if": { "properties": { "type": { "const": "items.answered" } } },       "then": { "properties": { "body": { "$ref": "#/$defs/itemsAnswered" } } } },
        { "if": { "properties": { "type": { "const": "content.requested" } } },    "then": { "properties": { "body": { "$ref": "#/$defs/contentRequested" } } } },
        { "if": { "properties": { "type": { "const": "content.answered" } } },     "then": { "properties": { "body": { "$ref": "#/$defs/contentAnswered" } } } },
        { "if": { "properties": { "type": { "const": "candidates.requested" } } }, "then": { "properties": { "body": { "$ref": "#/$defs/candidatesRequested" } } } },
        { "if": { "properties": { "type": { "const": "candidates.answered" } } },  "then": { "properties": { "body": { "$ref": "#/$defs/candidatesAnswered" } } } },
        { "if": { "properties": { "type": { "const": "knowledge.published" } } },  "then": { "properties": { "body": { "$ref": "#/$defs/knowledgePublished" } } } },
        { "if": { "properties": { "type": { "const": "publication.answered" } } }, "then": { "properties": { "body": { "$ref": "#/$defs/publicationAnswered" } } } },
        { "if": { "properties": { "type": { "const": "request.failed" } } },       "then": { "properties": { "body": { "$ref": "#/$defs/requestFailed" } } } }
      ] },
      "else": { "properties": { "body": { "$ref": "#/$defs/continuation" } } } }
  ],
  "$defs": {
    "uuid": { "type": "string", "pattern": "^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$" },
    "name": { "type": "string", "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$", "maxLength": 1024 },
    "revision": { "type": "string", "pattern": "^[A-Za-z0-9_-]+$", "maxLength": 1024 },
    "contentId": { "type": "string", "pattern": "^[0-9a-f]{64}$" },
    "pin": { "type": "string", "maxLength": 1024,
             "pattern": "^[a-z0-9]+(-[a-z0-9]+)*#(section|context|rule)/[a-z0-9]+(-[a-z0-9]+)*@[A-Za-z0-9_-]+$" },
    "collectionPin": { "type": "string", "maxLength": 1024, "pattern": "^[a-z0-9]+(-[a-z0-9]+)*@[A-Za-z0-9_-]+$" },
    "anyPin": { "anyOf": [ { "$ref": "#/$defs/pin" }, { "$ref": "#/$defs/collectionPin" } ] },
    "pins": { "type": "array", "items": { "$ref": "#/$defs/pin" }, "maxItems": 128, "uniqueItems": true },
    "memberPins": { "type": "array", "items": { "$ref": "#/$defs/pin" }, "maxItems": 4096, "uniqueItems": true },
    "kinds": { "type": "array", "items": { "enum": ["collection", "section", "context", "rule"] }, "minItems": 1, "maxItems": 4, "uniqueItems": true },

    "content": { "type": "object", "required": ["id", "text"], "additionalProperties": false,
                 "properties": { "id": { "$ref": "#/$defs/contentId" }, "text": { "type": "string", "maxLength": 16384 } } },
    "document": { "type": "object", "required": ["collection", "revision", "current", "frames", "contexts", "rules"],
                  "additionalProperties": false,
                  "properties": { "collection": { "$ref": "#/$defs/name" }, "revision": { "$ref": "#/$defs/revision" },
                                  "current": { "type": "boolean" },
                                  "frames": { "$ref": "#/$defs/memberPins" }, "contexts": { "$ref": "#/$defs/memberPins" },
                                  "rules": { "$ref": "#/$defs/memberPins" } } },
    "frame": { "type": "object", "required": ["ref", "content_id", "contexts", "rules"], "additionalProperties": false,
               "properties": { "ref": { "$ref": "#/$defs/pin" }, "content_id": { "$ref": "#/$defs/contentId" },
                               "contexts": { "$ref": "#/$defs/pins", "minItems": 1 }, "rules": { "$ref": "#/$defs/pins" } } },
    "context": { "type": "object", "required": ["ref", "content_id", "rules"], "additionalProperties": false,
                 "properties": { "ref": { "$ref": "#/$defs/pin" }, "content_id": { "$ref": "#/$defs/contentId" },
                                 "rules": { "$ref": "#/$defs/pins" } } },
    "rule": { "type": "object", "required": ["ref", "content_id", "schema_content_id"], "additionalProperties": false,
              "properties": { "ref": { "$ref": "#/$defs/pin" }, "content_id": { "$ref": "#/$defs/contentId" },
                              "schema_content_id": { "$ref": "#/$defs/contentId" } } },

    "documents": { "type": "array", "items": { "$ref": "#/$defs/document" } },
    "frames":    { "type": "array", "items": { "$ref": "#/$defs/frame" } },
    "contexts":  { "type": "array", "items": { "$ref": "#/$defs/context" } },
    "rules":     { "type": "array", "items": { "$ref": "#/$defs/rule" } },
    "contents":  { "type": "array", "items": { "$ref": "#/$defs/content" } },

    "documentsRequested": { "type": "object", "required": ["current", "exact"], "additionalProperties": false,
      "properties": { "current": { "type": "array", "items": { "$ref": "#/$defs/name" }, "maxItems": 64, "uniqueItems": true },
                      "exact":   { "type": "array", "items": { "$ref": "#/$defs/collectionPin" }, "maxItems": 64, "uniqueItems": true } } },
    "documentsAnswered": { "type": "object", "required": ["documents"], "additionalProperties": false,
      "properties": { "documents": { "$ref": "#/$defs/documents", "maxItems": 128 } } },
    "itemsRequested": { "type": "object", "required": ["pins", "content"], "additionalProperties": false,
      "properties": { "pins": { "type": "array", "items": { "$ref": "#/$defs/pin" }, "minItems": 1, "maxItems": 256, "uniqueItems": true },
                      "content": { "type": "boolean" } } },
    "itemsAnswered": { "type": "object", "required": ["frames", "contexts", "rules", "content"], "additionalProperties": false,
      "properties": { "frames": { "$ref": "#/$defs/frames" }, "contexts": { "$ref": "#/$defs/contexts" },
                      "rules": { "$ref": "#/$defs/rules" }, "content": { "$ref": "#/$defs/contents" } } },
    "contentRequested": { "type": "object", "required": ["ids"], "additionalProperties": false,
      "properties": { "ids": { "type": "array", "items": { "$ref": "#/$defs/contentId" }, "minItems": 1, "maxItems": 256, "uniqueItems": true } } },
    "contentAnswered": { "type": "object", "required": ["content"], "additionalProperties": false,
      "properties": { "content": { "$ref": "#/$defs/contents" } } },
    "candidatesRequested": { "type": "object", "required": ["kinds", "scope", "after", "limit"], "additionalProperties": false,
      "properties": { "kinds": { "$ref": "#/$defs/kinds" },
                      "scope": { "anyOf": [ { "type": "null" },
                                            { "type": "array", "items": { "$ref": "#/$defs/name" }, "minItems": 1, "maxItems": 50, "uniqueItems": true } ] },
                      "after": { "anyOf": [ { "type": "null" }, { "$ref": "#/$defs/anyPin" } ] },
                      "limit": { "type": "integer", "minimum": 1, "maximum": 129 } } },
    "candidatesAnswered": { "type": "object", "required": ["candidates"], "additionalProperties": false,
      "properties": { "candidates": { "type": "array", "items": { "$ref": "#/$defs/anyPin" }, "maxItems": 129 } } },
    "knowledgePublished": { "type": "object", "required": ["head", "documents", "frames", "contexts", "rules", "content"],
      "additionalProperties": false,
      "properties": {
        "head": { "type": "object", "required": ["collection", "previous", "revision"], "additionalProperties": false,
                  "properties": { "collection": { "$ref": "#/$defs/name" },
                                  "previous": { "anyOf": [ { "type": "null" }, { "$ref": "#/$defs/revision" } ] },
                                  "revision": { "$ref": "#/$defs/revision" } } },
        "documents": { "$ref": "#/$defs/documents", "minItems": 1, "maxItems": 1 },
        "frames": { "$ref": "#/$defs/frames", "maxItems": 256 }, "contexts": { "$ref": "#/$defs/contexts", "maxItems": 256 },
        "rules": { "$ref": "#/$defs/rules", "maxItems": 256 }, "content": { "$ref": "#/$defs/contents", "maxItems": 1024 } } },
    "publicationAnswered": { "type": "object", "required": ["outcome", "head"], "additionalProperties": false,
      "properties": { "outcome": { "enum": ["applied", "head_changed"] },
                      "head": { "anyOf": [ { "type": "null" }, { "$ref": "#/$defs/collectionPin" } ] } } },
    "requestFailed": { "type": "object", "required": ["reason"], "additionalProperties": false,
      "properties": { "reason": { "enum": ["unavailable", "too_large"] } } },
    "continuation": { "type": "object", "minProperties": 1, "additionalProperties": false,
      "properties": {
        "documents": { "$ref": "#/$defs/documents" }, "frames": { "$ref": "#/$defs/frames" },
        "contexts": { "$ref": "#/$defs/contexts" }, "rules": { "$ref": "#/$defs/rules" },
        "content": { "$ref": "#/$defs/contents" },
        "candidates": { "type": "array", "items": { "$ref": "#/$defs/anyPin" } },
        "pins": { "type": "array", "items": { "$ref": "#/$defs/pin" } },
        "ids": { "type": "array", "items": { "$ref": "#/$defs/contentId" } } } }
  }
}
```
