# SEP-XXXX: Primitive Definition Tags

- **Status**: Draft
- **Type**: Standards Track
- **Created**: 2026-12-08
- **Author(s)**: Shaun Smith (@evalstate), Kurtis Van Gent (@kurtisvg), Sam Morrow (@SamMorrowDrums)
- **Sponsor**: None
- **PR**: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/XXXX
- **Prerequisites**: [transports-wg#77] (Collection-Level Caching for Paginated List Results)
- **Related**: [SEP-2243] (HTTP Standardization), [SEP-2322] (Multi Round-Trip Requests), [SEP-2549] (TTL for List Results), [SEP-2567] (Sessionless MCP)

## Abstract

This SEP adds optional per-primitive definition tags directly to leaf MCP descriptors—`Tool`, `Prompt`, `Resource`, and `ResourceTemplate`, plus extension leaf descriptors that opt in—so servers and clients can detect definition drift between discovery and invocation without adding collection-level envelope tags. Collection and content result types (`DiscoverResult`, `ListToolsResult`, `ListPromptsResult`, `ListResourcesResult`, `ListResourceTemplatesResult`, and `ReadResourceResult`) as well as `BaseMetadata`, `PromptArgument`, and `ResourceContents` remain unchanged and do not carry `tag`.

Whenever a client prepares `tools/call`, `prompts/get`, `resources/read`, or a multi-round-trip retry from a tagged descriptor, it pins that descriptor's `tag` at preparation time and sends it in `params._meta["io.modelcontextprotocol/primitiveTag"]` (`O(1)` per call). On Streamable HTTP, clients mirror `primitiveTag` in the singleton `Mcp-Primitive-Tag` request header. Enforcing servers evaluate `primitiveTag` before returning lookup or validation errors and before side effects: compatible calls execute once and may return `result._meta["io.modelcontextprotocol/stale"]` (`{ methods, tag }`, naming the list/discovery methods to re-fetch and echoing only the client's outdated `primitiveTag` or `null`) to trigger a deduplicated background refresh without replay, while incompatible calls fail before execution with JSON-RPC error `-32030` (`DefinitionTagMismatchError`). Although clients treat every `tag` as an opaque string, servers may compose structured tags (such as `<catalog-rev>:<primitive-rev>`) to distinguish catalog-membership or instruction drift from isolated primitive edits in `O(1)` without retaining catalog history.

