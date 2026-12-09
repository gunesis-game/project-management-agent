# access — Module Specification

| | |
| --- | --- |
| **Module** | access: caller authentication, scopes, rate limits, concurrency slots, provider backoff and security diagnostics |
| **Part of** | project-management-mcp ([overview](README.md)) |
| **Uses** | Cloudflare Access (production) or an OAuth issuer with JWKS and RFC 7662 introspection (Node acceptance host); the `StrictJson` library of [markdown-codec](markdown-codec.md) |
| **Used by** | [gateway](gateway.md) |
| **Source** | `src/access/` |

This module decides who the caller is, what they may do and how much of it they may do now. It never sees knowledge.

---

## Contents

1. [Purpose and boundary](#1-purpose-and-boundary)
2. [Dependencies](#2-dependencies)
3. [API](#3-api)
4. [Behaviour](#4-behaviour)
5. [Configuration](#5-configuration)
6. [Limits](#6-limits)
7. [Running standalone](#7-running-standalone)
8. [Verification](#8-verification)
9. [Source files](#9-source-files)

---

## 1. Purpose and boundary

**Does:** verifies Cloudflare Access assertions (production) or bearer JWTs with introspection (Node acceptance host); derives the principal and scopes; serves protected-resource metadata on the Node host; keeps the rate-limit counters and concurrency slots; guards identity-provider calls with backoff; writes security diagnostics.

**Does not:** parse MCP, validate tool arguments, or touch knowledge or the channel. Its limits are instance-local, in memory, and reset on eviction.

## 2. Dependencies

| Direction | Module or service | Through | What |
| --- | --- | --- | --- |
| Uses | Cloudflare Access | HTTPS | Signing keys at `<issuer>/cdn-cgi/access/certs` |
| Uses | OAuth issuer (Node host only) | HTTPS | JWKS and RFC 7662 introspection |
| Uses | [markdown-codec](markdown-codec.md) | bundled library | `StrictJson` for token headers, claims and provider responses |
| Used by | [gateway](gateway.md) | typed interface or HTTP API (§3) | Authentication, admission, diagnostics |

## 3. API

### 3.1 Typed interface

```ts
interface Access {
  authenticate(input: { assertion?: string; authorization?: string; edgeAudience?: string }, signal: AbortSignal):
    Promise<
      | { ok: true; principal: string; scopes: Scope[] }
      | { ok: false; reason: "denied"; challenge?: string }       // 401
      | { ok: false; reason: "unavailable" }>;                     // 503
  metadata(): ProtectedResourceMetadata | null;                    // Node host only (§4.3)

  admitIngress(peer: string): Admission;                           // rate limit (§4.6) + ingress slot (§4.7)
  admitAuthentication(): Admission;                                // authentication slot
  admitPrincipal(principal: string): Admission;                    // authenticated + per-principal slots
  chargeOperation(principal: string, tool: string): { granted: true } | { granted: false; retryAfter: number };

  record(event: SecurityEvent, operation: string): void;           // §4.9
  timing(line: ToolTiming): void;                                  // §4.9
}

type Admission = { granted: true; release(): void } | { granted: false; retryAfter: number };
```

- `assertion` is the `Cf-Access-Jwt-Assertion` header and `edgeAudience` the invocation-local `ctx.access.aud` (production). `authorization` is the `Authorization` header (Node host).
- `chargeOperation` charges the per-principal bucket and the tool's bucket atomically. An unknown tool name charges the principal bucket only.
- A slot is released only after the work it guards has settled. A limiter error denies (fail closed).

### 3.2 HTTP API

When access runs as its own Worker, it serves the module API conventions of [README.md §3.4](README.md):

| Route | Request body | `200` body |
| --- | --- | --- |
| `POST /v1/authenticate` | `{"assertion": "…", "edge_audience": "…"}` or `{"authorization": "Bearer …"}` | `{"principal": "…", "scopes": [...]}` |
| `GET /v1/metadata` | — | protected-resource metadata (Node host) |
| `POST /v1/ingress` | `{"peer": "…"}` | `{"lease": "<uuid>"}` |
| `POST /v1/authentication-slots` | `{}` | `{"lease": "<uuid>"}` |
| `POST /v1/principal-slots` | `{"principal": "…"}` | `{"lease": "<uuid>"}` |
| `DELETE /v1/leases/{lease}` | — | `{}` |
| `POST /v1/operations` | `{"principal": "…", "tool": "…"}` | `{}` |

| Status | `error.code` |
| --- | --- |
| `401` | `denied` (with `challenge` when one applies) |
| `429` + `Retry-After` | `limited` |
| `503` | `unavailable` |

Over HTTP a lease cannot be tied to the caller's work in progress, so a lease that is not released ends **60 s** after it was granted. This is the one behavioural difference from the composed module, where slots never expire. Security events and timing lines are not served over HTTP: each Worker writes its own diagnostics (§4.9).

## 4. Behaviour

### 4.1 Principles

- Rate limiting and admission are enforced **inside project-management-mcp**, independent of the hosting provider; edge protections are defense in depth.
- Ingress limits apply **before** authentication and body parsing; per-principal and per-operation quotas apply **before** schema validation or knowledge execution. Invalid calls count.
- Identity for limits is server-established: the edge/socket peer before authentication, the verified principal after. Forwarded headers and caller-supplied keys are never identity.
- All knowledge, guides and tool discovery require authentication. Only protected-resource metadata (Node host) is anonymous.
- No protected response is cached (`no-store` everywhere).
- No security, user, credential, principal, ACL or telemetry data in any channel message: messages carry knowledge records and record keys only.

### 4.2 Production authentication — Cloudflare Access assertions (`CloudflareAssertionVerifier`)

Configuration: `PROJECT_MANAGEMENT_MCP_ACCESS_ISSUER` must be an `https://<team>.cloudflareaccess.com` origin; `PROJECT_MANAGEMENT_MCP_ACCESS_AUDIENCE` must be 64 lowercase hex characters. Keys: `<issuer>/cdn-cgi/access/certs`.

Verification of `Cf-Access-Jwt-Assertion`:
1. The invocation-local `ctx.access.aud` must equal the configured audience (a replayed assertion without the edge audience is rejected).
2. Token syntax and encoding checks (§4.4).
3. `jose.jwtVerify` with issuer, audience, `RS256` only, required claims `exp`, `iat`, `sub`, `type`, `email`.
4. `type === "app"`; `aud` is an array of exactly the configured audience; `sub` 1–128 chars; `email` ≤ 254 chars and, lower-cased, matches `^[a-z0-9]+(\.[a-z0-9]+)*@gmail\.com$` (no `+` tags, no other domains); `iat` ≤ now < `exp`; integer timestamps.
5. Principal = SHA-256(JSON `[issuer, sub]`); expiry rechecked after the async work.
6. Result: scopes `["project-management-mcp:read","project-management-mcp:write"]` (caller-supplied scope claims are ignored).

Any invalid token → 401 `Access denied.`; key retrieval timeout or non-JOSE errors → treated as unavailable → 503.

### 4.3 Local authentication — RFC 9068 + RFC 7662 (`OAuthGate`, `OAuthTokenVerifier`, `TokenIntrospection`)

- `Authorization` header (if present) must be ≤ 8,200 chars and match `Bearer <token68>`; otherwise a 401 challenge.
- JWT: trusted HTTPS issuer and JWKS, audience = exact resource URL, `RS256`/`ES256`, `typ: at+jwt`, required `exp`, `iat`, `sub`, `client_id`, `jti`; `sub` and `client_id` ≤ 128; lifetime and age ≤ 900 s (configurable 1–3,600); `scope` a valid space-separated token list ≤ 2,048 chars.
- Then **online introspection on every admission**: HTTPS POST with client credentials (Basic), `redirect: "error"`, `no-store`, 3 s timeout, JSON response ≤ 16 KiB with boolean `active`. Inactive → 401; unavailable/malformed → fail closed (503). No positive caching. Expiry rechecked afterwards.
- Principal = SHA-256(JSON `[issuer, sub]`), so refreshes or other clients of the same subject share quotas.
- SDK 5xx auth results are normalized to 503 `server_error` without detail.

### 4.4 Token hygiene (`TrustedJwt`)

- Token ≤ 8,192 chars, three base64url segments; each segment must be **canonical unpadded base64url**; header and claims must be strict JSON objects (no duplicate keys, valid UTF-8, ≤ 8 KiB each).
- Reject `crit` header extensions and `cnf` (confirmation-bound) claims — sender-constrained tokens are never downgraded to bearer use.
- JWKS retrieval: HTTPS only, `redirect: "manual"` + exact 200 check, `application/json` or `application/jwk-set+json`, ≤ 64 KiB, 1–64 keys, 3 s timeout, 30 s cooldown, 5 min cache, guarded by `ProviderBackoff`.
- `jti` is not a nonce: bearer tokens may be reused until expiry/revocation. No replay state is stored.

### 4.5 Authorization

- Two permission identifiers: `project-management-mcp:read` (search, get, `search_guide`) and `project-management-mcp:write` (write, `write_guide`). Neither implies the other.
- Production: every identity admitted by the stage's Access Allow policy gets both. Local: from token scopes.
- One repository-wide boundary; no collection/document/item ACLs, ownership or principals in storage.

### 4.6 Rate limiting (`RateLimiter`)

| Bucket | Limit (fixed 60 s windows) |
| --- | --- |
| Ingress per peer | 120 |
| Ingress global | 12,000 |
| Operations per principal (all tools) | 120 |
| `search_guide` / `write_guide` per principal | 20 each |
| `search_knowledge` / `get_knowledge` per principal | 60 each |
| `write_knowledge` per principal | 15 |

- All buckets of a decision are charged **atomically** (all-or-none); denials charge nothing further.
- In-memory map of ≤ 10,000 counters per instance; expired counters are reclaimed only when capacity is needed; active counters are never evicted. If still full → deny with Retry-After 60.
- Monotonic clock; a reading behind the previous one counts as no elapsed time (Workers advance time only across I/O). Counter errors deny.
- Limits are **per isolate**, not deployment-wide; restarts reset them.

### 4.7 Concurrency (`ConcurrencyLimiter`)

| Slot | Limit per instance |
| --- | --- |
| Ingress exchanges | 256 |
| Concurrent authentications | 16 |
| Authenticated exchanges (global) | 128 |
| Per principal | 4 |

Atomic, never expiring; released only after the guarded work settles. No distributed leases. Exhaustion → 429 with `Retry-After: 1`.

### 4.8 Provider backoff (`ProviderBackoff`)

Wraps JWKS and introspection calls. After a failure, calls are refused for `min(30 s, 1 s × 2^(failures−1))` (failures capped at 5 → max 16 s); after that window a single probe is allowed at a time. Stale completions from an older generation cannot reset the state.

### 4.9 Diagnostics (`SecurityLog`)

Best-effort JSON lines on stderr (Worker logs). Never contain credentials, principals, peers, URLs, exception text, arguments or content.

- **Security events** (≤ 60/min/instance; skipped under backpressure): `{"timestamp_ms","event","operation"}` where `operation` is an allowlisted tool name, `"unknown"` or `""`. Events: `ingress_limited`, `operation_limited`, `concurrency_limited`, `authentication_denied`, `authentication_unavailable`, `host_denied`, `origin_denied`, `permission_denied`, `request_invalid`, `protection_unavailable`, `rate_limit_unavailable`, `admission_unavailable`, `channel_unavailable`, `channel_timeout`, `channel_invalid`, `channel_rejected`, `handler_unavailable`, `execution_timeout`, `schema_denied` (reserved), `resource_limited`, `response_limited`, `execution_cancelled`, `knowledge_validation_denied`.
- **Timing lines** (separate allowance, ≤ 120/min): one per tool call — `{"event":"tool_timing","operation","outcome","total_ms","subscribe_ms","rounds","round_ms","parts_out","parts_in","foreign_events"}`. On Workers these measure waiting (I/O), not CPU.

Worker observability: logs on, invocation logs off, traces off, query-string redaction on.

## 5. Configuration

Owned variables (rules in [operations.md §5.1](operations.md)): `PROJECT_MANAGEMENT_MCP_ACCESS_ISSUER` and `PROJECT_MANAGEMENT_MCP_ACCESS_AUDIENCE` (Worker), and `PROJECT_MANAGEMENT_MCP_OAUTH_ISSUER`, `PROJECT_MANAGEMENT_MCP_OAUTH_JWKS_URL`, `PROJECT_MANAGEMENT_MCP_OAUTH_INTROSPECTION_URL`, `PROJECT_MANAGEMENT_MCP_OAUTH_INTROSPECTION_CLIENT_ID`, `PROJECT_MANAGEMENT_MCP_OAUTH_INTROSPECTION_CLIENT_SECRET` (Node host). `PROJECT_MANAGEMENT_MCP_RESOURCE_URL` (owned by the gateway) is read for the token audience and the metadata.

## 6. Limits

| Area | Limit | Value |
| --- | --- | --- |
| Auth | JWT length / Authorization header | 8,192 / 8,200 chars |
| Auth | JWKS size / keys / timeout / cooldown / cache | 64 KiB / 64 / 3 s / 30 s / 5 min |
| Auth | Introspection timeout / size | 3 s / 16 KiB |
| Auth | Local token lifetime | ≤ 900 s default (1–3,600) |
| Rate | Peer / global ingress / principal / guides / search+get / write (per min) | 120 / 12,000 / 120 / 20 / 60 / 15 |
| Rate | Counter capacity | 10,000 |
| Concurrency | Ingress / auth / authenticated / per principal | 256 / 16 / 128 / 4 |
| Diagnostics | Security events / timing lines per minute | 60 / 120 |

## 7. Running standalone

- **Composed:** constructed in-process with `Access.create({config, fetch, clock})`.
- **Split:** `workers/access.ts` serves §3.2 and is bound only to the gateway Worker of the same stage. The gateway passes the assertion and `ctx.access.aud` it received; the access Worker never sees the public request itself.
- **Alone, for tests:** with signed test JWTs and mocked JWKS and introspection endpoints.

## 8. Verification

Unit tests cover assertion verification, JWT and introspection verification, token hygiene, the rate limiter, the concurrency limiter, provider backoff, diagnostics and the HTTP API of §3.2. The integration security acceptance uses a real loopback listener, signed ES256 JWTs, mocked JWKS and introspection, and the official SDK ([operations.md §7.1](operations.md)). Live OAuth revocation is accepted on every release candidate ([operations.md §7.2](operations.md)).

## 9. Source files

| File | Role |
| --- | --- |
| `src/access/Access.ts` | The typed interface (§3.1) |
| `src/access/CloudflareAssertionVerifier.ts` | Production authentication (§4.2) |
| `src/access/OAuthGate.ts`, `OAuthTokenVerifier.ts`, `TokenIntrospection.ts` | Node host authentication and metadata (§4.3) |
| `src/access/TrustedJwt.ts`, `BoundedResponse.ts` | Token hygiene and bounded provider responses (§4.4) |
| `src/access/RateLimiter.ts`, `RateLimitFeedback.ts` | Rate limiting (§4.6) |
| `src/access/ConcurrencyLimiter.ts` | Concurrency slots (§4.7) |
| `src/access/ProviderBackoff.ts` | Provider backoff (§4.8) |
| `src/access/SecurityLog.ts` | Diagnostics (§4.9) |
| `src/access/AccessHttp.ts` | The HTTP API (§3.2) |
| `workers/access.ts` | Standalone Worker entry |
