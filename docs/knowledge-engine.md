# knowledge-engine — Module Specification

| | |
| --- | --- |
| **Module** | knowledge-engine: the knowledge model and the domain logic of search, read and write |
| **Part of** | project-management-mcp ([overview](README.md)) |
| **Uses** | [markdown-codec](markdown-codec.md), [record-channel](record-channel.md) |
| **Used by** | [gateway](gateway.md) |
| **Source** | `src/engine/` |

This module owns the knowledge model: collections, sections, contexts and rules, their revisions, heads and relationships. It carries out `search_knowledge`, `get_knowledge` and `write_knowledge` over records fetched from record-channel. It turns Markdown into JSON and back only through markdown-codec. Its results are the public tool result Markdown that [gateway.md §3.6](gateway.md) specifies.

---

## Contents

1. [Purpose and boundary](#1-purpose-and-boundary)
2. [Dependencies](#2-dependencies)
3. [API](#3-api)
4. [Knowledge model](#4-knowledge-model)
5. [Operation behaviour](#5-operation-behaviour)
6. [Configuration](#6-configuration)
7. [Limits](#7-limits)
8. [Running standalone](#8-running-standalone)
9. [Verification](#9-verification)
10. [Source files](#10-source-files)

---

## 1. Purpose and boundary

**Does:** resolves references, reads dependency closures, searches, plans writes, computes forks, renders results and acknowledgements, and drives the rounds of one record session per operation. It checks scopes again on every operation, and it validates its arguments against the same request schemas the gateway uses, so it is safe to call on its own.

**Does not:** authenticate callers, rate-limit, speak MCP or HTTP to the public, or talk to the messagebus. It keeps no knowledge between operations.

## 2. Dependencies

| Direction | Module | Through | What |
| --- | --- | --- | --- |
| Uses | [markdown-codec](markdown-codec.md) | typed interface or HTTP API | Parsing submissions, rendering canonical Markdown, rule validation, schema admission, content ids |
| Uses | [record-channel](record-channel.md) | typed interface or HTTP API | One record session per operation: documents, items, content, candidates, publication |
| Used by | [gateway](gateway.md) | typed interface or HTTP API (§3) | The three knowledge tools |

## 3. API

### 3.1 Typed interface

```ts
interface KnowledgeEngine {
  search(args: SearchKnowledgeArguments, caller: Caller, signal: AbortSignal): Promise<ToolOutcome>;
  get(args: GetKnowledgeArguments, caller: Caller, signal: AbortSignal): Promise<ToolOutcome>;
  write(args: WriteKnowledgeArguments, caller: Caller, signal: AbortSignal): Promise<ToolOutcome>;
}

type Scope = "project-management-mcp:read" | "project-management-mcp:write";
type Caller = { principal: string; scopes: Scope[] };   // principal: 64 lowercase hex characters

type ToolOutcome =
  | { ok: true; markdown: string }
  | { ok: false; code: FailureCode; markdown: string; event: string };   // markdown is "# Error: <CODE>…"
```

- Arguments are the tool arguments of [gateway.md Appendix A](gateway.md), with the strict rules of [gateway.md Appendix B](gateway.md). The engine validates them again; an invalid argument set is `INVALID_REQUEST`.
- `caller` is trusted as given. It is used for scope checks (§5.5), for binding search cursors and for hiding stored details from write-only callers. It never crosses the channel.
- `FailureCode` is one of the public codes of [gateway.md §3.7](gateway.md) except `RATE_LIMITED`, which only the gateway produces. `event` is the diagnostic event of the failure (for example `channel_timeout`, from the record-channel failure codes).
- `markdown` is ≤ 65,536 bytes. A write acknowledgement is rendered and size-checked before publication (§5.6).

Record-channel failures map to outcomes as follows:

| record-channel `code` | Outcome |
| --- | --- |
| `unavailable`, `rejected`, `configuration` | `UNAVAILABLE` "Knowledge channel unavailable." |
| `timeout` | `UNAVAILABLE` "Execution deadline exceeded. Check current knowledge before retrying a write." |
| `invalid` | `UNAVAILABLE` "Knowledge channel returned an invalid answer." |
| `uncertain` | `UNAVAILABLE` "Write outcome uncertain; verify current knowledge before retrying." |
| `too_large` | `RESOURCE_LIMIT` "Knowledge answer exceeds channel limits." |
| `budget_exhausted` | `RESOURCE_LIMIT` "Aggregate channel budget exhausted until <ISO time>. Do not retry before then." |
| `outbound_exhausted` | `RESOURCE_LIMIT` "Worker outbound operation allowance exhausted." |

### 3.2 HTTP API

When knowledge-engine runs as its own Worker, it serves the module API conventions of [README.md §3.4](README.md):

| Route | Request body | `200` body |
| --- | --- | --- |
| `POST /v1/search` | `{"arguments": {…search_knowledge arguments…}, "caller": {"principal": "…", "scopes": [...]}}` | `{"markdown": "…"}` |
| `POST /v1/get` | `{"arguments": {…get_knowledge arguments…}, "caller": {…}}` | `{"markdown": "…"}` |
| `POST /v1/write` | `{"arguments": {…write_knowledge arguments…}, "caller": {…}}` | `{"markdown": "…"}` |

A failed outcome is answered with the "Design HTTP" status of its code ([gateway.md §3.7](gateway.md)) and `{"error": {"code": "<CODE>", "markdown": "# Error: …", "event": "…"}}`. A body that is not strict JSON, or a missing or malformed `caller`, is `400` `invalid_request`. Because `caller` is trusted, the HTTP API is reachable only through a service binding from the gateway ([README.md §3.4](README.md)).

## 4. Knowledge model

### 4.1 Names and references (grammar)

```text
name       = [a-z0-9]+(-[a-z0-9]+)*          ; lowercase kebab-case, case-sensitive
kind       = section | context | rule
revision   = [A-Za-z0-9_-]+                  ; opaque (UUIDs in practice)
collection = name [ "@" revision ]
item       = name "#" kind "/" name [ "@" revision ]
local      = name [ "@" revision ]           ; only inside a collection, for the expected kind
```

- `none` is reserved and cannot name a rule (it clears a `Rules:` list).
- Revisions are bound to the full public identity and are not necessarily globally unique.
- Reference strings are ≤ 1,024 characters.

### 4.2 Revisions, heads and snapshots

- Every published collection revision is an immutable snapshot: ordered section pins (`position`), and unordered context and rule pins (ordered by name on read).
- Exactly one revision per collection is current: its **head**. An item's *current* revision is the revision listed in its collection's head snapshot. On the channel, the head is the document record marked `current: true` (§4.3), and a publication moves it with a compare-and-set (§5.3).
- New revisions are allocated as random UUIDs (`crypto.randomUUID`) for items and for the collection, by the application, when it plans a write.
- All revisions are retained forever (initial-release policy). Removing a section only unbinds it from future snapshots; shared content remains resolvable through older pins.
- Empty collections (zero sections) are allowed, including a heading-only create and removal of the final section.

### 4.3 Internal entities

The public vocabulary maps onto five internal entities joined through exact public pins. They are kept as **JSON records on the channel**: the engine publishes, through record-channel, the records each write creates, and asks for records by key when it reads. The other end of the channel holds them somewhere; where is not this application's concern.

```mermaid
erDiagram
    DOCUMENT }o--|{ FRAME : composes
    FRAME }o--|{ CONTEXT : requires
    FRAME }o--|| CONTENT : presents
    CONTEXT }o--|| CONTENT : explains
    FRAME }o--o{ RULE : associates
    CONTEXT }o--o{ RULE : associates
    RULE }o--|| CONTENT : "rule payload"
    RULE }o--|| CONTENT : "rule schema"
```

| Public term | Entity | Channel record (JSON) | Key |
| --- | --- | --- | --- |
| collection revision (+ head) | DOCUMENT | `documents[]`: `{"collection", "revision", "current", "frames": [pin…], "contexts": [pin…], "rules": [pin…]}` | `collection@revision`; the current one by `collection` |
| section | FRAME | `frames[]`: `{"ref", "content_id", "contexts": [pin…], "rules": [pin…]}` | exact item pin `c#section/n@r` |
| context | CONTEXT | `contexts[]`: `{"ref", "content_id", "rules": [pin…]}` | exact item pin `c#context/n@r` |
| rule | RULE | `rules[]`: `{"ref", "content_id", "schema_content_id"}` | exact item pin `c#rule/n@r` |
| payload, rule JSON, rule schema | CONTENT | `content[]`: `{"id", "text"}` | SHA-256 hex of the exact UTF-8 text |

Rules of the representation:

- **One record per entity revision, immutable.** A record is published once, by the write that creates it, and never changes. The same key always names the same record. Only the head (which document is `current`) moves.
- **Relationships are carried once,** as exact pin strings in the owner's record: `documents[].frames` in position order; `documents[].contexts` and `.rules` sorted by name; `frames[].contexts`, `frames[].rules` and `contexts[].rules` in authored order. Reverse relationships (where an item is used) are derived by the application from current documents and item records (§5.1).
- **Content is carried once per message** in `content[]`, and every record that presents it refers to it by id. A publication carries only content that did not exist before (§4.4).
- **No storage keys.** Entities are identified by exact public pins and content by its address. No storage-assigned id ever crosses the channel.

How the channel's messages use the entities:

| Message | DOCUMENT | FRAME | CONTEXT | RULE | CONTENT |
| --- | --- | --- | --- | --- | --- |
| `documents.requested` → `documents.answered` | by collection name (current) or exact pin | — | — | — | — |
| `items.requested` → `items.answered` | — | by pin | by pin | by pin | optionally the items' content |
| `content.requested` → `content.answered` | — | — | — | — | by id |
| `candidates.requested` → `candidates.answered` | current heads, as collection pins | current members, as pins | current members, as pins | current members, as pins | — |
| `knowledge.published` → `publication.answered` | the new revision + head move | new revisions | new revisions | new revisions | new texts only |

### 4.4 Content addressing

`ContentAddress.create(text)` requires well-formed Unicode and returns `{id: sha256_hex(utf8(text)), text}`. Before publication, existing content with the new ids is fetched in one round (chunks of 256 ids) and compared **byte for byte**. A mismatch aborts the write ("Content identity mismatch"). Only missing content is published. Every content record received is checked: its id must equal SHA-256 of its text ([record-channel.md §6.6](record-channel.md)). Payload bytes are never normalized (line endings and Unicode are preserved exactly).

### 4.5 Relationship invariants

- Every section references ≥ 1 context (enforced at parse, plan, publication and read).
- No duplicate pins in one association list.
- No context-to-context or rule-to-anything associations; the domain DAG is rule → context → section.
- External (other-collection) associations must be pinned. Local associations may be short names.
- ≤ 128 entries per association list; ≤ 4,096 members of each kind per snapshot.
- **Referential integrity.** The application publishes a record only once every pin in it resolves to a record that exists or is in the same publication (§5.3). If a received record pins something that the other end then cannot return, the answer is treated as invalid ([record-channel.md §6.6](record-channel.md)), never as missing knowledge.

## 5. Operation behaviour

The domain classes carry out every operation over **rounds** on the channel session ([record-channel.md §5](record-channel.md)). Each round is one request message and its answer.

### 5.1 Search (`KnowledgeSearch`)

**Matching.**
- The query is lower-cased and split at whitespace, `-` and `_`. Leading and trailing non-letter/digit characters are trimmed from each word, and duplicates are removed.
- An item matches when `"<reference> <payload>"` (lower-cased) contains **every** word as a substring, in any order. `seal` matches `seals`/`sealed`, not the reverse. No stemming or semantics.
- A query with no terms (or no `query`) matches everything within `kinds`/`scope` (listing mode).

**Candidate paging.**
- Candidates are current head identities: collections and/or members of the selected kinds, optionally restricted by `scope`. They are ordered by `(collection, kind, name)` in binary code-point order and resume strictly after the cursor position.
- One `candidates.requested` round loads up to 129 identities (128 processed). One `items.requested` round then fetches the payloads for the page.

**Collection-across matching.** When the query has ≥ 2 words and `collection` is among the requested kinds, all kinds are loaded. A collection none of whose items is itself a result is still emitted as a result if its items **together** contain every word. Its `Matched across:` names a greedy minimal set of items (in collection order) and the words each supplies. A page never ends inside such a collection before it is evaluated (the cursor rewinds to the collection's start), unless the collection alone exceeds one page of candidates.

**Round bounds per page**, so that a page fits the deadline and the Worker's subrequest allowance:
- After **6** rounds, optional work stops: `Bytes` becomes `unknown` and collection excerpts are omitted.
- After **10** rounds the page ends with `Next:`, even if it holds fewer than `limit` results.
- Collections are only sized if they have ≤ 32 members; optional closures stop at 64 items.
- Hard caps: 512 lookups per search, 256 items per dependency closure; output ≤ 65,536 bytes.

**Excerpt placement.** Starts near the whole query if it occurs in the payload, else near the earliest word (up to 32 code points of lead-in), 160 code points long. Unicode case-folding offsets are mapped back to original code points.

**Cursors.** `base64url(JSON{filters, position, expires}) "." base64url(HMAC-SHA256(key, "project-management-mcp-search-cursor-v1\0" + principal + "\0" + payload))`.
- Lifetime **5 minutes**. Bound to the caller's principal; verified in constant time; any isolate holding `PROJECT_MANAGEMENT_MCP_CURSOR_KEY` can resume. Without the key (Node host) a random per-process key is used.
- Redundant parameters sent with a cursor must equal the original (arrays compared as sets, strings exactly). Otherwise, or when invalid or expired, the answer is `INVALID_REQUEST` "Invalid or expired cursor. Restart search."
- A cursor is never an authorization grant; every page re-checks scope. Pagination does not imply an immutable snapshot.

**Usage search.** The engine answers `where_used` by paging through current candidates of kinds section and context (within `scope`) and fetches their records without content (`items.requested`, `content: false`). It then matches their pins locally:
- sections and contexts that pin the target;
- sections that use a target rule through a context, which costs one more round for the contexts' records;
- collections containing such members.

An unpinned target matches uses of any revision; a pinned one matches that exact revision. Usage search uses the same round bounds and cursor as search. Each item result is resolved and verified before display, and snippets are produced only for complete direct association lists.

### 5.2 Read (`KnowledgeReader`)

1. Validate `max_bytes` (1,024–65,536), 1–50 references, ≤ 256 `known` (each must be pinned).
2. **Snapshot round:** one `documents.requested` loads, for every reference, the current head (by collection name) or the pinned collection revision. The current head is always asked for as well, so the two failures can be told apart. A pinned collection revision that does not exist while the collection does → `REVISION_UNAVAILABLE`; otherwise `NOT_FOUND`. A pinned item revision that is missing while the item exists in the snapshot → `REVISION_UNAVAILABLE`.
3. Roots are the single item, or all members of the collection. Resolve the **complete dependency closure** (≤ 1,024 items per selection, ≤ 1,024 lookups per request) with `DependencyPrefetch`. It fetches level by level, sections → contexts → rules, with up to 256 pins per `items.requested` round, so a closure costs one round per level rather than per item. A section with no contexts → `NOT_FOUND`.
4. `overview: true` → render the overview table per collection and skip the rest.
5. A reference whose exact identity is in `known` → listed under `# Unchanged`.
6. **Expand possession:** anything transitively reachable from a `known` pin, or every member of a `known` collection revision, is *held* and renders as `Already held: true` stubs. Possession is never inferred from names or newer revisions. Held items are fetched without content.
7. Group roots by collection snapshot and render each group in request order. Items already reserved by another group (local definitions or explicit roots) or already emitted are not repeated; repeated payloads become `Same text as`.
8. Join the blocks. If the UTF-8 size exceeds `max_bytes` → `RESPONSE_LIMIT`: `Actual: N bytes. Limit: M bytes. Request smaller complete selections.` plus `## Available selections`. That lists up to 8 individually measured complete selections that fit (examining ≤ 64 candidates, ≤ 3,072 bytes of lines). Failing that, it gives the smallest measured size, or advises requesting an overview or raising `max_bytes`. Context and rules are never dropped to fit.

### 5.3 Write (`MutationPlanner` + `KnowledgePublication`)

**Target and operation checks.**
- The Markdown heading is authoritative. `collection` must match as described in [gateway.md §3.6.5](gateway.md), else `INVALID_REQUEST` "Collection mismatch."
- `create`: the collection must not exist, heading must be unpinned, Markdown required, no `remove`, no base revisions on items.
- `update`/`replace`: the collection must exist (else `CONFLICT` "Collection state changed.").
- `replace`, and any request with `remove`: the heading (or `collection` parameter) revision must equal the **current** collection revision, else `CONFLICT` with the current pin to retrieve.
- `replace` requires `Selection: all` (`VALIDATION_FAILED`).
- ≤ 256 items and ≤ 256 removals (`RESOURCE_LIMIT`).
- Pre-resolution checks (aggregated, ≤ 16 problems): no base revisions on create; `Keep text` only in update; each new section needs `Contexts` or a collection `Contexts` default.

**Planning order:** rules, then contexts, then sections, so that forward references inside the submission resolve to planned definitions. The records it needs come from the session: the target's current head in the first round, then base items and referenced pins in prefetch rounds. For each editable item:
1. Parse the reference (local or qualified-own-collection).
2. Existing name without a base revision → `CONFLICT` "Existing item requires base revision."; a base revision whose name is not current → `CONFLICT` "Item is not current."
3. Build the candidate definition. The payload comes from the body, `Keep text`, `Already held` (base payload), `Same text as` or `Reuse`. A rule's schema comes from `default-v1`, `inline` or a pinned rule, and the rule payload is validated against it. Associations are resolved by §5.4.
4. **Unchanged classification (update/replace):** if the candidate equals its base (payload, schema and exact association pins), it is *not* a mutation and does not need to be current. A stale unchanged definition may anchor existing exact bindings but cannot establish a new historical binding. For `replace`, a stale base is a conflict.
5. Otherwise the base must be the current revision (`CONFLICT` "Edited item revision changed."), and a new UUID revision is planned.

Read-only dependency items in the submission must exactly equal their stored revision (`VALIDATION_FAILED` "Read-only dependency cannot be modified.").

**Removals:** each must be an exact current section pin of the target collection, not duplicated and not also edited. A stale revision → `CONFLICT` "Removal revision changed."

**Resulting snapshot.**
- `replace`: sections = exactly the declared sections in submission order. Every omitted existing section must be listed in `remove` (`VALIDATION_FAILED` otherwise).
- `create`/`update`: existing sections keep their order (minus removals, with edited ones re-pinned), then new sections are appended in submission order. Reordering requires `replace`.
- Contexts/rules: existing members (re-pinned where edited) plus new ones.
- The full proposed graph is walked (≤ 4,096 visits), verifying that every pin resolves and every section has a context.
- `unchanged` when nothing was added or removed and section order is identical → no publication, same revision.

**Forks** (`DefinitionForks`) are computed from the validated graph without extra rounds, and only for callers with read scope. For every edited existing context or rule, the engine counts and lists (≤ 8) the sections now using the new revision and those still using the previous one, including rules inherited through contexts. It also proposes up to 4 pinned rebind snippets (≤ 2,048 bytes each), each targeting the actual direct association: the section, or the context for inherited rules.

**Publication** (`KnowledgePublication`, in the same session):
1. **Content round:** ask for the ids of all new texts (`content.requested`, chunks of 256). Byte-compare the content that already exists; a mismatch aborts. Keep only missing content.
2. **One publication message** (`knowledge.published`, [record-channel.md §6.4.5](record-channel.md)) holds every new record of the write:
   - content;
   - rule, context and section records;
   - the new document;
   - and **last**, the head move `{collection, previous, revision}`.

   `previous` is the head the plan was based on, or `null` for `create`. It is one logical message, split into parts if needed ([record-channel.md §6.5](record-channel.md)). The parts form one atomic unit: a partial publication is never valid.
3. **Acknowledgement round:** `publication.answered` with `outcome`:
   - `applied`: the records are kept and the head now equals `revision`. Done.
   - `head_changed`: the head was no longer `previous`, so the publication is refused as a whole and nothing was applied. A concurrent publication won. The engine **re-plans from the new head** (back to the planning order above, with the same submission) and publishes again as a new message. It makes at most 2 more attempts, within the deadline and budgets. Whatever the re-plan finds follows the normal rules: an append still succeeds; an edit of an item that is no longer current, or a `replace`/`remove` based on an old collection revision, becomes `CONFLICT`. If the attempts run out → `CONFLICT` "Collection state changed."

**Concurrency semantics.** The head compare-and-set plus re-planning makes concurrent writes behave as if they ran one after another. Concurrent appends of distinct new sections may both succeed (in publication order), since appends only need the item, not the collection, to be current. Duplicate names conflict; edits require current item revisions; removals and replaces require the current collection revision.

### 5.4 Association resolution (`ReferenceResolver.associations`)

| Situation | Result |
| --- | --- |
| List omitted on a revisioned existing item | Exact previous pins preserved (each re-verified to exist) |
| List omitted on a new item | Collection `Contexts` default for sections, else `VALIDATION_FAILED` "Section requires at least one context."; no rules |
| `Rules: none` | No direct rules |
| Explicit short name with a submitted definition of that name | Binds to the planned/submitted revision. A stale-unchanged submission requires the binding to already exist, else `CONFLICT` "Explicit historical reference required" |
| Explicit short name without a submitted definition | Binds to the **current** local definition. But if the item previously bound a different revision of that name → `CONFLICT` with `Retain:` / `Adopt:` alternatives that preserve every other entry |
| Pinned local (`oauth2@r2`) or qualified self-pin | That exact revision |
| Qualified external | Must be pinned; exact revision |
| Duplicate after resolution | `VALIDATION_FAILED` "Duplicate association." |
| > 128 entries | `RESOURCE_LIMIT` |

### 5.5 Authorization interplay

- `get_knowledge`/`search_knowledge` require `project-management-mcp:read`; `write_knowledge` requires `project-management-mcp:write` (checked by the gateway and again by the engine).
- A write may internally resolve any stored knowledge to validate relationships, but a write-only caller never receives stored pins or payloads. `CONFLICT` details are replaced by "Collection or item revision conflict. Obtain current knowledge through an authorized reader before retrying.", and forks are omitted.
- No identity or scope ever crosses the channel ([record-channel.md §7](record-channel.md)).

### 5.6 Write lifecycle

1. Scope check (`project-management-mcp:write`) in `KnowledgeEngine.write`.
2. Open a **channel session**.
3. `MutationPlanner.plan`: parse the Markdown, then resolve references against the records the session fetches. The first round fetches the target's current head document; later rounds fetch items level by level. It then classifies unchanged vs. edited definitions, allocates new opaque UUID revisions, validates the complete resulting dependency graph, and computes forks (only for callers that also hold `project-management-mcp:read`).
4. Build the `WriteReceipt` and **render the public acknowledgement before publication**. If it exceeds 65,536 bytes, the whole mutation is rejected (`RESOURCE_LIMIT`).
5. `KnowledgePublication.publish`:
   - one `content.requested` round for the ids of new texts, comparing any existing content **byte for byte**;
   - one `knowledge.published` message holding every new record of the write and the head move ([record-channel.md §6.4.5](record-channel.md));
   - awaiting `publication.answered`. `applied` → done. `head_changed` → nothing was applied; re-plan from the new head, re-render, and publish again as a new message (at most 2 more attempts, §5.3).
6. Close the session. Return the acknowledgement.

No-op writes (`unchanged`) publish nothing and return `# Unchanged`.

### 5.7 Result rendering

The engine renders every successful result in the exact public formats of [gateway.md §3.6](gateway.md): search results and usage blocks (§5.1), canonical knowledge and overview tables (§5.2), and the `# Written` / `# Unchanged` acknowledgement (§5.3, §5.6). Canonical knowledge blocks are produced by markdown-codec ([markdown-codec.md §4.6](markdown-codec.md)). Every result is ≤ 65,536 bytes.

## 6. Configuration

Owned variable (rules in [operations.md §5.1](operations.md)): `PROJECT_MANAGEMENT_MCP_CURSOR_KEY`, the key that signs search cursors (§5.1). Without it (Node acceptance host) a random per-process key is used.

## 7. Limits

| Area | Limit | Value |
| --- | --- | --- |
| Read | `max_bytes` | 1,024–65,536 (default 16,384) |
| Read | References / known | 50 / 256 |
| Read | Lookups per request; closure per selection | 1,024; 1,024 |
| Read | RESPONSE_LIMIT alternatives | ≤ 8 lines, ≤ 3,072 B, ≤ 64 measured |
| Search | `limit` | 1–50 (default 10) |
| Search | Query length / scope entries | 2,048 chars / 50 |
| Search | Candidates loaded / processed per page | 129 / 128 |
| Search | Optional / total rounds per page | 6 / 10 |
| Search | Lookups / closure size | 512 / 256 |
| Search | Excerpt | 160 code points |
| Search | Cursor lifetime / length | 5 min / 16,384 chars |
| Write | Items / removals | 256 / 256 |
| Write | Lookups / dependency visits | 4,096 / 4,096 |
| Write | Associations per list | 128 |
| Write | Validation problems reported | 16 |
| Write | Acknowledgement / forks block / suggestions | 65,536 B / 8,192 B / 4,096 B |
| Write | Markdown input | 262,144 B |
| Write | Publication attempts after `head_changed` | 2 |
| Snapshot | Members per kind / stored associations | 4,096 / 128 |

## 8. Running standalone

- **Composed:** constructed in-process with `KnowledgeEngine.create({codec, channel, cursorKey})`, where `codec` and `channel` are the typed interfaces of markdown-codec and record-channel.
- **Split:** `workers/knowledge-engine.ts` serves §3.2, with service bindings to markdown-codec and record-channel (or with either composed in-process). It is bound only to the gateway Worker of the same stage.
- **Alone, for tests:** with an in-memory record source and publication (`TestRecordStore` behind the record-channel interface), and markdown-codec in-process.

## 9. Verification

Unit tests cover reference resolution, mutation planning, read, search, cursors, forks, acknowledgement rendering and the failure mapping of §3.1. They run against record-channel over `FakeEventQueue` + `TestRecordStore` ([record-channel.md §11](record-channel.md)). Contract cases live in `tests/fixtures/contract-cases.md`.

Contract acceptance:

- Read → write(replace/update) of an unchanged read is a no-op (no new revisions, no forks).
- Partial reads cannot be used to replace; editing a partially read item updates only selected bindings.
- Combined edits, appends and removals are atomic: one publication, applied whole or not at all.
- Concurrent appends of distinct sections both succeed; concurrent edits of one item conflict.
- Lexical round-trip identity of canonical Markdown; persisted read-to-write no-op.

## 10. Source files

| File | Role |
| --- | --- |
| `src/engine/KnowledgeEngine.ts` | The typed interface (§3.1); argument validation, scope checks, one record session per operation, failure mapping |
| `src/engine/KnowledgeReader.ts` | `get_knowledge` (§5.2) |
| `src/engine/KnowledgeSearch.ts` | `search_knowledge` (§5.1) |
| `src/engine/SearchCursor.ts` | Signed stateless cursors |
| `src/engine/ReferenceResolver.ts` | Reference parsing, exact resolution, association rules (§5.4) |
| `src/engine/SelectionRenderer.ts` | Selections and overview tables, rendered through markdown-codec |
| `src/engine/DependencyPrefetch.ts` | Level-by-level closure prefetch (one round per level) |
| `src/engine/Reference.ts`, `Entities.ts` | Types and `ReferenceFormat` |
| `src/engine/KnowledgeFailure.ts`, `ValidationProblems.ts` | Public failure codes; aggregated problems |
| `src/engine/MutationPlanner.ts`, `DefinitionForks.ts`, `MutationPlan.ts` | Write planning (§5.3) |
| `src/engine/KnowledgePublication.ts` | Content check, one atomic publication, head compare-and-set outcome and re-planning |
| `src/engine/WriteAcknowledgement.ts` | `# Written` / `# Unchanged` rendering with bounds |
| `src/engine/KnowledgeEngineHttp.ts` | The HTTP API (§3.2) |
| `workers/knowledge-engine.ts` | Standalone Worker entry |
