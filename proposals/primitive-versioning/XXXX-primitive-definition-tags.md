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

This SEP adds optional collection-level and per-primitive definition tags to MCP discovery and list responses so servers and clients can detect definition drift between discovery and invocation. At the collection layer, responses extending a new internal `TaggedCacheableResult` interface—`server/discover`, `tools/list`, `prompts/list`, `resources/list`, and `resources/templates/list`, plus extension list endpoints that opt in—may carry a non-empty opaque `tag` string identifying the advertised collection state (`ReadResourceResult` on `resources/read` remains on `CacheableResult` without `tag`). At the per-primitive layer, individual `Tool`, `Prompt`, `Resource`, and `ResourceTemplate` descriptors may also carry an optional non-empty `tag` string identifying that descriptor's state, allowing servers to verify unchanged primitives without catalog history and update isolated primitives in place without invalidating an entire catalog.

Whenever a client prepares `tools/call`, `prompts/get`, `resources/read`, or a multi-round-trip retry from tagged discovery or list results, it pins those tags at preparation time and sends them as separate fields in `params._meta`: `io.modelcontextprotocol/knownTags` for collection tags, `io.modelcontextprotocol/primitiveTag` for the single invoked primitive (`O(1)` per call), and `io.modelcontextprotocol/resourceTemplate` when `resources/read` expands a tagged `ResourceTemplate`. On Streamable HTTP, clients mirror non-empty `knownTags` in `Mcp-Known-Tags` and `primitiveTag` in `Mcp-Primitive-Tag`. Enforcing servers evaluate supplied tags before lookup, schema validation, and side effects: compatible calls execute once and may return `io.modelcontextprotocol/staleTags` and/or `io.modelcontextprotocol/stalePrimitive` in `result._meta` to trigger deduplicated background refreshes without replay, while incompatible calls fail before execution with JSON-RPC error `-32030` (`DefinitionTagMismatchError`). Identical collection `tag` values across cursor pages guard paginated list assembly, and optional `knownTags` on `server/discover` and `subscriptions/listen` support single-round-trip cache validation and stateless reconnect catch-up.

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

### Rolling deployments, large catalogs, and multi-backend gateways

During a rolling update behind a shared endpoint, discovery and invocation routinely land on different replicas:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Replica A (v1)
    participant B as Replica B (v2)
    C->>A: tools/list
    A-->>C: search (tag: "S1"), publish_report (tag: "P1"), tag: "L1"
    C->>B: tools/call publish_report { report_id }
    Note over B: v2 requires destination<br/>without tags, looks like bad args
    B-->>C: CallToolResult (isError: true, missing "destination")
    C->>A: tools/list (refresh)
    A-->>C: search (tag: "S1"), publish_report (tag: "P1"), tag: "L1"
```

Without definition references on `tools/call`, Replica B cannot tell whether the model omitted `destination` against `v2` or prepared a valid call against `v1`, and an L7 router cannot steer the `v1` call to Replica A. Even if the client refreshes `tools/list` after the tool error, hitting Replica A returns the `v1` catalog again.

At the same time, collection-level and primitive-level state fail in complementary ways when used alone:

- **Collection-only blast radius and statefulness:** On a server exposing 5,000 tools, filtering catalogs per caller, or aggregating multiple independently deployed upstream backends, a single collection tag `L1` changes to `L2` whenever *any* tool changes or an upstream backend adds an unrelated tool. Without per-primitive tags, Replica B receiving `L1` on a call to an untouched tool (`search`) cannot tell that `search` is unchanged unless it retains prior catalog snapshots, reconstructs that caller's filtered `L1` list, or consults a precomputed compatibility index—and editing one tool in place forces callers of all 4,999 unaffected tools to re-fetch `tools/list`.
- **Per-primitive-only blind spots:** Tagging individual primitives alone cannot represent `server/discover` `instructions`, empty collections, item removals, cross-page cursor skew during pagination, or single-round-trip startup checks (`server/discover` and `subscriptions/listen`).

Pairing collection tags as the base layer with optional per-primitive tags addresses both: collection tags cover catalog membership, pagination order, and server-wide instructions, while per-primitive tags (`S1`, `P1`) let stateless replicas verify unchanged definitions directly (`S1 == S1`) and let servers update one primitive in place (`P1 -> P2`, keeping `L1` unchanged) with zero churn for callers of untouched primitives.

### Why TTLs, notifications, and `serverInfo.version` are insufficient

[SEP-2549] (`ttlMs`) and `notifications/*/list_changed` reduce stale reads, but neither binds an invocation to the definition used to build it:

- Clients persist catalogs across process restarts (permitted once [SEP-2567] removed session-scoped list variation) to avoid blocking cold start on `tools/list`, invoking tools optimistically before re-checking freshness.
- Prepared work outlives the client's cache: an agent can construct a `tools/call` against `(L1, P1)` and pause for human approval while a background notification refreshes the cache to `(L1, P2)` or `(L2, P2)`. Updating the cache does not rewrite the arguments of the pending call, and stamping `P2` onto that call would misrepresent what the user approved.
- Over Streamable HTTP, `subscriptions/listen` is a long-lived stream pinned to a single replica—typically the last connection drained during a deploy while unary RPCs already hit updated replicas—and reconnecting opens a fresh stream with no record of what tags the client held before the disconnect.
- Paginated `tools/list` traversals can straddle a rollout across `cursor` pages, mixing entries from two catalog revisions, while out-of-order responses to concurrent refreshes can overwrite a newer catalog with an older one.
- `Implementation.version` in `serverInfo` identifies server software builds rather than advertised definitions: dynamic, caller-filtered, or gateway-aggregated catalogs change without a binary release, while code releases bump `version` without altering definitions.

## Specification

The normative rules below are self-contained and specify both collection-level and per-primitive definition tags. Paginated caching rules build on [transports-wg#77], which establishes the assembled collection (rather than an individual cursor page) as the cacheable unit. Exact line-by-line diffs against `modelcontextprotocol/modelcontextprotocol` (`draft`) are recorded in [`spec-changes-base-collection-tags.md`](spec-changes-base-collection-tags.md) and [`spec-changes-per-primitive-tags.md`](spec-changes-per-primitive-tags.md).

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://datatracker.ietf.org/doc/html/bcp14) ([RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119), [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174)).

### Schema Changes

The TypeScript schema (`schema/draft/schema.ts`) adds `TaggedMethod`, `KnownTags`, `StaleTags`, `StalePrimitive`, reserved `_meta` properties on requests and results, an `@internal` `TaggedCacheableResult` subtype of `CacheableResult`, optional `tag` fields on `Tool`, `Prompt`, `Resource`, and `ResourceTemplate`, and error code `-32030` (`DefinitionTagMismatchError` — provisional code subject to final MCP error-code registry allocation):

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

/**
 * Identifies a single invoked primitive whose client-supplied
 * `io.modelcontextprotocol/primitiveTag` was outdated or omitted.
 *
 * Exactly one target identifier MUST be set according to how the request
 * resolved:
 * - `name` for `tools/call` and `prompts/get`
 * - `uri` for `resources/read` matched against a direct `Resource`
 * - `uriTemplate` for `resources/read` matched against a `ResourceTemplate`
 *
 * `tag` carries the client's outdated `primitiveTag` (non-empty string) or
 * `null` when omitted. Servers MUST NOT place their current tag in `tag`.
 */
