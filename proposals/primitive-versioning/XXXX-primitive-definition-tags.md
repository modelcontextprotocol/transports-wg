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

A tool can change between the time a client prepares a call and the time the user approves it. This SEP lets the server check which definition the client used before it runs the call.

Servers can add a `tag` to each `Tool`, `Prompt`, `Resource`, and `ResourceTemplate` descriptor. Extensions can opt in. The client saves the tag when it prepares the call and sends it in `params._meta["io.modelcontextprotocol/primitiveTag"]` on every round trip. On Streamable HTTP, it also includes the same tag in the `Mcp-Primitive-Tag` header.

If the definition has changed, a server that enforces tags can:

- **Accept the call** under the old definition and mark the result with `result._meta["io.modelcontextprotocol/stale"]: true`. The client uses the result without repeating the call.
- **Reject the call** before execution with `-32030` (`DefinitionTagMismatchError`) if it cannot honor the old definition.

In both cases, the client uses the original request to decide which lists to refresh.

---

## Motivation

### Input Validation Limitations

A tool's behaviour can change without changing its input schema.

For example, `charge(amount)` might start accepting cents rather than dollars. A client using the old description could successfully charge five cents instead of five dollars.

Other changes can also go unnoticed:

- A tool changes `_meta.ui.visibility` or `_meta.ui.resourceUri`, or sets `annotations.destructiveHint: true`. A host using the old definition may skip an approval step.
- A tool changes its `outputSchema`. By the time the client rejects the returned `structuredContent`, the tool may already have performed the action.
- A prompt changes its argument descriptions.

### Rolling Deployments

During a rolling update, one replica can answer `tools/list` and another can handle `tools/call`:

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

Replica B cannot tell whether the model missed a required argument or followed the `v1` definition correctly. A router has no tag to steer the call to Replica A, and a client that tries `tools/list` again may get the same `v1` catalog from A.

If only `publish_report` changes, clients can keep using the existing `search` tag without the server having to retain earlier versions of the catalog.

### Why Refreshing the Cache Is Not Enough

An agent prepares a call to `publish_report` using definition `P1` and waits for approval. A `notifications/tools/list_changed` notification arrives and the client refreshes its cache to `P2`. The refresh does not change the call awaiting approval. Sending `P2` with it would misrepresent what the user approved.

Even without an approval step, the client and server may have different definitions:

- With [SEP-2567], clients can keep catalogs across restarts and make a call without waiting for `tools/list`. A definition can change before the list's `ttlMs` expires ([SEP-2549]).
- On Streamable HTTP, a `subscriptions/listen` stream can stay connected to an old replica while new replicas handle calls.
- A rollout can happen between pages of `tools/list` if the server does not use snapshot cursors. Concurrent refreshes can also finish out of order.

`serverInfo.version` identifies the server software. A gateway can add tools or a caller's permissions can change without a new release. Conversely, a release need not change any definitions.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://datatracker.ietf.org/doc/html/bcp14) ([RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119), [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174)).

### Schema Changes

The [TypeScript schema patch](schema-changes.md) adds an optional `tag` to four descriptor types, reserves two `_meta` fields, and defines `DefinitionTagMismatchError`. The error code `-32030` is provisional pending allocation in the MCP error-code registry.

```typescript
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
  "io.modelcontextprotocol/stale"?: true;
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

// A resource link in a result is not a listed definition.
export interface ResourceLink extends Omit<Resource, "tag"> {
  type: "resource_link";
}

// Unchanged: DiscoverResult, ListToolsResult, ListPromptsResult,
// ListResourcesResult, ListResourceTemplatesResult, ReadResourceResult,
// BaseMetadata, PromptArgument, and ResourceContents MUST NOT include `tag`.

export const DEFINITION_TAG_MISMATCH = -32030;

export interface DefinitionTagMismatchError extends Omit<JSONRPCErrorResponse, "error"> {
  error: Error & {
    code: typeof DEFINITION_TAG_MISMATCH;
  };
}
```

### Definition Tags

#### What a Tag Covers

Servers **MAY** include `tag` on individual `Tool`, `Prompt`, `Resource`, and `ResourceTemplate` descriptors and on descriptors from extensions that opt in. The tag covers the definition in the list, not the list itself or the content returned by `resources/read`.

