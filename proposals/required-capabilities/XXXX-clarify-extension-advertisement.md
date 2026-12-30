# SEP-XXXX: Clarifying Extension Advertisement

- **Status**: Draft
- **Type**: Standards Track
- **Created**: 2026-12-18
- **Author(s)**: Kurtis Van Gent (@kurtisvg), Gabriel Zimmerman (@gjz22)
- **Sponsor**: None
- **PR**: https://github.com/modelcontextprotocol/transports-wg/pull/{NUMBER}
- **Supersedes**: [Required Capabilities for Tools (transports-wg #31)](https://github.com/modelcontextprotocol/transports-wg/pull/31)
- **Related**: [SEP-2127](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2127-mcp-server-cards.md), [SEP-2133](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2133-extensions.md), [SEP-2484](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2484-conformance-tests-required-for-final-seps.md), [SEP-2575](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2575-stateless-mcp.md), [SEP-2640](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2640-skills-extension.md), [SEP-2663](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2663-tasks-extension.md), [SEP-3392](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3392-extension-lifecycle.md), [SEP-3415](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3415-events-extension.md)

## Abstract

This SEP makes extension capability advertisement mandatory and bidirectional for future revisions of the Model Context Protocol (`docs/specification/draft/`). Today, the core specification says peers can negotiate optional extensions without requiring them to advertise every extension they enable. It also refers to a single settings object per extension, leaves per-request scoping of `clientCapabilities` unclear, omits response-level confirmation of active extensions, and leaves Experimental and Beta `revision` mismatch handling non-normative.

This proposal amends [SEP-2133](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2133-extensions.md) and [SEP-3392](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3392-extension-lifecycle.md) with five rules for the adopting protocol revision and later:

1. Any client or server that enables an extension for MCP JSON-RPC interactions **MUST** advertise it in `capabilities.extensions`.
2. Clients **MUST** include every enabled capability in `_meta["io.modelcontextprotocol/clientCapabilities"]` (both core capabilities and `extensions`) on every request, regardless of whether that request is specific to that capability or extension or not.
3. Servers **MUST** echo active extensions in `result._meta["io.modelcontextprotocol/serverCapabilities"].extensions` whenever at least one extension is active for a response.
4. Extension specifications **MUST** define separate client and server settings schemas, and senders **MUST NOT** include opposite-role properties.
5. Peers **MUST NOT** assume extension support unless the other party advertises a matching effective `revision`.

## Motivation

The current specification leaves five gaps in extension negotiation:

1. **No normative advertisement requirement:** `versioning.mdx#extension-negotiation` says peers "can negotiate support for optional extensions" without requiring advertisement. Extension specs have diverged: `tasks` expects bilateral advertisement, `events` says clients "may declare" it, and `skills` specifies only server advertisement.
2. **Ambiguous settings ownership:** `versioning.mdx` and `docs/extensions/overview.mdx` refer to a single "settings object" per extension, leaving implementers to guess when one role has settings and the other does not.
3. **Unclear per-request capability scoping:** `basic/index.mdx` describes `io.modelcontextprotocol/clientCapabilities` as "Client capabilities relevant to this request." Implementers cannot tell whether to include capabilities only on methods tied to them (such as `skills/list`) or on all requests (such as `tools/list`, `resources/list`, and `server/discover`). If omitted on `tools/list`, servers cannot hide fallback tools, attach UI metadata, or filter tools that require elicitation. For example, the [MCP Apps specification](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx) says servers **SHOULD** check client capabilities before registering UI-enabled tools. Without `initialize`, a server can only do this for `tools/list` if the client declares `io.modelcontextprotocol/ui` on that request, even though the request is not specific to MCP Apps.
4. **No response-level signal of active extensions:** Because `server/discover` is optional for core calls and load-balanced fleets roll out updates unevenly, a client sending an extension on `tools/list` or `tools/call` cannot tell whether the server applied it or silently reverted to core behavior.
5. **Non-normative revision handling:** [SEP-3392](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3392-extension-lifecycle.md) recommends a `revision` string for Experimental and Beta breaking changes (`SHOULD` / `SHOULD NOT`), but servers cannot detect client revision mismatches unless clients advertise the extension.

### Evidence from the Skills extension

The Skills extension (`io.modelcontextprotocol/skills`, [SEP-2640](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2640-skills-extension.md)) defines only server advertisement (`capabilities.extensions["io.modelcontextprotocol/skills"]`, with optional `directoryRead: true`) and shows `"io.modelcontextprotocol/clientCapabilities": {}` in `modelcontextprotocol/ext-skills` (`specification/beta/skills.mdx`).

In the `evalstate/mcp-clients` dataset (through 2026-12-09, 45,922 raw records), clients advertise `io.modelcontextprotocol/skills` anyway, inconsistently:

| Observed client configuration                                                | Count |
| ---------------------------------------------------------------------------- | ----- |
| Distinct normalized client names advertising `skills` in `extensions`        | 80    |
| Client names observed sending `{}` as the settings object                    | 76    |
| Client names observed sending server-only `{"directoryRead": true}`          | 5     |
| Client names observed placing the key under `capabilities` or `experimental` | 2     |

The 80 clients include Claude.ai, GitHub Copilot, VS Code Agent Host, OpenCode, Kiro, and Glean (the `76` and `5` rows count configurations across versions/builds of those 80 client names). Without mandatory bilateral advertisement and role-separated schemas, servers cannot rely on client declarations to adapt responses or evolve Beta revisions safely.

## Specification

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14) ([RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119), [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174)).

**Scope:** Every requirement below applies strictly to the protocol revision that adopts this SEP (currently `docs/specification/draft/`) and later. Published revisions (`2026-07-28`, `2025-11-25`, and earlier) are unchanged. This SEP amends [SEP-2133](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2133-extensions.md) and [SEP-3392](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3392-extension-lifecycle.md) §Identifiers and compatibility.

### 1. Mandatory Bilateral Advertisement

Every client and server that enables an extension for MCP JSON-RPC interactions **MUST** advertise it in `capabilities.extensions`:

- **Clients** **MUST** advertise enabled extensions in `_meta["io.modelcontextprotocol/clientCapabilities"].extensions`.
- **Servers** **MUST** advertise enabled extensions in `server/discover` (`result.capabilities.extensions`) and echo active extensions in `result._meta["io.modelcontextprotocol/serverCapabilities"].extensions` (see §3).
- **Placement and types:** Implementations **MUST** place extension identifiers under `capabilities.extensions` and **MUST NOT** place them directly under `capabilities` or under `capabilities.experimental`. Keys **MUST** follow the [`_meta` key naming rules](https://modelcontextprotocol.io/specification/draft/basic/index#_meta) with a mandatory prefix, and every value **MUST** be an `ExtensionSettings` JSON object.
- **Enabled-only:** Per [SEP-2133](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2133-extensions.md), extensions are disabled by default. Implementations **MUST NOT** advertise an extension that is disabled by configuration or policy for the target peer or request.
- **Promotion to Core:** Per [SEP-3392](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3392-extension-lifecycle.md), once an extension moves into the core specification in revision `R`, requests declaring `R` or later use core behavior unconditionally without requiring extension advertisement.
- **Pre-connection HTTP/OAuth extensions:** Extensions whose bootstrap runs over HTTP or OAuth discovery metadata (`WWW-Authenticate`, RFC 9728 / RFC 8414, `.well-known`) **MAY** complete pre-connection bootstrap prior to `server/discover`. Pure out-of-band HTTP consumers that never issue MCP JSON-RPC requests (such as catalog crawlers fetching `io.modelcontextprotocol/server-card`, [SEP-2127](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2127-mcp-server-cards.md)) have no JSON-RPC capability requirement.

### 2. Per-Request `clientCapabilities` and Caching

This scoping rule applies uniformly to all `io.modelcontextprotocol/clientCapabilities`—both core capabilities (such as `elicitation`) and `extensions`:

- For a given configuration and peer, a client **MUST** send the same set of enabled capabilities in `_meta["io.modelcontextprotocol/clientCapabilities"]` on **every request**, regardless of whether that request is specific to that capability or extension or not (including `server/discover`, `tools/list`, `resources/list`, `resources/templates/list`, `prompts/list`, `resources/read`, `prompts/get`, `completion/complete`, `subscriptions/listen`, `tools/call`, and extension-defined methods).
- Clients **MUST NOT** vary `clientCapabilities` based on the request method, the target tool, or whether a capability appears relevant to the request. A client therefore cannot declare support for a capability on one method but not on another.
- A client **MAY** omit a capability only when the context issuing the request cannot support it or has it disabled (for example, a headless subagent without `elicitation`, `io.modelcontextprotocol/ui`, or `io.modelcontextprotocol/tasks`, or an unauthenticated probe with extensions disabled), and **MUST** then omit it from every request issued from that context. Servers **MUST** treat omitted capabilities as unsupported for that request.
- Clients **MAY** advertise different extensions to different servers. For example, a client can advertise an organization's private extensions only to that organization's servers.
- Clients **MUST** keep `clientCapabilities` identical across all pages of a paginated list (`cursor`) and across all retries of a Multi Round-Trip Request (`inputResponses` / `requestState`).
- **Caching (`caching.mdx`):** Clients and MCP-aware caches **MUST** include `io.modelcontextprotocol/protocolVersion` and canonicalized `io.modelcontextprotocol/clientCapabilities` in the cache key alongside `(method, params)` and **MUST NOT** serve a cached entry when either differs. Varying a response on `clientCapabilities` does not by itself require `cacheScope: "private"`, because those capabilities are part of the cache key. Servers **MUST** set `cacheScope` to `"private"` when the response depends on the authenticated user or authorization context.

### 3. Per-Response Active `serverCapabilities`

This SEP adds an optional reserved key `"io.modelcontextprotocol/serverCapabilities"` (typed as `ServerCapabilities`) to `ResultMetaObject`.

- **Active means mutually negotiated:** An extension is active for a response if and only if the client advertised it in `clientCapabilities.extensions`, the server enabled it for that request, and both sides matched on effective `revision` (see §5).
- Whenever one or more extensions are active for a request, the server **MUST** include `result._meta["io.modelcontextprotocol/serverCapabilities"].extensions` containing every active extension mapped to its server settings object (including `"revision"` when defined).
- When no extensions are active, the server **SHOULD** omit `io.modelcontextprotocol/serverCapabilities` (or omit `extensions`).
- If an extension sent by the client is absent from `result._meta["io.modelcontextprotocol/serverCapabilities"].extensions` (or the key is absent), the client **MUST** treat that extension as not active for that response.
- **Relationship to `server/discover`:** Non-extension `ServerCapabilities` (`tools`, `resources`, `prompts`, `completions`) are not negotiated per request. Omitting them from response `_meta` does not mean the server lacks those primitives. `DiscoverResult.capabilities` remains the complete declaration of all server capabilities (on `server/discover`, `result.capabilities` lists all server-enabled extensions while `_meta["io.modelcontextprotocol/serverCapabilities"]` echoes only the mutually negotiated subset).

### 4. Settings Schemas

Every extension specification **MUST** define separate client and server settings schemas and **MUST** document fallback behavior (editorial obligations enforced in `docs/extensions/overview.mdx` §Requirements):

- **No extension-specific settings:** When a role has no extension-specific settings, the specification **MUST** state that the role defines no extension-specific properties (`{}` on the wire, aside from reserved `revision`). Any published JSON Schema for an empty role **MUST** constrain the object (for example, `{"type": "object", "additionalProperties": false}` or allowing only `"revision": {"type": "string"}`), not an unconstrained `{}`.
- **Role separation:** Clients **MUST NOT** send properties defined only for servers, and servers **MUST NOT** send properties defined only for clients.
- **Receiver tolerance:** Receivers **MUST** ignore unrecognized extension identifiers. Inside a recognized extension's settings object, receivers **MUST** ignore unrecognized and opposite-role properties (other than `revision`) without applying them.

### 5. Revision Compatibility, Validation Order, and Errors

`revision` is a reserved optional `string` property on `ExtensionSettings`.

- **Stable extensions:** Behavior follows the core protocol revision declared on the request ([SEP-3392](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3392-extension-lifecycle.md)). Both peers **MUST** still advertise the extension in `capabilities.extensions`.
- **Experimental and Beta extensions:**
  - Any breaking change under the same identifier **MUST** define or increment a distinct `revision` string in both client and server settings schemas (amending SEP-3392's `SHOULD`).
  - An absent `revision` denotes the **initial revision**. Together, an explicit string or absent `revision` forms the **effective revision**.
  - Peers implementing a revision with a defined `revision` string **MUST** include it in their settings object.
  - Peers **MUST** enable an extension only when effective revisions match, and **MUST** treat any non-matching effective revision as unsupported for that interaction.
  - When two incompatible revisions must coexist simultaneously under one core protocol revision, the extension **MUST** use a new identifier (for example, `com.example/my-extension-v2`).
- **No assumed support:** Servers **MUST NOT** assume a client supports an extension unless declared on the current request. Clients **MUST NOT** invoke extension-defined methods before observing a compatible server declaration (including required server settings such as `directoryRead: true`) in either a fresh `server/discover` result (within `ttlMs` and the same authorization context) or `result._meta["io.modelcontextprotocol/serverCapabilities"].extensions` from a prior response.
- **Security invariant:** Implementations **MUST NOT** treat extension advertisement as an authorization or trust signal, and servers **MUST NOT** relax authentication or authorization checks based on advertised extensions.

#### Server validation order and error matrix

Servers **MUST** process `clientCapabilities.extensions` in this order:

1. Enforce authentication (`HTTP 401`) and protocol version validation (`-32022`).
2. Validate structure: if `extensions` is not a JSON object, any entry value is not a JSON object, or any `revision` property is not a `string`, return `-32602` (`Invalid params`, HTTP `400`).
3. Ignore unrecognized extension identifiers.
4. For recognized, server-enabled extensions, check effective `revision` compatibility **before** validating revision-specific fields. For a compatible revision, return `-32602` (HTTP `400`) on a known in-role property with an invalid type.
5. Dispatch according to the following matrix:

| Situation                                                                                            | Required server response                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Extension-defined method, extension is not implemented or is disabled on the server for this request | `-32601` (`Method not found`, HTTP `404`)                                                                                                                   |
| Extension-defined method, extension is enabled, client omitted it or sent non-matching `revision`    | `-32021` (`MissingRequiredClientCapabilityError`, HTTP `400`) with `data.requiredCapabilities.extensions` naming the required extension and client settings |
| Any request carrying a non-matching `revision` on an **unrelated** optional extension                | Treat only the unrelated extension as unsupported and process the requested method normally                                                                 |
| Core method (`tools/list`, `tools/call`, etc.) with an omitted or incompatible optional extension    | Revert to core behavior for that extension. Return `-32021` only if the specific operation cannot execute without that capability                           |
| `server/discover` with a non-matching extension `revision`                                           | **MUST NOT** fail with `-32021` solely for an extension mismatch. Return `DiscoverResult` with the server's `capabilities.extensions`                       |

When a server requires the initial revision in `-32021`, `data.requiredCapabilities.extensions[id]` omits `revision` (for example, `{}`), and a client that sent a `revision` string **MUST** interpret absent `revision` in `-32021` as requiring the initial revision.

**Malformed server `extensions`:** If a client receives a malformed entry in `ServerCapabilities.extensions` (non-object value, non-string `revision`, or invalid type on a known server property), it **MUST** treat that extension as unsupported without failing core discovery (and if `extensions` is not an object, treat all server extensions as unsupported).

### 6. Schema and Wire Examples

#### `schema/draft/schema.ts` additions

```typescript
export interface ExtensionSettings {
  revision?: string;
  [key: string]: JSONValue;
}
```

`ClientCapabilities.extensions` and `ServerCapabilities.extensions` change from `{ [key: string]: JSONObject }` to `{ [key: string]: ExtensionSettings }`, and `ResultMetaObject` adds `"io.modelcontextprotocol/serverCapabilities"?: ServerCapabilities`.

#### Client `tools/list` request and server response

_(Examples use `"2026-07-28"` as the current `LATEST_PROTOCOL_VERSION` placeholder in `schema/draft/schema.ts`. The release workflow stamps the adopting revision date at release time.)_

Client advertises both `skills` (`{}`) and `ui` on `tools/list`:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {
        "extensions": {
          "io.modelcontextprotocol/skills": {},
          "io.modelcontextprotocol/ui": {
            "mimeTypes": ["text/html;profile=mcp-app"]
          }
        }
      }
    }
  }
}
```

Server supports `skills` (not `ui`), hides fallback skill tools, echoes only the active extension in `_meta["io.modelcontextprotocol/serverCapabilities"]`, and sets `cacheScope: "public"` because the list varies by capability but not by user:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "complete",
    "tools": [
      {
        "name": "run_tests",
        "description": "Run the project test suite",
        "inputSchema": { "type": "object", "properties": {} }
      }
    ],
    "_meta": {
      "io.modelcontextprotocol/serverCapabilities": {
        "extensions": {
          "io.modelcontextprotocol/skills": { "directoryRead": true }
        }
      }
    },
    "ttlMs": 300000,
    "cacheScope": "public"
  }
}
```