[SEP-2243]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2243
[SEP-2322]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2322
[SEP-2549]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2549
[SEP-2567]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2567
[transports-wg#77]: https://github.com/modelcontextprotocol/transports-wg/pull/77

## Motivation

### Drift that passes schema validation

MCP servers update tools, prompts, resource templates, and server instructions while clients still hold earlier definitions. Input schema validation catches only structural argument mismatches; it cannot detect changes in semantics, UI requirements, output contracts, or cross-tool conventions:

1. Suppose `combine(a, b)` changes from returning `a + b` to returning `a - b` with the same parameter schema. A client invoking `combine(10, 4)` from a cached definition passes validation and receives `6` instead of `14`.
2. Suppose `charge(amount)` changes `_meta.ui.visibility` / `_meta.ui.resourceUri` or marks `annotations.destructiveHint: true` without changing its input schema. A client holding the prior definition invokes `charge(50)` without applying the updated host safety gate, and the server cannot tell from the request that the gate was skipped.
3. Suppose `get_price(item)` continues returning dollars (`5`) while `charge(amount)` switches from dollars to cents, or a server updates `server/discover` `instructions` changing unit or ordering conventions across tools. Both calls validate individually, yet `charge(5)` bills `$0.05` instead of `$5.00`.
4. If a tool changes its `outputSchema`, input validation succeeds, side effects run, and the client rejects `structuredContent` only after execution has already occurred. Prompts gaining required arguments and resource templates changing URI structure (for example, `reports://{report_id}` to `reports://{workspace}/{report_id}`) fail the same way when submitted after discovery.

### Rolling deployments, large catalogs, and multi-backend gateways

During a rolling update behind a shared endpoint, discovery and invocation routinely land on different replicas:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Replica A (v1)
    participant B as Replica B (v2)
    C->>A: tools/list
    A-->>C: search (tag: "S1"), publish_report (tag: "P1")
    C->>B: tools/call publish_report { report_id }
    Note over B: v2 requires destination<br/>without primitiveTag, looks like bad args
    B-->>C: CallToolResult (isError: true, missing "destination")
    C->>A: tools/list (refresh)
    A-->>C: search (tag: "S1"), publish_report (tag: "P1")
```

Without a definition reference on `tools/call`, Replica B cannot tell whether the model omitted `destination` against `v2` or prepared a valid call against `v1`, and an L7 router cannot steer the `v1` call to Replica A. Even if the client refreshes `tools/list` after the tool error, hitting Replica A returns the `v1` catalog again.

Versioning entire list collections with a single collection tag creates the opposite problem at scale. On a server exposing 5,000 tools, filtering catalogs per caller, or aggregating multiple independently deployed upstream backends, a single collection tag rotates whenever *any* tool changes or an upstream backend adds an unrelated tool: Replica B cannot tell that an untouched tool (`search`) is still safe to execute without retaining historical catalog snapshots or per-caller diffs, and editing one tool in place invalidates callers of all 4,999 unaffected tools.

Placing `tag` directly on leaf descriptors binds each invocation to the exact `Tool`, `Prompt`, `Resource`, or `ResourceTemplate` definition used to prepare it (`O(1)` per call). Stateless replicas verify unchanged primitives by direct comparison (`S1 == S1`), isolated edits (`P1 -> P2`) create zero churn for callers of untouched primitives, and servers that also want catalog-membership or cross-tool drift detection can prepend a server-managed prefix (`L1:S1 -> L2:S1`) without introducing a second collection-tag layer on the wire.

### Why TTLs, notifications, and `serverInfo.version` are insufficient

[SEP-2549] (`ttlMs`) and `notifications/*/list_changed` reduce stale reads, but neither binds an invocation to the definition used to build it:

- Clients persist catalogs across process restarts (permitted once [SEP-2567] removed session-scoped list variation) to avoid blocking cold start on `tools/list`, invoking tools optimistically before re-checking freshness.
- Prepared work outlives the client's cache: an agent can construct a `tools/call` against definition `P1` and pause for human approval while a background notification refreshes the cache to `P2`. Updating the cache does not rewrite the arguments of the pending call, and stamping `P2` onto that call would misrepresent what the user approved.
- Over Streamable HTTP, `subscriptions/listen` is a long-lived stream pinned to a single replica—typically the last connection drained during a deploy while unary RPCs already hit updated replicas.
- Paginated `tools/list` traversals without snapshot cursors or out-of-order responses to concurrent refreshes can leave a client holding stale descriptors unless each invocation carries the `primitiveTag` of the definition actually used.
- `Implementation.version` in `serverInfo` identifies server software builds rather than advertised definitions: dynamic, caller-filtered, or gateway-aggregated catalogs change without a binary release, while code releases bump `version` without altering definitions.

## Specification

The normative rules below are self-contained. Collection caching rules for paginated list endpoints build on [transports-wg#77], which establishes the complete assembled collection (rather than an individual cursor page) as the cacheable unit.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://datatracker.ietf.org/doc/html/bcp14) ([RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119), [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174)).

### Schema Changes

The TypeScript schema (`schema/draft/schema.ts`) adds `StaleHint`, reserved `_meta` properties on requests and results, optional `tag` fields on leaf descriptors (`Tool`, `Prompt`, `Resource`, and `ResourceTemplate`), and error code `-32030` (`DefinitionTagMismatchError` — provisional code subject to final MCP error-code registry allocation):

```typescript
/**
 * Identifies the discovery or list methods a client should re-fetch, along
 * with the outdated `primitiveTag` supplied by the client (or `null` if
 * omitted). Servers MUST NOT place their current tag in `tag`.
 */
export interface StaleHint {
  /** @minItems 1 */
  methods: string[];
  tag: string | null;
}

export interface RequestMetaObject extends MetaObject {
  // ... existing fields ...
  /**
   * @minLength 1
   * @maxLength 256
   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
   */
  "io.modelcontextprotocol/primitiveTag"?: string;
}

export interface ResultMetaObject extends MetaObject {
  // ... existing fields ...
  "io.modelcontextprotocol/stale"?: StaleHint;
}

export interface Tool extends BaseMetadata, Icons {
  // ... existing fields ...
  /**
   * @minLength 1
   * @maxLength 256
   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
   */
  tag?: string;
  _meta?: MetaObject;
}

export interface Prompt extends BaseMetadata, Icons {
  // ... existing fields ...
  /**
   * @minLength 1
   * @maxLength 256
   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
   */
  tag?: string;
  _meta?: MetaObject;
}

export interface Resource extends BaseMetadata, Icons {
  // ... existing fields ...
  /**
   * @minLength 1
   * @maxLength 256
   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
   */
  tag?: string;
  _meta?: MetaObject;
}

export interface ResourceTemplate extends BaseMetadata, Icons {
  // ... existing fields ...
  /**
   * @minLength 1
   * @maxLength 256
   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
   */
  tag?: string;
  _meta?: MetaObject;
}

// Unchanged: DiscoverResult, ListToolsResult, ListPromptsResult,
// ListResourcesResult, ListResourceTemplatesResult, ReadResourceResult,
// BaseMetadata, PromptArgument, and ResourceContents MUST NOT include `tag`.

export const DEFINITION_TAG_MISMATCH = -32030;

/**
 * Structured `error.data` payload for `DefinitionTagMismatchError`.
 */
export interface TagMismatchErrorData {
  stale: StaleHint;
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
    Result <|-- CacheableResult
    CacheableResult <|-- DiscoverResult : no tag
    CacheableResult <|-- ReadResourceResult : no tag
    CacheableResult <|-- ListToolsResult : no tag
    CacheableResult <|-- ListPromptsResult : no tag
    CacheableResult <|-- ListResourcesResult : no tag
    CacheableResult <|-- ListResourceTemplatesResult : no tag
    class Tool {
        +tag?: string
    }
    class Prompt {
        +tag?: string
    }
    class Resource {
        +tag?: string
    }
    class ResourceTemplate {
        +tag?: string
    }
    ListToolsResult *-- Tool : tools
    ListPromptsResult *-- Prompt : prompts
    ListResourcesResult *-- Resource : resources
    ListResourceTemplatesResult *-- ResourceTemplate : resourceTemplates
```

### Tag Semantics, Coverage, and Server-Side Compound Tags

#### Leaf Descriptor `tag` Coverage

Servers **MAY** include `tag` on individual `Tool`, `Prompt`, `Resource`, and `ResourceTemplate` descriptors (and on extension leaf descriptors that opt into this specification). This SEP does not define `tag` on result envelopes (`DiscoverResult`, `List*Result`, `ReadResourceResult`) or on `BaseMetadata`, `PromptArgument`, or `ResourceContents`.

| Descriptor Type | List Method | Covered Descriptor Fields | Excluded Fields |
| --- | --- | --- | --- |
| `Tool` | `tools/list` | `name`, `title`, `description`, `inputSchema`, `outputSchema`, `annotations`, and item-level `_meta` (including `_meta.ui`) | `Tool.tag`, `icons` |
| `Prompt` | `prompts/list` | `name`, `title`, `description`, `arguments` (all `PromptArgument` entries), and item-level `_meta` | `Prompt.tag`, `icons` |
| `Resource` | `resources/list` | `uri`, `name`, `title`, `description`, `mimeType`, `annotations` (excluding `lastModified`), and item-level `_meta` (including `_meta.ui`) — descriptor metadata only, not dynamic `resources/read` payloads | `Resource.tag`, `size`, `annotations.lastModified`, `icons` |
| `ResourceTemplate` | `resources/templates/list` | `uriTemplate`, `name`, `title`, `description`, `mimeType`, `annotations` (excluding `lastModified`), and item-level `_meta` | `ResourceTemplate.tag`, `annotations.lastModified`, `icons` |

Any change to any covered field of a tagged descriptor **MUST** produce a different `tag` for that descriptor.

#### Opacity, Determinism, Scope, and TTL Orthogonality

When present, `tag` **MUST** be a 1–256 character ASCII token matching `^[A-Za-z0-9._~:+/=-]{1,256}$`; servers that do not emit tags omit the property rather than sending `null` or `""`. Clients **MUST** treat every `tag` value as an opaque string and compare tags solely for exact byte/ASCII equality; clients **MUST NOT** parse prefixes, suffixes, or delimiters, and **MUST NOT** sort or infer version chronology from tag values.

For a given service, primitive, and effective request context (including authorization and request-context selectors), servers **SHOULD** compute `tag` deterministically—such as a cryptographic digest over canonicalized definitions or a structured server revision string—so every replica serving identical definitions produces the same `tag` regardless of transport framing or HTTP content compression. Servers computing cryptographic digests over descriptors **SHOULD** use deterministic canonical JSON serialization (such as [RFC 8785 JCS](https://www.rfc-editor.org/rfc/rfc8785.html)) and normalize omitted versus empty `_meta` objects so minor SDK serialization differences do not rotate tags mid-deploy. Whenever caller identity, scopes, or permissions alter which definitions are visible or how a descriptor is shaped, servers **MUST** set `cacheScope: "private"` on the enclosing list response even if individual definitions contain no personally identifiable information. Because `io.modelcontextprotocol/clientCapabilities` is carried per request rather than negotiated per session, clients **SHOULD** send consistent `clientCapabilities` between discovery (`*/list`) and invocation requests (and servers SHOULD avoid varying `tag` on request-only capabilities where possible) to avoid spurious tag mismatches; broader cross-request capability consistency is left to a future SEP.

Definition tags are orthogonal to TTL expiration: `tag` values **MUST NOT** extend `ttlMs`. Observing an unchanged `tag` does not reset `t_received` unless the client completes a fresh fetch of the enclosing collection.

#### Pure Per-Primitive vs. Server-Side Compound Tags *(Non-Normative Implementation Pattern)*

Because clients treat `tag` as opaque and servers control both tag generation and `primitiveTag` evaluation, servers **MAY** use either pure per-primitive tags or server-structured **compound tags** (for example, `<prefix>:<suffix>` or `<prefix>-<suffix>`) without any change to the wire schema:

- **Pure per-primitive mode (`P1`):** The server computes each descriptor's `tag` solely from that descriptor's canonicalized fields (plus an optional group token when a subset of primitives shares coupled conventions such as currency units). Editing `publish_report` rotates `P1 -> P2` while untouched `search` keeps `S1` with zero churn; adding or removing an unrelated primitive leaves `S1` unchanged.
- **Compound mode (`L1:P1` or `D1:L1:P1`):** The server prepends one or more shared context revisions—such as a catalog membership/ordering/selection digest `L1` and/or a `server/discover` `instructions` digest `D1`—to the primitive's own descriptor digest `P1`. Because the server owns the format, a stateless replica receiving `primitiveTag` splits the incoming string into its prefix and suffix components and evaluates each dimension without retaining prior catalog snapshots:
  1. **Catalog membership or selection-metadata change (`L1:S1 -> L2:S1`):** When an unrelated tool is added or removed (or selection-relevant catalog metadata changes), `L1` rotates to `L2`, advancing `search` from `L1:S1` to `L2:S1`. When a client invokes `search` carrying `primitiveTag: "L1:S1"`, a stateless replica splits `L1:S1`, verifies `S1 == S1` (the `search` definition itself is unchanged) while `L1 != L2` (the surrounding catalog drifted), executes `search` once, and returns `result._meta["io.modelcontextprotocol/stale"]: { "methods": ["tools/list"], "tag": "L1:S1" }` so the client refreshes `tools/list` in the background without replaying the call.
  2. **In-place primitive edit (`L1:P1 -> L1:P2` or `L2:P2`):** When `publish_report` is edited in place, `P1` rotates to `P2`. If the server keeps `L1` over primitive names and catalog-selection metadata rather than full bodies, `L1` stays `L1` so callers of untouched primitives (`L1:S1`) experience zero churn, while callers of `publish_report` (`L1:P1`) fail `P1 != P2` and are rejected before execution with `-32030` (or accepted with `stale: { "methods": ["tools/list"], "tag": "L1:P1" }` when the edit is backward-compatible). Servers preferring every edit to rotate the catalog prefix **MAY** advance `L1 -> L2` as well while still verifying `S1 == S1` on untouched primitives.
  3. **Cross-tool convention or `server/discover` `instructions` change (`D1:L1:P1 -> D2:L1:P1`):** Rotating a shared instruction or convention prefix `D1 -> D2` causes any invocation still carrying `D1:...` to fail prefix verification before execution (`-32030`) with `error.data.stale: { "methods": ["tools/list", "server/discover"], "tag": "D1:L1:P1" }`, forcing the client to refresh both `server/discover` and `tools/list` before replanning.
  4. **Gateway and proxy prefix wrapping (`G1:<upstream-tag>`):** An aggregating gateway or multi-hop proxy **MAY** prepend its own revision or routing prefix (`G1:`) to each upstream leaf descriptor's `tag` when serving `*/list` (composing cleanly across hops, such as `P2:G1:<upstream-tag>`). On invocation, the gateway peels and evaluates its own prefix, forwards `<upstream-tag>` unmodified as `primitiveTag` (and `Mcp-Primitive-Tag`) to the executing backend in `O(1)` without a tag-mapping table, and **MUST** rewrite `stale.tag` on any forwarded `result._meta` or `-32030` error back to the exact `primitiveTag` supplied by the client (`G1:<upstream-tag>`, or `null` if omitted). Because `stale.methods` names only list/discovery methods (never tool names or URIs), gateways that rename or namespace tools never need to rewrite primitive identifiers.

### Request Tag Pinning (`primitiveTag`)

Whenever a server supplies `tag` on the `Tool`, `Prompt`, `Resource`, or `ResourceTemplate` descriptor that a client uses to prepare an invocation, the client **MUST** capture that `tag` at preparation time and include it in `params._meta["io.modelcontextprotocol/primitiveTag"]`. Each invocation carries **only** the single target descriptor's `tag` (`O(1)` per call, never a map of all cached primitive tags).

| Request Method | Client Requirement | `params._meta` Field and Server Handling |
| --- | --- | --- |
| `tools/call` | **MUST** when the invoked `Tool` carried `tag` | `primitiveTag` set to that `Tool.tag`. |
| `prompts/get` | **MUST** when the invoked `Prompt` carried `tag` | `primitiveTag` set to that `Prompt.tag`. |
| `resources/read` | **MUST** when prepared from a tagged `Resource` or `ResourceTemplate` | `primitiveTag` set to that `Resource.tag` or `ResourceTemplate.tag` (the template's own tag, not the expanded URI). Direct `resources/read` calls for URIs obtained outside discovery (for example, from user input, tool output, or `resource_link`) have no known descriptor tag and omit `primitiveTag`; accordingly, servers **MUST NOT** reject `resources/read` solely for omitting `primitiveTag`. |

Clients **MUST NOT** send `primitiveTag` on `server/discover`, `*/list`, `subscriptions/listen`, or `completion/complete`, which do not invoke an individual primitive.

On `resources/read`, when `primitiveTag` is present, the server evaluates it against whichever listed `Resource` or `ResourceTemplate` its own URI router selects for `params.uri`. Because each `ResourceTemplate.tag` covers `uriTemplate`, both template edits and newly overlapping templates produce a tag mismatch automatically; if `params.uri` matches no current `Resource` or `ResourceTemplate` while `primitiveTag` is present, an enforcing server treats the request as a definition mismatch (returning `-32030` with `error.data.stale` naming `"resources/list"` and/or `"resources/templates/list"`) rather than `-32602` (`Resource not found`).

Clients **MUST** pin `primitiveTag` at **preparation time**—the point when the caller, model context, or user inspects the descriptor to construct the call—preserving that exact value across human-in-the-loop approval prompts, queuing delays, and retries, and **MUST NOT** overwrite a prepared request's pinned `primitiveTag` if a background refresh updates the cache before transmission. Client SDKs **MUST NOT** auto-stamp `primitiveTag` from a mutable live cache at send time when the originating descriptor's provenance is unknown; if provenance cannot be established, omit `primitiveTag` rather than stamping a potentially newer tag.

### Pre-Execution Evaluation, Staleness Hints, and Error Semantics

Servers that enforce definition tags **MUST** complete evaluation of `primitiveTag` before returning any primitive-lookup or argument-validation error, and before task creation or any side effects; servers **MAY** consult the target primitive's current definition (and, for compound tags, its decomposed prefix/suffix components) to decide whether a stale tag is compatible with execution. Verification **MUST** reflect the backend implementation that actually executes the request; a gateway that checks its own cached tags and forwards to an incompatible backend, or rewrites tool names/schemas without mapping advertised `primitiveTag` values to backend definitions, violates this requirement. Any gateway or proxy that wraps or transforms upstream `tag` values **MUST** rewrite `stale.tag` on forwarded responses and `-32030` errors back to the exact `primitiveTag` supplied by the client (or `null` if omitted).

| Client Tag vs. Server State | Server Policy | Wire Response | Required Client Action |
| --- | --- | --- | --- |
| Supplied `primitiveTag` matches current server definition (or no tag is required) | Honor | Normal JSON-RPC `result` (no `io.modelcontextprotocol/stale`) | Process result normally |
| `primitiveTag` is outdated or omitted (including compound-prefix drift with an unchanged primitive suffix), and the server determines the call is compatible with current execution | Accept stale | Normal JSON-RPC `result` carrying `result._meta["io.modelcontextprotocol/stale"]` | Process result; **MUST NOT** replay the executed call; invalidate named caches per deduplication rules |
| `primitiveTag` cannot be honored (including target/template removal or incompatible suffix/prefix drift), or `primitiveTag` required by server policy was omitted | Reject pre-execution | JSON-RPC error `-32030` (`DefinitionTagMismatchError`) with `error.data.stale` | No side effects ran; invalidate named caches, re-fetch definitions, then rebuild call, replan, or surface error |

Servers **MUST** report pre-execution tag rejections as JSON-RPC Protocol Errors with code `-32030` (`DefinitionTagMismatchError`, containing `error.data.stale`) and **MUST NOT** wrap tag mismatches inside `CallToolResult` with `isError: true`.

Every `StaleHint` (in `result._meta["io.modelcontextprotocol/stale"]` or `error.data.stale`) obeys the **tag acquisition invariant**:

- `stale.methods` carries a non-empty array of discovery or list method names to re-fetch (for example, `["tools/list"]`, `["resources/templates/list"]`, or `["tools/list", "server/discover"]` when server-wide instructions also changed).
- `stale.tag` carries the **exact outdated `primitiveTag` string supplied by the client**, or `null` if the client omitted `primitiveTag`.
- Servers **MUST NOT** place their current `tag` in `stale.tag`; clients acquire valid tags exclusively from list responses.

Servers that do not enforce definition tags **MUST** ignore unrecognized values in `io.modelcontextprotocol/primitiveTag` rather than rejecting the request with `-32602` (`Invalid params`). (On Streamable HTTP, structural validity and header–body equivalence for `primitiveTag` remain enforced during `Mcp-Primitive-Tag` validation.) A server **MUST NOT** return `-32030` in response to a request whose `io.modelcontextprotocol/protocolVersion` predates the protocol version introducing this SEP.

#### Wire Examples

List response advertising simple per-primitive `tag` values (`tools/list`, no collection `tag`):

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
        },
        "tag": "sha256-7d793037a0760186"
      }
    ],
    "ttlMs": 300000,
    "cacheScope": "private"
  }
}
```

Tool invocation carrying the single pinned `primitiveTag` (`tools/call`):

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
      "io.modelcontextprotocol/primitiveTag": "sha256-7d793037a0760186"
    }
  }
}
```

Incompatible tool edit rejected before execution (`publish_report` now requires `destination`):

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "error": {
    "code": -32030,
    "message": "Definition tag mismatch for tool publish_report",
    "data": {
      "stale": {
        "methods": ["tools/list"],
        "tag": "sha256-7d793037a0760186"
      }
    }
  }
}
```