export interface StalePrimitive {
  name?: string;
  /** @format uri */
  uri?: string;
  /** @format uri-template */
  uriTemplate?: string;
  tag: string | null;
}

export interface RequestMetaObject extends MetaObject {
  // ... existing fields ...
  "io.modelcontextprotocol/knownTags"?: KnownTags;
  /** @minLength 1 */
  "io.modelcontextprotocol/primitiveTag"?: string;
  /**
   * @format uri-template
   * @minLength 1
   */
  "io.modelcontextprotocol/resourceTemplate"?: string;
}

export interface ResultMetaObject extends MetaObject {
  // ... existing fields ...
  "io.modelcontextprotocol/staleTags"?: StaleTags;
  "io.modelcontextprotocol/stalePrimitive"?: StalePrimitive;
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

export interface Tool extends BaseMetadata, Icons {
  // ... existing fields ...
  /** @minLength 1 */
  tag?: string;
  _meta?: MetaObject;
}

export interface Prompt extends BaseMetadata, Icons {
  // ... existing fields ...
  /** @minLength 1 */
  tag?: string;
  _meta?: MetaObject;
}

export interface Resource extends BaseMetadata, Icons {
  // ... existing fields ...
  /** @minLength 1 */
  tag?: string;
  _meta?: MetaObject;
}

export interface ResourceTemplate extends BaseMetadata, Icons {
  // ... existing fields ...
  /** @minLength 1 */
  tag?: string;
  _meta?: MetaObject;
}

// Unchanged: BaseMetadata, PromptArgument, and ResourceContents MUST NOT include `tag`.

export const DEFINITION_TAG_MISMATCH = -32030;

/**
 * Structured `error.data` payload for `DefinitionTagMismatchError`.
 * At least one of `staleTags` or `stalePrimitive` MUST be present.
 */
export interface TagMismatchErrorData {
  staleTags?: StaleTags;
  stalePrimitive?: StalePrimitive;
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

### Tag Semantics, Coverage, and Independent Change Rates

#### Collection `tag` Coverage

Servers **MAY** include `tag` on `resultType: "complete"` responses for the five core discovery and list methods (`server/discover`, `tools/list`, `prompts/list`, `resources/list`, `resources/templates/list`) and on extension list results that extend `TaggedCacheableResult`. Servers **MUST NOT** include `tag` on `ReadResourceResult` (`resources/read`), which returns resource content rather than a definition collection.

| Method | Result Type | Covered State | Excluded Envelope Fields |
| --- | --- | --- | --- |
| `server/discover` | `DiscoverResult` | `supportedVersions`, `capabilities`, `instructions` | `resultType`, `ttlMs`, `cacheScope`, `tag`, result `_meta` |
| `tools/list` | `ListToolsResult` | `Tool` membership and traversal order; when `Tool.tag` is omitted, all `Tool` fields (`name`, `title`, `description`, `icons`, `inputSchema`, `outputSchema`, `annotations`, item-level `_meta`) | `resultType`, `ttlMs`, `cacheScope`, `tag`, `nextCursor`, result `_meta` |
| `prompts/list` | `ListPromptsResult` | `Prompt` membership and traversal order; when `Prompt.tag` is omitted, all `Prompt` fields (`name`, `title`, `description`, `icons`, `arguments`, item-level `_meta`) | `resultType`, `ttlMs`, `cacheScope`, `tag`, `nextCursor`, result `_meta` |
| `resources/list` | `ListResourcesResult` | `Resource` membership and traversal order; when `Resource.tag` is omitted, all `Resource` fields (`uri`, `name`, `title`, `description`, `icons`, `mimeType`, `size`, `annotations`, item-level `_meta`) | `resultType`, `ttlMs`, `cacheScope`, `tag`, `nextCursor`, result `_meta` |
| `resources/templates/list` | `ListResourceTemplatesResult` | `ResourceTemplate` membership and traversal order; when `ResourceTemplate.tag` is omitted, all `ResourceTemplate` fields (`uriTemplate`, `name`, `title`, `description`, `icons`, `mimeType`, `annotations`, item-level `_meta`) | `resultType`, `ttlMs`, `cacheScope`, `tag`, `nextCursor`, result `_meta` |

#### Per-Primitive `tag` Coverage

Servers **MAY** also include `tag` on individual `Tool`, `Prompt`, `Resource`, and `ResourceTemplate` descriptors. Servers **MUST NOT** place `tag` on `BaseMetadata`, `PromptArgument`, or `ResourceContents`.

| Descriptor Type | List Method | Covered Descriptor Fields | Excluded Fields |
| --- | --- | --- | --- |
| `Tool` | `tools/list` | `name`, `title`, `description`, `icons`, `inputSchema`, `outputSchema`, `annotations`, and item-level `_meta` (including `_meta.ui`) | `Tool.tag` |
| `Prompt` | `prompts/list` | `name`, `title`, `description`, `icons`, `arguments` (all `PromptArgument` entries), and item-level `_meta` | `Prompt.tag` |
| `Resource` | `resources/list` | `uri`, `name`, `title`, `description`, `icons`, `mimeType`, `size`, `annotations`, and item-level `_meta` (including `_meta.ui`) — descriptor metadata only, not dynamic `resources/read` payloads | `Resource.tag` |
| `ResourceTemplate` | `resources/templates/list` | `uriTemplate`, `name`, `title`, `description`, `icons`, `mimeType`, `annotations`, and item-level `_meta` | `ResourceTemplate.tag` |

#### Opacity, Determinism, Scope, and TTL Orthogonality

When present, every collection `tag` and per-primitive `tag` **MUST** be a non-empty string (`minLength: 1`); servers that do not emit tags omit the property rather than sending `null` or `""`. Clients **MUST** treat all `tag` values as opaque strings and compare them solely for exact code-point equality; clients **MUST NOT** parse, sort, or infer version chronology from tag values.

For a given service, method or primitive, and effective request context (including authorization, negotiated client capabilities, and request-context selectors), servers **SHOULD** compute `tag` deterministically—such as a cryptographic digest over canonicalized definitions or a shared revision identifier—so every replica serving identical definitions produces the same `tag` regardless of transport framing or HTTP content compression. For per-primitive tags to let a newly deployed replica verify an unchanged primitive without prior catalog state, an unchanged primitive's `tag` **SHOULD** remain stable across unrelated server releases and unrelated catalog edits. Whenever caller identity, scopes, or permissions alter which definitions are visible, servers **MUST** set `cacheScope: "private"` on the enclosing collection even if individual definitions contain no personally identifiable information.

Definition tags are orthogonal to TTL expiration: collection and per-primitive `tag` values **MUST NOT** extend `ttlMs`. Observing an unchanged `tag` does not reset `t_received` unless the client completes a fresh fetch of the collection.

#### Independent Change Rates When Both Layers Are Published

When a server publishes **only** a collection `tag` on a list endpoint, any change to collection membership, pagination traversal order, or any covered field of any entry **MUST** produce a different collection `tag`.

When a server publishes **both** a collection `tag` (`L1`) and per-primitive `tag` values (`S1`, `P1`) on a list endpoint, the two layers track distinct dimensions of change:

- **Collection `tag` changes (`L1 -> L2`)** **MUST** occur whenever a primitive is added, removed, or renamed, whenever pagination traversal order changes, or whenever any untagged entry in that collection changes. Changing a primitive's `title` or `description` in a way that alters how a model or caller selects *between* primitives in the catalog **SHOULD** also change the collection `tag`. Unchanged primitives retain their existing `tag` (`S1`), so a replica holding `L2` can verify an incoming call to `S1` directly (`S1 == S1`) while attaching `staleTags` so the client refreshes `L1 -> L2` in the background.
- **Per-primitive `tag` changes (`P1 -> P2`)** **MUST** occur whenever any covered field of that descriptor changes. For isolated in-place edits—such as tightening parameter constraints, adding an optional argument, updating `outputSchema`, or adding a confirmation dialog in `_meta.ui`—servers **MAY** leave the collection `tag` unchanged (`L1` stays `L1` by computing `L1` over ordered primitive identifiers and catalog-selection metadata rather than full descriptor bodies). Callers of untouched primitives (`L1`, `S1`) match both tags and neither fail nor re-fetch `tools/list`, while callers of the edited primitive (`L1`, `P1`) are caught via `primitiveTag`. When multiple primitives share coupled conventions (such as shared currency units across `get_price` and `charge`), servers **MAY** fold a shared group revision into each coupled primitive's `tag` so they rotate together.

Keeping `L1` unchanged across isolated in-place edits carries one cold-start trade-off: a reconnecting client that validates persisted caches solely by sending collection `knownTags` on `server/discover` or `subscriptions/listen` will not observe an in-place `P1 -> P2` edit until `ttlMs` expires, a `notifications/*/list_changed` notification arrives, or that primitive is invoked with `primitiveTag: "P1"`. Servers requiring `server/discover` or `subscriptions/listen` alone to surface every in-place edit **MAY** change both `L1 -> L2` and `P1 -> P2` on every edit, retaining stateless `S1 == S1` compatibility verification on untouched primitives.

### Request Tag Pinning (`knownTags`, `primitiveTag`, and `resourceTemplate`)

Whenever a server supplies a collection `tag` and/or a per-primitive `tag` on the discovery or list responses that a client uses to prepare an invocation, the client **MUST** capture those tags at preparation time and include them in `params._meta`. Clients and servers **MUST** transmit `io.modelcontextprotocol/knownTags` and `io.modelcontextprotocol/primitiveTag` as separate `_meta` fields and **MUST NOT** concatenate them into a composite string (such as `"L1:P1"`). On each invocation, `io.modelcontextprotocol/primitiveTag` carries **only** the single target descriptor's `tag` (`O(1)` per call, never a map of all cached primitive tags).

| Request Method | Client Requirement | `params._meta` Fields and Server Handling |
| --- | --- | --- |
| `tools/call` | **MUST** when prepared from tagged discovery/list results | `knownTags` (`"tools/list"` when tagged, `"server/discover"` when held) and `primitiveTag` (when the invoked `Tool` carried `tag`). Omit `resourceTemplate`. |
| `prompts/get` | **MUST** when prepared from tagged discovery/list results | `knownTags` (`"prompts/list"` when tagged, `"server/discover"` when held) and `primitiveTag` (when the invoked `Prompt` carried `tag`). Omit `resourceTemplate`. |
| `resources/read` | **MUST** when prepared from tagged discovery/list results | `knownTags` (`"resources/list"` and/or `"resources/templates/list"` for whichever tagged collection(s) supplied the descriptor or template used to prepare the read, plus `"server/discover"` when held), `primitiveTag` (when that `Resource` or `ResourceTemplate` carried `tag`), and—**REQUIRED** alongside `primitiveTag` when prepared by expanding a tagged `ResourceTemplate`—`resourceTemplate` set to that template's RFC 6570 `uriTemplate` string. Direct `resources/read` calls for URIs obtained outside discovery (for example, from user input or tool output) have no known collection or primitive tags and omit them. |
| `server/discover` | **MAY** when holding persisted cached tags | `knownTags` containing any cached `TaggedMethod` keys (omit `primitiveTag` and `resourceTemplate`). Server **MAY** report mismatched collections in `result._meta["io.modelcontextprotocol/staleTags"]` for single-round-trip startup validation and **MUST NOT** reject `server/discover` with `-32030`. |
| `subscriptions/listen` | **MAY** on stream open or reconnect | `knownTags` containing cached list tags for subscribed domains (omit `primitiveTag` and `resourceTemplate`). When a supplied tag differs from the server's current tag for a subscribed notification type, the server (including a stateless replica after a rolling-deploy drain) **SHOULD** emit the corresponding `notifications/*/list_changed` immediately after `notifications/subscriptions/acknowledged` (`notifications/resources/list_changed` covers both `resources/list` and `resources/templates/list`; `server/discover` has no `list_changed` notification). |

On `resources/read`, unlike `tools/call` and `prompts/get` (where `params.name` names the exact descriptor), `params.uri` contains only the expanded URI. Including `io.modelcontextprotocol/resourceTemplate` alongside `primitiveTag` lets the server disambiguate overlapping templates (such as `files://{path}` versus `files://public/{name}`) and identify which template drifted even when a `uriTemplate` pattern edit causes `params.uri` to stop matching. When `resourceTemplate` is present, the server **MUST** verify that `params.uri` is an expansion of that named template, that the read will be dispatched under that template's definition, and that `primitiveTag` matches it; if the named template no longer exists, does not match `params.uri`, or the server would dispatch the read via a different template, the server **MUST** treat the request as a primitive mismatch (`stalePrimitive.uriTemplate` set to the client-supplied `resourceTemplate`, returning `-32030` or accepting with `stalePrimitive` per server policy). When `resourceTemplate` is omitted alongside `primitiveTag`, the server **MUST** evaluate `primitiveTag` against the listed `Resource` whose `uri` equals `params.uri` exactly, if one exists, and only otherwise against the template selected by its own routing rules. Clients **SHOULD** omit `resourceTemplate` whenever `primitiveTag` is absent or when `resources/read` was prepared from a direct `Resource` entry.

Clients **MUST** pin `knownTags`, `primitiveTag`, and `resourceTemplate` to the prepared call when arguments or URIs are constructed—preserving those exact values across human-in-the-loop approval prompts, queuing delays, and retries—and **MUST NOT** overwrite a prepared request's pinned fields if a background refresh updates the client's cache before the request is sent. Clients holding no known collection tags **SHOULD** omit `io.modelcontextprotocol/knownTags` rather than sending an empty `{}` object.

### Pre-Execution Evaluation, Staleness Hints, and Error Semantics

Servers that enforce definition tags **MUST** complete evaluation of `knownTags`, `primitiveTag`, and `resourceTemplate` before returning any primitive-lookup or argument-validation error, and before task creation or any side effects; servers **MAY** consult the target primitive's current definition to decide whether a stale tag is compatible with execution. Verification **MUST** reflect the backend implementation that actually executes the request; a gateway that checks its own cached tags and forwards to an incompatible backend, or rewrites tool names/schemas without mapping advertised `primitiveTag` values to backend definitions, violates this requirement.

| Client Tags vs. Server State | Server Policy | Wire Response | Required Client Action |
| --- | --- | --- | --- |
| All supplied collection and primitive tags match current server definitions (and no required tag is missing) | Honor | Normal JSON-RPC `result` (no `staleTags` or `stalePrimitive`) | Process result normally |
| One or more collection tags and/or `primitiveTag` are outdated or omitted, but the server determines the call is compatible with current execution | Accept stale | Normal JSON-RPC `result` carrying `staleTags` and/or `stalePrimitive` in `result._meta` | Process result; **MUST NOT** replay the executed call; invalidate named caches per deduplication rules |
| A supplied collection tag or `primitiveTag` cannot be honored, or a tag required by server policy was omitted | Reject pre-execution | JSON-RPC error `-32030` (`DefinitionTagMismatchError`) with `staleTags` and/or `stalePrimitive` in `error.data` | No side effects ran; invalidate named caches, re-fetch definitions, then rebuild call, replan, or surface error |

Servers **MUST** report pre-execution tag rejections as JSON-RPC Protocol Errors with code `-32030` (`DefinitionTagMismatchError`, containing at least one of `staleTags` or `stalePrimitive` in `error.data`) and **MUST NOT** wrap tag mismatches inside `CallToolResult` with `isError: true`.

Servers **MUST** populate `staleTags` and `stalePrimitive` selectively according to which layer actually differed (or lacked a required tag):

- Include a method in `staleTags` **only** when that method's collection tag differed from the server's current collection tag or was omitted when required by policy. When an in-place primitive edit left the collection `tag` unchanged (`L1 == L1`), servers **MUST NOT** report `"L1"` in `staleTags`.
- Include `stalePrimitive` **only** when `io.modelcontextprotocol/primitiveTag` differed from the target primitive's current `tag` (including when the target primitive or `resourceTemplate` was removed or renamed) or was omitted when required by policy. When the collection `tag` changed (`L1 -> L2`) due to an unrelated primitive edit while the invoked primitive's `tag` still matches (`S1 == S1`), servers **MUST NOT** include `stalePrimitive`.

Both `staleTags` and `stalePrimitive` (whether in `result._meta` or `error.data`) obey the **tag acquisition invariant**:

- Each key in `staleTags` maps to the **exact outdated tag string supplied by the client** for that method, or `null` if the client omitted a tag for that method.
- `stalePrimitive` sets **exactly one** target identifier (`name` for `tools/call` and `prompts/get`, `uri` for a direct `Resource`, or `uriTemplate` for a `ResourceTemplate`) and sets `stalePrimitive.tag` to the **exact outdated `primitiveTag` string supplied by the client**, or `null` if the client omitted `primitiveTag`.
- Servers **MUST NOT** place their current collection tag in `staleTags` or their current primitive tag in `stalePrimitive.tag`; clients acquire valid tags exclusively from discovery and list responses.

Servers that do not enforce definition tags **MUST** ignore unknown method keys and unrecognized values in `io.modelcontextprotocol/knownTags`, `io.modelcontextprotocol/primitiveTag`, and `io.modelcontextprotocol/resourceTemplate` rather than rejecting the request with `-32602` (`Invalid params`). (On Streamable HTTP, structural validity and header–body equivalence for `knownTags` and `primitiveTag` remain enforced during `Mcp-Known-Tags` and `Mcp-Primitive-Tag` validation.) A server **MUST NOT** return `-32030` in response to a request whose `io.modelcontextprotocol/protocolVersion` predates the protocol version introducing this SEP.

#### Wire Examples

Discovery response advertising both a collection `tag` and per-primitive `tag` values (`tools/list`):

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
    "cacheScope": "private",
    "tag": "sha256-9f86d081884c7d65"
  }
}
```

Tool invocation carrying separate pinned `knownTags` and `primitiveTag` (`tools/call`):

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
      },
      "io.modelcontextprotocol/primitiveTag": "sha256-7d793037a0760186"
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
      "io.modelcontextprotocol/knownTags": {
        "server/discover": "sha256-4b227777d4dd1fc6",
        "resources/templates/list": "sha256-1b4f0e9851971998"
      },
      "io.modelcontextprotocol/primitiveTag": "sha256-60303ae22b998861",
      "io.modelcontextprotocol/resourceTemplate": "reports://{workspace}/{report_id}"
    }
  }
}
```