#### Beta `revision` mismatch error (`-32021`)

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "error": {
    "code": -32021,
    "message": "Missing required client capability",
    "data": {
      "requiredCapabilities": {
        "extensions": {
          "com.example/workflow": { "revision": "2" }
        }
      }
    }
  }
}
```

### 7. Specification Files to Update

When accepted, the implementation PR updates:

| File                                                                 | Summary of edits                                                                                                                                                                                                                                                                   |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `docs/specification/draft/basic/versioning.mdx`                      | Qualify `server/discover` optionality for extension methods and replace `## Extension Negotiation` with §§1–5 above.                                                                                                                                                               |
| `docs/specification/draft/basic/index.mdx`                           | Update `clientCapabilities` to `"All capabilities the client has enabled, regardless of the request method"` in **both** `_meta` tables (lines 355 and 378). Add `io.modelcontextprotocol/serverCapabilities` to reserved keys and per-response fields, plus normative paragraphs. |
| `docs/specification/draft/server/utilities/caching.mdx`              | Add `protocolVersion` and canonicalized `clientCapabilities` to `## Cache Key`. Clarify that varying on `clientCapabilities` alone does not require `cacheScope: "private"`, and require `"private"` when varying on the authenticated user or authorization context.              |
| `docs/specification/draft/server/discover.mdx`                       | Add extension negotiation to `## When to Call`, noting that a cached `DiscoverResult` or in-band `_meta["io.modelcontextprotocol/serverCapabilities"]` satisfies the prerequisite.                                                                                                 |
| `schema/draft/schema.ts` (+ generated `schema.json`, `schema.mdx`)   | Add `ExtensionSettings` and `ResultMetaObject["io.modelcontextprotocol/serverCapabilities"]`. Update JSDoc on `RequestMetaObject`, `ClientCapabilities.extensions`, `ServerCapabilities.extensions`, and `MissingRequiredClientCapabilityError`.                                   |
| `docs/extensions/overview.mdx` (+ `skills`, `events`, `auth` guides) | Require separate role schemas and fallback docs in `### Requirements`. Align `### Evolution` and `## Negotiation` with §§1–5.                                                                                                                                                      |
| `docs/specification/draft/changelog.mdx`                             | Add release changelog entry.                                                                                                                                                                                                                                                       |