Resource read expanded from a tagged `ResourceTemplate` (`resources/read`):

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "resources/read",
  "params": {
    "uri": "reports://eng/rpt_42",
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2027-XX-XX",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/primitiveTag": "sha256-60303ae22b998861"
    }
  }
}
```

Compound `<prefix>:<suffix>` tag example (`cat-9f86d081:tool-3a1f9c02`, opaque to the client): after an unrelated tool is added so the server's catalog prefix advances to `cat-c4d21890` while `search` keeps suffix `tool-3a1f9c02`, a stateless replica splits `cat-9f86d081:tool-3a1f9c02`, sees `tool-3a1f9c02 == tool-3a1f9c02` with `cat-9f86d081 != cat-c4d21890`, executes `search` once, and returns `io.modelcontextprotocol/stale` so the client refreshes `tools/list` in the background without replaying:

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "resultType": "complete",
    "content": [{ "type": "text", "text": "3 matching reports." }],
    "isError": false,
    "_meta": {
      "io.modelcontextprotocol/stale": {
        "methods": ["tools/list"],
        "tag": "cat-9f86d081:tool-3a1f9c02"
      }
    }
  }
}
```

### Cache Invalidation, Concurrent Deduplication, and Pagination

Per-primitive tags do not add per-primitive fetch or delta RPCs: refreshing stale definitions re-fetches the discovery or list methods named in `stale.methods` (such as `["tools/list"]` or `["tools/list", "server/discover"]`). Receiving `io.modelcontextprotocol/stale` or `-32030` (`DefinitionTagMismatchError`) immediately invalidates each named cache, even if `ttlMs` has not elapsed.

