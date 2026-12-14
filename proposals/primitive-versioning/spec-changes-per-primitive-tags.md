# Addendum: Exact Specification Changes — Optional Optimization: Per-Primitive Definition Tags

> **Superseded Draft Note:** This addendum reflects the earlier dual-layer design (layering per-primitive tags on top of collection tags). The current standalone leaf-only specification is in [`XXXX-primitive-definition-tags.md`](XXXX-primitive-definition-tags.md); see [`sep-comparison-delta.md`](sep-comparison-delta.md) for the peer comparison with collection tags.

This document specifies the exact file-by-file changes to [`modelcontextprotocol/modelcontextprotocol`](https://github.com/modelcontextprotocol/modelcontextprotocol) (`draft` specification) for **Optional Optimization: Per-Primitive Definition Tags**, layered strictly on top of [Base: Collection Definition Tags](./spec-changes-base-collection-tags.md) and [PR #77 (`sep/list-cache-unit`)](../list-cache-unit/spec-changes-addendum.md).

All line numbers and diff context lines reflect the specification state **after** applying [PR #77](../list-cache-unit/spec-changes-addendum.md) and [`spec-changes-base-collection-tags.md`](./spec-changes-base-collection-tags.md) onto `modelcontextprotocol/modelcontextprotocol` (`main` @ `e1effa02`).

---

## Summary of Affected Files

| File | Summary of Changes |
| --- | --- |
| `schema/draft/schema.ts` | Add `StalePrimitive`; add `io.modelcontextprotocol/primitiveTag` and `io.modelcontextprotocol/resourceTemplate` to `RequestMetaObject`; add `io.modelcontextprotocol/stalePrimitive` to `ResultMetaObject`; extend `TagMismatchErrorData` with optional `stalePrimitive` and make `staleTags` optional when `stalePrimitive` is present; add optional `tag?: string` to `Resource`, `ResourceTemplate`, `Prompt`, and `Tool` (**not** on `BaseMetadata`, `PromptArgument`, or `ResourceContents`). |
| `docs/specification/draft/server/utilities/caching.mdx` | Add **Per-Primitive Definition Tags (Optional Optimization)** specifying independent collection vs. primitive change rates, separate wire fields, cold-start trade-off, and concurrent-request deduplication when the collection tag is unchanged. |
| `docs/specification/draft/basic/index.mdx` | Add `io.modelcontextprotocol/primitiveTag`, `io.modelcontextprotocol/resourceTemplate`, and `io.modelcontextprotocol/stalePrimitive` to **Reserved keys**, **Per-request protocol fields**, ignore-unknown rules, and conditional **Per-response protocol fields** prose. |
| `docs/specification/draft/server/tools.mdx` | Add `tag` to `Tool` data type; specify `io.modelcontextprotocol/primitiveTag` and `io.modelcontextprotocol/stalePrimitive` on `tools/call` with request/response examples. |
| `docs/specification/draft/server/prompts.mdx` | Add `tag` to `Prompt` data type (explicitly excluding `PromptArgument`); specify `io.modelcontextprotocol/primitiveTag` and `io.modelcontextprotocol/stalePrimitive` on `prompts/get`. |
| `docs/specification/draft/server/resources.mdx` | Add `tag` to `Resource` and `ResourceTemplate` data types (explicitly excluding `ResourceContents`); specify `primitiveTag` and `resourceTemplate` template-disambiguation rules on `resources/read`. |
| `docs/specification/draft/basic/patterns/mrtr.mdx` | Extend multi-round-trip tag-pinning rules to `io.modelcontextprotocol/primitiveTag` and `io.modelcontextprotocol/resourceTemplate`. |
| `docs/specification/draft/changelog.mdx` | Add changelog entry for optional per-primitive definition tags. |

---

## 1. `schema/draft/schema.ts`

### §1.1 `StalePrimitive`, `RequestMetaObject`, and `ResultMetaObject`

```diff
 export type StaleTags = {
   [method in TaggedMethod]?: string | null;
 };

+/**
+ * Identifies a single invoked primitive whose client-supplied
+ * `io.modelcontextprotocol/primitiveTag` was outdated or omitted.
+ *
+ * Exact one-of target identity applies by method:
+ * - `name` for `tools/call` and `prompts/get`
+ * - `uri` for `resources/read` against a direct {@link Resource}
+ * - `uriTemplate` for `resources/read` resolved via a {@link ResourceTemplate}
+ *
+ * Servers MUST NOT place their current primitive tag in `tag`; clients obtain
+ * updated tags solely by reading definitions.
+ *
+ * @category Common Types
+ */
+export interface StalePrimitive {
+  /**
+   * The invoked tool or prompt `name` (`tools/call`, `prompts/get`).
+   */
+  name?: string;
+  /**
+   * The read resource `uri` when matched against a direct {@link Resource}
+   * (`resources/read`).
+   *
+   * @format uri
+   */
+  uri?: string;
+  /**
+   * The matched template `uriTemplate` when `resources/read` resolved via a
+   * {@link ResourceTemplate}.
+   *
+   * @format uri-template
+   */
+  uriTemplate?: string;
+  /**
+   * The outdated `io.modelcontextprotocol/primitiveTag` value supplied by the
+   * client, or `null` if the client omitted `primitiveTag`. MUST NOT contain
+   * the server's current tag.
+   */
+  tag: string | null;
+}
+
 /**
  * Extends {@link MetaObject} with additional request-specific fields. All key naming rules from `MetaObject` apply.
```

```diff
   /**
    * Opaque definition tags identifying the cached discovery or list
    * collections used to prepare this request, keyed by method name
    * (e.g., `"tools/list"`, `"server/discover"`, or extension list methods
    * such as `"skills/list"`).
    *
    * Clients MUST pin these values when a request is prepared and MUST NOT
    * overwrite them if a background cache refresh completes before transmission.
    */
   "io.modelcontextprotocol/knownTags"?: KnownTags;
+  /**
+   * Opaque definition `tag` of the specific {@link Tool}, {@link Prompt},
+   * {@link Resource}, or {@link ResourceTemplate} descriptor used to prepare
+   * this request.
+   *
+   * Sent alongside `io.modelcontextprotocol/knownTags` as a separate field
+   * (never concatenated into a composite string). Clients MUST pin this value
+   * when the request is prepared and MUST NOT overwrite it if a background
+   * cache refresh completes before transmission.
+   */
+  "io.modelcontextprotocol/primitiveTag"?: string;
+  /**
+   * The RFC 6570 `uriTemplate` string of the {@link ResourceTemplate} the
+   * client expanded to construct `params.uri` on a `resources/read` request.
+   *
+   * Disambiguates which template's `primitiveTag` applies when multiple
+   * templates could match the expanded URI.
+   *
+   * @format uri-template
+   */
+  "io.modelcontextprotocol/resourceTemplate"?: string;
 }
```

```diff
   /**
    * Advisory staleness hint attached when a server accepts a request whose
    * `io.modelcontextprotocol/knownTags` contained outdated or missing tags.
    *
    * Each entry maps a method name to the outdated tag supplied by the client
    * (or `null` if the client omitted a tag for that method). Servers MUST NOT
    * return their current tag here. Clients MUST NOT replay an already-executed
    * operation upon receiving `staleTags`.
    */
   "io.modelcontextprotocol/staleTags"?: StaleTags;
+  /**
+   * Advisory staleness hint attached when a server accepts a request whose
+   * `io.modelcontextprotocol/primitiveTag` was outdated or omitted.
+   *
+   * Reports only the client's outdated primitive tag (or `null` if omitted),
+   * never the server's current tag. Clients MUST NOT replay an already-executed
+   * operation upon receiving `stalePrimitive`.
+   */
+  "io.modelcontextprotocol/stalePrimitive"?: StalePrimitive;
 }
```

### §1.2 `TagMismatchErrorData` Extension

Update `TagMismatchErrorData` so `-32030` (`DefinitionTagMismatchError`) can report collection-tag mismatches, per-primitive tag mismatches (where the collection tag itself has not changed), or both:

```diff
 /**
  * Structured `error.data` payload for {@link DefinitionTagMismatchError}.
  *
+ * At least one of `staleTags` or `stalePrimitive` MUST be present.
+ *
  * @category Errors
  */
 export interface TagMismatchErrorData {
   /**
    * Methods whose client-supplied definition tags could not be honored.
    * Each value is the outdated tag supplied by the client, or `null` if the
    * client omitted a tag for that method. MUST NOT contain the server's
    * current tag.
    */
-  staleTags: StaleTags;
+  staleTags?: StaleTags;
+  /**
+   * The specific invoked primitive whose client-supplied
+   * `io.modelcontextprotocol/primitiveTag` could not be honored (or `null` in
+   * `stalePrimitive.tag` if a required `primitiveTag` was omitted). MUST NOT
+   * contain the server's current tag.
+   */
+  stalePrimitive?: StalePrimitive;
 }
```

### §1.3 `TaggedCacheableResult` JSDoc Clarification & Descriptor `tag?: string` Fields

Update `TaggedCacheableResult` JSDoc to note independent collection vs. per-primitive tag responsibilities when both are published, and add `tag?: string` to `Resource`, `ResourceTemplate`, `Prompt`, and `Tool` (`BaseMetadata`, `PromptArgument`, and `ResourceContents` remain unchanged):

```diff
 export interface TaggedCacheableResult extends CacheableResult {
   /**
    * An opaque string identifying the advertised definition state for this
    * collection or discovery result.
    *
    * - Clients MUST treat `tag` as opaque and compare tags only for exact
    *   string equality.
    * - `tag` never extends `ttlMs`.
    * - For paginated list results, servers MUST return the same `tag` on every
    *   page of a consistent traversal.
    * - `ReadResourceResult` (`resources/read`) MUST NOT include `tag` (it
    *   extends {@link CacheableResult} rather than this interface).
+   * - When individual descriptors in the collection also carry per-primitive
+   *   `tag` fields, this collection `tag` MAY cover collection membership,
+   *   pagination traversal order, and cross-catalog selection guidance while
+   *   in-place edits to an individual descriptor update only that descriptor's
+   *   `tag`.
    */
   tag?: string;
 }
```

```diff
   /**
    * The size of the raw resource content, in bytes (i.e., before base64 encoding or any tokenization), if known.
    *
    * This can be used by Hosts to display file sizes and estimate context window usage.
    */
   size?: number;

+  /**
+   * An optional opaque string identifying the advertised definition state of
+   * this resource descriptor (or coupled resource group).
+   *
+   * Covers all advertised {@link Resource} descriptor fields (excluding `tag`
+   * itself), not the dynamic payload returned by `resources/read`. Clients MUST
+   * treat `tag` as opaque and compare tags only for exact string equality.
+   *
+   * @minLength 1
+   */
+  tag?: string;
+
   _meta?: MetaObject;
 }
```

```diff
   /**
    * The MIME type for all resources that match this template. This should only be included if all resources matching this template have the same type.
    */
   mimeType?: string;

   /**
    * Optional annotations for the client.
    */
   annotations?: Annotations;

+  /**
+   * An optional opaque string identifying the advertised definition state of
+   * this resource template (or coupled template group).
+   *
+   * Covers all advertised {@link ResourceTemplate} fields (excluding `tag`
+   * itself). Clients MUST treat `tag` as opaque and compare tags only for
+   * exact string equality.
+   *
+   * @minLength 1
+   */
+  tag?: string;
+
   _meta?: MetaObject;
 }
```

```diff
   /**
    * A list of arguments to use for templating the prompt.
    */
   arguments?: PromptArgument[];

+  /**
+   * An optional opaque string identifying the advertised definition state of
+   * this prompt (or coupled prompt group).
+   *
+   * Covers all advertised {@link Prompt} fields, including `arguments` and
+   * item-level `_meta` (excluding `tag` itself). Clients MUST treat `tag` as
+   * opaque and compare tags only for exact string equality.
+   *
+   * @minLength 1
+   */
+  tag?: string;
+
   _meta?: MetaObject;
 }
```

```diff
   /**
    * Optional additional tool information.
    *
    * Display name precedence order is: `title`, `annotations.title`, then `name`.
    */
   annotations?: ToolAnnotations;

+  /**
+   * An optional opaque string identifying the advertised definition state of
+   * this tool (or coupled tool group).
+   *
+   * Covers all advertised {@link Tool} fields, including `inputSchema`,
+   * `outputSchema`, `annotations`, and item-level `_meta` such as `_meta.ui`
+   * (excluding `tag` itself). Clients MUST treat `tag` as opaque and compare
+   * tags only for exact string equality.
+   *
+   * @minLength 1
+   */
+  tag?: string;
+
   _meta?: MetaObject;
 }
```

---

## 2. `docs/specification/draft/server/utilities/caching.mdx`

### §3.4 `### Per-Primitive Definition Tags (Optional Optimization)`

Insert immediately after `#### Concurrent Refreshes` in `### Definition Tag Field`:

```diff
 #### Concurrent Refreshes

 Because opaque tags do not establish ordering&mdash;and request completion order alone
 cannot establish which replica serves a newer catalog during a rolling
 deployment&mdash;clients **SHOULD** serialize or single-flight refreshes per cache key
 so that a delayed earlier refresh response cannot overwrite a completed later refresh.
+
+### Per-Primitive Definition Tags (Optional Optimization)
+
+In addition to collection-level definition tags, servers with large or frequently edited
+catalogs **MAY** include an optional `tag` field on individual
+[`Tool`](/specification/draft/schema#tool),
+[`Prompt`](/specification/draft/schema#prompt),
+[`Resource`](/specification/draft/schema#resource), and
+[`ResourceTemplate`](/specification/draft/schema#resourcetemplate) descriptors. Servers
+**MUST NOT** attach `tag` to [`PromptArgument`](/specification/draft/schema#promptargument)
+or [`ResourceContents`](/specification/draft/schema#resourcecontents).
+
+#### Relationship Between Collection Tags and Primitive Tags
+
+When a server publishes **only** collection-level `tag` values, the collection `tag`
+**MUST** change whenever any advertised descriptor in that collection changes.
+
+When a server publishes **both** collection-level `tag` values and per-primitive `tag`
+values for a collection, the two tags track independent dimensions of drift:
+
+- **Collection `tag`** covers collection membership (additions, removals, and renames),
+  pagination traversal order, and cross-catalog selection guidance:
+  - Adding, removing, or renaming a primitive, or changing pagination order, **MUST**
+    change the collection `tag`.
+  - Changing a primitive's `description` or `title` in a way that alters how a model
+    chooses **between** primitives in the catalog **SHOULD** also change the collection
+    `tag`.
+- **Primitive `tag`** covers all advertised fields of that descriptor (`name` / `uri` /
+  `uriTemplate`, `title`, `description`, `inputSchema`, `outputSchema`, `arguments`,
+  `mimeType`, `size`, `annotations`, and item-level `_meta`, excluding `tag` itself):
+  - An in-place edit to a single primitive (for example, adding an optional parameter or
+    clarifying parameter constraints) **MUST** change that primitive's `tag` and **MAY**
+    leave the collection `tag` unchanged so callers of unaffected primitives do not
+    receive `io.modelcontextprotocol/staleTags`.
+  - When multiple primitives form a coupled workflow whose contracts must advance
+    together, servers **MAY** assign a shared group tag or rotate their `tag` values
+    together.
+
+<Note>
+  Keeping the collection `tag` stable across isolated in-place primitive edits avoids
+  catalog-wide `staleTags` churn during active sessions, with one trade-off: a
+  reconnecting client that validates persisted caches solely via
+  `server/discover` with `io.modelcontextprotocol/knownTags` will not detect an
+  in-place primitive edit until `ttlMs` expires, a `list_changed` notification arrives,
+  or that primitive is invoked with its cached `io.modelcontextprotocol/primitiveTag`.
+  Servers that require `server/discover` alone to surface every in-place edit can change
+  both the primitive `tag` and the collection `tag` on every edit.
+</Note>
+
+#### Separate Wire Fields and Pinning
+
+When preparing `tools/call`, `prompts/get`, or `resources/read` from a descriptor that
+includes `tag`, clients **MUST** send `io.modelcontextprotocol/primitiveTag` alongside
+`io.modelcontextprotocol/knownTags` in `params._meta` (plus
+`io.modelcontextprotocol/resourceTemplate` when `resources/read` was prepared by
+expanding a `ResourceTemplate`).
+
+Clients and servers **MUST** transmit `io.modelcontextprotocol/knownTags` and
+`io.modelcontextprotocol/primitiveTag` as separate `_meta` fields and **MUST NOT**
+encode both values into a single composite string. Both fields **MUST** be captured and
+pinned together when the request is prepared&mdash;including across user-approval
+pauses&mdash;and **MUST NOT** be overwritten on a prepared request if a background cache
+refresh updates the cached catalog before transmission.
+
+<Note>
+  Separate fields allow each party to validate at the granularity it supports without
+  string parsing: a server that enforces only collection tags checks `knownTags`, a
+  stateless worker that validates only the target primitive checks `primitiveTag`, and a
+  server that enforces both checks each independently.
+</Note>
+
+#### Per-Primitive Staleness Signaling and Concurrent Requests
+
+When a server detects that `io.modelcontextprotocol/primitiveTag` differs from the
+invoked primitive's current `tag` (or was omitted when required):
+
+- **Incompatible change:** Before execution and before any side effects, the server
+  **MUST** reject the request with
+  [`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+  (`-32030`) and populate `error.data.stalePrimitive` with the target identifier (`name`,
+  `uri`, or `uriTemplate`) and the client's outdated `tag` (or `null` if omitted). If a
+  collection tag in `knownTags` is also stale, the server **SHOULD** populate
+  `error.data.staleTags` in the same error response.
+- **Compatible change:** If the server accepts and executes the request, it **SHOULD**
+  include `io.modelcontextprotocol/stalePrimitive` in `result._meta` (and
+  `io.modelcontextprotocol/staleTags` only if a collection tag in `knownTags` also
+  differs from the server's current collection tag). Clients **MUST NOT** replay an
+  already-executed operation upon receiving `stalePrimitive`.
+
+Servers **MUST NOT** place their current primitive `tag` in `stalePrimitive`. Because an
+in-place edit can change a primitive's `tag` while leaving the collection `tag`
+unchanged, clients **SHOULD** deduplicate concurrent refreshes using the cached
+descriptor's `tag`:
+
+- When `stalePrimitive.tag` is non-`null`, the client **SHOULD** refresh the parent list
+  collection (`tools/list`, `prompts/list`, `resources/list`, or
+  `resources/templates/list`) only if its cached descriptor for the named primitive
+  still holds that same `tag` value. Once a refresh replaces the descriptor's `tag` (or
+  removes the descriptor), concurrent responses reporting the same outdated
+  `stalePrimitive.tag` **SHOULD** be ignored.
+- When `stalePrimitive.tag` is `null`, the client **SHOULD** refresh the parent list
+  collection only if no refresh of that collection has completed since the originating
+  request was prepared.
```

---

## 3. `docs/specification/draft/basic/index.mdx`

### §5.1 `### _meta`

Add `io.modelcontextprotocol/primitiveTag`, `io.modelcontextprotocol/resourceTemplate`, and `io.modelcontextprotocol/stalePrimitive` to the **Reserved keys** table, **Per-request protocol fields** table, ignore-unknown rule, and conditional **Per-response protocol fields** prose (leaving the `serverInfo` "every result" table unchanged):

```diff
 | `io.modelcontextprotocol/clientCapabilities` | Client capabilities relevant to a request                   | Per-request protocol fields (below)                                |
 | `io.modelcontextprotocol/logLevel`           | Minimum log level the server should emit for a request      | [Logging](/specification/draft/server/utilities/logging)           |
 | `io.modelcontextprotocol/knownTags`          | Definition tags used to prepare a request                   | [Caching](/specification/draft/server/utilities/caching)           |
+| `io.modelcontextprotocol/primitiveTag`       | Definition tag of the specific primitive invoked            | [Caching](/specification/draft/server/utilities/caching)           |
+| `io.modelcontextprotocol/resourceTemplate`   | URI template expanded to construct a `resources/read` URI   | [Resources](/specification/draft/server/resources)                 |
 | `io.modelcontextprotocol/serverInfo`         | Server name and version                                     | Per-response protocol fields (below)                               |
 | `io.modelcontextprotocol/staleTags`          | Client-supplied definition tags that are out of date        | [Caching](/specification/draft/server/utilities/caching)           |
+| `io.modelcontextprotocol/stalePrimitive`     | Outdated client-supplied primitive definition tag           | [Caching](/specification/draft/server/utilities/caching)           |
 | `io.modelcontextprotocol/subscriptionId`     | Correlates a notification with its originating subscription | [Subscriptions](/specification/draft/basic/patterns/subscriptions) |
```

```diff
 | `io.modelcontextprotocol/clientCapabilities` | `ClientCapabilities` | Yes      | Client capabilities relevant to this request              |
 | `io.modelcontextprotocol/logLevel`           | `LoggingLevel`       | No       | Minimum log level the server should emit for this request |
 | `io.modelcontextprotocol/knownTags`          | `KnownTags`          | No       | Opaque definition tags used to prepare this request       |
+| `io.modelcontextprotocol/primitiveTag`       | `string`             | No       | Opaque definition tag of the specific primitive invoked   |
+| `io.modelcontextprotocol/resourceTemplate`   | `string`             | No       | RFC 6570 `uriTemplate` expanded for `resources/read`      |
```

```diff
-Servers that do not enforce definition tags **MUST** ignore unknown or malformed
-entries in `io.modelcontextprotocol/knownTags` rather than rejecting the request with
-`-32602` (Invalid params). A server **MUST NOT** return
+Servers that do not enforce collection or per-primitive definition tags **MUST** ignore
+`io.modelcontextprotocol/knownTags`, `io.modelcontextprotocol/primitiveTag`, and
+`io.modelcontextprotocol/resourceTemplate` (including unknown or malformed values)
+rather than rejecting the request with `-32602` (Invalid params). A server **MUST NOT**
+return
 [`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
 (`-32030`) in response to a request whose `io.modelcontextprotocol/protocolVersion`
 predates the protocol revision that defines `-32030`.
```

```diff
-When a server accepts a request whose `io.modelcontextprotocol/knownTags` contained
-outdated or missing tags, it **SHOULD** include `io.modelcontextprotocol/staleTags` in
-the result's `_meta` so the client can refresh affected collections without replaying
-the completed operation; see
+When a server accepts a request whose `io.modelcontextprotocol/knownTags` or
+`io.modelcontextprotocol/primitiveTag` contained outdated or missing tags, it **SHOULD**
+include `io.modelcontextprotocol/staleTags` and/or
+`io.modelcontextprotocol/stalePrimitive` in the result's `_meta` so the client can
+refresh affected definitions without replaying the completed operation; see
 [Caching](/specification/draft/server/utilities/caching#definition-tag-field).
```

---

## 4. `docs/specification/draft/server/tools.mdx`

### §3.2 `### Calling Tools`

Extend `### Calling Tools` with per-primitive tag rules and a **Request** / **Response** example (omitting per-request `protocolVersion` and `clientCapabilities` in `_meta` per `tools.mdx`'s file-top note):

````diff
 Servers enforcing definition tags **MUST** evaluate `knownTags` before tool lookup, input
 schema validation, and any side effects. If the server cannot honor the referenced
 definitions, it **MUST** reject the request with a
 [`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
 (`-32030`) reporting only the client's outdated tags (or `null` when omitted) in
 `error.data.staleTags`. If the server accepts and executes the call despite a stale tag,
 it **SHOULD** include `io.modelcontextprotocol/staleTags` in `result._meta`; clients
 **MUST NOT** replay an already-executed tool call upon receiving `staleTags`.

+When the invoked `Tool` descriptor also includes a per-primitive `tag`, the client
+**MUST** include `io.modelcontextprotocol/primitiveTag` alongside
+`io.modelcontextprotocol/knownTags` in `params._meta`, pinned when the call is prepared.
+If the tool's definition has changed incompatibly, the server **MUST** reject the call
+before execution with
+[`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+(`-32030`) carrying `error.data.stalePrimitive` (`{ "name": "<tool>", "tag": "<clientTagOrNull>" }`).
+If the change is compatible (for example, a clarified description or new optional
+parameter) and the collection `tag` has not changed, the server **MAY** execute the call
+and include `io.modelcontextprotocol/stalePrimitive` in `result._meta` without setting
+`io.modelcontextprotocol/staleTags`:
+
+**Request:**
+
+```json
+{
+  "jsonrpc": "2.0",
+  "id": 3,
+  "method": "tools/call",
+  "params": {
+    "name": "get_weather",
+    "arguments": {
+      "location": "New York"
+    },
+    "_meta": {
+      "io.modelcontextprotocol/knownTags": {
+        "tools/list": "c4ca4238",
+        "server/discover": "9f86d081"
+      },
+      "io.modelcontextprotocol/primitiveTag": "7d793037"
+    }
+  }
+}
+```
+
+**Response:**
+
+```json
+{
+  "jsonrpc": "2.0",
+  "id": 3,
+  "result": {
+    "resultType": "complete",
+    "content": [
+      {
+        "type": "text",
+        "text": "Current weather in New York:\nTemperature: 72°F\nConditions: Partly cloudy"
+      }
+    ],
+    "isError": false,
+    "_meta": {
+      "io.modelcontextprotocol/stalePrimitive": {
+        "name": "get_weather",
+        "tag": "7d793037"
+      }
+    }
+  }
+}
+```
+
 ### Input Required Tool Results
````

### §4.1 `### Tool` (Data Types)

```diff
 - `outputSchema`: Optional JSON Schema defining expected output structure
   - Follows the [JSON Schema usage guidelines](/specification/draft/basic#json-schema-usage)
   - Defaults to 2020-12 if no `$schema` field is present
 - `annotations`: Optional properties describing tool behavior
+- `tag`: Optional opaque string identifying the advertised definition state of this tool
+  (see [Per-Primitive Definition Tags](/specification/draft/server/utilities/caching#per-primitive-definition-tags-optional-optimization))

 <Warning>
```

### §7 `## Error Handling`

```diff
 1. **Protocol Errors** indicate issues with the request structure itself that models are less likely to be able to fix:
    - Unknown tool
    - Malformed requests (requests that fail to satisfy [CallToolRequest schema](/specification/draft/schema#calltoolrequest))
-   - Definition tag mismatch ([`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror), `-32030`) when the server rejects a call before execution because `io.modelcontextprotocol/knownTags` is stale or missing. Servers **MUST NOT** report definition tag mismatches as tool execution errors (`CallToolResult` with `isError: true`).
+   - Definition tag mismatch ([`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror), `-32030`) when the server rejects a call before execution because `io.modelcontextprotocol/knownTags` or `io.modelcontextprotocol/primitiveTag` is stale or missing. Servers **MUST NOT** report definition tag mismatches as tool execution errors (`CallToolResult` with `isError: true`).
    - Server errors
```

---

## 5. `docs/specification/draft/server/prompts.mdx`

### §3.2 `### Getting a Prompt`

```diff
 When a request is prepared from a tagged `prompts/list` (or `server/discover`) response,
 clients **MUST** include pinned `io.modelcontextprotocol/knownTags` in `params._meta`
-and **MUST NOT** overwrite pinned tags on a prepared request if a background cache
-refresh completes before transmission. Servers enforcing definition tags **MUST** check
-`knownTags` before prompt lookup, argument validation, and any side effects, returning
-[`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
-(`-32030`) when the referenced definitions cannot be honored. If the server accepts the
-request despite a stale tag, it **SHOULD** include `io.modelcontextprotocol/staleTags`
-in `result._meta`, and clients **MUST NOT** replay the completed request.
+(and `io.modelcontextprotocol/primitiveTag` when the `Prompt` descriptor includes `tag`)
+and **MUST NOT** overwrite pinned tags on a prepared request if a background cache
+refresh completes before transmission. Servers enforcing definition tags **MUST** check
+`knownTags` and `primitiveTag` before prompt lookup, argument validation, and any side
+effects, returning
+[`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+(`-32030`) with `staleTags` and/or `stalePrimitive` (`{ "name": "<prompt>", "tag": "<clientTagOrNull>" }`)
+when the referenced definitions cannot be honored. If the server accepts the request
+despite a stale tag, it **SHOULD** include `io.modelcontextprotocol/staleTags` and/or
+`io.modelcontextprotocol/stalePrimitive` in `result._meta`, and clients **MUST NOT**
+replay the completed request.
```

### §4.1 `### Prompt` (Data Types)

```diff
 A prompt definition includes:

 - `name`: Unique identifier for the prompt
 - `title`: Optional human-readable name of the prompt for display purposes.
 - `description`: Optional human-readable description
 - `icons`: Optional array of icons for display in user interfaces
 - `arguments`: Optional list of arguments for customization
+- `tag`: Optional opaque string identifying the advertised definition state of this
+  prompt (`PromptArgument` items do not carry individual `tag` fields; see
+  [Per-Primitive Definition Tags](/specification/draft/server/utilities/caching#per-primitive-definition-tags-optional-optimization))
```

---

## 6. `docs/specification/draft/server/resources.mdx`

### §3.2 `### Reading Resources`

```diff
 When a read request is prepared from tagged `resources/list`,
 `resources/templates/list`, or `server/discover` responses, clients **MUST** include
 pinned `io.modelcontextprotocol/knownTags` in `params._meta` and, when the matched
 `Resource` or `ResourceTemplate` descriptor includes `tag`,
 `io.modelcontextprotocol/primitiveTag`. When `params.uri` was constructed by expanding a
 tagged `ResourceTemplate`, clients **MUST** also include
 `io.modelcontextprotocol/resourceTemplate` set to that template's `uriTemplate`. When
 `resourceTemplate` is present, the server **MUST** verify that `params.uri` matches that
 template and is dispatched under it (treating removal, non-match, or dispatch via a
 different template as a `stalePrimitive.uriTemplate` mismatch); when `resourceTemplate`
 is omitted, the server **MUST** match an exact listed `Resource.uri` before falling back
 to template routing. Direct `resources/read` calls for URIs not obtained from tagged
 discovery have no known tags to send. Clients **MUST NOT** overwrite pinned tags on a
 prepared request after a background refresh.
+
+Servers enforcing definition tags **MUST** check `knownTags` and `primitiveTag` before
+resource lookup and any side effects, returning
+[`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+(`-32030`) when the referenced definitions cannot be honored, or including
+`io.modelcontextprotocol/staleTags` and/or `io.modelcontextprotocol/stalePrimitive`
+(using `uri` for a direct `Resource` or `uriTemplate` for a `ResourceTemplate`) in
+`result._meta` when accepting a compatible read. Servers **MUST NOT** include `tag` on
+`ReadResourceResult` or `ResourceContents`, which carry resource contents rather than
+definitions.
```

### §4.1 `### Resource` & §4.2 `### Resource Template` (Data Types)

```diff
 - `mimeType`: Optional MIME type
 - `annotations`: Optional [annotations](#annotations)
 - `size`: Optional size in bytes
+- `tag`: Optional opaque string identifying the advertised definition state of this
+  resource descriptor (`ResourceContents` items returned by `resources/read` do not
+  carry `tag`; see
+  [Per-Primitive Definition Tags](/specification/draft/server/utilities/caching#per-primitive-definition-tags-optional-optimization))
```

```diff
 - `mimeType`: Optional MIME type, only included if all resources that match the template have the same type
 - `annotations`: Optional [annotations](#annotations)
+- `tag`: Optional opaque string identifying the advertised definition state of this
+  resource template (see
+  [Per-Primitive Definition Tags](/specification/draft/server/utilities/caching#per-primitive-definition-tags-optional-optimization))
```

### §7 `## Error Handling`

```diff
 If the requested resource does not exist, servers **MUST** return a JSON-RPC error with
 code `-32602` (Invalid Params). Servers **SHOULD** return `-32603` for internal errors.
 If a server rejects `resources/read` before execution due to stale or missing
-`io.modelcontextprotocol/knownTags`, it **MUST** return `-32030`
+`io.modelcontextprotocol/knownTags` or `io.modelcontextprotocol/primitiveTag`, it
+**MUST** return `-32030`
 ([`DefinitionTagMismatch`](/specification/draft/schema#definitiontagmismatcherror)).
```

---

## 7. `docs/specification/draft/basic/patterns/mrtr.mdx`

### §1.4.1 `#### Server Requirements (Basic Workflow)` & §1.4.2 `#### Client Requirements (Basic Workflow)`

Extend multi-round-trip tag-pinning rules so `primitiveTag` and `resourceTemplate` remain pinned alongside `knownTags` across `InputRequiredResult` retries:

```diff
 1. To prevent replay, servers **SHOULD** include the following inside the integrity-protected `requestState` payload and verify each on receipt:
    - the authenticated principal, rejecting state presented by a different principal.
    - a short expiry (TTL), rejecting state presented after it lapses;
    - an identifier for the originating request, e.g. the method name and a digest of its salient parameters, rejecting state presented on a request that does not match.
-   - when enforcing definition tags, the definition state (or honored `knownTags`) under which the initial request was accepted, rejecting the retry with [`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror) (`-32030`) before side effects if definitions changed incompatibly between round trips.
+   - when enforcing definition tags, the definition state (or honored `knownTags` and `primitiveTag`) under which the initial request was accepted, rejecting the retry with [`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror) (`-32030`) before side effects if definitions changed incompatibly between round trips.
```

```diff
 1. If an `InputRequiredResult` contains the `requestState` field, the client **MUST** echo back the exact value of that field when retrying the original request.
    Clients **MUST NOT** inspect, parse, modify, or make any assumptions about the `requestState` contents. If the `InputRequiredResult` does not contain a `requestState` field, the client **MUST NOT** include one in the retry.
-1. When retrying a request with `inputResponses` and/or `requestState`, the client **MUST** echo the same pinned `io.modelcontextprotocol/knownTags` sent on the initial request, even if a background cache refresh updated the client's cache in the meantime. If an `InputRequiredResult` carries `io.modelcontextprotocol/staleTags` in `result._meta`, the client **MUST NOT** abort the in-progress multi round-trip exchange; it refreshes its cache separately (subject to the [concurrent-request deduplication rules](/specification/draft/server/utilities/caching#tag-acquisition-and-concurrent-requests)). If a retry is rejected with `-32030` (`DefinitionTagMismatch`), the client **MUST** discard the stale `requestState` and refresh before re-preparing the operation.
+1. When retrying a request with `inputResponses` and/or `requestState`, the client **MUST** echo the same pinned `io.modelcontextprotocol/knownTags`, `io.modelcontextprotocol/primitiveTag`, and `io.modelcontextprotocol/resourceTemplate` sent on the initial request, even if a background cache refresh updated the client's cache in the meantime. If an `InputRequiredResult` carries `io.modelcontextprotocol/staleTags` or `io.modelcontextprotocol/stalePrimitive` in `result._meta`, the client **MUST NOT** abort the in-progress multi round-trip exchange; it refreshes its cache separately (subject to the [concurrent-request deduplication rules](/specification/draft/server/utilities/caching#tag-acquisition-and-concurrent-requests)). If a retry is rejected with `-32030` (`DefinitionTagMismatch`), the client **MUST** discard the stale `requestState` and refresh before re-preparing the operation.
 1. The JSON-RPC `id` **MUST** be different between the initial request and the retry, as they are independent requests.
```

---

## 8. `docs/specification/draft/changelog.mdx`

```diff
 1. Update the referenced version of [OAuth Client ID Metadata Document](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document-03) from `draft-ietf-oauth-client-id-metadata-document-00` to `draft-ietf-oauth-client-id-metadata-document-03`. MCP implementations that support Client ID Metadata Documents **MUST** follow this version.
 1. Add optional collection definition `tag` on discovery and list results (`TaggedCacheableResult`), request/result `_meta` keys (`io.modelcontextprotocol/knownTags`, `io.modelcontextprotocol/staleTags`), and standard error code `-32030` (`DefinitionTagMismatch`) to detect and handle definition drift (SEP-XXXX).
+1. Add optional per-primitive definition `tag` on `Tool`, `Prompt`, `Resource`, and `ResourceTemplate` descriptors, along with `io.modelcontextprotocol/primitiveTag`, `io.modelcontextprotocol/resourceTemplate`, and `io.modelcontextprotocol/stalePrimitive` for targeted per-primitive staleness signaling (SEP-XXXX).
```

---

## Appendix: Prototype Delta (`fast-agent` + `hf-mcp-server`)

The reference implementations in [`evalstate/fast-agent`](https://github.com/evalstate/fast-agent) (PRs [#1143](https://github.com/evalstate/fast-agent/pull/1143), [#1144](https://github.com/evalstate/fast-agent/pull/1144)) and [`huggingface/hf-mcp-server`](https://github.com/huggingface/hf-mcp-server) (PR [#307](https://github.com/huggingface/hf-mcp-server/pull/307)) exercise the per-primitive layer over released MCP Python and TypeScript SDKs that predate top-level `tag` fields:

1. **Transitional `_meta` tag facsimile:** Until top-level `Tool.tag` / `Prompt.tag` / `Resource.tag` / `ResourceTemplate.tag` land in `schema/draft/schema.ts` and downstream SDK models, `hf-mcp-server` emits per-primitive tags at `descriptor._meta["io.modelcontextprotocol/tag"]` alongside top-level `tag` (excluding that facsimile key from canonical descriptor hashing), and `fast-agent` reads top-level `tag` first with fallback to `_meta["io.modelcontextprotocol/tag"]`.
2. **Same wire `_meta` request/response/error contract:** Request `params._meta["io.modelcontextprotocol/primitiveTag"]`, `params._meta["io.modelcontextprotocol/resourceTemplate"]`, response `result._meta["io.modelcontextprotocol/stalePrimitive"]`, and `-32030` `error.data.stalePrimitive` match the schema above with no translation layer.