| Descriptor Type | List Method | Covered Descriptor Fields | Excluded Fields |
| --- | --- | --- | --- |
| `Tool` | `tools/list` | `name`, `title`, `description`, `inputSchema`, `outputSchema`, `annotations`, and item-level `_meta` (including `_meta.ui`) | `Tool.tag`, `icons` |
| `Prompt` | `prompts/list` | `name`, `title`, `description`, `arguments` (all `PromptArgument` entries), and item-level `_meta` | `Prompt.tag`, `icons` |
| `Resource` | `resources/list` | `uri`, `name`, `title`, `description`, `mimeType`, `annotations` (excluding `lastModified`), and item-level `_meta` (including `_meta.ui`) | `Resource.tag`, `size`, `annotations.lastModified`, `icons` |
| `ResourceTemplate` | `resources/templates/list` | `uriTemplate`, `name`, `title`, `description`, `mimeType`, `annotations` (excluding `lastModified`), and item-level `_meta` | `ResourceTemplate.tag`, `annotations.lastModified`, `icons` |

If a covered field changes, the server **MUST** change the descriptor's `tag`. Servers may also change tags to reflect catalog membership or conventions shared by multiple primitives. Server-wide `instructions` are outside the scope of this proposal.

#### Tag Format and Comparison

A `tag` **MUST** be a 1–256 character ASCII string matching `^[A-Za-z0-9._~:+/=-]{1,256}$`. Servers that do not publish a tag omit the field rather than sending `null` or `""`.

Clients **MUST** treat tags as opaque strings and compare them byte for byte. They **MUST NOT** parse prefixes, suffixes, or delimiters and **MUST NOT** sort tags or infer which is newer.

#### Generating Tags

Servers **SHOULD** generate tags deterministically. Replicas serving the same definition in the same request context (including authorization and selectors) should agree on the tag regardless of transport framing or compression.