Because `io.modelcontextprotocol/stale` is a per-request response signal rather than part of cached content, client and shared caches **MUST** strip `result._meta["io.modelcontextprotocol/stale"]` before storing any `CacheableResult` (such as `ReadResourceResult`) so staleness hints are never replayed or leaked across callers. Conversely, the absence of `io.modelcontextprotocol/stale` on a response **MUST NOT** be treated as confirmation that cached definitions are fresh or used to extend `ttlMs`.

When multiple requests prepared from the same cached catalog are in flight concurrently, clients **SHOULD** deduplicate refreshes using `stale.tag`:

- For the invoked primitive's enclosing list method: if `stale.tag` is a non-`null` string `T`, refresh that list only if the local cached descriptor still exists and holds `tag === T`. Because comparison uses exact opaque equality, deduplication works identically for simple tags (`P1 -> P2`) and server-composed compound tags (`L1:S1 -> L2:S1` or `L1:P1 -> L1:P2`): once one concurrent call refreshes `tools/list` to `L2:S1` (or `L1:P2`), remaining in-flight responses echoing `L1:S1` (or `L1:P1`) observe `cachedDescriptor.tag !== stale.tag` and skip redundant refreshes.
- If `stale.tag` is `null`, or for any additional method named in `stale.methods` (such as `"server/discover"`), refresh that method only if no refresh of it has completed since the originating request was prepared.

Because opaque tags have no ordering and responses from replicas in a rolling deploy can arrive out of order, clients **SHOULD** serialize or single-flight refreshes per collection cache key so a delayed response from an earlier refresh cannot overwrite a completed later refresh. Clients **SHOULD** also apply a minimum refresh interval or backoff (with jitter) when reacting to advisory `io.modelcontextprotocol/stale` hints on successful responses, so alternating `v1`/`v2` replicas during a rolling deployment do not trigger unbounded full-list re-fetches.