Compatible in-place tool edit accepted (an optional parameter was added to `publish_report` while `tools/list` kept its collection `tag`; executed once, client refreshes `tools/list` in background without replaying):

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "content": [{ "type": "text", "text": "Published rpt_42." }],
    "isError": false,
    "_meta": {
      "io.modelcontextprotocol/stalePrimitive": {
        "name": "publish_report",
        "tag": "sha256-7d793037a0760186"
      }
    }
  }
}
```

Incompatible in-place tool edit rejected before execution (`publish_report` now requires `destination` while `server/discover` was omitted when required by policy):

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "error": {
    "code": -32030,
    "message": "Definition tag mismatch for tool publish_report and server/discover",
    "data": {
      "staleTags": {
        "server/discover": null
      },
      "stalePrimitive": {
        "name": "publish_report",
        "tag": "sha256-7d793037a0760186"
      }
    }
  }
}
```

### Cache Invalidation, Concurrent Deduplication, and Pagination

Per-primitive tags do not add per-primitive fetch or delta RPCs: refreshing stale definitions always re-fetches the enclosing collection (`tools/list` or `prompts/list` for `stalePrimitive.name`, `resources/list` for `stalePrimitive.uri`, and `resources/templates/list` for `stalePrimitive.uriTemplate`). Receiving `staleTags`, `stalePrimitive`, or `-32030` (`DefinitionTagMismatchError`) immediately invalidates the affected cached collection(s), even if `ttlMs` has not elapsed.

