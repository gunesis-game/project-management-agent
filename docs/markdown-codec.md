# markdown-codec — Module Specification

| | |
| --- | --- |
| **Module** | markdown-codec: canonical Markdown ↔ JSON, strict JSON, rule validation, schema admission and content addressing |
| **Part of** | project-management-mcp ([overview](README.md)) |
| **Uses** | nothing at run time (pure) |
| **Used by** | [knowledge-engine](knowledge-engine.md) (API); [gateway](gateway.md) and [record-channel](record-channel.md) (bundled libraries `StrictJson`, `ContentAddress`) |
| **Source** | `src/codec/` |

This module is the transformation at the centre of the application: it turns a canonical Markdown submission into JSON and JSON selections back into canonical Markdown, losslessly. It has no I/O, no clock, no configuration and no state, so it runs anywhere unchanged.

---

## Contents

1. [Purpose and boundary](#1-purpose-and-boundary)
2. [Dependencies](#2-dependencies)
3. [API](#3-api)
4. [Canonical Markdown format and JSON handling](#4-canonical-markdown-format-and-json-handling)
5. [Configuration](#5-configuration)
6. [Limits](#6-limits)
7. [Running standalone](#7-running-standalone)
8. [Verification](#8-verification)
9. [Source files](#9-source-files)
- [Appendix A — `default-v1` rule schema](#appendix-a--default-v1-rule-schema)

---

## 1. Purpose and boundary

**Does:** parses submissions (§4.1–§4.5) into a JSON submission; renders JSON selections as canonical Markdown (§4.6) and proves the round trip; decodes and encodes strict JSON (§4.7); admits custom rule schemas (§4.8) and validates rule payloads against `default-v1`, inline or referenced schemas (§4.5); computes content ids (§4.9).

**Does not:** resolve references against stored knowledge, decide whether a definition is new or unchanged, or fetch anything. Those are knowledge-engine's.

## 2. Dependencies

| Direction | Module | Through | What |
| --- | --- | --- | --- |
| Uses | — | — | Pure. Third-party: `mdast-util-from-markdown`, `@cfworker/json-schema` ([operations.md §3](operations.md)) |
| Used by | [knowledge-engine](knowledge-engine.md) | typed interface or HTTP API (§3) | Parse, render, rule validation, schema admission, content ids |
| Used by | [gateway](gateway.md), [record-channel](record-channel.md) | bundled library | `StrictJson`, `ContentAddress` (pure functions, compiled into the user's bundle, never called over HTTP) |

## 3. API

### 3.1 Typed interface

```ts
interface MarkdownCodec {
  parseSubmission(markdown: string): { ok: true; submission: Submission } | { ok: false; problems: Problem[] };
  render(blocks: RenderBlock[]): string;               // canonical Markdown; throws if its own output does not re-parse identically
  validateRule(rule: { schema: RuleSchema; payload: string }): { ok: true; canonical: string } | { ok: false; problems: Problem[] };
  admitSchema(schemaText: string): { ok: true; canonical: string } | { ok: false; problems: Problem[] };
}

// Bundled libraries (pure functions)
StrictJson.parse(text: string, limits?: JsonLimits): unknown;   // §4.7; throws on any violation
StrictJson.canonical(value: unknown): string;                    // sorted keys, compact
ContentAddress.create(text: string): { id: string; text: string };   // §4.9
```

**`Submission`** is the JSON form of one submission. Nothing in it is resolved against stored knowledge:

```json
{ "collection": { "name": "authentication", "revision": null, "selection": "all", "contexts": ["oauth2"] },
  "definitions": [
    { "kind": "section", "heading": { "name": "google-login", "revision": "r3", "collection": null },
      "contexts": ["oauth2"], "rules": null,
      "body": { "form": "plain", "text": "Use the authorization code flow." } },
    { "kind": "rule", "heading": { "name": "require-pkce", "revision": null, "collection": null },
      "schema": { "form": "default-v1" },
      "body": { "form": "json", "text": "{\"condition\":\"Public OAuth2 clients\",\"directive\":\"Use PKCE.\",\"severity\":\"required\"}" } } ],
  "dependencies": [] }
```

- `kind` is `section`, `context` or `rule`. `heading.collection` is set only for a qualified heading.
- `contexts` and `rules` hold the references as written, or `null` when the label is absent; `Rules: none` is `[]`.
- `body.form` is `plain`, `literal`, `json`, `same_text_as` (`target`), `reuse` (`target`), `keep_text` or `already_held`. `text` is present for `plain`, `literal` and `json`, as exact payload bytes.
- A rule's `schema.form` is `default-v1`, `inline` (with `text`) or `pin` (with `target`).
- `dependencies` hold the `# Dependencies (read-only)` items, with pinned qualified headings.
- `Problem` is `{ "location": "Definition 3 (section)", "message": "…" }`. Locations are ordinal, and input is never echoed.

**`RenderBlock`** is one collection snapshot to render: `{collection: {name, revision}, selection, items: [...], dependencies: [...]}`. Each item is `{kind, heading, contexts?, rules?, schema?, body}`, where `body.form` is `plain`, `json`, `same_text_as` (`target`) or `already_held`. The codec picks the plain or literal form, and the readable or fenced rule form, by the rules of §4.5–§4.6.

### 3.2 HTTP API

When markdown-codec runs as its own Worker, it serves the module API conventions of [README.md §3.4](README.md). Every route is pure: same input, same output.

| Route | Request body | `200` body | Failure |
| --- | --- | --- | --- |
| `POST /v1/parse` | `{"markdown": "…"}` | `{"submission": {…}}` | `422` `{"error": {"code": "validation_failed", "problems": [...]}}` |
| `POST /v1/render` | `{"blocks": [...]}` | `{"markdown": "…"}` | `422` `render_failed` (round trip not identical) |
| `POST /v1/rules/validate` | `{"schema": {…}, "payload": "…"}` | `{"canonical": "…"}` | `422` `validation_failed` |
| `POST /v1/schemas/admit` | `{"schema": "…"}` | `{"canonical": "…"}` | `422` `schema_denied` |
| `POST /v1/content/address` | `{"text": "…"}` | `{"id": "<sha-256 hex>"}` | `400` ill-formed Unicode |

Request bodies are ≤ 262,144 bytes of strict JSON (`400` / `413` / `415` otherwise).

## 4. Canonical Markdown format and JSON handling

### 4.1 Structural headings

Only these headings are structural, and only at column zero, outside fenced code, at the right depth:

```text
# Collection: name[@revision]
## Section: name[@revision]
## Context: name[@revision]
## Rule: name[@revision]
# Dependencies (read-only)
```

- Keyword case and horizontal spacing are tolerated on input; names and revisions are never normalized. Every other heading belongs to the payload.
- A submission must contain exactly **one** `# Collection:` heading, first (only whitespace before it), and at most one `# Dependencies (read-only)` block, after all editable items.
- Under Dependencies, headings carry fully qualified pinned references (`collection#kind/name@rev`) and the kind must match.
- On input, an existing section/context may be identified by a qualified editable heading in its own collection (revision still required); output always uses local headings.

### 4.2 Metadata

Single-line `Label: value` lines immediately below a heading (one blank line before them is tolerated). Canonical output: exact label spelling, `": "`, no blank line, canonical order. A blank line ends metadata and starts the payload.

| Heading | Allowed labels (canonical order) |
| --- | --- |
| Collection | `Selection`, `Contexts` |
| Section | `Contexts`, `Rules`, `Same text as`, `Keep text`, `Already held`, `Reuse` |
| Context | `Rules`, `Same text as`, `Keep text`, `Already held` |
| Rule | `Schema`, `Severity`, `Condition`, `Already held` |
| Dependency items | applicable association labels, `Schema`, `Severity`, `Condition`, `Same text as`, `Already held`, `Reuse` — never `Keep text` |

Errors: unknown/misplaced label, duplicate label, empty value, missing blank line between metadata and payload.

- **Association lists** are comma-separated references; `Rules: none` explicitly clears direct rules.
- **Collection `Contexts`** is authoring shorthand: the default context list for *new* sections lacking an explicit list. Reads never emit it.
- **`Selection`**: `all`, or comma-separated `kind/name` locators (bare section names accepted as input shorthand). Reads always emit it. Required as `all` for `replace`; informational (syntax-checked) for `update`.

### 4.3 Payloads

- **Plain payload:** text after the metadata separator up to the next structural heading or EOF. Only the structural separator is stripped (two LFs before the next heading, one LF at EOF).
- **Exact literal form** — for payloads containing reserved headings or significant boundary whitespace:

  ```markdown
  ## Section: markdown-example
  Contexts: markdown

  ~~~project-management-mcp-payload
  ## Rule: this-is-literal

  This heading is information, not a rule.
  ~~~
  ```

  A column-zero tilde fence (≥ 3 tildes, longer than any leading tilde run in the payload) with info string `project-management-mcp-payload`, closed by the same tildes. The LF before the closing fence is a delimiter (add one more LF to preserve a trailing LF). No escaping or trimming inside.
- **Ordinary code fences** in a payload are payload, but must be closed (CommonMark recognition); an unclosed fence that would swallow structure is an error, never repaired.
- **Outer wrapper:** the whole submission may be wrapped in one closed backtick/tilde fence with info string `markdown` or empty, if its interior starts with a collection heading. Ambiguous or unclosed wrappers are errors.
- CRLF structural lines are accepted; payload bytes are not modified.
- Payload limits apply to the **decoded** UTF-8 payload: context 4,096; section 2,048; rule 2,048 (compact validated JSON). Whole Markdown input ≤ 262,144 bytes and must be well-formed Unicode.

### 4.4 Body forms (mutually exclusive with each other and with a literal body)

| Form | Applies to | Semantics |
| --- | --- | --- |
| `Same text as: <exact section/context pin>` | section, context | Copies only the information of another item; associations supplied independently (or preserved on update). Target size limit still applies. |
| `Reuse: <exact section pin>` | section | Copies a section's information, contexts and rules. Cannot be combined with `Contexts`/`Rules`. |
| `Keep text: true` | section, context (update only, revisioned) | Keep the payload; supplied association lists replace, omitted ones preserve. |
| `Already held: true` | any (revisioned) | Exact revision stub: asserts the definition is unchanged; validated against the named revision; cannot alter anything. On reads, marks content the consumer declared as `known`. |

### 4.5 Rules and schemas

**Readable `default-v1` form** (canonical on read whenever lossless):

```markdown
## Rule: require-pkce
Schema: default-v1
Severity: required
Condition: Public OAuth2 clients

Use PKCE.
```

Maps to `{"condition": ..., "directive": <body>, "severity": ...}` validated by `schemas/default-rule-v1.schema.json` (all three required; condition and directive contain non-whitespace; severity `required`|`recommended`; no other properties). Used on read only if the condition is single-line, non-blank and untrimmed-equal, and the directive round-trips as an exact plain payload; otherwise the fenced JSON form is emitted.

**Fenced JSON form:** `Schema: default-v1` (no `Severity`/`Condition`) with one ```` ```json ```` fence.

**Custom inline schema:**

````markdown
## Rule: require-pkce
Schema: inline

```project-management-mcp-schema
{"type":"object","required":["condition","directive"],"properties":{"condition":{"type":"string"},"directive":{"type":"string"}},"additionalProperties":false}
```

```json
{"condition":"OAuth2 public client authorization","directive":"MUST use PKCE"}
```
````

**Schema by reference:** `Schema: <exact rule pin>` reuses that rule revision's schema. On reads, custom-schema rules show `Schema: <their own exact pin>` and only the JSON payload.

JSON handling (both payloads and schemas): strict decoding (no duplicate keys, lossless numbers, safe integers, no `-0`, no unpaired surrogates), canonical compact serialization with lexically sorted keys. Payload ≤ 2,048 bytes; custom schema ≤ 16 KiB and must pass the admission profile (§4.8). Rule validation checks structure only — never obedience — and never executes content.

### 4.6 Read output rules

- Local editable items first, in snapshot order: sections (by position), then contexts, then rules; then `# Dependencies (read-only)` with external/historical items under qualified headings.
- Every section shows its explicit `Contexts`; every section/context shows `Rules` (or `Rules: none`); every rule shows `Schema`.
- Associations inside the same collection render as `name@rev`; external ones as full pins.
- A payload already emitted earlier in the same response is replaced by `Same text as: <first emitter>`; items declared `known` render as `Already held: true` without body.
- Serialization (`CollectionWriter`) re-parses its own output and fails if the lexical identity differs (lossless round-trip guarantee). Payloads that cannot be plain are emitted in the literal form.

### 4.7 Strict JSON (`StrictJson`)

- **Strict JSON** (`StrictJson`): ≤ 256 KiB, ≤ 32,768 tokens, depth ≤ 64; a lexical preflight rejects duplicate decoded keys before `JSON.parse`; a source-aware reviver rejects precision loss, unsafe integers, `-0`, non-finite numbers and ill-formed strings. Canonical encoding sorts keys, preserves array order, rejects non-plain values, sparse arrays, symbols and cycles.

### 4.8 Custom schema admission (`SchemaAdmission`)

- **Custom schema admission** (`SchemaAdmission`): ≤ 16 KiB serialized, ≤ 1,024 nodes, depth ≤ 24, ≤ 64 entries per array/object, strings ≤ 8,192 chars, keys ≤ 256 chars, no `__proto__`/`constructor`/`prototype` keys. Allowlisted keywords only: `title description type enum const minimum maximum exclusiveMinimum exclusiveMaximum multipleOf minLength maxLength minItems maxItems uniqueItems minProperties maxProperties required items additionalProperties properties $defs prefixItems`, root `$schema` = 2020-12, and `$ref` only to `#/$defs/<simple-name>`. Expanded traversal ≤ 256 visits, depth ≤ 16; cycles rejected. **Rejected:** remote refs, `$id`, dynamic refs, `pattern`/regex, `format`, combinators (`allOf/anyOf/oneOf/not/if`). Unknown keywords fail closed.

### 4.9 Content addressing (`ContentAddress`)

`ContentAddress.create(text)` requires well-formed Unicode and returns `{id: sha256_hex(utf8(text)), text}`. Payload bytes are never normalized: line endings and Unicode are preserved exactly. How ids are used for deduplication is in [knowledge-engine.md §4.4](knowledge-engine.md).

### 4.10 Markdown input hardening

- **Markdown:** well-formed Unicode, size limit, single collection, explicit error on any ambiguity.

## 5. Configuration

None.

## 6. Limits

| Area | Limit | Value |
| --- | --- | --- |
| Payloads | Context / section / rule | 4,096 / 2,048 / 2,048 B |
| Payloads | Custom schema | 16,384 B |
| JSON | Size / tokens / depth | 256 KiB / 32,768 / 64 |
| Schema admission | Nodes / depth / entries / string / key / expanded visits / expanded depth | 1,024 / 24 / 64 / 8,192 / 256 / 256 / 16 |

Markdown input is ≤ 262,144 bytes.

## 7. Running standalone

- **Composed:** constructed in-process with `MarkdownCodec.create()`.
- **Split:** `workers/markdown-codec.ts` serves §3.2. It needs no bindings, secrets or configuration.
- **Alone, for tests:** directly, with no fakes.

## 8. Verification

Unit tests cover Markdown reading and writing, the lexical round-trip identity of canonical Markdown, every body form and rule form, strict JSON, schema admission, rule validation, content ids, and the HTTP API of §3.2. The bundled `default-v1` schema is byte-equal to `schemas/default-rule-v1.schema.json`.

## 9. Source files

| File | Role |
| --- | --- |
| `src/codec/MarkdownCodec.ts` | The typed interface (§3.1) |
| `src/codec/CollectionReader.ts`, `ItemReader.ts`, `ItemPayload.ts`, `MarkdownSource.ts`, `MetadataLabels.ts` | Parsing (§4.1–§4.5) |
| `src/codec/CollectionWriter.ts` | Canonical rendering with the round-trip check (§4.6) |
| `src/codec/StrictJson.ts` | Strict JSON (§4.7) |
| `src/codec/RuleValidator.ts`, `SchemaAdmission.ts`, `SchemaValidator.ts` | Rule validation and schema admission |
| `src/codec/ContentAddress.ts` | Content ids (§4.9) |
| `src/codec/MarkdownCodecHttp.ts` | The HTTP API (§3.2) |
| `workers/markdown-codec.ts` | Standalone Worker entry |
| `schemas/default-rule-v1.schema.json` | The `default-v1` rule schema (Appendix A) |

## Appendix A — `default-v1` rule schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "project-management-mcp default-v1 rule",
  "type": "object",
  "properties": {
    "condition": { "type": "string", "pattern": "\\S", "description": "When the rule applies." },
    "directive": { "type": "string", "pattern": "\\S", "description": "What the consumer is required or recommended to do." },
    "severity":  { "type": "string", "enum": ["required","recommended"] }
  },
  "required": ["condition","directive","severity"],
  "additionalProperties": false
}
```

---