Rebuilding a call after `-32030` **MUST** re-evaluate arguments and safety gates against the refreshed definitions (for example, re-presenting updated definitions to the model or user) rather than blindly restamping the new tag onto previously prepared arguments. In LLM-driven hosts, on `-32030` (including when the target primitive was removed or split into new tools), hosts **SHOULD** refresh the named definitions in the model context and return a structured replan notice to the model rather than aborting the turn with an unhandled transport exception. Clients **MUST** bound automatic `-32030` refresh-and-reprepare loops per operation: if refreshing the named methods makes no progress—meaning the re-fetched descriptor still carries the exact same `stale.tag` (or still omits `tag` when `null`) or no longer exists, and no other named method (such as `server/discover`) changed—or after a bounded attempt limit (for example, at most two retries), the client **MUST** stop retrying automatically and surface the mismatch rather than looping against a split rollout.

For paginated list endpoints (`tools/list`, `prompts/list`, `resources/list`, `resources/templates/list`, and paginated extension lists):

- Consistent with [transports-wg#77], the cacheable unit is the complete assembled collection across all pages. Clients **MUST NOT** cache individual cursor pages or re-fetch an expired page by `cursor`; any expiry or invalidation requires re-fetching from page 1 without `cursor`.
- Because each leaf descriptor carries its own `tag`, per-descriptor `primitiveTag` verification guards invocations even if a rollout straddles cursor pages (and servers may optionally use snapshot cursors to avoid mid-traversal skew). If a paginated traversal returns the same primitive identifier (`name`, `uri`, or `uriTemplate`) on two pages with different `tag` values, the client **MUST** discard the partial traversal and restart from page 1 without `cursor` (within a bounded retry limit).

### Multi Round-Trip Requests (MRTR)

Under [SEP-2322], `tools/call`, `prompts/get`, and `resources/read` may return `InputRequiredResult` (`resultType: "input_required"`) with an opaque `requestState` token that the client echoes alongside `inputResponses` on a follow-up request:

- Clients retrying an MRTR exchange with `inputResponses` and/or `requestState` **MUST** echo the exact pinned `io.modelcontextprotocol/primitiveTag` sent on the initial request, even if a background refresh updated the client's cache while waiting for user or model input.
- If `InputRequiredResult._meta` contains `io.modelcontextprotocol/stale`, the client **MUST NOT** abort the in-progress MRTR exchange; it marks each named cache stale separately (subject to concurrent-request deduplication).
- Servers enforcing definition tags **SHOULD** bind the honored definition state (or accepted `primitiveTag`) inside the integrity-protected `requestState` payload and verify it on retry, returning `-32030` (`DefinitionTagMismatchError`) before side effects if definitions changed incompatibly between round trips.
- If a retry fails with `-32030`, the client **MUST** discard `requestState`, refresh the stale collection, and re-prepare the operation from scratch rather than re-sending the stale `requestState`.

### Streamable HTTP Binding (`Mcp-Primitive-Tag`)

On Streamable HTTP, clients mirror `primitiveTag` into a standard HTTP request header so L7 load balancers, rollout routers, and API gateways can steer requests using cohort/build prefixes (such as `v1:…`) without parsing JSON-RPC bodies (note that pure content hashes without a deployment/cohort prefix are not directly L7-routable):

- When `params._meta["io.modelcontextprotocol/primitiveTag"]` is present, the client **MUST** mirror that value in `Mcp-Primitive-Tag`; when `primitiveTag` is absent, the client **MUST NOT** send `Mcp-Primitive-Tag`.

#### Header Syntax

Because every valid `tag` matches `^[A-Za-z0-9._~:+/=-]{1,256}$`, `Mcp-Primitive-Tag` is a plain singleton ASCII header field requiring no Base64 or sentinel encoding:

```abnf
Mcp-Primitive-Tag = 1*256tag-char
tag-char          = ALPHA / DIGIT / "." / "_" / "~" / ":" / "+" / "/" / "=" / "-"
```

Because `Mcp-Primitive-Tag` is a singleton header field, sending multiple `Mcp-Primitive-Tag` header lines, an empty value, or any value outside `1*256tag-char` is malformed (`400 Bad Request` / `-32020`). Header–body verification reduces to exact string equality (`Mcp-Primitive-Tag === params._meta["io.modelcontextprotocol/primitiveTag"]`).

```http
POST /mcp HTTP/1.1
Host: mcp.example.com
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2027-XX-XX
Mcp-Method: tools/call
Mcp-Name: publish_report
Mcp-Primitive-Tag: cat-9f86d081:tool-7d793037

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
      "io.modelcontextprotocol/primitiveTag": "cat-9f86d081:tool-7d793037"
    }
  }
}
```

#### HTTP Server Validation Order and Status Codes

For requests whose `MCP-Protocol-Version` is at or above the protocol revision introducing this SEP, servers processing Streamable HTTP requests **MUST** verify exact equivalence between `Mcp-Primitive-Tag` and `params._meta["io.modelcontextprotocol/primitiveTag"]`—rejecting requests where `Mcp-Primitive-Tag` is malformed, duplicated across multiple header lines, present alongside an absent `primitiveTag`, or omitted alongside a present `primitiveTag`—with HTTP `400 Bad Request` and JSON-RPC error `-32020` (`HeaderMismatch`).

After authentication and authorization (`401 Unauthorized` / `403 Forbidden`), a server enforcing both Streamable HTTP header validation ([SEP-2243]) and definition tags **MUST** evaluate incoming requests in three ordered stages (evaluating definition tags strictly against the caller-visible catalog so `-32030` vs. `-32602` cannot act as an existence oracle for hidden primitives):

1. **Standard transport headers, request envelope, and required `_meta`** (`MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, `Mcp-Primitive-Tag` header–body equivalence, required `_meta` fields, and client capability checks), returning HTTP `404 Not Found` with `-32601` (`Method not found`) for unknown methods, or HTTP `400 Bad Request` with `-32020` (`HeaderMismatch`), `-32022` (`UnsupportedProtocolVersion`), `-32021` (`MissingRequiredClientCapability`), or `-32602` (`Invalid params`) on failure.
2. **Definition tag** (`params._meta["io.modelcontextprotocol/primitiveTag"]`), returning HTTP `409 Conflict` (`Content-Type: application/json`) with a JSON-RPC `DefinitionTagMismatchError` (`-32030`) body on failure (or delivering the JSON-RPC error in-stream if a `text/event-stream` `200 OK` response has already been committed). Streamable HTTP clients **MUST** parse `application/json` JSON-RPC error bodies on HTTP `409 Conflict` responses rather than treating `409` as an opaque transport failure.
3. **Tool-derived `x-mcp-header` (`Mcp-Param-{Name}`) headers and per-method request processing**, returning HTTP `400 Bad Request` with `-32020` (`HeaderMismatch`) on `Mcp-Param-*` mismatch, followed by normal method execution and error reporting (such as `CallToolResult` with `isError: true` for invalid tool arguments, or `-32602` for invalid `prompts/get` arguments or missing resources).

Running stage 2 before stage 3 guarantees that when a tool adds or renames an `x-mcp-header` property in `inputSchema`, a caller holding the prior tool definition receives `-32030` (`DefinitionTagMismatch`) rather than a misleading `-32020` (`HeaderMismatch`). Using `409 Conflict` for stage 2 gives L7 proxies, logs, and metrics an unambiguous HTTP conflict signal distinct from `400 Bad Request` transport/header errors. No HTTP response header is defined for `tag` because multiple descriptors appear in a single list response and Streamable HTTP responses may stream over `text/event-stream` or span paginated requests.

### Extension Intersections

Extension list endpoints that advertise invokable leaf definitions may declare optional `tag?: string` on their leaf descriptor interface and bind single-primitive invocations via `io.modelcontextprotocol/primitiveTag` and `io.modelcontextprotocol/stale`. `ext-skills` is out of scope for `primitiveTag`: skills have no invocation RPC (files are read via `resources/read` and already verified by frontmatter and per-file `SkillResource.digest`). In progressive-disclosure extensions where a single tool definition appears across multiple groups, pure per-primitive tags (`S1`) allow the shared tool to carry one identical `tag` across every group that exposes it, whereas servers opting into group-prefixed compound tags (`G1:S1`) scope tags to the group from which the tool was discovered.

For UI apps (`ext-apps`), `Tool._meta.ui` (`resourceUri`, `visibility`) is covered by `Tool.tag`, and `Resource._meta.ui` (`UIResourceMeta`) is covered by `Resource.tag` when the UI resource is listed in `resources/list` (note that `resources/read` content `_meta.ui` takes precedence and UI resources may be omitted from `resources/list`). When a host forwards `tools/call` on behalf of an MCP App View, it **SHOULD** attach the `primitiveTag` from the catalog snapshot active when the View was loaded (or omit `primitiveTag` if unavailable) rather than stamping from a live cache. For task-augmented calls (`ext-tasks`), servers **MUST** evaluate `primitiveTag` synchronously before spawning a task (returning `-32030` without creating a task on rejection, or attaching `io.modelcontextprotocol/stale` to `CreateTaskResult._meta` when accepting); subsequent `tasks/get`, `tasks/update`, and `tasks/cancel` calls act on an already-accepted `taskId`, omit `primitiveTag`, and **MUST NOT** be rejected due to later `Tool.tag` drift. If a draining server fails an already-started task, it **MUST** report a normal task-failure error rather than `-32030`, since side effects may already have occurred. Where request-context extensions such as `experimental-ext-variants` (`io.modelcontextprotocol/server-variant`) partition catalogs per request, clients **MUST** partition cache keys by the client-sent selector (`server-variant`, or absent) while servers **MUST** compute `tag` over the effective (resolved) variant. `ext-events` (which handles schema evolution via cursor epochs) and `ext-server-card` (which does not enumerate primitives) are out of scope; `experimental-ext-interceptors` mutators that rewrite `*/list` descriptors **MUST** re-mint or strip affected `tag` values.

## Rationale

### Leaf-Only Tags and Server-Side Compound Prefixes vs. Collection Tags

An alternative design places `tag` on collection/discovery envelopes (`DiscoverResult`, `List*Result`) and transmits a map of collection tags on every call, either instead of leaf tags or as a second wire layer alongside `primitiveTag`. Placing `tag` **solely on leaf descriptors** avoids both collection-wide blast radius and dual-layer wire complexity:

- **Smaller, uniform wire surface:** Only one schema concept (`tag?: string` on leaf descriptors), one request tag field (`io.modelcontextprotocol/primitiveTag`), one staleness list (`io.modelcontextprotocol/stale`), and one singleton HTTP header (`Mcp-Primitive-Tag`) exist on the wire—avoiding collection-tag maps, comma-separated dictionary header grammars, and dual-field coordination rules.
- **Stateless `O(1)` verification with optional catalog sensitivity:** Pure per-primitive tags (`P1`) isolate single-tool edits from 4,999 untouched tools with zero catalog-history state. Servers that also need to surface catalog-membership edits, ordering changes, or cross-tool/`server/discover` `instructions` updates can encode compound tags (`L1:P1` or `D1:L1:P1`) completely inside the opaque `tag` string: stateless replicas decompose `L1:S1` on arrival, execute unchanged `S1` calls once with `stale: ["tools/list"]` when only `L1` rotated, and reject incompatible `P1 != P2` or `D1 != D2` calls pre-execution with `-32030` (naming `"server/discover"` in `stale` when instructions drifted).
- **Stateless 1:N gateway prefix composition:** While a 1:1 proxy can prefix a single upstream collection tag in either design, an aggregating gateway fronting *K* independent backends can only wrap tags statelessly in `O(1)` when tags live on leaves: each invocation targets one backend, so the gateway peels `G1:` from `G1:<backend-tag>`, forwards `<backend-tag>` directly to that backend, and passes `stale` method names straight back without rewriting tags or namespaced tool names. Under collection-only tags, a 1:N gateway must either pack all *K* upstream collection tags into an `O(K)` composite tag/header or maintain a replicated state table mapping its aggregated digest back to per-backend tags.

This leaf-only design makes four explicit engineering trade-offs relative to standalone collection tags:

1. **Prefix fan-out in compound mode:** When a server embeds a shared catalog prefix (`L1:`) in every leaf `tag`, adding or removing one primitive rewrites all *N* leaf `tag` strings in the next `*/list` response (roughly 25–75 bytes per descriptor before compression), although invocation-time request overhead remains strictly `O(1)` (`primitiveTag` carries one string). Servers prioritizing minimal `*/list` diff churn use pure per-primitive tags (`P1`) instead.
2. **No standalone tags on `server/discover`, empty lists, or `subscriptions/listen`:** Empty collections have no leaf descriptors to carry `tag`, and clients cannot probe cache freshness by sending collection tags on `server/discover` or `subscriptions/listen`. Instead, cold-start clients invoke cached primitives optimistically in 0-RTT with `primitiveTag` alongside `ttlMs` ([SEP-2549]) and `notifications/*/list_changed`. When a server folds a `server/discover` `instructions` prefix (`D1 -> D2`) into compound leaf tags, stale invocations are halted before execution (`-32030`) with `error.data.stale: ["tools/list", "server/discover"]`, instructing the client to refresh both before replanning.
3. **Paginated list traversal:** Without a collection `tag` repeated on every `*/list` page envelope, clients cannot compare page-1 and page-2 envelope tags directly; invocations remain guarded at call time by each descriptor's own `primitiveTag` (and servers may optionally use snapshot cursors).
4. **Progressive-disclosure group scoping:** Exposing the same tool across groups `A` and `B` yields identical tags in pure mode (`S1`) or group-specific tags (`A1:S1` vs. `B1:S1`) if a server prepends group membership prefixes.

### Optional, Non-Null, Non-Empty `tag` and Excluded Types

Unlike `ttlMs`—where `0` has well-defined "immediately stale" semantics—`tag` has no valid dummy value. Making `tag` required on descriptors would push static or simple servers into emitting constant placeholder strings (`"default"` or `"1"`), actively masking real definition changes. Omitting `tag` cleanly signals that a server does not publish definition tags for that primitive. Typing `tag` as `string` (`@minLength 1`) rather than `string | null` matches MCP `schema.ts` conventions (`nextCursor`, `instructions`), and prevents empty-string ambiguity in `Mcp-Primitive-Tag`.

`tag` is placed directly on `Tool`, `Prompt`, `Resource`, and `ResourceTemplate` rather than on `BaseMetadata`, `PromptArgument`, `ResourceContents`, or `ReadResourceResult`: `BaseMetadata` is also inherited by `Implementation` (`serverInfo`) and `PromptArgument`, sub-arguments of a `Prompt` are versioned atomically by `Prompt.tag`, and `ReadResourceResult` / `ResourceContents` carry dynamic read payloads rather than discovered definitions.

### Mandatory Client Echo vs. Server Enforcement Policy

Publication, client echoing, and enforcement have asymmetric responsibilities. If echoing supplied `tag` values were optional for conforming clients, neither rollout routers nor enforcing servers could rely on `primitiveTag` being present even among upgraded peers, forcing extra capability flags. Requiring clients to pin and return `primitiveTag` whenever the target descriptor supplied `tag` makes server opt-in unilateral: a static server omits `tag` at zero cost; a large gateway publishes compound `L1:P1` tags, steers traffic on `Mcp-Primitive-Tag`, and accepts compatible catalog-prefix drift with `stale: ["tools/list"]`; and a safety-critical service enforces strict pre-execution `-32030` checks.

### Staleness Hints (`stale: { methods, tag }`) and Tag Acquisition Invariant

Returning the server's new tag (`P2` or `L2:S1`) inside responses or `-32030` error payloads would invite buggy clients to copy the new tag onto a rejected request and retry blind—bypassing updated descriptions, annotations, and unit changes. Instead, `io.modelcontextprotocol/stale` (and `error.data.stale`) returns `{ methods, tag }`:

1. **`methods` names what to re-fetch:** Allows a server to name `"server/discover"` alongside `"tools/list"` when a `D1:` compound prefix detects `instructions` drift, and eliminates per-primitive target discriminators (`name`/`uri`/`uriTemplate`) so gateways renaming tools never break refresh routing.
2. **`tag` echoes only the client's outdated `primitiveTag` (or `null`):** Makes responses and errors self-contained for concurrent refresh deduplication (`cachedDescriptor.tag === stale.tag`) and immediately exposes `tag: null` when a middlebox strips `_meta.primitiveTag`, while forcing clients to acquire new tags exclusively via `*/list`.

### Streamable HTTP Request Mirroring vs. HTTP `ETag`

Mirroring `primitiveTag` into `Mcp-Primitive-Tag` follows the same L7 routing architecture as [SEP-2243] (`Mcp-Method`, `Mcp-Name`, `Mcp-Param-*`): Envoy, NGINX, or cloud application load balancers can route in-flight calls to replicas serving matching tool or prefix revisions using singleton header match or prefix rules without buffering and parsing JSON-RPC request bodies, while origin validation (`-32020 HeaderMismatch`) prevents header–body desynchronization.

HTTP `ETag` / `If-Match` ([RFC 9110 §13.1](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1)) was rejected as the wire mechanism for four reasons:

1. MCP runs over `stdio` and custom transports that have no HTTP headers; preconditions must live in the JSON-RPC `_meta` layer first.
2. An HTTP `ETag` identifies a selected HTTP representation (such as an entire compressed `POST /mcp` list response), whereas an invocation depends on a single logical MCP primitive definition (`Tool`, `Prompt`, `Resource`, or `ResourceTemplate`) fetched inside an earlier list RPC.
3. Standard HTTP middleware (such as Apache `mod_deflate` or file-inode ETag generators) mutates or weakens `ETag` headers across compression encodings and replicas, breaking cross-replica equality.
4. `If-Match` failure returns `412 Precondition Failed` without structured `stale` refresh targets or support for advisory `accept-stale` execution.

## Backward Compatibility

This proposal is additive and requires no capability flag. Against an older server that omits `tag` on descriptors, an upgraded client has no `tag` to pin and omits `primitiveTag` and `Mcp-Primitive-Tag`. If an upgraded client invokes a server that publishes `tag` without enforcing it (or after a rollback to a non-enforcing version while cached tags remain on disk), older servers permit unknown keys on `RequestMetaObject` and ignore unrecognized `Mcp-Primitive-Tag` HTTP headers per RFC 9110, while upgraded non-enforcing servers MUST likewise ignore unrecognized values in `primitiveTag` rather than returning `-32602`.

Against an older client, an upgraded server's top-level descriptor `tag` fields are ignored or dropped on deserialization, and incoming invocations omit `primitiveTag`. (Note: SDK-based proxies built against pre-SEP schemas will drop top-level `tag` until updated to the new schema.) Servers MUST NOT return `-32030` (`DefinitionTagMismatchError`) when `io.modelcontextprotocol/protocolVersion` predates the protocol revision introducing this SEP, falling back instead to their untagged compatibility policy and each method's normal error reporting. When first introducing tags across a multi-replica fleet, servers **SHOULD** roll out in two phases—publishing `tag` across all replicas before enabling strict rejection of omitted `primitiveTag`—to avoid rejecting clients that discovered untagged definitions from older replicas. On Streamable HTTP, returning HTTP `409 Conflict` (with `Content-Type: application/json`) for `-32030` keeps definition mismatches distinct from `400 Bad Request` transport/header errors; clients supporting this protocol revision parse JSON-RPC error bodies on `409`.

## Security Implications

### UI Metadata and Annotation Bypass

Changes to `Tool._meta.ui` (`visibility`, `resourceUri`) or `Tool.annotations` (`destructiveHint`, `readOnlyHint`) alter host safety gates without changing `inputSchema`. Servers publishing primitive tags MUST include item-level `_meta` and `annotations` in descriptor `tag` computation, and servers gating destructive actions on updated annotations or UI visibility SHOULD reject calls carrying stale or missing `primitiveTag` with `-32030` before execution.

### Cross-Tenant Cache and Tag Isolation

When a server filters `tools/list`, `prompts/list`, `resources/list`, or `resources/templates/list` by caller authorization—or embeds caller-visible catalog state in compound prefixes—descriptor `tag` values can reflect what that principal is permitted to see. Servers MUST set `cacheScope: "private"` on the enclosing list response whenever visibility or definitions vary by caller so shared proxies do not leak filtered catalogs or tags across principals, and MUST still enforce caller authorization on every invocation regardless of whether `primitiveTag` matches. Because `stale.tag` never contains the server's current tag, unauthenticated or lower-privileged callers probing `primitiveTag` cannot extract current tags from error responses. Because a match-versus-mismatch response can still confirm a guessed tag, servers publishing `cacheScope: "private"` collections SHOULD use keyed or high-entropy tags rather than guessable sequential counters.

### Header–Body Desynchronization on Streamable HTTP

If an L7 router steers requests using `Mcp-Primitive-Tag` while the MCP server evaluates `params._meta["io.modelcontextprotocol/primitiveTag"]` without cross-checking the header, a crafted request could route to a legacy replica via one header value while supplying a different `_meta` tag in the body. Mandatory equivalence validation between decoded `Mcp-Primitive-Tag` and `params._meta["io.modelcontextprotocol/primitiveTag"]` (`400 Bad Request` / `-32020 HeaderMismatch`) closes this split-brain vector. Intermediaries enforcing routing or policy on `Mcp-Primitive-Tag` SHOULD verify that `MCP-Protocol-Version` indicates a protocol version requiring header–body validation.

### Multi Round-Trip State Binding

In MRTR flows, a server that pauses for user input under definition `P1` and resumes on a replica running incompatible definition `P2` could misapply user input collected for `P1`'s prompt or schema. Binding the accepted `primitiveTag` inside integrity-protected `requestState` and verifying compatibility before executing the resumed action prevents cross-revision state confusion.

## Reference Implementation

Working client and server prototypes of per-tool `primitiveTag` pinning and enforcement are running across two open-source codebases:

- **Client — [`evalstate/fast-agent`](https://github.com/evalstate/fast-agent)** ([PR #1143](https://github.com/evalstate/fast-agent/pull/1143), [PR #1144](https://github.com/evalstate/fast-agent/pull/1144)): Persists tagged `tools/list` catalogs and per-tool tags in a salted disk cache for zero-round-trip startup, pins the invoked tool's `primitiveTag` per prepared turn via context-local state (`PreparedToolTagContext`) so background refreshes and human-approval pauses cannot overwrite in-flight calls, refreshes without replaying on staleness hints, and invalidates/replans on `-32030` pre-execution tag mismatch errors.
- **Server — [`huggingface/hf-mcp-server`](https://github.com/huggingface/hf-mcp-server)** ([PR #307](https://github.com/huggingface/hf-mcp-server/pull/307), building on earlier tag enforcement infrastructure from [PR #266](https://github.com/huggingface/hf-mcp-server/pull/266)–[PR #271](https://github.com/huggingface/hf-mcp-server/pull/271)): Computes deterministic SHA-256 `Tool` tags memoized per caller/header selection on stateless HTTP and supports configurable `reject`, `accept-stale`, and `ignore` enforcement modes on `io.modelcontextprotocol/primitiveTag`.

Prior to upstream MCP SDK schema regeneration for top-level `tag` fields, both prototypes also mirror descriptor tags in `_meta` (excluding the `_meta` facsimile from canonical descriptor digests). Remaining prototype deltas relative to this specification are removing earlier dual-layer collection-tag fields in favor of leaf-only `tag` (with optional server-composed `<prefix>:<suffix>` compound tags), emitting and deduplicating `io.modelcontextprotocol/stale` across concurrent calls and `Mcp-Primitive-Tag` HTTP header mirroring.

### Conformance Test Plan (`sep-XXXX.yaml`)

Per [SEP-2484](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2484), transitioning from `Accepted` to `Final` requires client and server scenarios in `modelcontextprotocol/conformance` with a `sep-XXXX.yaml` traceability manifest covering:

| Check ID | Role | Requirement Verified |
| --- | --- | --- |
| `tag-format-and-exclusions` | Server | `Tool`, `Prompt`, `Resource`, and `ResourceTemplate` emit non-empty string `tag` (or omit it); `DiscoverResult`, `List*Result` envelopes, `ReadResourceResult`, `BaseMetadata`, `PromptArgument`, and `ResourceContents` omit `tag`; caller-filtered lists set `cacheScope: "private"`. |
| `client-pin-primitive-tag` | Client | Client captures target descriptor `tag` as an opaque string (without parsing prefixes/suffixes), sends a single `O(1)` `io.modelcontextprotocol/primitiveTag` on invocations, omits it when untagged, and preserves the pinned value when a background refresh updates the cache before transmission. |
| `client-resource-read-modes` | Client | `resources/read` from a tagged `Resource` or `ResourceTemplate` sends `primitiveTag` set to that descriptor's `tag`; an unlisted URI read omits `primitiveTag`. |
| `isolated-primitive-edit` | Client & Server | Editing one primitive in place changes its descriptor `tag` while leaving untouched primitives' `tag`s unchanged; calls to untouched primitives succeed with no `io.modelcontextprotocol/stale`, while incompatible calls to the edited primitive fail with `-32030` carrying `error.data.stale: { methods: ["tools/list"], tag: "<client-tag>" }` (or the matching list method). |
| `server-reject-pre-execution` | Server | Stale or missing required `primitiveTag` (including drifted `ResourceTemplate` patterns or incompatible compound prefixes) returns JSON-RPC `-32030` (`DefinitionTagMismatchError`) before returning lookup or validation errors and before side effects (never `CallToolResult` with `isError: true`), echoing only the client's `primitiveTag` or `null` in `error.data.stale.tag` alongside non-empty `stale.methods`. |
| `accept-stale-and-dedup` | Client & Server | Compatible stale call executes once with `result._meta["io.modelcontextprotocol/stale"]` (never containing the server's current tag); caches strip `stale` before storing `ReadResourceResult`; client never replays the call, deduplicates concurrent refreshes via `cachedDescriptor.tag === stale.tag` across simple and compound tags, bounds `-32030` no-progress retries, and never extends `ttlMs` without a fresh fetch. |
| `mrtr-pinned-tag-retry` | Client & Server | Client echoes original pinned `primitiveTag` on MRTR retry with `inputResponses`/`requestState`, continues exchange on `InputRequiredResult._meta["io.modelcontextprotocol/stale"]`, and discards `requestState` if retry fails with `-32030`. |
| `http-primitive-tag-and-ordering` | Client & Server | Client mirrors `primitiveTag` verbatim in singleton `Mcp-Primitive-Tag` (omitting the header when absent); server enforces stage order: malformed/out-of-charset/duplicate `Mcp-Primitive-Tag` or header–body mismatch -> `400`/`-32020`, stale tag -> `409`/`-32030` (parsed as JSON-RPC error by client), then `Mcp-Param-*` -> `400`/`-32020`. |
| `backward-compat-version-guard` | Server | Non-enforcing server ignores unrecognized `primitiveTag` without `-32602`; enforcing server never returns `-32030` when `io.modelcontextprotocol/protocolVersion` predates this SEP. |