When multiple requests prepared from the same cached catalog are in flight concurrently, clients **SHOULD** deduplicate refreshes using the outdated tags echoed in `staleTags` and `stalePrimitive`:

1. **Collection hints (`staleTags`):** If `staleTags[method]` is a non-`null` string `L`, refresh `method` only if the local cache for `method` still holds `tag === L`. If `staleTags[method]` is `null`, refresh `method` only if no refresh of `method` has completed since the originating request was prepared.
2. **Per-primitive hints (`stalePrimitive`):** If `stalePrimitive.tag` is a non-`null` string `P`, refresh the parent list collection only if the local cached descriptor for that primitive (`name`, `uri`, or `uriTemplate`) still exists and holds `tag === P`; once an earlier refresh updates that descriptor to `P2` (or removes it), ignore concurrent responses still reporting `P` even though the collection `tag` remained `L1`. If `stalePrimitive.tag` is `null`, refresh the parent list collection only if no refresh of that collection has completed since the originating request was prepared.

Because opaque tags have no ordering and responses from replicas in a rolling deploy can arrive out of order, clients **SHOULD** serialize or single-flight refreshes per collection cache key so a delayed response from an earlier refresh cannot overwrite a completed later refresh.

Clients **MUST** bound automatic `-32030` refresh-and-reprepare loops per operation: if refreshing a stale collection makes no progress—meaning every reported `staleTags[method]` re-fetches the exact same collection `tag` (or still omits `tag` when `null`) and any reported `stalePrimitive` re-fetches a descriptor still carrying the exact same `stalePrimitive.tag` (or still omitting `tag` when `null`)—or after a bounded attempt limit (for example, at most two retries), the client **MUST** stop retrying automatically and surface the mismatch rather than looping against a split rollout.

For paginated list endpoints (`tools/list`, `prompts/list`, `resources/list`, `resources/templates/list`, and paginated extension lists):