## Rationale

### Existing Practice

This SEP largely writes down what implementations already do. [SEP-2575](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2575-stateless-mcp.md) says a client **MUST** "specify its capabilities on every request", and the MCP SDKs let a client set its capabilities once and apply them to every request. There are some variances: the C# SDK's Tasks helpers add the Tasks capability only to `tools/call`, `tasks/get`, `tasks/update`, and `tasks/cancel` requests. Under this SEP, they would declare it on every request.

### Alternatives Considered

- **Method-scoped `clientCapabilities`:** Each request would declare only the capabilities relevant to its method. The key implication of rejecting this is that a client cannot support a capability on one method but not on another. We accept that limit because clients cannot predict which core methods a server adapts (`skills`, `ui`, `tasks`, and `elicitation` can all affect `tools/list`, `tools/call`, `server/discover`, or `subscriptions/listen`). `elicitation.mdx` already requires declaration on each request, and SDKs and clients have already adopted this interpretation.
- **Required capabilities as tool annotations ([transports-wg #31](https://github.com/modelcontextprotocol/transports-wg/pull/31)):** Servers would list every tool and annotate each one with the capabilities it requires, leaving clients to filter. This has real advantages: one tool list can be cached for all clients, clients see unavailable tools and choose how to present them, and clients disclose fewer capabilities. It was rejected because it covers only tools, not other core methods. It also cannot tailor a tool's definition to the client (as MCP Apps does), and every client would have to implement matching. Servers can already adapt lists using the capabilities that SDKs send on every request.
- **`SHOULD` instead of `MUST` for advertisement:** Rejected because servers still could not distinguish a non-supporting client from a compliant client that omitted the extension, blocking tool-list adaptation and Beta `revision` checks.
- **Allowing one-sided opt-out for client-initiated extensions:** Rejected because even read-only extensions like Skills benefit from server adaptation on core methods, and adding client advertisement later for a breaking Beta `revision` breaks deployed clients.
- **Full `ServerCapabilities` on every response vs. `server/discover` only vs. active-only `_meta["io.modelcontextprotocol/serverCapabilities"]`:** `server/discover` alone cannot detect silent fallback, rolling-deploy backend differences, or inline `tools/call` task creation. Repeating full `ServerCapabilities` on every response adds payload bloat and duplicates `DiscoverResult.capabilities`. Active-only intersection adds zero overhead when no extension applies and is computed deterministically in SDK middleware.
- **Dedicated error code for revision mismatch:** Rejected because `MissingRequiredClientCapabilityError` (`-32021`) already carries `data.requiredCapabilities: ClientCapabilities`.

## Backward Compatibility

- **No changes to past protocol revisions:** Published specifications (`2026-07-28`, `2025-11-25`, and earlier) are immutable and unaffected. All new `MUST` / `MUST NOT` rules apply strictly to requests declaring the adopting protocol revision and later. Dual-version servers continue serving `2026-07-28` and legacy `2025-11-25` clients under their published rules.
- **Additive schema changes:** `ResultMetaObject["io.modelcontextprotocol/serverCapabilities"]` is optional. `ExtensionSettings` constrains only the reserved `revision` field to `string`.
- **Smooth migration for existing extensions:** Official extension repositories (`ext-skills`, `ext-events`, `ext-auth`, `ext-tasks`, `ext-apps`) update their `draft/` or Beta specs for the next revision without modifying published `2026-07-28` Stable snapshots. Mandatory receiver tolerance for unrecognized and opposite-role properties avoids breaking clients migrating from `{"directoryRead": true}` to `{}` and protects dual-era `server/discover` fallback from `-32602` false positives.

## Security Implications

- **Client fingerprinting:** Advertising enabled capabilities on every request widens passive fingerprinting. Extensions remain disabled by default. Clients **SHOULD** enable only extensions configured for the target server and **MAY** disable them for specific contexts (such as unauthenticated probes), as described in §2.
- **Capability spoofing:** Declarations are self-reported. Implementations **MUST NOT** treat extension advertisement as a trust or authorization signal, and servers **MUST NOT** relax authentication or authorization checks based on advertised extensions.
- **Cache leakage:** Adding `protocolVersion` and `clientCapabilities` to the cache key prevents a response tailored to one capability set from being served to a client with another, including subagents that share a token. Responses that depend on the authenticated user or authorization context require `cacheScope: "private"`, which prevents sharing across authorization contexts.
- **Error-based capability disclosure:** Disabled or unimplemented extensions return `-32601` (HTTP `404`), never `-32021`, and servers enforce authentication before capability validation.

## Reference Implementation

We will link a working prototype before acceptance ([Prototype Requirements](https://modelcontextprotocol.io/community/sep-guidelines#prototype-requirements)) and complete reference implementation plus conformance tests before Final ([SEP-2484](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2484-conformance-tests-required-for-final-seps.md)):

- **SDK prototype:** TBD
- **Conformance scenario:** TBD (`modelcontextprotocol/conformance` scenario targeting `draft` and `sep-NNNN.yaml`)

## Testing Plan

Conformance scenarios targeting `draft` will verify observable wire requirements (editorial spec-author rules in §4 are recorded as editorial exclusions in `sep-NNNN.yaml`):

1. Clients send identical enabled `clientCapabilities` (core and `extensions`) from the same context across `server/discover`, `tools/list`, `tools/call`, and extension methods.
2. Servers advertise enabled extensions in `server/discover` and echo only mutually negotiated extensions in `result._meta["io.modelcontextprotocol/serverCapabilities"].extensions`.
3. Extensions appear only under `capabilities.extensions` (never top-level or `experimental`), and senders omit opposite-role properties.
4. Error matrix checks verify every error path:
   - Disabled or unimplemented extension method returns `-32601` (`404`).
   - Enabled extension method with missing or mismatched client capability returns `-32021` (`400`), including absent `revision` for the initial revision.
   - Malformed structure or types return `-32602` (`400`).
   - `server/discover` never fails with `-32021` on a revision mismatch.
   - An unrelated extension mismatch does not fail another extension's method.
5. Receivers ignore unrecognized identifiers and opposite-role properties. Clients tolerate malformed `ServerCapabilities.extensions` without failing discovery.
6. Cache isolation: clients do not reuse cached entries when `clientCapabilities` changes, even under the same token. `tools/list` responses that vary by authenticated user set `cacheScope: "private"`.

## Open Questions

1. **Multi-revision Beta coexistence without a new identifier:** Single-string `revision` works as a mismatch circuit-breaker while dual-revision coexistence uses a new identifier (`-v2`) per [SEP-3392](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3392-extension-lifecycle.md). Do any Beta working groups need a server-side `supportedRevisions: string[]` mechanism to avoid flag-day cutovers under one identifier?
2. **Non-extension fields in response `_meta["io.modelcontextprotocol/serverCapabilities"]`:** Should servers be permitted (`MAY`) to include non-extension `ServerCapabilities` (`tools`, `resources`, `prompts`, `completions`) in response `_meta`, or should response `_meta` restrict `serverCapabilities` strictly to negotiated `extensions`?
