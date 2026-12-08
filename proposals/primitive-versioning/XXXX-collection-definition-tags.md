# SEP-XXXX: Collection Definition Tags

- **Status**: Draft
- **Type**: Standards Track
- **Created**: 2026-12-08
- **Author(s)**: Shaun Smith (@evalstate), Kurtis Van Gent (@kurtisvg), Sam Morrow (@SamMorrowDrums)
- **Sponsor**: None
- **PR**: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/XXXX
- **Prerequisites**: [transports-wg#77] (Collection-Level Caching for Paginated List Results)
- **Related**: [SEP-2243] (HTTP Standardization), [SEP-2322] (Multi Round-Trip Requests), [SEP-2549] (TTL for List Results), [SEP-2567] (Sessionless MCP)

## Abstract

This SEP adds optional collection-level definition tags to MCP discovery and list responses so servers and clients can detect definition drift between discovery and invocation. Responses extending a new internal `TaggedCacheableResult` interface—`server/discover`, `tools/list`, `prompts/list`, `resources/list`, and `resources/templates/list`, plus extension list endpoints that opt in—may carry a non-empty opaque `tag` string identifying the advertised collection state. `ReadResourceResult` (`resources/read`) continues to extend `CacheableResult` without `tag`.

Whenever a client prepares `tools/call`, `prompts/get`, `resources/read`, or a multi-round-trip retry from tagged discovery or list results, it pins those tags at preparation time and sends them in `params._meta["io.modelcontextprotocol/knownTags"]`, mirroring non-empty maps in the `Mcp-Known-Tags` HTTP header on Streamable HTTP. Enforcing servers evaluate `knownTags` before lookup, schema validation, and side effects: compatible calls execute once and may return `result._meta["io.modelcontextprotocol/staleTags"]` to trigger a background refresh without replay, while incompatible calls fail before execution with JSON-RPC error `-32030` (`DefinitionTagMismatchError`). Identical `tag` values across cursor pages guard paginated list assembly, and optional `knownTags` on `server/discover` and `subscriptions/listen` support single-round-trip cache validation and stateless reconnect catch-up.

[SEP-2243]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2243
[SEP-2322]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2322
[SEP-2549]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2549
[SEP-2567]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2567
[transports-wg#77]: https://github.com/modelcontextprotocol/transports-wg/pull/77

## Motivation

### Drift that passes schema validation

MCP servers update tools, prompts, resource templates, and server instructions while clients still hold earlier definitions. Input schema validation catches only structural argument mismatches; it cannot detect changes in semantics, UI requirements, output contracts, or cross-tool conventions:

1. Suppose `combine(a, b)` changes from returning `a + b` to returning `a - b` with the same parameter schema. A client invoking `combine(10, 4)` from a cached definition passes validation and receives `6` instead of `14`.
2. Suppose `charge(amount)` adds a confirmation dialog in `_meta.ui` or marks `annotations.destructiveHint: true` without changing its input schema. A client holding the prior definition invokes `charge(50)` without rendering the confirmation step, and the server cannot tell from the request that the UI gate was skipped.
3. Suppose `get_price(item)` continues returning dollars (`5`) while `charge(amount)` switches from dollars to cents, or a server updates `server/discover` `instructions` changing unit or ordering conventions across tools. Both calls validate individually, yet `charge(5)` bills `$0.05` instead of `$5.00`.
4. If a tool changes its `outputSchema`, input validation succeeds, side effects run, and the client rejects `structuredContent` only after execution has already occurred. Prompts gaining required arguments and resource templates changing URI structure (for example, `reports://{report_id}` to `reports://{workspace}/{report_id}`) fail the same way when submitted after discovery.

### Rolling deployments and multi-backend gateways

During a rolling update behind a shared endpoint, discovery and invocation routinely land on different replicas:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Replica A (v1)
    participant B as Replica B (v2)
    C->>A: tools/list
    A-->>C: publish_report(report_id), tag: "L1"
    C->>B: tools/call publish_report { report_id }
    Note over B: v2 requires destination<br/>without knownTags, looks like bad args
    B-->>C: CallToolResult (isError: true, missing "destination")
    C->>A: tools/list (refresh)
    A-->>C: publish_report(report_id), tag: "L1"
```

Without a definition reference on `tools/call`, Replica B cannot tell whether the model omitted `destination` against `v2` or prepared a valid call against `v1`, and an L7 router cannot steer the `v1` call to Replica A. Even if the client refreshes `tools/list` after the tool error, hitting Replica A returns the `v1` catalog again. Multi-backend gateways that aggregate independently deployed upstream services hit the same skew whenever a gateway's cached catalog lags or leads the backend executing the call, or when a rollback reverts definitions mid-flight.

### Why TTLs, notifications, and `serverInfo.version` are insufficient

[SEP-2549] (`ttlMs`) and `notifications/*/list_changed` reduce stale reads, but neither binds an invocation to the definition used to build it:

- Clients persist catalogs across process restarts (permitted once [SEP-2567] removed session-scoped list variation) to avoid blocking cold start on `tools/list`, invoking tools optimistically before re-checking freshness.
- Prepared work outlives the client's cache: an agent can construct a `tools/call` against catalog `L1` and pause for human approval while a background notification refreshes the cache to `L2`. Updating the cache does not rewrite the arguments of the pending call, and stamping `L2` onto that call would misrepresent what the user approved.
- Over Streamable HTTP, `subscriptions/listen` is a long-lived stream pinned to a single replica—typically the last connection drained during a deploy while unary RPCs already hit updated replicas—and reconnecting opens a fresh stream with no record of what tags the client held before the disconnect.
- Paginated `tools/list` traversals can straddle a rollout across `cursor` pages, mixing entries from two catalog revisions, while out-of-order responses to concurrent refreshes can overwrite a newer catalog with an older one.
- `Implementation.version` in `serverInfo` identifies server software builds rather than advertised definitions: dynamic, caller-filtered, or gateway-aggregated catalogs change without a binary release, while code releases bump `version` without altering definitions.

## Specification

The normative rules below are self-contained. Paginated caching rules build on [transports-wg#77], which establishes the assembled collection (rather than an individual cursor page) as the cacheable unit. Exact line-by-line diffs against `modelcontextprotocol/modelcontextprotocol` (`draft`) are recorded in [`spec-changes-base-collection-tags.md`](spec-changes-base-collection-tags.md).

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://datatracker.ietf.org/doc/html/bcp14) ([RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119), [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174)).

### Schema Changes

The TypeScript schema (`schema/draft/schema.ts`) adds `TaggedMethod`, `KnownTags`, `StaleTags`, reserved `_meta` properties on requests and results, an `@internal` `TaggedCacheableResult` subtype of `CacheableResult`, and error code `-32030` (`DefinitionTagMismatchError` — provisional code subject to final MCP error-code registry allocation):

```typescript
/**
 * Methods whose cacheable collection or discovery results can carry a
 * definition `tag`. Extension list methods (e.g., `"skills/list"`) are
 * permitted via the open `string & {}` union member.
 */
export type TaggedMethod =
  | "server/discover"
  | "tools/list"
  | "prompts/list"
  | "resources/list"
  | "resources/templates/list"
  | (string & {});

/**
 * Map of discovery or list method names to the opaque definition `tag` values
 * the client used when preparing a request. Each tag MUST be non-empty.
 */
export type KnownTags = {
  [method in TaggedMethod]?: string;
};

/**
 * Map of discovery or list method names whose client-supplied definition tags
 * are out of date. Each value is the outdated tag supplied by the client, or
 * `null` when the client omitted a tag for that method. Servers MUST NOT place
 * their current tag in `StaleTags`.
 */
export type StaleTags = {
  [method in TaggedMethod]?: string | null;
};

export interface RequestMetaObject extends MetaObject {
  // ... existing fields ...
  "io.modelcontextprotocol/knownTags"?: KnownTags;
}

export interface ResultMetaObject extends MetaObject {
  // ... existing fields ...
  "io.modelcontextprotocol/staleTags"?: StaleTags;
}

/**
 * A cacheable discovery or list result that MAY carry an opaque definition `tag`.
 *
 * @internal
 */
export interface TaggedCacheableResult extends CacheableResult {
  /**
   * Opaque string identifying the advertised definition state for this
   * collection or discovery result.
   *
   * @minLength 1
   */
  tag?: string;
}

export interface DiscoverResult extends TaggedCacheableResult { /* ... */ }
export interface ListResourcesResult extends PaginatedResult, TaggedCacheableResult { /* ... */ }
export interface ListResourceTemplatesResult extends PaginatedResult, TaggedCacheableResult { /* ... */ }
export interface ListPromptsResult extends PaginatedResult, TaggedCacheableResult { /* ... */ }
export interface ListToolsResult extends PaginatedResult, TaggedCacheableResult { /* ... */ }

// Unchanged: ReadResourceResult continues to extend CacheableResult and MUST NOT include `tag`.
// export interface ReadResourceResult extends CacheableResult { ... }

export const DEFINITION_TAG_MISMATCH = -32030;

export interface TagMismatchErrorData {
  staleTags: StaleTags;
}

export interface DefinitionTagMismatchError extends Omit<JSONRPCErrorResponse, "error"> {
  error: Error & {
    code: typeof DEFINITION_TAG_MISMATCH;
    data: TagMismatchErrorData;
  };
}
```

```mermaid
classDiagram
    class Result
    class CacheableResult {
        <<@internal>>
        +ttlMs: number
        +cacheScope: "public" | "private"
    }
    class TaggedCacheableResult {
        <<@internal>>
        +tag?: string
    }
    Result <|-- CacheableResult
    CacheableResult <|-- TaggedCacheableResult
    CacheableResult <|-- ReadResourceResult : content (no tag)
    TaggedCacheableResult <|-- DiscoverResult
    TaggedCacheableResult <|-- ListToolsResult
    TaggedCacheableResult <|-- ListPromptsResult
    TaggedCacheableResult <|-- ListResourcesResult
    TaggedCacheableResult <|-- ListResourceTemplatesResult
```

### Collection `tag` Semantics and Coverage

Servers **MAY** include `tag` on `resultType: "complete"` responses for the five core discovery and list methods (`server/discover`, `tools/list`, `prompts/list`, `resources/list`, `resources/templates/list`) and on extension list results that extend `TaggedCacheableResult`. When present, `tag` **MUST** be a non-empty string (`minLength: 1`); servers that do not emit definition tags omit the property rather than sending `null` or `""`. Servers **MUST NOT** include `tag` on `ReadResourceResult` (`resources/read`), which returns resource content rather than a definition collection.

| Method | Result Type | Covered Fields | Excluded Envelope Fields |
| --- | --- | --- | --- |
| `server/discover` | `DiscoverResult` | `supportedVersions`, `capabilities`, `instructions` | `resultType`, `ttlMs`, `cacheScope`, `tag`, result `_meta` |
| `tools/list` | `ListToolsResult` | Every `Tool` entry: `name`, `title`, `description`, `inputSchema`, `outputSchema`, `annotations`, and item-level `_meta` (including `_meta.ui`) | `resultType`, `ttlMs`, `cacheScope`, `tag`, `nextCursor`, result `_meta` |
| `prompts/list` | `ListPromptsResult` | Every `Prompt` entry: `name`, `title`, `description`, `arguments`, and item-level `_meta` | `resultType`, `ttlMs`, `cacheScope`, `tag`, `nextCursor`, result `_meta` |
| `resources/list` | `ListResourcesResult` | Every `Resource` entry: `uri`, `name`, `title`, `description`, `mimeType`, `size`, `annotations`, and item-level `_meta` (including `_meta.ui`) | `resultType`, `ttlMs`, `cacheScope`, `tag`, `nextCursor`, result `_meta` |
| `resources/templates/list` | `ListResourceTemplatesResult` | Every `ResourceTemplate` entry: `uriTemplate`, `name`, `title`, `description`, `mimeType`, `annotations`, and item-level `_meta` | `resultType`, `ttlMs`, `cacheScope`, `tag`, `nextCursor`, result `_meta` |

Clients **MUST** treat `tag` as an opaque string and compare tags solely for exact code-point equality; clients **MUST NOT** parse, sort, or infer version chronology from tag values.

For a given service, method, and effective request context (including authorization, negotiated client capabilities, and request-context selectors), servers **SHOULD** compute `tag` deterministically—such as a cryptographic digest over canonicalized definitions or a shared catalog revision ID—so every replica serving identical definitions produces the same `tag` regardless of transport framing or HTTP content compression. Any change to collection membership, pagination traversal order, or covered entry fields **MUST** produce a different `tag`. Whenever caller identity, scopes, or permissions alter which definitions are visible, servers **MUST** set `cacheScope: "private"` even if individual definitions contain no personally identifiable information.

Definition tags are orthogonal to TTL expiration: `tag` **MUST NOT** extend `ttlMs`. Observing an unchanged `tag` does not reset `t_received` unless the client completes a fresh fetch of the collection.

### Request Tag Pinning (`knownTags`)

Whenever a server supplies a `tag` on a discovery or list response that a client uses to prepare an invocation, the client **MUST** capture those tags at preparation time and include them in `params._meta["io.modelcontextprotocol/knownTags"]`. Two non-invocation requests (`server/discover` and `subscriptions/listen`) **MAY** also carry `knownTags` for proactive cache validation and reconnect catch-up:

| Request Method | Client Requirement | `knownTags` Keys and Server Handling |
| --- | --- | --- |
| `tools/call` | **MUST** when prepared from tagged discovery/list results | `"tools/list"` (when prepared from tagged `tools/list`) and `"server/discover"` (when held). |
| `prompts/get` | **MUST** when prepared from tagged discovery/list results | `"prompts/list"` (when prepared from tagged `prompts/list`) and `"server/discover"` (when held). |
| `resources/read` | **MUST** when prepared from tagged discovery/list results | `"resources/list"` and/or `"resources/templates/list"` for whichever tagged collection(s) supplied the descriptor or URI template used to prepare the read, plus `"server/discover"` when held. Direct `resources/read` calls for URIs obtained outside a tagged list (for example, from user input or tool output) have no known tag for those list methods and omit them. |
| `server/discover` | **MAY** when holding persisted cached tags | Any cached `TaggedMethod` keys. Server **MAY** report mismatched collections in `result._meta["io.modelcontextprotocol/staleTags"]` for single-round-trip startup validation and **MUST NOT** reject `server/discover` with `-32030`. |
| `subscriptions/listen` | **MAY** on stream open or reconnect | Cached list tags for subscribed domains. When a supplied tag differs from the server's current tag for a subscribed notification type, the server (including a stateless replica after a rolling-deploy drain) **SHOULD** emit the corresponding `notifications/*/list_changed` immediately after `notifications/subscriptions/acknowledged` (`notifications/resources/list_changed` covers both `resources/list` and `resources/templates/list`; `server/discover` has no `list_changed` notification). |

Clients **MUST** pin `knownTags` to the prepared call when arguments are constructed—preserving those exact values across human-in-the-loop approval prompts, queuing delays, and retries—and **MUST NOT** overwrite a prepared request's pinned tags if a background refresh updates the client's cache before the request is sent. Clients holding no known tags **SHOULD** omit `io.modelcontextprotocol/knownTags` rather than sending an empty `{}` object.

### Pre-Execution Evaluation, Staleness Hints, and Error Semantics

Servers that enforce definition tags **MUST** complete evaluation of `params._meta["io.modelcontextprotocol/knownTags"]` before returning any primitive-lookup or argument-validation error, and before task creation or any side effects; servers **MAY** consult the target primitive's definition to decide whether a stale tag is compatible with current execution. Verification **MUST** reflect the backend implementation that actually executes the request; a gateway that checks its own cached catalog tag and forwards to an incompatible backend violates this requirement.

| Client `knownTags` vs. Server State | Server Policy | Wire Response | Required Client Action |
| --- | --- | --- | --- |
| All supplied tags match current server definitions (and no required tag is missing) | Honor | Normal JSON-RPC `result` (no `staleTags`) | Process result normally |
| Supplied tag is outdated or omitted, but server determines the call is compatible with current execution | Accept stale | Normal JSON-RPC `result` with `result._meta["io.modelcontextprotocol/staleTags"]` | Process result; **MUST NOT** replay the executed call; invalidate named caches per deduplication rules |
| Supplied tag cannot be honored, or a tag required by server policy was omitted | Reject pre-execution | JSON-RPC error `-32030` (`DefinitionTagMismatchError`) with `error.data.staleTags` | No side effects ran; invalidate named caches, re-fetch definitions, then rebuild call, replan, or surface error |

Servers **MUST** report pre-execution tag rejections as JSON-RPC Protocol Errors with code `-32030` (`DefinitionTagMismatchError`) and **MUST NOT** wrap tag mismatches inside `CallToolResult` with `isError: true`.

Both `result._meta["io.modelcontextprotocol/staleTags"]` and `error.data.staleTags` obey the **tag acquisition invariant**: each key in `staleTags` maps to the **exact outdated tag string supplied by the client** for that method, or `null` if the client omitted a tag for that method. Servers **MUST NOT** place their current tag in `staleTags`; clients acquire valid tags exclusively from discovery and list responses.

Servers that do not enforce definition tags **MUST** ignore unknown method keys and unrecognized tag values in `io.modelcontextprotocol/knownTags` rather than rejecting the request with `-32602` (`Invalid params`). (On Streamable HTTP, structural validity of `knownTags` as a map of non-empty strings is still enforced during `Mcp-Known-Tags` header–body validation.) A server **MUST NOT** return `-32030` in response to a request whose `io.modelcontextprotocol/protocolVersion` predates the protocol version introducing this SEP.

#### Wire Examples

Discovery response advertising a collection tag (`tools/list`):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "complete",
    "tools": [
      {
        "name": "publish_report",
        "description": "Publish a finalized report.",
        "inputSchema": {
          "type": "object",
          "properties": { "report_id": { "type": "string" } },
          "required": ["report_id"]
        }
      }
    ],
    "ttlMs": 300000,
    "cacheScope": "private",
    "tag": "sha256-9f86d081884c7d65"
  }
}
```

Invocation carrying pinned `knownTags` (`tools/call`):

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "publish_report",
    "arguments": { "report_id": "rpt_42" },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2027-XX-XX",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/knownTags": {
        "server/discover": "sha256-4b227777d4dd1fc6",
        "tools/list": "sha256-9f86d081884c7d65"
      }
    }
  }
}
```

Compatible call accepted after an unrelated tool was added to `tools/list` (executed once; client refreshes cache in background without replaying):

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "content": [{ "type": "text", "text": "Published rpt_42." }],
    "isError": false,
    "_meta": {
      "io.modelcontextprotocol/staleTags": {
        "tools/list": "sha256-9f86d081884c7d65"
      }
    }
  }
}
```

Incompatible call rejected before execution (`publish_report` now requires `destination`, while `server/discover` was omitted when required by server policy):

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "error": {
    "code": -32030,
    "message": "Definition tag mismatch for tools/list, server/discover",
    "data": {
      "staleTags": {
        "tools/list": "sha256-9f86d081884c7d65",
        "server/discover": null
      }
    }
  }
}
```

### Cache Invalidation, Concurrent Calls, and Pagination

Receiving `result._meta["io.modelcontextprotocol/staleTags"]` or `-32030` (`DefinitionTagMismatchError`) immediately invalidates the client's cached collection for each method present in `staleTags`, even if `ttlMs` has not elapsed.

When multiple requests prepared from the same cached catalog are in flight concurrently, clients **SHOULD** deduplicate refreshes using the values echoed in `staleTags`:

1. If `staleTags[method]` is a non-`null` string `T`, invalidate and re-fetch `method` only if the local cache entry for `method` still holds `tag === T`. If an earlier refresh has already replaced `T`, ignore the superseded hint.
2. If `staleTags[method]` is `null`, re-fetch `method` only if no refresh of `method` has completed since the originating request was prepared.

Because opaque tags have no ordering and responses from replicas in a rolling deploy can arrive out of order, clients **SHOULD** serialize or single-flight refreshes per cache key so a delayed response from an earlier refresh cannot overwrite a completed later refresh.

Clients **MUST** bound automatic `-32030` refresh-and-reprepare loops per operation: if refreshing a stale collection returns the exact `tag` just reported in `staleTags` (or still omits `tag` when `staleTags` reported `null`), or after a bounded attempt limit (for example, at most two retries), the client **MUST** stop retrying automatically and surface the mismatch rather than looping against a split rollout.

For paginated list endpoints (`tools/list`, `prompts/list`, `resources/list`, `resources/templates/list`, and paginated extension lists):

- Consistent with [transports-wg#77], the cacheable and tagged unit is the complete assembled collection across all pages. Clients **MUST NOT** cache individual cursor pages or re-fetch an expired page by `cursor`; any expiry or invalidation requires re-fetching from page 1 without `cursor`.
- When a server includes `tag` on a paginated list response, every page of a consistent traversal **MUST** carry the identical `tag` string, and the server **MUST** maintain a consistent item traversal order for a given `tag` so equal tags across pages cannot mask skipped or duplicated items.
- If any continuation page (`cursor` present) returns a `tag` that differs from page 1's `tag`—or omits `tag` when page 1 included one, or includes `tag` when page 1 omitted it—the client **MUST** discard all pages accumulated in that traversal and restart from page 1 without `cursor`. Clients **MUST** bound automatic pagination restarts (for example, at most two restarts per fetch) to prevent retry loops during an active rollout.

### Multi Round-Trip Requests (MRTR)

Under [SEP-2322], `tools/call`, `prompts/get`, and `resources/read` may return `InputRequiredResult` (`resultType: "input_required"`) with an opaque `requestState` token that the client echoes alongside `inputResponses` on a follow-up request:

- Clients retrying an MRTR exchange with `inputResponses` and/or `requestState` **MUST** echo the exact pinned `io.modelcontextprotocol/knownTags` sent on the initial request, even if a background refresh updated the client's cache while waiting for user or model input.
- If `InputRequiredResult._meta` contains `io.modelcontextprotocol/staleTags`, the client **MUST NOT** abort the in-progress MRTR exchange; it marks the named caches stale separately (subject to concurrent-request deduplication).
- Servers enforcing definition tags **SHOULD** bind the honored definition state (or accepted `knownTags`) inside the integrity-protected `requestState` payload and verify it on retry, returning `-32030` (`DefinitionTagMismatchError`) before side effects if definitions changed incompatibly between round trips.
- If a retry fails with `-32030`, the client **MUST** discard `requestState`, refresh the stale collections, and re-prepare the operation from scratch rather than re-sending the stale `requestState`.

### Streamable HTTP Binding (`Mcp-Known-Tags`)

When sending a Streamable HTTP request whose `params._meta["io.modelcontextprotocol/knownTags"]` contains one or more entries, the client **MUST** mirror that map in the `Mcp-Known-Tags` HTTP request header so L7 load balancers, rollout routers, and API gateways can steer requests to a replica serving matching definitions without parsing JSON-RPC bodies. When `knownTags` is absent or empty (`{}`), the client **MUST NOT** include `Mcp-Known-Tags`.

#### Header Syntax and Value Encoding

`Mcp-Known-Tags` is a comma-separated list of `<method>=<encoded-tag>` members:

```abnf
Mcp-Known-Tags  = member *( OWS "," OWS member )
member          = method-key "=" encoded-tag
method-key      = 1*safe-char
encoded-tag     = 1*safe-char / base64-sentinel
base64-sentinel = "=?base64?" 1*( ALPHA / DIGIT / "+" / "/" ) *2"=" "?="
safe-char       = %x21 / %x23-2B / %x2D-3C / %x3E-5B / %x5D-7E ; visible ASCII except '"' (0x22), "," (0x2C), "=" (0x3D), "\" (0x5C)
```

Each `<encoded-tag>` uses literal ASCII when the tag consists solely of visible ASCII characters (`0x21`–`0x7E`) excluding `"` (`0x22`), `,` (`0x2C`), `=` (`0x3D`), and `\` (`0x5C`) and does not start with `=?base64?` and end with `?=`. Any tag containing `"`, `,`, `=`, `\`, whitespace (`0x20`, `0x09`), control characters, non-ASCII UTF-8 bytes, or matching the `=?base64?...?=` sentinel pattern **MUST** be encoded using the existing Streamable HTTP Base64 sentinel format (`=?base64?{Base64EncodedValue}?=`, standard RFC 4648 Base64 over UTF-8 bytes with lowercase markers). Per [RFC 9110 §5.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-5.3) and [§5.6.1](https://www.rfc-editor.org/rfc/rfc9110.html#section-5.6.1), recipients combine multiple `Mcp-Known-Tags` header lines with `,` before parsing and ignore empty list elements (such as trailing commas). Parsers split each non-empty member on its first `=` (`0x3D`) so `=` characters inside `=?base64?...?=` sentinels and Base64 padding remain part of `<encoded-tag>`. Extension list methods participating in `Mcp-Known-Tags` **MUST** use `<method-key>` names composed solely of `<safe-char>`. After combining header lines, duplicate method keys, empty keys, or empty tag values are malformed (`400 Bad Request` / `-32020`).

```http
POST /mcp HTTP/1.1
Host: mcp.example.com
Content-Type: application/json
MCP-Protocol-Version: 2027-XX-XX
Mcp-Method: tools/call
Mcp-Name: publish_report
Mcp-Known-Tags: server/discover=sha256-4b227777d4dd1fc6, tools/list==?base64?djI6dG9vbHM9MSx1aT0x?=

{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "publish_report",
    "arguments": { "report_id": "rpt_42" },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2027-XX-XX",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/knownTags": {
        "server/discover": "sha256-4b227777d4dd1fc6",
        "tools/list": "v2:tools=1,ui=1"
      }
    }
  }
}
```

#### HTTP Server Validation Order and Status Codes

Servers processing Streamable HTTP requests **MUST** decode `Mcp-Known-Tags` and verify exact map equivalence against `params._meta["io.modelcontextprotocol/knownTags"]`—rejecting requests where `Mcp-Known-Tags` is malformed, where `Mcp-Known-Tags` is present alongside an absent or empty `knownTags`, or where `Mcp-Known-Tags` is omitted alongside a non-empty `knownTags`—with HTTP `400 Bad Request` and JSON-RPC error `-32020` (`HeaderMismatch`).

When a server enforces both Streamable HTTP header validation ([SEP-2243]) and definition tags, it **MUST** evaluate incoming requests in three ordered stages:

1. **Standard transport headers, request envelope, and required `_meta`** (`MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, `Mcp-Known-Tags` header–body equivalence, required `_meta` fields, and client capability checks), returning HTTP `400 Bad Request` with `-32020` (`HeaderMismatch`), `-32022` (`UnsupportedProtocolVersion`), `-32021` (`MissingRequiredClientCapability`), or `-32602` (`Invalid params`) on failure.
2. **Definition tags** (`params._meta["io.modelcontextprotocol/knownTags"]`), returning HTTP `200 OK` or `409 Conflict` with a JSON-RPC `DefinitionTagMismatchError` (`-32030`) body on failure. Servers **MUST NOT** return HTTP `400 Bad Request` for `-32030`.
3. **Tool-derived `x-mcp-header` (`Mcp-Param-{Name}`) headers and per-method request processing**, returning HTTP `400 Bad Request` with `-32020` (`HeaderMismatch`) on `Mcp-Param-*` mismatch, followed by normal method execution and error reporting (such as `CallToolResult` with `isError: true` for invalid tool arguments, or `-32602` for invalid `prompts/get` arguments).

Running stage 2 before stage 3 guarantees that when a tool adds or renames an `x-mcp-header` property in `inputSchema`, a caller holding the prior tool definition receives `-32030` (`DefinitionTagMismatch`) rather than a misleading `-32020` (`HeaderMismatch`). Prohibiting `400 Bad Request` on stage 2 prevents clients performing modern-to-legacy fallback probing from mistaking a definition mismatch for a transport/header rejection. No HTTP response header is defined for `tag` because Streamable HTTP responses may stream over `text/event-stream` after status and headers are committed or span multiple paginated requests.

### Extension Intersections

`TaggedMethod` includes `(string & {})` so extension collection endpoints—such as `skills/list` (`ListSkillsResult` in `ext-skills`)—can extend `TaggedCacheableResult` and participate in `knownTags`, `staleTags`, and `Mcp-Known-Tags` without core schema changes. Content or parameterized extension results (`GetSkillResult`, `ReadResourceDirectoryResult`) remain on `CacheableResult` without `tag`, and per-file `SkillResource.digest` verification continues to govern skill file reads on `resources/read`.

For UI apps (`ext-apps`), item-level `_meta` (including `Tool._meta.ui` and `Resource._meta.ui`) is covered by the collection `tag`; hosts forwarding `tools/call` on behalf of an app view **SHOULD** attach the pinned `knownTags` from discovery. For task-augmented calls (`ext-tasks`), servers **MUST** evaluate `knownTags` synchronously before spawning a task (returning `-32030` without creating a task on rejection, or attaching `staleTags` to `CreateTaskResult._meta` when accepting); subsequent `tasks/get`, `tasks/update`, and `tasks/cancel` calls act on an already-accepted `taskId` and **MUST NOT** be rejected due to later `tools/list` tag drift, transitioning to `status: "failed"` with `-32030` in `FailedTask.error` only if a draining server cannot finish execution. Where request-context extensions such as `experimental-ext-variants` (`io.modelcontextprotocol/server-variant`) partition catalogs per request, both client cache keys and server `tag` computation **MUST** be partitioned by the effective variant.

## Rationale

### Collection Granularity

Collection-level tags are the minimal complete primitive for drift detection: one optional string per list or discovery response adds negligible discovery payload, requires `O(1)` client pinning and server comparison per call, and naturally covers catalog-wide state that has no individual primitive entry—empty lists, cross-page cursor consistency, item removals, and `server/discover` `instructions`. The trade-off is blast radius in large or multi-backend catalogs: editing one tool out of 5,000 changes the `tools/list` tag for callers of all 4,999 unchanged tools unless the server maintains a lightweight compatibility index across recent collection tags. Per-primitive tags can address that blast radius as an additive layer, but are omitted here to keep the base mechanism small and self-contained.

### Optional, Non-Null, Non-Empty `tag` on `TaggedCacheableResult`

Unlike `ttlMs`—where `0` has well-defined "immediately stale" semantics—`tag` has no valid dummy value. Making `tag` required would push simple or dynamic servers into emitting constant placeholder strings (such as `"default"` or `"1"`), actively masking real definition changes. Omitting `tag` cleanly signals that a server does not publish definition identifiers. Typing `tag` as `string` (`@minLength 1`) rather than `string | null` matches MCP `schema.ts` conventions (`nextCursor`, `instructions`), prevents empty-string ambiguity in `Mcp-Known-Tags` serialization, and reserves `null` in `StaleTags` (`{ [method]?: string | null }`) strictly to mean "the client omitted a tag for this method." Introducing `@internal TaggedCacheableResult extends CacheableResult` keeps `tag` out of `ReadResourceResult`'s generated JSON Schema while preserving `CacheableResult` inheritance for content-returning results.

### Mandatory Client Echo vs. Server Enforcement Policy

Publication, client echoing, and enforcement have asymmetric responsibilities. If echoing supplied tags were optional for conforming clients, neither rollout routers nor enforcing servers could rely on `knownTags` being present even among upgraded peers, forcing an extra capability-negotiation flag. Requiring clients to pin and return `knownTags` whenever a server publishes `tag` on the discovery/list responses used to prepare a call makes server opt-in unilateral: a static server omits `tag` at zero cost; a gateway or canary deployment publishes `tag` and routes on `Mcp-Known-Tags` while accepting stale calls with `staleTags`; and a safety-critical service enforces strict pre-execution `-32030` checks.

### Tag Acquisition Invariant (`staleTags` Carries Old Tag, Never New Tag)

Returning the server's new tag inside `staleTags` or `-32030` error payloads would invite buggy clients to copy the new tag into the rejected request and retry immediately—bypassing updated descriptions, new confirmation dialogs in `_meta.ui`, and unit changes. Echoing only the client's outdated tag (or `null`) forces clients to read updated definitions via `*/list` or `server/discover` before constructing new calls, while simultaneously giving clients an exact compare-and-invalidate token (`cached.tag === staleTags[method]`) to suppress duplicate refreshes across parallel calls in flight.

### Streamable HTTP Request Mirroring vs. HTTP `ETag`

Mirroring `knownTags` into `Mcp-Known-Tags` follows the same L7 routing architecture as [SEP-2243] (`Mcp-Method`, `Mcp-Name`, `Mcp-Param-*`): Envoy, NGINX, or cloud application load balancers can route in-flight `v1` calls to draining `v1` pods using header match rules without buffering and parsing JSON-RPC request bodies, while origin validation (`-32020 HeaderMismatch`) prevents header–body desynchronization.

HTTP `ETag` / `If-Match` ([RFC 9110 §13.1](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1)) was rejected as the wire mechanism for four reasons:

1. MCP runs over `stdio` and custom transports that have no HTTP headers; preconditions must live in the JSON-RPC `_meta` layer first.
2. An HTTP `ETag` identifies a selected HTTP representation (such as a single compressed cursor page of `POST /mcp`), whereas an invocation depends conjunctively on logical MCP collections (`tools/list` *and* `server/discover`) that were fetched on earlier RPCs.
3. Standard HTTP middleware (such as Apache `mod_deflate` or file-inode ETag generators) mutates or weakens `ETag` headers across compression encodings and replicas, breaking cross-replica equality.
4. `If-Match` failure returns `412 Precondition Failed` without structured per-method `staleTags` data distinguishing which collection drifted or supporting advisory `accept-stale` execution.

## Backward Compatibility

This proposal is additive and requires no capability flag. Against an older server that omits `tag`, an upgraded client has no tags to pin and omits both `knownTags` and `Mcp-Known-Tags`. If a client carrying persisted tags from an earlier deployment sends `knownTags` on `server/discover` or `subscriptions/listen`, older servers permit unknown keys on `RequestMetaObject` and ignore unrecognized `Mcp-Known-Tags` HTTP headers per RFC 9110; upgraded servers that do not enforce tags MUST likewise ignore unknown method keys and unrecognized tag values in `knownTags` rather than returning `-32602`.

Against an older client, an upgraded server's `tag` field is ignored via `[key: string]: unknown` on `Result`, and incoming invocations omit `knownTags`. Servers MUST NOT return `-32030` (`DefinitionTagMismatchError`) when `io.modelcontextprotocol/protocolVersion` predates the protocol revision introducing this SEP, falling back instead to their untagged compatibility policy and each method's normal error reporting. On Streamable HTTP, restricting `-32030` to HTTP `200 OK` or `409 Conflict` (never `400 Bad Request`) preserves modern-to-legacy version probing, which treats `400` as a transport/header/version error.

## Security Implications

### Confirmation UI and Annotation Bypass

Changes to `Tool._meta.ui` (confirmation dialogs, visibility rules, CSP declarations) or `Tool.annotations` (`destructiveHint`, `readOnlyHint`) alter host safety gates without changing `inputSchema`. Servers publishing collection tags MUST include item-level `_meta` and `annotations` in `tag` computation, and servers gating destructive actions on client-rendered confirmation UI SHOULD reject calls carrying stale or missing `tools/list` tags with `-32030` before execution.

### Cross-Tenant Cache and Tag Isolation

When a server filters `tools/list`, `prompts/list`, or `resources/list` by caller authorization, a collection `tag` encodes which primitives that principal can see. Servers MUST set `cacheScope: "private"` whenever visibility varies by caller so shared proxies do not leak filtered catalogs or tags across principals, and MUST still enforce caller authorization on every invocation regardless of tag match. Because `staleTags` never contains the server's current tag, unauthenticated or lower-privileged callers probing `knownTags` cannot extract current catalog tags from error responses. Because a match-versus-mismatch response can still confirm a guessed tag, servers publishing `cacheScope: "private"` collections SHOULD use keyed or high-entropy tags rather than guessable sequential counters.

### Header–Body Desynchronization on Streamable HTTP

If an L7 router steers requests using `Mcp-Known-Tags` while the MCP server evaluates `params._meta["io.modelcontextprotocol/knownTags"]` without cross-checking the header, a crafted request could route to a legacy replica via one header tag while supplying a different body tag. Mandatory equivalence validation between decoded `Mcp-Known-Tags` and `params._meta["io.modelcontextprotocol/knownTags"]` (`400 Bad Request` / `-32020 HeaderMismatch`) closes this split-brain vector. Intermediaries enforcing routing or policy on `Mcp-Known-Tags` SHOULD verify that `MCP-Protocol-Version` indicates a protocol version requiring header–body validation.

### Multi Round-Trip State Binding

In MRTR flows, a server that pauses for user input under definition `L1` and resumes on a replica running incompatible definition `L2` could misapply user input collected for `L1`'s prompt or schema. Binding the accepted `knownTags` inside integrity-protected `requestState` and verifying compatibility before executing the resumed action prevents cross-revision state confusion.

## Reference Implementation

Working client and server implementations of collection-level definition tags are merged in two open-source codebases:

- **Client — [`evalstate/fast-agent`](https://github.com/evalstate/fast-agent)** ([PR #1143](https://github.com/evalstate/fast-agent/pull/1143), [PR #1144](https://github.com/evalstate/fast-agent/pull/1144)): Persists tagged `tools/list` catalogs in a salted disk cache for zero-round-trip startup, pins `knownTags` per prepared turn via context-local state (`PreparedToolTagContext`) so background refreshes and human-approval pauses cannot overwrite in-flight calls, refreshes without replaying on `staleTags` hints, and invalidates/replans on pre-execution tag mismatch errors.
- **Server — [`huggingface/hf-mcp-server`](https://github.com/huggingface/hf-mcp-server)** ([PR #266](https://github.com/huggingface/hf-mcp-server/pull/266)–[PR #271](https://github.com/huggingface/hf-mcp-server/pull/271)): Computes deterministic SHA-256 collection tags over canonicalized `tools/list`, `server/discover`, and `skills/list` payloads, memoizes tags per caller/header selection on stateless HTTP, and supports `reject`, `accept-stale`, and `ignore` enforcement policies. (Prior to upstream SDK schema regeneration, both prototypes also mirror `tag` under `_meta["io.modelcontextprotocol/tag"]` so strict response parsers retain tags.)

### Conformance Test Plan (`sep-XXXX.yaml`)

Per [SEP-2484](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2484), transitioning from `Accepted` to `Final` requires client and server scenarios in `modelcontextprotocol/conformance` with a `sep-XXXX.yaml` traceability manifest covering:

| Check ID | Role | Requirement Verified |
| --- | --- | --- |
| `tag-format-and-read-exclusion` | Server | `TaggedCacheableResult` endpoints emit non-empty string `tag` (or omit it); `resources/read` (`ReadResourceResult`) omits `tag`; caller-filtered lists set `cacheScope: "private"`. |
| `client-pin-known-tags` | Client | Client captures `tag` from `server/discover`, `tools/list`, `prompts/list`, `resources/list`, and `resources/templates/list`, sends `io.modelcontextprotocol/knownTags` on invocations, and preserves pinned tags when a background refresh updates the cache before transmission. |
| `client-direct-resource-read` | Client | Direct `resources/read` for an un-listed URI omits `resources/list` and `resources/templates/list` from `knownTags` when neither list was used to prepare the read. |
| `server-reject-pre-execution` | Server | Stale or missing required `knownTags` returns JSON-RPC `-32030` (`DefinitionTagMismatchError`) before lookup, schema validation, and side effects (never `CallToolResult` with `isError: true`), echoing only client tags or `null` in `error.data.staleTags`. |
| `accept-stale-no-replay` | Client & Server | Compatible stale call executes once with `result._meta["io.modelcontextprotocol/staleTags"]` (never containing the server's current tag); client does not replay the call, deduplicates concurrent refreshes when `cached.tag !== staleTag`, and does not extend `ttlMs` without a fresh fetch. |
| `pagination-tag-consistency` | Client & Server | Server emits identical `tag` and stable order across cursor pages; when page 2 changes `tag` (or toggles presence), client discards page 1 and restarts without `cursor` within a bounded retry limit. |
| `mrtr-pinned-tag-retry` | Client & Server | Client echoes original pinned `knownTags` on MRTR retry with `inputResponses`/`requestState`, continues exchange on `InputRequiredResult._meta.staleTags`, and discards `requestState` if retry fails with `-32030`. |
| `discover-and-subscribe-catchup` | Server | `server/discover` with `knownTags` returns `staleTags` without ever rejecting with `-32030`; `subscriptions/listen` with stale `knownTags` emits `notifications/*/list_changed` after `notifications/subscriptions/acknowledged`. |
| `http-known-tags-and-ordering` | Client & Server | Client mirrors non-empty `knownTags` in `Mcp-Known-Tags` (using `=?base64?...?=` for `,`, `=`, whitespace, non-ASCII, and sentinel literals) and omits the header when empty; server enforces stage order: `Mcp-Known-Tags` mismatch -> `400`/`-32020`, stale tag -> `200` or `409`/`-32030` (never `400`), then `Mcp-Param-*` -> `400`/`-32020`. |
| `backward-compat-version-guard` | Server | Non-enforcing server ignores unknown/malformed `knownTags` without `-32602`; enforcing server never returns `-32030` when `io.modelcontextprotocol/protocolVersion` predates this SEP. |