- Consistent with [transports-wg#77], the cacheable and tagged unit is the complete assembled collection across all pages. Clients **MUST NOT** cache individual cursor pages or re-fetch an expired page by `cursor`; any expiry or invalidation requires re-fetching from page 1 without `cursor`.
- When a server includes a collection `tag` on a paginated list response, every page of a consistent traversal **MUST** carry the identical collection `tag` string, and the server **MUST** maintain a consistent item traversal order for a given collection `tag` so equal tags across pages cannot mask skipped or duplicated items.
- If any continuation page (`cursor` present) returns a collection `tag` that differs from page 1's `tag`—or omits `tag` when page 1 included one, or includes `tag` when page 1 omitted it—the client **MUST** discard all pages accumulated in that traversal and restart from page 1 without `cursor`. Clients **MUST** bound automatic pagination restarts (for example, at most two restarts per fetch) to prevent retry loops during an active rollout.

### Multi Round-Trip Requests (MRTR)

Under [SEP-2322], `tools/call`, `prompts/get`, and `resources/read` may return `InputRequiredResult` (`resultType: "input_required"`) with an opaque `requestState` token that the client echoes alongside `inputResponses` on a follow-up request:

- Clients retrying an MRTR exchange with `inputResponses` and/or `requestState` **MUST** echo the exact pinned `io.modelcontextprotocol/knownTags`, `io.modelcontextprotocol/primitiveTag`, and `io.modelcontextprotocol/resourceTemplate` sent on the initial request, even if a background refresh updated the client's cache while waiting for user or model input.
- If `InputRequiredResult._meta` contains `io.modelcontextprotocol/staleTags` or `io.modelcontextprotocol/stalePrimitive`, the client **MUST NOT** abort the in-progress MRTR exchange; it marks the affected caches stale separately (subject to concurrent-request deduplication).
- Servers enforcing definition tags **SHOULD** bind the honored definition state (or accepted `knownTags` and `primitiveTag`) inside the integrity-protected `requestState` payload and verify it on retry, returning `-32030` (`DefinitionTagMismatchError`) before side effects if definitions changed incompatibly between round trips.
- If a retry fails with `-32030`, the client **MUST** discard `requestState`, refresh the stale collection(s), and re-prepare the operation from scratch rather than re-sending the stale `requestState`.

### Streamable HTTP Binding (`Mcp-Known-Tags` and `Mcp-Primitive-Tag`)

On Streamable HTTP, clients mirror pinned tags into standard HTTP request headers so L7 load balancers, rollout routers, and API gateways can steer requests to a replica serving matching collection and primitive versions without parsing JSON-RPC bodies:

- When `params._meta["io.modelcontextprotocol/knownTags"]` contains one or more entries, the client **MUST** mirror that map in `Mcp-Known-Tags`; when `knownTags` is absent or empty (`{}`), the client **MUST NOT** send `Mcp-Known-Tags`.
- When `params._meta["io.modelcontextprotocol/primitiveTag"]` is present, the client **MUST** mirror that value in `Mcp-Primitive-Tag`; when `primitiveTag` is absent, the client **MUST NOT** send `Mcp-Primitive-Tag`.
- `io.modelcontextprotocol/resourceTemplate` remains in `params._meta` only and has no HTTP header mirror: `Mcp-Method`, `Mcp-Name` (`params.uri`), `Mcp-Known-Tags`, and `Mcp-Primitive-Tag` already carry all routing selectors, whereas `resourceTemplate` only disambiguates overlapping templates inside the executing server.

#### Header Syntax and Value Encoding

`Mcp-Known-Tags` is a comma-separated list of `<method>=<encoded-tag>` members, while `Mcp-Primitive-Tag` is a singleton field carrying one value encoded per Streamable HTTP Value Encoding ([SEP-2243]):

```abnf
Mcp-Known-Tags    = member *( OWS "," OWS member )
member            = method-key "=" encoded-tag
method-key        = 1*safe-char
encoded-tag       = 1*safe-char / base64-sentinel
safe-char         = %x21 / %x23-2B / %x2D-3C / %x3E-5B / %x5D-7E ; visible ASCII except '"' (0x22), "," (0x2C), "=" (0x3D), "\" (0x5C)

Mcp-Primitive-Tag = plain-value / base64-sentinel
plain-value       = VCHAR [ *( SP / HTAB / VCHAR ) VCHAR ] ; visible ASCII (internal SP/HTAB allowed), not starting with "=?base64?" and ending with "?="
base64-sentinel   = "=?base64?" 1*( ALPHA / DIGIT / "+" / "/" ) *2"=" "?="
```

In `Mcp-Known-Tags`, each `<encoded-tag>` uses literal ASCII when composed solely of `<safe-char>` (`0x21`–`0x7E` excluding `"`, `,`, `=`, and `\`) and not starting with `=?base64?` and ending with `?=`; any tag containing `"`, `,`, `=`, `\`, whitespace (`0x20`, `0x09`), control characters, non-ASCII UTF-8 bytes, or matching `=?base64?...?=` **MUST** use the Base64 sentinel format (`=?base64?{Base64EncodedValue}?=`, standard RFC 4648 Base64 over UTF-8 bytes with lowercase markers). Per [RFC 9110 §5.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-5.3) and [§5.6.1](https://www.rfc-editor.org/rfc/rfc9110.html#section-5.6.1), recipients combine multiple `Mcp-Known-Tags` header lines with `,` before parsing, ignore empty list elements, and split each member on its first `=` (`0x3D`) so `=` inside `=?base64?...?=` sentinels and padding remains part of `<encoded-tag>`. Extension list methods in `Mcp-Known-Tags` **MUST** use `<method-key>` names composed solely of `<safe-char>`. Duplicate method keys, empty keys, or empty tag values in `Mcp-Known-Tags` are malformed (`400 Bad Request` / `-32020`).

In `Mcp-Primitive-Tag`, the tag is encoded using the same Streamable HTTP Value Encoding rule as `Mcp-Name` and `Mcp-Param-{Name}`: literal visible ASCII (with optional internal `SP`/`HTAB`) when free of leading/trailing whitespace, control characters, and non-ASCII bytes and not matching `=?base64?...?=`, and otherwise `=?base64?{Base64EncodedValue}?=`. Because `Mcp-Primitive-Tag` is a singleton header field, sending multiple `Mcp-Primitive-Tag` header lines or an empty value is malformed (`400 Bad Request` / `-32020`).

```http
POST /mcp HTTP/1.1
Host: mcp.example.com
Content-Type: application/json
MCP-Protocol-Version: 2027-XX-XX
Mcp-Method: tools/call
Mcp-Name: publish_report
Mcp-Known-Tags: server/discover=sha256-4b227777d4dd1fc6, tools/list==?base64?djI6dG9vbHM9MSx1aT0x?=
Mcp-Primitive-Tag: sha256-7d793037a0760186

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
      },
      "io.modelcontextprotocol/primitiveTag": "sha256-7d793037a0760186"
    }
  }
}
```

#### HTTP Server Validation Order and Status Codes

Servers processing Streamable HTTP requests **MUST** decode `Mcp-Known-Tags` and `Mcp-Primitive-Tag` and verify exact equivalence against `params._meta["io.modelcontextprotocol/knownTags"]` and `params._meta["io.modelcontextprotocol/primitiveTag"]`—rejecting requests where either header is malformed, where `Mcp-Known-Tags` is present alongside an absent or empty `knownTags` (or omitted alongside a non-empty `knownTags`), or where `Mcp-Primitive-Tag` is present alongside an absent `primitiveTag` (or omitted alongside a present `primitiveTag`)—with HTTP `400 Bad Request` and JSON-RPC error `-32020` (`HeaderMismatch`).

When a server enforces both Streamable HTTP header validation ([SEP-2243]) and definition tags, it **MUST** evaluate incoming requests in three ordered stages:

1. **Standard transport headers, request envelope, and required `_meta`** (`MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, `Mcp-Known-Tags` and `Mcp-Primitive-Tag` header–body equivalence, required `_meta` fields, and client capability checks), returning HTTP `400 Bad Request` with `-32020` (`HeaderMismatch`), `-32022` (`UnsupportedProtocolVersion`), `-32021` (`MissingRequiredClientCapability`), or `-32602` (`Invalid params`) on failure.
2. **Definition tags** (`params._meta["io.modelcontextprotocol/knownTags"]`, `params._meta["io.modelcontextprotocol/primitiveTag"]`, and `params._meta["io.modelcontextprotocol/resourceTemplate"]`), returning HTTP `200 OK` or `409 Conflict` with a JSON-RPC `DefinitionTagMismatchError` (`-32030`) body on failure. Servers **MUST NOT** return HTTP `400 Bad Request` for `-32030`.
3. **Tool-derived `x-mcp-header` (`Mcp-Param-{Name}`) headers and per-method request processing**, returning HTTP `400 Bad Request` with `-32020` (`HeaderMismatch`) on `Mcp-Param-*` mismatch, followed by normal method execution and error reporting (such as `CallToolResult` with `isError: true` for invalid tool arguments, or `-32602` for invalid `prompts/get` arguments or missing resources).

Running stage 2 before stage 3 guarantees that when a tool adds or renames an `x-mcp-header` property in `inputSchema`, a caller holding the prior tool definition receives `-32030` (`DefinitionTagMismatch`) rather than a misleading `-32020` (`HeaderMismatch`). Prohibiting `400 Bad Request` on stage 2 prevents clients performing modern-to-legacy fallback probing from mistaking a definition mismatch for a transport/header rejection. No HTTP response header is defined for `tag` because Streamable HTTP responses may stream over `text/event-stream` after status and headers are committed or span multiple paginated requests.

### Extension Intersections

`TaggedMethod` includes `(string & {})` so extension collection endpoints—such as `skills/list` (`ListSkillsResult` in `ext-skills`)—can extend `TaggedCacheableResult` and participate in `knownTags`, `staleTags`, and `Mcp-Known-Tags` without core schema changes, while individual `Skill` descriptors in `skills/list` may likewise declare optional `tag?: string`. Content or parameterized extension results (`GetSkillResult`, `ReadResourceDirectoryResult`) remain on `CacheableResult` without `tag`, and per-file `SkillResource.digest` verification continues to govern skill file reads on `resources/read`. In progressive-disclosure extensions where a single tool definition appears across multiple groups, keeping `Tool.tag` separate from group collection tags allows the shared tool to carry one identical `tag` across every group that exposes it.

For UI apps (`ext-apps`), item-level `_meta` (including `Tool._meta.ui` and `Resource._meta.ui`) is covered by `Tool.tag` / `Resource.tag` and by collection `tag` when descriptor tags are omitted; hosts forwarding `tools/call` on behalf of an app view **SHOULD** attach both pinned `knownTags` and `primitiveTag` from discovery. For task-augmented calls (`ext-tasks`), servers **MUST** evaluate `knownTags` and `primitiveTag` synchronously before spawning a task (returning `-32030` without creating a task on rejection, or attaching `staleTags` and/or `stalePrimitive` to `CreateTaskResult._meta` when accepting); subsequent `tasks/get`, `tasks/update`, and `tasks/cancel` calls act on an already-accepted `taskId`, omit `primitiveTag`, and **MUST NOT** be rejected due to later `tools/list` or `Tool.tag` drift, transitioning to `status: "failed"` with `-32030` in `FailedTask.error` only if a draining server cannot finish execution. Where request-context extensions such as `experimental-ext-variants` (`io.modelcontextprotocol/server-variant`) partition catalogs per request, both client cache keys and server collection/primitive `tag` computation **MUST** be partitioned by the effective variant.

## Rationale

### Two Composable Layers and Separate Wire Fields

Collection tags and per-primitive tags solve complementary parts of definition drift. Simple or small-catalog servers can emit a single collection `tag` on `TaggedCacheableResult` with near-zero discovery overhead, while large, caller-filtered, or gateway-aggregated servers add per-primitive `tag`s so replicas verify unchanged tools in `O(1)` without historical catalog state and isolate in-place single-tool edits from catalog-wide invalidation. Per-primitive `tag`s add one string per descriptor on discovery (roughly 73 bytes per entry in compact JSON for a 64-character hex digest before compression, or less with shorter encodings), while invocation overhead stays `O(1)` because `primitiveTag` carries only the single target primitive's tag rather than all cached primitive tags.

Encoding collection and primitive state as **separate `_meta` fields** (`knownTags` plus `primitiveTag`) rather than concatenating them into a composite string on each primitive (such as `"L1:P1"`) avoids four structural flaws:

1. **Standalone collection state has no primitive entry:** `server/discover` `instructions`, empty lists, and cross-page cursor consistency checks require standalone collection tags regardless.
2. **Membership edits would rewrite every primitive tag:** Embedding `L1` inside each descriptor's tag repeats `L1` across all *N* entries and rewrites all *N* primitive tags (`L1:S1 -> L2:S1`) whenever one unrelated tool is added or removed.
3. **Shared-group collisions:** When progressive-disclosure groups expose the same tool across groups `A` and `B`, composite tags assign conflicting strings (`A1:S1` versus `B1:S1`) to an identical tool definition.
4. **Independent layer transparency:** Separate fields let collection-only servers ignore `primitiveTag`, let stateless worker backends or L7 routers validate `primitiveTag` (`Mcp-Primitive-Tag`) without parsing opaque strings, and let enforcing servers attribute staleness precisely via `staleTags` versus `stalePrimitive`.

### Optional, Non-Null, Non-Empty `tag` and Excluded Types

Unlike `ttlMs`—where `0` has well-defined "immediately stale" semantics—`tag` has no valid dummy value. Making `tag` required on collections or descriptors would push static or simple servers into emitting constant placeholder strings (`"default"` or `"1"`), actively masking real definition changes. Omitting `tag` cleanly signals that a server does not publish tags at that layer. Typing `tag` as `string` (`@minLength 1`) rather than `string | null` matches MCP `schema.ts` conventions (`nextCursor`, `instructions`), prevents empty-string ambiguity in `Mcp-Known-Tags` and `Mcp-Primitive-Tag`, and reserves `null` in `StaleTags` and `StalePrimitive.tag` strictly to mean "the client omitted a tag."

At the collection layer, `@internal TaggedCacheableResult extends CacheableResult` keeps `tag` out of `ReadResourceResult` (`resources/read`), which returns parameterized resource *content* rather than a definition collection and has no downstream invocation that consumes it as a precondition. At the descriptor layer, `tag` is placed directly on `Tool`, `Prompt`, `Resource`, and `ResourceTemplate` rather than on `BaseMetadata`, `PromptArgument`, or `ResourceContents`: `BaseMetadata` is also inherited by `Implementation` (`serverInfo`) and `PromptArgument`, sub-arguments of a `Prompt` are versioned atomically by `Prompt.tag`, and `ResourceContents` items carry dynamic read payloads rather than discovered definitions.

### Template Disambiguation on `resources/read` (`resourceTemplate`)

On `tools/call` and `prompts/get`, `params.name` uniquely identifies which `Tool` or `Prompt` descriptor's `primitiveTag` the client pinned. On `resources/read`, `params` carries only the expanded `uri`. Two RFC 6570 templates in `resources/templates/list` can match the same URI (for example, `files://{path}` and `files://public/{name}`), or a template pattern edit can cause the expanded URI to stop matching any current template. Sending `io.modelcontextprotocol/resourceTemplate` alongside `primitiveTag` lets the server evaluate `primitiveTag` against the exact template expanded by the client and return `-32030` with `stalePrimitive.uriTemplate` before falling through to `-32602` (`Resource not found`).

### Mandatory Client Echo vs. Server Enforcement Policy

Publication, client echoing, and enforcement have asymmetric responsibilities. If echoing supplied collection or primitive tags were optional for conforming clients, neither rollout routers nor enforcing servers could rely on `knownTags` or `primitiveTag` being present even among upgraded peers, forcing extra capability flags. Requiring clients to pin and return whichever tags the server supplied on the discovery/list responses used to prepare a call makes server opt-in unilateral: a static server omits all tags at zero cost; a large gateway publishes both collection and per-primitive tags and steers traffic on `Mcp-Known-Tags` / `Mcp-Primitive-Tag` while accepting compatible stale calls; and a safety-critical service enforces strict pre-execution `-32030` checks.

### Tag Acquisition Invariant (Old Tag or `null`, Never Current Tag)

Returning the server's new tag (`L2` or `P2`) inside `staleTags`, `stalePrimitive`, or `-32030` error payloads would invite buggy clients to copy the new tag into the rejected request and retry immediately—bypassing updated descriptions, new confirmation dialogs in `_meta.ui`, and unit changes. Echoing only the client's outdated tag (or `null`) forces clients to read updated definitions via `*/list` or `server/discover` before constructing new calls, while giving clients an exact compare-and-invalidate token (`cached.tag === staleTag` and `cachedDescriptor.tag === stalePrimitive.tag`) to deduplicate concurrent refreshes—crucially including in-place edits where `L1` stayed `L1` and comparing collection tags alone could not tell that a peer call already refreshed `P1 -> P2`.

### Streamable HTTP Request Mirroring vs. HTTP `ETag`

Mirroring `knownTags` into `Mcp-Known-Tags` and `primitiveTag` into `Mcp-Primitive-Tag` follows the same L7 routing architecture as [SEP-2243] (`Mcp-Method`, `Mcp-Name`, `Mcp-Param-*`): Envoy, NGINX, or cloud application load balancers can route in-flight calls to replicas serving matching catalog or tool versions using header match rules without buffering and parsing JSON-RPC request bodies, while origin validation (`-32020 HeaderMismatch`) prevents header–body desynchronization.

HTTP `ETag` / `If-Match` ([RFC 9110 §13.1](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1)) was rejected as the wire mechanism for four reasons:

1. MCP runs over `stdio` and custom transports that have no HTTP headers; preconditions must live in the JSON-RPC `_meta` layer first.
2. An HTTP `ETag` identifies a selected HTTP representation (such as a single compressed cursor page of `POST /mcp`), whereas an invocation depends conjunctively on logical MCP definitions (`server/discover`, `tools/list`, *and* the target `Tool`) fetched on earlier RPCs.
3. Standard HTTP middleware (such as Apache `mod_deflate` or file-inode ETag generators) mutates or weakens `ETag` headers across compression encodings and replicas, breaking cross-replica equality.
4. `If-Match` failure returns `412 Precondition Failed` without structured `staleTags` or `stalePrimitive` data distinguishing which layer drifted or supporting advisory `accept-stale` execution.

## Backward Compatibility

This proposal is additive and requires no capability flag. Against an older server that omits `tag`, an upgraded client has no tags to pin and omits `knownTags`, `primitiveTag`, `resourceTemplate`, `Mcp-Known-Tags`, and `Mcp-Primitive-Tag`. If a client carrying persisted tags from an earlier deployment sends `knownTags` on `server/discover` or `subscriptions/listen`, older servers permit unknown keys on `RequestMetaObject` and ignore unrecognized `Mcp-Known-Tags` HTTP headers per RFC 9110; upgraded servers that do not enforce tags MUST likewise ignore unknown method keys and unrecognized values in `knownTags`, `primitiveTag`, and `resourceTemplate` rather than returning `-32602`. Because the two layers use separate fields, a client or server supporting both layers interoperates cleanly with a peer that publishes only collection `tag`s or only per-primitive `tag`s.

Against an older client, an upgraded server's collection and descriptor `tag` fields are ignored via open object schemas on `Result` and descriptor interfaces, and incoming invocations omit tag `_meta` fields. Servers MUST NOT return `-32030` (`DefinitionTagMismatchError`) when `io.modelcontextprotocol/protocolVersion` predates the protocol revision introducing this SEP, falling back instead to their untagged compatibility policy and each method's normal error reporting. On Streamable HTTP, restricting `-32030` to HTTP `200 OK` or `409 Conflict` (never `400 Bad Request`) preserves modern-to-legacy version probing, which treats `400` as a transport/header/version error.

## Security Implications

### Confirmation UI and Annotation Bypass

Changes to `Tool._meta.ui` (confirmation dialogs, visibility rules, CSP declarations) or `Tool.annotations` (`destructiveHint`, `readOnlyHint`) alter host safety gates without changing `inputSchema`. Servers publishing per-primitive tags MUST include item-level `_meta` and `annotations` in descriptor `tag` computation (and in collection `tag` computation whenever descriptor tags are omitted). Particularly when a server keeps its collection `tag` stable across in-place edits, gating destructive actions on client-rendered confirmation UI requires rejecting calls carrying stale or missing `primitiveTag` (or stale/missing `knownTags["tools/list"]`) with `-32030` before execution.

### Cross-Tenant Cache and Tag Isolation

When a server filters `tools/list`, `prompts/list`, or `resources/list` by caller authorization, a collection `tag` (and any caller-specific descriptor `tag`) encodes what that principal can see. Servers MUST set `cacheScope: "private"` whenever visibility varies by caller so shared proxies do not leak filtered catalogs or tags across principals, and MUST still enforce caller authorization on every invocation regardless of whether `knownTags` or `primitiveTag` matches. Because `staleTags` and `stalePrimitive.tag` never contain the server's current tags, unauthenticated or lower-privileged callers probing tag fields cannot extract current tags from error responses. Because a match-versus-mismatch response can still confirm a guessed tag, servers publishing `cacheScope: "private"` collections SHOULD use keyed or high-entropy tags rather than guessable sequential counters.

### Header–Body Desynchronization on Streamable HTTP

If an L7 router steers requests using `Mcp-Known-Tags` or `Mcp-Primitive-Tag` while the MCP server evaluates `params._meta` without cross-checking the headers, a crafted request could route to a legacy replica via header values while supplying different `_meta` tags in the body. Mandatory equivalence validation between decoded `Mcp-Known-Tags` / `Mcp-Primitive-Tag` and `params._meta["io.modelcontextprotocol/knownTags"]` / `params._meta["io.modelcontextprotocol/primitiveTag"]` (`400 Bad Request` / `-32020 HeaderMismatch`) closes this split-brain vector. Intermediaries enforcing routing or policy on `Mcp-Known-Tags` or `Mcp-Primitive-Tag` SHOULD verify that `MCP-Protocol-Version` indicates a protocol version requiring header–body validation.

### Multi Round-Trip State Binding

In MRTR flows, a server that pauses for user input under `(L1, P1)` and resumes on a replica running incompatible definition `P2` could misapply user input collected for `P1`'s prompt or schema. Binding the accepted `knownTags` and `primitiveTag` inside integrity-protected `requestState` and verifying compatibility before executing the resumed action prevents cross-revision state confusion.

## Reference Implementation

Working client and server implementations spanning both collection-level definition tags and per-tool `primitiveTag` are running across two open-source codebases:

- **Client — [`evalstate/fast-agent`](https://github.com/evalstate/fast-agent)** ([PR #1143](https://github.com/evalstate/fast-agent/pull/1143), [PR #1144](https://github.com/evalstate/fast-agent/pull/1144)): Persists tagged `tools/list` catalogs and per-tool tags in a salted disk cache for zero-round-trip startup, pins both `knownTags` and the invoked tool's `primitiveTag` per prepared turn via context-local state (`PreparedToolTagContext`) so background refreshes and human-approval pauses cannot overwrite in-flight calls, refreshes without replaying on staleness hints, and invalidates/replans on pre-execution tag mismatch errors.
- **Server — [`huggingface/hf-mcp-server`](https://github.com/huggingface/hf-mcp-server)** ([PR #266](https://github.com/huggingface/hf-mcp-server/pull/266)–[PR #271](https://github.com/huggingface/hf-mcp-server/pull/271) for collection tags; [PR #307](https://github.com/huggingface/hf-mcp-server/pull/307) for per-tool `primitiveTag` and enforcement modes): Computes deterministic SHA-256 tags for `tools/list`, `server/discover`, `skills/list`, and individual `Tool` descriptors, memoizes tags per caller/header selection on stateless HTTP, and supports configurable `reject`, `accept-stale` (executing when `primitiveTag` matches while attaching `staleTags`), and `ignore` policies.

Prior to upstream MCP SDK schema regeneration for top-level `tag` fields, both prototypes mirror collection and descriptor tags in `_meta` alongside top-level `tag` (excluding the `_meta` facsimile from canonical descriptor digests). Two small deltas remain between the prototype and this specification: decoupling `hf-mcp-server`'s `tools/list` collection digest from full `Tool` bodies when per-tool `tag` is active so in-place single-tool edits keep `L1` unchanged, and emitting/deduplicating `stalePrimitive` across parallel calls on compatible in-place edits, plus `Mcp-Known-Tags` / `Mcp-Primitive-Tag` HTTP header mirroring.

### Conformance Test Plan (`sep-XXXX.yaml`)

Per [SEP-2484](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2484), transitioning from `Accepted` to `Final` requires client and server scenarios in `modelcontextprotocol/conformance` with a `sep-XXXX.yaml` traceability manifest covering:

| Check ID | Role | Requirement Verified |
| --- | --- | --- |
| `tag-format-and-exclusions` | Server | `TaggedCacheableResult` endpoints and `Tool`, `Prompt`, `Resource`, `ResourceTemplate` emit non-empty string `tag` (or omit it); `ReadResourceResult`, `BaseMetadata`, `PromptArgument`, and `ResourceContents` omit `tag`; caller-filtered lists set `cacheScope: "private"`. |
| `client-pin-separate-tags` | Client | Client captures collection `tag` and target descriptor `tag`, sends `knownTags` and `primitiveTag` as separate `_meta` fields (`O(1)` single `primitiveTag`), and preserves pinned values when a background refresh updates the cache before transmission. |
| `client-resource-read-modes` | Client | `resources/read` from a tagged `ResourceTemplate` sends `knownTags["resources/templates/list"]`, `primitiveTag`, and `resourceTemplate`; direct `Resource` read sends `knownTags["resources/list"]` and `primitiveTag` without `resourceTemplate`; un-listed URI read omits all three. |
| `server-resource-overlap-precedence` | Server | When `resourceTemplate` is present, server rejects or flags `stalePrimitive.uriTemplate` if `params.uri` does not match or dispatches via a different overlapping template; when `resourceTemplate` is omitted, server matches an exact listed `Resource.uri` before falling back to template routing. |
| `independent-in-place-primitive-edit` | Client & Server | Editing one primitive in place changes its descriptor `tag` while leaving collection `tag` unchanged; calls to untouched primitives succeed with no `staleTags` or `stalePrimitive`, while incompatible calls to the edited primitive fail with `-32030` carrying `error.data.stalePrimitive` (and no `staleTags`). |
| `server-reject-pre-execution` | Server | Stale or missing required `knownTags` or `primitiveTag` (including drifted `resourceTemplate` patterns) returns JSON-RPC `-32030` (`DefinitionTagMismatchError`) before lookup, schema validation, and side effects (never `CallToolResult` with `isError: true`), echoing only client tags or `null` in `staleTags` / `stalePrimitive`. |
| `accept-stale-and-dedup` | Client & Server | Compatible stale call executes once with `staleTags` and/or `stalePrimitive` (never containing current server tags); client never replays the call, deduplicates concurrent refreshes on both `cached.tag === staleTags[method]` and `cachedDescriptor.tag === stalePrimitive.tag` (when `L1` stayed `L1`), bounds `-32030` no-progress retries across both fields, and never extends `ttlMs` without a fresh fetch. |
| `pagination-tag-consistency` | Client & Server | Server emits identical collection `tag` and stable order across cursor pages; when page 2 changes collection `tag` (or toggles presence), client discards page 1 and restarts without `cursor` within a bounded retry limit. |
| `mrtr-pinned-tag-retry` | Client & Server | Client echoes original pinned `knownTags`, `primitiveTag`, and `resourceTemplate` on MRTR retry with `inputResponses`/`requestState`, continues exchange on `InputRequiredResult._meta` `staleTags`/`stalePrimitive`, and discards `requestState` if retry fails with `-32030`. |
| `discover-and-subscribe-catchup` | Server | `server/discover` with `knownTags` returns `staleTags` without ever rejecting with `-32030`; `subscriptions/listen` with stale `knownTags` emits `notifications/*/list_changed` after `notifications/subscriptions/acknowledged`. |
| `http-headers-and-ordering` | Client & Server | Client mirrors non-empty `knownTags` in `Mcp-Known-Tags` and `primitiveTag` in `Mcp-Primitive-Tag` (using `=?base64?...?=` Value Encoding for unsafe/sentinel values, omitting headers when absent, leaving `resourceTemplate` in `_meta`); server enforces stage order: `Mcp-Known-Tags` / `Mcp-Primitive-Tag` mismatch -> `400`/`-32020`, stale tag -> `200` or `409`/`-32030` (never `400`), then `Mcp-Param-*` -> `400`/`-32020`. |
| `backward-compat-version-guard` | Server | Non-enforcing server ignores unknown keys and unrecognized values in `knownTags`, `primitiveTag`, and `resourceTemplate` without `-32602`; enforcing server never returns `-32030` when `io.modelcontextprotocol/protocolVersion` predates this SEP. |