Servers **MAY** use individual or compound tags. Only the issuer interprets their parts. Servers that hash descriptors **SHOULD** use canonical JSON (such as [RFC 8785 JCS](https://www.rfc-editor.org/rfc/rfc8785.html)) and treat an omitted `_meta` like an empty object.

Clients **SHOULD** send consistent `io.modelcontextprotocol/clientCapabilities` when listing and invoking a primitive. Where possible, servers **SHOULD** avoid varying tags based on capabilities that apply only to one request.

#### Cache Scope and Lifetime

If the caller's identity, scopes, or permissions affect which descriptors appear or what they contain, servers **MUST** set `cacheScope: "private"` on the list response. This applies even if the descriptors contain no personal information.

Tags **MUST NOT** extend `ttlMs`. Seeing the same tag again does not reset `t_received` unless the client fetches the complete collection again.

The stale marker applies to the request, not the returned content. Client and shared caches **MUST** remove `result._meta["io.modelcontextprotocol/stale"]` before storing any `CacheableResult`, including `ReadResourceResult`. Its absence **MUST NOT** extend `ttlMs`.

#### Tag Examples (Non-Normative)

- **Individual.** Editing `publish_report` changes its tag from `P1` to `P2`. The tag for `search` stays at `S1`.
- **Compound.** A server can prefix the tool revision with a catalog membership revision. Adding a tool changes `L1:S1` to `L2:S1` for `search`. Editing `publish_report` alone changes `L1:P1` to `L1:P2`.
- **Gateway.** A gateway can prefix a backend tag with its own revision (`G1:<backend-tag>`) within the length limit. It checks and removes `G1:` before forwarding the backend tag in the body and, on Streamable HTTP, in the header. Even if it renamed the tool, it can forward a stale marker or `-32030` unchanged.

### Pinning the Tag to a Request

When a client uses a tagged descriptor to prepare a call, it **MUST** save that tag and send it in `params._meta["io.modelcontextprotocol/primitiveTag"]`. This is the call's *pinned tag*. Each call carries at most one tag.

| Request | Value of `primitiveTag` |
| --- | --- |
| `tools/call` | The `tag` of the `Tool` used to prepare the call. |
| `prompts/get` | The `tag` of the `Prompt` used to prepare the call. |
| `resources/read` | The `tag` of the `Resource` or `ResourceTemplate` used to prepare the read. For a template, use its tag, not the expanded URI. |

Clients **MUST** pin the tag when the caller, model, or user consults the definition to construct the call. They keep that value while the call waits for approval, sits in a queue, or goes through retries. Clients **MUST NOT** replace it if a background refresh updates the cache.

If the descriptor had no tag or the SDK cannot tell which descriptor the caller used, omit `primitiveTag`. Client SDKs **MUST NOT** fill it in from the current cache at send time.

Clients **MUST NOT** send `primitiveTag` on `server/discover`, `*/list`, `subscriptions/listen`, or `completion/complete`. None of these methods invokes an individual primitive.

#### Reading a Resource

The tag covers the resource or template definition, not the content returned by `resources/read`.

`weather://london` can return `15°C` at 10am and `17°C` at 11am with the same tag. If the server changes the advertised units from Celsius to Fahrenheit, the tag must change.

Clients that get a URI directly from a user, a tool result or a `resource_link` omit `primitiveTag`, even if the URI matches a listed resource. Servers **MUST NOT** reject `resources/read` solely because the tag is absent.

For a tagged read, an enforcing server checks the definition that matches the URI for this caller. An exact resource may now take precedence over a template, or vice versa. If the match has changed, the compatibility rules below apply. If nothing matches, the server returns `-32030` instead of a lookup error.

### Checking the Tag Before Execution

Servers that enforce tags **MUST** check `primitiveTag` before returning lookup or argument validation errors, creating a task, or causing any side effects. They can route the call to an implementation that honors the pinned tag.

The check **MUST** reflect the definition the executing backend will use. A match in a gateway's cache is not enough. If a gateway changes a name, schema, or tag, it must preserve the mapping to the backend definition.

| Server decision | Response | Client action |
| --- | --- | --- |
| Honor the tag or accept an untagged call normally | Ordinary result or method error | Process normally. The absence of a stale marker does not guarantee freshness. |
| Accept a compatible call with an outdated tag, or warn about an accepted untagged call | Result with `result._meta["io.modelcontextprotocol/stale"]: true` | Use the result once. Invalidate the relevant definitions for future calls. |
| Reject a tag the server cannot honor (including a removed target) or a missing required tag | JSON-RPC error `-32030` (`DefinitionTagMismatchError`) | The call did not execute. Report the mismatch or refresh the definitions before preparing a new call. |

Servers **MUST** report a tag rejection as JSON-RPC error `-32030`, never as a `CallToolResult` with `isError: true`. The code alone identifies the mismatch. This SEP defines no `error.data` payload. Clients **MUST NOT** require `error.data`, parse the error message for refresh instructions, or rely on implementation-specific diagnostics.

To mark a result stale, set `result._meta["io.modelcontextprotocol/stale"]` to the boolean `true`. Otherwise, omit the field. Neither the marker nor the error supplies an old or new tag, a primitive identifier, or a list of methods to refresh. Clients get tags from descriptors in list responses.

#### Missing or Unrecognized Tags

Without a tag, the server cannot tell which definition the client used. It can accept the call with or without a stale marker. For calls using this protocol revision, it can also require a tag it published, except on `resources/read`. A client cannot assume the server honored the original definition if the client omitted the tag or the server ignored it.

Servers that do not enforce tags **MUST** ignore unrecognized `primitiveTag` values rather than return `-32602` (`Invalid params`). On Streamable HTTP, they still check the tag's format and verify that the header and body agree.

A server **MUST NOT** return `-32030` if the request's `io.modelcontextprotocol/protocolVersion` predates the revision that introduced this SEP.

#### Wire Examples

The server returns a tag for `publish_report` in `tools/list`:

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

The client sends that tag with `tools/call`:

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

`publish_report` now requires `destination`. The server rejects the call before execution:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "error": {
    "code": -32030,
    "message": "Definition tag mismatch"
  }
}
```

Suppose the tag for `search` changes from `L1:S1` to `L2:S1` because another tool joined the catalog. The server runs `search` once. The client uses the result and can refresh `tools/list` in the background:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "resultType": "complete",
    "content": [{ "type": "text", "text": "3 matching reports." }],
    "isError": false,
    "_meta": {
      "io.modelcontextprotocol/stale": true
    }
  }
}
```

### Refreshing Definitions

When a client receives a result marked stale or an error with code `-32030`, it **MUST** use the original request and its discovery context to decide which lists to refresh. Use the same service, caller, authorization scope and request selectors.

| Request | Definition collections to invalidate |
| --- | --- |
| `tools/call` | `tools/list` |
| `prompts/get` | `prompts/list` |
| `resources/read` | Both `resources/list` and `resources/templates/list` where supported and applicable to URI routing for this caller. |
| Extension call | The lists specified by the extension for this call. |

A server may start listing `weather://london` as an individual resource where previously it was available only through the `weather://{city}` template. The reverse can also happen. Clients **MUST** include both applicable lists when refreshing definitions, even if one was previously empty or uncached.

Invalidate the affected lists even if `ttlMs` has not expired, unless a refresh has already replaced the stale definitions. There is no RPC to fetch a single definition or just the changes.

#### What to Do With the Call

Clients **MUST NOT** repeat or replan an accepted call because of a stale marker. The client can refresh the lists in the background or defer the refresh until it needs them.

On `-32030`, the client can report the mismatch and stop. To continue, it **MUST** obtain refreshed definitions and reconsider the primitive, arguments, safety checks, and approvals before preparing a new call. A concurrent refresh can supply those definitions. The client **MUST NOT** simply put a new tag on the old request.

Clients **MUST** limit automatic recovery attempts. Stop and report the mismatch if the descriptor is gone, the relevant definitions have not changed, or the client reaches that limit.

#### Concurrent Calls

Several calls can report the same stale definition. Clients **SHOULD** combine refreshes for the same list and request context. They **SHOULD** also prevent a slow refresh from overwriting a newer list.

Suppose two calls use `P1`. The first response prompts the client to refresh `tools/list` and fetch `P2`. A late response marking `P1` stale should neither invalidate `P2` nor trigger another refresh.

The refresh affects future calls. A call prepared with `P1` keeps `P1` while awaiting approval and throughout a multi-round-trip exchange.

### Multi Round-Trip Requests (MRTR)

Under [SEP-2322], `tools/call`, `prompts/get`, and `resources/read` can ask for input by returning an `InputRequiredResult` (`resultType: "input_required"`). The client returns the opaque `requestState` token with its `inputResponses`.

- **Continuing the call.** Clients **MUST** preserve the original tag or its absence on every follow-up request with `inputResponses`, `requestState`, or both. A cache refresh while waiting for input does not change this rule.
- **Stale result.** If `InputRequiredResult._meta["io.modelcontextprotocol/stale"]` is `true`, process the input request normally. The client **MUST NOT** restart, abort, or replan the exchange because of the marker. Invalidate the applicable definitions separately using the original request context.
- **Checking the continuation.** Servers that enforce tags **SHOULD** include the accepted definition state or `primitiveTag` in the integrity-protected `requestState` and verify it on retry. If the definition has changed incompatibly, return `-32030` before any side effects.
- **Rejected continuation.** On `-32030`, the client **MUST** discard `requestState` and **MUST NOT** replay the continuation or reuse input collected for that state. The rejected step did not execute. Earlier steps are not rolled back. Report the mismatch or prepare a new call using refreshed definitions and obtain new approvals or input as needed.

### Streamable HTTP Binding (`Mcp-Primitive-Tag`)

When a request includes `params._meta["io.modelcontextprotocol/primitiveTag"]`, the client **MUST** send the same value in `Mcp-Primitive-Tag`. Otherwise, it **MUST NOT** send the header.

A load balancer or gateway can use a prefix such as `v1:` to route the call to a compatible replica without parsing the JSON-RPC body. A content hash alone does not identify a deployment.

#### Header Syntax

`Mcp-Primitive-Tag` takes a single ASCII value. The client sends the tag as is, without additional encoding:

```abnf
Mcp-Primitive-Tag = 1*256tag-char
tag-char          = ALPHA / DIGIT / "." / "_" / "~" / ":" / "+" / "/" / "=" / "-"
```

For example, the header and body carry the same tag in this request:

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

#### HTTP Validation Order and Status Codes

The following header checks apply when `MCP-Protocol-Version` is this revision or later. Servers **MUST** return HTTP `400 Bad Request` with JSON-RPC error `-32020` (`HeaderMismatch`) if:

- `Mcp-Primitive-Tag` is empty, malformed or repeated.
- The tag appears only in the header or only in the body.
- The header value differs from `params._meta["io.modelcontextprotocol/primitiveTag"]`.

After authentication and authorization, servers enforcing both [SEP-2243] and definition tags **MUST** check requests in this order:

1. **Transport headers and request.** Apply the [SEP-2243] checks for the request envelope, standard headers, required `_meta` fields and client capabilities. Check `Mcp-Primitive-Tag` against the body at this stage. Defer tool-specific headers to step 3.
2. **Definition tag.** Check the tag against only the definitions the caller can see. Otherwise, different errors could reveal a hidden primitive. On rejection, return HTTP `409 Conflict` with a JSON-RPC `DefinitionTagMismatchError` (`-32030`) and `Content-Type: application/json`. If a `200 OK` response with `text/event-stream` has already started, send the error on that stream. Clients **MUST** parse JSON-RPC error bodies returned as `application/json` on `409 Conflict`.
3. **Tool headers and arguments.** Check `Mcp-Param-{Name}` headers derived from `x-mcp-header`. On a mismatch, return `400 Bad Request` with `-32020` (`HeaderMismatch`). Otherwise, process the request normally.

If a tool adds or renames an `x-mcp-header` property, checking the definition first avoids reporting a missing header (`-32020`) when the server can no longer honor the old definition (`-32030`).

There is no response header for `tag`. A list can contain many tagged descriptors and can span several pages or arrive over `text/event-stream`.

### Extensions

An extension can opt in by adding `tag?: string` to descriptors for primitives that clients can invoke. The extension **MUST** specify which lists the client refreshes for each invocation and discovery context. It uses the same `primitiveTag`, stale marker, and `-32030` error as the core methods. The server does not tell the client what to refresh.

If an extension reveals definitions in groups, a tool can have the same tag in every group (`S1`) or a tag specific to the group where the client found it (`G1:S1`).

#### MCP Apps

In `ext-apps`, `Tool.tag` covers `Tool._meta.ui`, including `resourceUri` and `visibility`. If the server lists a UI resource, `Resource.tag` covers `Resource._meta.ui` (`UIResourceMeta`). The server can omit UI resources from `resources/list`, and `_meta.ui` on content returned by `resources/read` takes precedence.

When a host forwards `tools/call` for an MCP App View, it **SHOULD** use the tag from the catalog in use when the View loaded. If that tag is unavailable, omit `primitiveTag` rather than using the current cache.

#### Tasks

For `ext-tasks`, servers **MUST** check `primitiveTag` synchronously before creating a task. On rejection, return `-32030` without creating the task. To accept a stale call, set `CreateTaskResult._meta["io.modelcontextprotocol/stale"]` to `true`.

`tasks/get`, `tasks/update`, and `tasks/cancel` refer to an existing `taskId`. They omit `primitiveTag` and **MUST NOT** be rejected because `Tool.tag` later changed. If a server fails an existing task while draining, it **MUST** report a normal task failure. The task may already have had side effects, so `-32030` would be misleading.

#### Variants and Interceptors

When an extension such as `experimental-ext-variants` selects a catalog per request, clients **MUST** key the cache by the selector they sent (for example, `io.modelcontextprotocol/server-variant`), including whether they omitted it. Servers **MUST** compute the tag using the variant they resolved.

If an `experimental-ext-interceptors` mutator rewrites descriptors in a list, it **MUST** regenerate or remove the affected tags.

#### Skills

`ext-skills` has no invocation RPC. Clients read files through `resources/read` and can verify them using frontmatter and each file's `SkillResource.digest`.

## Rationale

### Why Tag Individual Definitions?

A change to a collection tag alone doesn't tell the server which tool changed. An individual tag lets it check the requested tool without keeping old catalogs. A gateway can forward one backend's tag without having to encode every backend's revision in a collection tag or keep a lookup table.

The trade-offs are:

- List responses carry a tag per definition. With a shared membership prefix, adding or removing a tool changes every tag.
- An empty list has nothing to tag. Clients cannot compare list tags across pages or check a catalog tag on `server/discover` or `subscriptions/listen`. They can still use `ttlMs` ([SEP-2549]) and `notifications/*/list_changed`.
- Changes to server-wide instructions alone go undetected.

`tag` belongs on the descriptor rather than `BaseMetadata`, which would also give `Implementation` and `PromptArgument` their own tags. `Prompt.tag` covers the arguments together. A resource tag covers its definition, not the content of a read.

### Why Must Clients Send Published Tags?

A server that does not track changes can omit the tag rather than publish a placeholder like `"default"`. When a client uses a tagged definition, it sends the tag back. A gateway can then route the call without negotiating a capability, even if the backend does not enforce tags.

### Why a Boolean Marker and an Error Code?

A result marked stale means the server accepted the call. `-32030` means it did not run. Returning a replacement tag would invite clients to retry with old arguments and approvals.

The client already knows which request it sent. It keeps that context until the response arrives so it can choose the lists to refresh. For resource reads, that can mean refreshing two lists.

### Why Not HTTP `ETag`?

MCP is an RPC protocol. It has no `tools/get` method or HTTP `GET` endpoint for an individual tool definition. Over Streamable HTTP, the client sends both `tools/list` and `tools/call` as `POST` requests to the same MCP endpoint.

An `ETag` on a `tools/list` response identifies the representation of the list, not the definition of `publish_report` within it. [`If-Match`](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1) checks the current representation of the HTTP resource at the target URI, not the tool named in the request body. A failed check returns `412 Precondition Failed` rather than allowing the server to run a compatible call and mark the result stale.

Putting the tag in `_meta` also works over `stdio` and custom transports. Like `Mcp-Method` in [SEP-2243], `Mcp-Primitive-Tag` lets HTTP proxies route calls without reading the body.

## Backward Compatibility

No capability flag is required.

**Older servers.** If a server omits `tag`, an updated client sends neither `primitiveTag` nor `Mcp-Primitive-Tag`. After a rollback, clients may still have tagged definitions in their caches. Older servers allow unknown keys in `RequestMetaObject` and ignore unknown HTTP headers per RFC 9110. Updated servers that do not enforce tags **MUST** likewise ignore unrecognized `primitiveTag` values rather than return `-32602`.

**Older clients.** Older clients ignore or drop `tag` and omit `primitiveTag`. SDK proxies built against earlier schemas may also drop `tag`. If `io.modelcontextprotocol/protocolVersion` predates this SEP, servers **MUST NOT** return `-32030`. They use their policy for untagged calls and report ordinary method errors.

**Rolling upgrades.** Servers **SHOULD** publish tags on all replicas before requiring clients to send them. Otherwise, one replica could reject a call because another replica supplied an untagged definition.

## Security Implications

### UI Metadata and Annotations

A host may decide whether to ask for approval based on `Tool._meta.ui` (`visibility`, `resourceUri`) or `Tool.annotations` (`destructiveHint`, `readOnlyHint`). These can change without affecting `inputSchema`. Servers that publish tool tags **MUST** include the tool's `_meta` and `annotations` when computing the tag. If a destructive action depends on updated annotations or UI visibility, servers **SHOULD** reject stale or missing tags with `-32030` before execution.

### Caller-Specific Definitions

A tag can reveal which definitions a caller can see, particularly when it includes a catalog revision. Servers **MUST** set `cacheScope: "private"` on lists whose contents or visibility vary by caller. They **MUST** check authorization on every call, even when the tag matches.

Neither response tells the caller the current tag or names other methods or descriptors. A caller can still guess a tag and learn whether it matches. Servers publishing private collections **SHOULD** use keyed or high-entropy tags instead of sequential counters.

### Conflicting HTTP Tags

A caller could send one tag in `Mcp-Primitive-Tag` to reach an older replica and another in the request body for the server to check. The server rejects this mismatch with `400 Bad Request` and `-32020` (`HeaderMismatch`). Intermediaries that use the header for routing or policy **SHOULD** check that `MCP-Protocol-Version` requires the server to compare the header and body.

### Resuming a Request on Another Replica

A user may supply input for definition `P1` and reach a replica running `P2` on the next round trip. Recording the accepted tag in the integrity-protected `requestState` lets that replica check compatibility before it acts on the user's input.

## Reference Implementation

Earlier prototypes in [fast-agent #1143](https://github.com/evalstate/fast-agent/pull/1143) and [hf-mcp-server #307](https://github.com/huggingface/hf-mcp-server/pull/307) explored both collection and per-tool tags. They show how to cache definitions, pin a tag when preparing a call and reject a call before execution. Both predate the wire format proposed here.

### Conformance Test Plan (`sep-XXXX.yaml`)

[SEP-2484](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2484) requires client and server scenarios in `modelcontextprotocol/conformance` before the SEP moves from `Accepted` to `Final`. The `sep-XXXX.yaml` manifest maps those scenarios to these requirements:

| Check ID | Role | Requirement Verified |
| --- | --- | --- |
| `tag-format-and-exclusions` | Server | `Tool`, `Prompt`, `Resource`, and `ResourceTemplate` emit non-empty string `tag` (or omit it); `DiscoverResult`, `List*Result` envelopes, `ReadResourceResult`, `BaseMetadata`, `PromptArgument`, and `ResourceContents` omit `tag`; caller-filtered lists set `cacheScope: "private"`. |
| `client-pin-primitive-tag` | Client | Send only the target descriptor's `tag` as `io.modelcontextprotocol/primitiveTag`. Do not parse it or replace it if the cache changes before transmission. Omit it for untagged definitions. |
| `client-resource-read-modes` | Client & Server | Pin the descriptor used (exact resource or template); a URI obtained directly omits the pin even if listed. Do not reject a read solely for absence of the pin. |
| `isolated-primitive-edit` | Client & Server | With independent tags, editing one definition changes only its tag. Calls to unchanged primitives proceed normally. Reject calls using an incompatible definition with `-32030`. With a shared membership prefix, a membership change alone may produce a stale marker. Changing server-wide instructions alone does not change tags. |
| `server-reject-pre-execution` | Client & Server | If the server cannot honor a tag or a required tag is missing, return `-32030` before lookup or validation errors, task creation, or side effects. Do not use `CallToolResult.isError`. The client needs no error data, tag, or method list. Stop if the target disappeared or the refresh made no progress. |
| `accept-stale-and-dedup` | Client & Server | Return a compatible result once with `result._meta["io.modelcontextprotocol/stale"]: true`. Use the result without repeating or replanning the call. Remove the marker before caching. Its absence does not extend TTL. A delayed `P1` response does not evict `P2`. A call awaiting approval keeps its original tag. |
| `mrtr-pinned-tag-retry` | Client & Server | Continue after an input request marked stale. Keep the initial tag or its absence on every round trip. Discard the old `requestState` on `-32030`. |
| `http-primitive-tag-and-ordering` | Client & Server | Send one matching `Mcp-Primitive-Tag` header when `primitiveTag` is present and none otherwise. Check in order: malformed, duplicate, or mismatched header (`400`/`-32020`), rejected definition tag (`409`/`-32030`, parsed by the client as JSON-RPC), then `Mcp-Param-*` mismatch (`400`/`-32020`). |
| `backward-compat-version-guard` | Server | Ignore unrecognized `primitiveTag` values without `-32602` when not enforcing tags. Never return `-32030` if `io.modelcontextprotocol/protocolVersion` predates this SEP. |
| `resource-shadowing-refresh` | Client & Server | An exact resource takes precedence over an incompatible template, or vice versa. Reject before execution; invalidate both applicable list keys, including the previously empty or uncached list. A concurrent refresh of only the original list does not suppress the other fetch. |
| `gateway-stale-forwarding` | Gateway & Client | Wrap an upstream tag and translate it in the request body and HTTP header. Forward the stale marker or mismatch error unchanged. The client chooses the public list without knowing the backend's tag format or name. |
| `refresh-context-pagination` | Client | Choose lists from the original method and any extension mapping. Keep cache keys separate by authorization and selector. Combine concurrent fetches. Only a complete list fetched from page 1 counts as a refresh. |

[SEP-2243]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2243
[SEP-2322]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2322
[SEP-2549]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2549
[SEP-2567]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2567
[transports-wg#77]: https://github.com/modelcontextprotocol/transports-wg/pull/77
