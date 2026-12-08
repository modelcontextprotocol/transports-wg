# Addendum: Proposed Specification & Schema Changes — Base Collection Definition Tags

Exact edits to `modelcontextprotocol/modelcontextprotocol` (`draft`, verified against `main` @ `e1effa02`) for the **Base Mechanism: Collection Definition Tags** (see [Problem Statement](problem-statement.md), [Versioning Scope Decision](versioning-scope-decision.md), and the strictly additive optimization addendum [Per-Primitive Definition Tags](spec-changes-per-primitive-tags.md)).

> **Prerequisite / Stacking Order (PR #77):** The diffs for `docs/specification/draft/server/utilities/caching.mdx` and `schema/draft/schema.ts` (`CacheableResult` JSDoc) assume **PR #77 (`Collection-Level Caching for Paginated List Results`, `sep/list-cache-unit`)** is applied first. Context lines in §2 (`caching.mdx`) and §1 (`CacheableResult`) reflect the post-PR #77 state and explicitly note where PR #77 modified surrounding lines. `ttlMs` is retained (`min(ttlMs)` across pages, `t_received` anchored to page 1, `cacheScope` fail-closed `"private"`), and `tag` **never extends `ttlMs`**.

---

## Summary of Affected Files

| File | Change |
| --- | --- |
| `schema/draft/schema.ts` | Add `TaggedMethod`, `KnownTags`, `StaleTags`; add `"io.modelcontextprotocol/knownTags"` to `RequestMetaObject` and `"io.modelcontextprotocol/staleTags"` to `ResultMetaObject`; introduce `@internal TaggedCacheableResult extends CacheableResult` (`tag?: string`) and update `DiscoverResult`, `ListResourcesResult`, `ListResourceTemplatesResult`, `ListPromptsResult`, `ListToolsResult` to extend it while leaving `ReadResourceResult` on `CacheableResult`; allocate `DEFINITION_TAG_MISMATCH = -32030`, `TagMismatchErrorData`, and `DefinitionTagMismatchError`. |
| `docs/specification/draft/server/utilities/caching.mdx` | *(Stacked on PR #77.)* Add `tag` to **§3 Cacheable Model** (new **§3.3 Definition Tag Field** covering opacity, replica determinism, field coverage, tag-acquisition invariant, parallel-call deduplication, single-flight refreshes, and non-extension of `ttlMs`), clarify `cacheScope: "private"` for caller-filtered definitions, add `staleTags`/`-32030` invalidation to **§4 Interaction with Notifications**, and add cross-page `tag` equality + bounded restart rules to **§5 Interaction with Pagination**. |
| `docs/specification/draft/server/utilities/pagination.mdx` | Add cross-reference in **§6 Implementation Guidelines** requiring consistent traversal order for a given definition `tag` and linking to `caching.mdx#interaction-with-pagination`. |
| `docs/specification/draft/basic/index.mdx` | Add `-32030` (`DefinitionTagMismatch`) to **Error Codes**; add `io.modelcontextprotocol/knownTags` and `io.modelcontextprotocol/staleTags` to **`_meta` Reserved Keys**, **Per-request protocol fields**, and conditional **Per-response protocol fields** prose; add ignore-unknown/malformed rule and protocol-version backward-compatibility guard. |
| `docs/specification/draft/server/tools.mdx` | Specify `tools/list` tag coverage (including item-level `_meta` such as `_meta.ui`, excluding envelope fields), prepared-call tag pinning, pre-execution tag check, result `_meta.staleTags` (no replay on accepted calls), and `-32030` as a Protocol Error (MUST NOT use `isError: true`). |
| `docs/specification/draft/server/prompts.mdx` | Specify `prompts/list` tag coverage, prepared-call tag pinning, pre-execution check, result `_meta.staleTags`, and `-32030` in **Error Handling**. |
| `docs/specification/draft/server/resources.mdx` | Specify `resources/list` and `resources/templates/list` tag coverage; specify that `resources/read` MUST carry pinned `knownTags` when prepared from tagged discovery/list results (not required for direct URIs without known tags) and MUST omit `tag` from `ReadResourceResult`; add `-32030` in **Error Handling**. |
| `docs/specification/draft/server/discover.mdx` | Specify `DiscoverResult.tag` coverage (`supportedVersions`, `capabilities`, `instructions`), accepting `knownTags` on `server/discover` for startup/reconnect staleness checks via `result._meta.staleTags`, and prohibiting `-32030` rejection of `server/discover` itself. |
| `docs/specification/draft/basic/patterns/mrtr.mdx` | Require MRTR retries carrying `inputResponses`/`requestState` to echo the original prepared `knownTags`; recommend binding honored definition state in integrity-protected `requestState`; handle `staleTags` on `InputRequiredResult` and `-32030` on retry. |
| `docs/specification/draft/basic/patterns/subscriptions.mdx` | Allow `io.modelcontextprotocol/knownTags` in `subscriptions/listen` `params._meta` so stateless replicas can immediately emit `notifications/*/list_changed` after acknowledgment when tags differ. |
| `docs/specification/draft/basic/transports/streamable-http.mdx` | Add `Mcp-Known-Tags` standard request header mirroring `params._meta["io.modelcontextprotocol/knownTags"]` (using existing Base64 sentinel encoding for unsafe characters and `-32020 HeaderMismatch` validation); specify HTTP status mapping for `-32030` (`200 OK` or `409 Conflict`, never `400 Bad Request`) and validation ordering: standard headers (including `Mcp-Known-Tags`) -> `knownTags` freshness (`-32030`) -> tool-derived `x-mcp-header` (`-32020`) & argument validation. |
| `docs/specification/draft/changelog.mdx` | Add entry under `## Minor changes` upon acceptance. |
| *(Generated / examples)* | Run `npm run prep` to regenerate `schema/draft/schema.json` and `docs/specification/draft/schema.mdx`; add `schema/draft/examples/DefinitionTagMismatchError/definition-tag-mismatch.json`. |

---

## 1. `schema/draft/schema.ts`

### Design Note: `TaggedCacheableResult` vs. `CacheableResult.tag`

`CacheableResult` (`schema/draft/schema.ts:1082`) is marked `@internal`, so TypeDoc and JSON Schema generation inline its fields directly into every interface that extends it. Six core result types extend `CacheableResult`:

- **Tagged definition/collection results (5):** `DiscoverResult`, `ListResourcesResult`, `ListResourceTemplatesResult`, `ListPromptsResult`, `ListToolsResult`.
- **Content result (1):** `ReadResourceResult` (`resources/read`), which **MUST** omit `tag`.

Splitting out an `@internal` subtype `TaggedCacheableResult extends CacheableResult` that adds `tag?: string` and having the five collection/discovery results extend `TaggedCacheableResult` keeps `ReadResourceResult` clean in generated `schema.json` and `schema.mdx` (no forbidden `tag` property exposed on `ReadResourceResult`) without breaking `CacheableResult` inheritance for extensions such as `GetSkillResult` or `ReadResourceDirectoryResult`.

- **Trade-off:** Extension list types such as `ext-skills`'s `ListSkillsResult` (which currently extends `PaginatedResult, CacheableResult`) will need to update their `extends` clause to `TaggedCacheableResult` (or declare `tag?: string` directly) rather than inheriting `tag` automatically via `CacheableResult`. Given that `ext-skills` also defines `GetSkillResult extends CacheableResult` and `ReadResourceDirectoryResult extends PaginatedResult, CacheableResult`—neither of which can use method-only `KnownTags`—explicit opt-in via `TaggedCacheableResult` is cleaner and avoids silently exposing `tag` on parameterized or content-returning results.

### §1.1 `TaggedMethod`, `KnownTags`, `StaleTags`, `RequestMetaObject`, and `ResultMetaObject` (lines 63–159)

```diff
+/**
+ * Methods whose cacheable collection or discovery results can carry a
+ * definition `tag`. Extension list methods (for example, `"skills/list"`)
+ * are permitted via the open `string & {}` union member.
+ *
+ * @category Common Types
+ */
+export type TaggedMethod =
+  | "server/discover"
+  | "tools/list"
+  | "prompts/list"
+  | "resources/list"
+  | "resources/templates/list"
+  | (string & {});
+
+/**
+ * Map of discovery or list method names to the opaque definition `tag` values
+ * the client used when preparing a request.
+ *
+ * @category Common Types
+ */
+export type KnownTags = {
+  [method in TaggedMethod]?: string;
+};
+
+/**
+ * Map of discovery or list method names whose client-supplied definition tags
+ * are out of date.
+ *
+ * Each value is the outdated tag supplied by the client, or `null` when
+ * the client omitted a tag for that method. Servers MUST NOT place their
+ * current tag in `StaleTags`; clients obtain new tags solely by reading
+ * definitions.
+ *
+ * @category Common Types
+ */
+export type StaleTags = {
+  [method in TaggedMethod]?: string | null;
+};
+
 /**
  * Extends {@link MetaObject} with additional request-specific fields. All key naming rules from `MetaObject` apply.
  *
  * @see {@link MetaObject} for key naming rules and reserved prefixes.
  * @see [General fields: `_meta`](/specification/draft/basic/index#_meta) for more details.
  * @category Common Types
  */
 export interface RequestMetaObject extends MetaObject {
```

```diff
    * Remains in the specification for at least twelve months; see the
    * deprecated features registry.
    */
   "io.modelcontextprotocol/logLevel"?: LoggingLevel;
+  /**
+   * Opaque definition tags identifying the cached discovery or list
+   * collections used to prepare this request, keyed by method name
+   * (e.g., `"tools/list"`, `"server/discover"`, or extension list methods
+   * such as `"skills/list"`).
+   *
+   * Clients MUST pin these values when a request is prepared and MUST NOT
+   * overwrite them if a background cache refresh completes before transmission.
+   */
+  "io.modelcontextprotocol/knownTags"?: KnownTags;
 }
```

```diff
   * SHOULD NOT use it to change their behavior, and SHOULD NOT rely on it for
    * security decisions.
    */
   "io.modelcontextprotocol/serverInfo"?: Implementation;
+  /**
+   * Advisory staleness hint attached when a server accepts a request whose
+   * `io.modelcontextprotocol/knownTags` contained outdated or missing tags.
+   *
+   * Each entry maps a method name to the outdated tag supplied by the client
+   * (or `null` if the client omitted a tag for that method). Servers MUST NOT
+   * return their current tag here. Clients MUST NOT replay an already-executed
+   * operation upon receiving `staleTags`.
+   */
+  "io.modelcontextprotocol/staleTags"?: StaleTags;
 }
```

### §1.2 Standard Error Code `-32030`, `TagMismatchErrorData`, and `DefinitionTagMismatchError` (lines 444–527)

> **Registry Allocation Note:** Existing allocated codes in `schema/draft/schema.ts` are `-32020` (`HEADER_MISMATCH`), `-32021` (`MISSING_REQUIRED_CLIENT_CAPABILITY`), and `-32022` (`UNSUPPORTED_PROTOCOL_VERSION`). Open proposals in `transports-wg` and `modelcontextprotocol` tentatively reserve codes through `-32029` (including PR #76's `-32029 UNAVAILABLE`). `-32030` is allocated here for `DEFINITION_TAG_MISMATCH`, subject to final registry allocation upon acceptance.

```diff
 /**
  * Error code returned when the request's protocol version is not supported
  * by the server.
  *
  * @category Errors
  */
 export const UNSUPPORTED_PROTOCOL_VERSION = -32022;

+/**
+ * Error code returned when a server rejects a request before execution because
+ * one or more definition tags in `io.modelcontextprotocol/knownTags` do not
+ * match a definition the server can honor (or a required tag was omitted).
+ *
+ * @category Errors
+ */
+export const DEFINITION_TAG_MISMATCH = -32030;
+
 /**
  * Returned when a server rejects a request because the values in the HTTP
```

```diff
 export interface MissingRequiredClientCapabilityError extends Omit<
   JSONRPCErrorResponse,
   "error"
 > {
   error: Error & {
     code: typeof MISSING_REQUIRED_CLIENT_CAPABILITY;
     data: {
       /**
        * The capabilities the server requires from the client to process this request.
        */
       requiredCapabilities: ClientCapabilities;
     };
   };
 }

+/**
+ * Structured `error.data` payload for {@link DefinitionTagMismatchError}.
+ *
+ * @category Errors
+ */
+export interface TagMismatchErrorData {
+  /**
+   * Methods whose client-supplied definition tags could not be honored.
+   * Each value is the outdated tag supplied by the client, or `null` if the
+   * client omitted a tag for that method. MUST NOT contain the server's
+   * current tag.
+   */
+  staleTags: StaleTags;
+}
+
+/**
+ * Returned when a server rejects a request before execution and side effects
+ * because the client's `io.modelcontextprotocol/knownTags` do not match a
+ * definition the server can honor (or a required tag was omitted).
+ *
+ * For Streamable HTTP, the response status code MUST be `200 OK` or
+ * `409 Conflict` (MUST NOT be `400 Bad Request`).
+ *
+ * @example Definition tag mismatch
+ * {@includeCode ./examples/DefinitionTagMismatchError/definition-tag-mismatch.json}
+ *
+ * @category Errors
+ */
+export interface DefinitionTagMismatchError extends Omit<
+  JSONRPCErrorResponse,
+  "error"
+> {
+  error: Error & {
+    code: typeof DEFINITION_TAG_MISMATCH;
+    data: TagMismatchErrorData;
+  };
+}
+
 /* Empty result */
```

### §1.3 `TaggedCacheableResult` & Result Inheritance (lines 679, 1082–1136, 1170–1173, 1579–1581, 1780–1782)

*(Context lines in `CacheableResult` reflect post-PR #77 JSDoc.)*

```diff
   *   same authorization context. Caches MUST NOT be shared across
    *   authorization contexts (e.g., a different access token requires a
    *   different cache).
    */
   cacheScope: "public" | "private";
 }

+/**
+ * A cacheable discovery or list result that MAY also carry an opaque
+ * definition `tag` identifying the advertised collection state.
+ *
+ * @internal
+ */
+export interface TaggedCacheableResult extends CacheableResult {
+  /**
+   * An opaque string identifying the advertised definition state for this
+   * collection or discovery result.
+   *
+   * - Clients MUST treat `tag` as opaque and compare tags only for exact
+   *   string equality.
+   * - `tag` never extends `ttlMs`.
+   * - For paginated list results, servers MUST return the same `tag` on every
+   *   page of a consistent traversal.
+   * - `ReadResourceResult` (`resources/read`) MUST NOT include `tag` (it
+   *   extends {@link CacheableResult} rather than this interface).
+   *
+   * @minLength 1
+   */
+  tag?: string;
+}
```

Update the five collection/discovery result interfaces (leaving `ReadResourceResult extends CacheableResult` at line 1230 unchanged):

```diff
-export interface DiscoverResult extends CacheableResult {
+export interface DiscoverResult extends TaggedCacheableResult {
```

```diff
-export interface ListResourcesResult extends PaginatedResult, CacheableResult {
+export interface ListResourcesResult
+  extends PaginatedResult, TaggedCacheableResult {
```

```diff
 export interface ListResourceTemplatesResult
-  extends PaginatedResult, CacheableResult {
+  extends PaginatedResult, TaggedCacheableResult {
```

```diff
-export interface ListPromptsResult extends PaginatedResult, CacheableResult {
+export interface ListPromptsResult
+  extends PaginatedResult, TaggedCacheableResult {
```

```diff
-export interface ListToolsResult extends PaginatedResult, CacheableResult {
+export interface ListToolsResult
+  extends PaginatedResult, TaggedCacheableResult {
```

*(Add `schema/draft/examples/DefinitionTagMismatchError/definition-tag-mismatch.json` and run `npm run prep` in `modelcontextprotocol/modelcontextprotocol` to regenerate `schema/draft/schema.json` and `docs/specification/draft/schema.mdx`.)*

---

## 2. `docs/specification/draft/server/utilities/caching.mdx`

*(Stacked on PR #77: context lines in §3.2, §4, and §5 below reflect PR #77's post-merge text.)*

### §3 `## Cacheable Model` (lines 39–45)

Add `tag` as the optional third field on collection/discovery results:

```diff
 ## Cacheable Model

-Cacheable Results in MCP use two fields to provide caching hints to clients:
+Cacheable Results in MCP use two required fields to provide caching hints to clients,
+and MAY include an optional definition tag on discovery and list results:

 - The <b>Time-to-live (TTL) Field</b>, `ttlMs`, is an integer value in milliseconds specifying how long the client MAY consider the result fresh.
 - The <b>Cache Scope Field</b>, `cacheScope`, indicates the intended scope of the cached response, either `"public"` or `"private"`.
+- The <b>Definition Tag Field</b>, `tag`, is an optional non-empty opaque string on discovery and list results identifying the advertised definition state of the collection.
```

### §3.2.1 `#### Choosing a Cache Scope` & new §3.3 `### Definition Tag Field` (lines 103–110)

```diff
 #### Choosing a Cache Scope

 - **`"public"`** is appropriate for lists of tools, prompts, and resource templates when
   they are identical for all users.
 - **`"private"`** is appropriate for `resources/read` results that depend on the
-  authenticated user, or for filtered list results that vary per user.
+  authenticated user, or for filtered list results that vary per user. Whenever caller
+  identity, authorization, or permissions change which definitions are visible, servers
+  **MUST** set `cacheScope: "private"` even if individual definitions contain no
+  personally identifiable information (PII).
+
+### Definition Tag Field
+
+Servers **MAY** include an optional `tag` field on `resultType: "complete"` responses
+for discovery and list operations (`server/discover`, `tools/list`, `prompts/list`,
+`resources/list`, `resources/templates/list`, and extension list methods that adopt
+`TaggedCacheableResult`). Servers **MUST NOT** include `tag` on `resources/read`
+(`ReadResourceResult`), which returns resource content rather than a definition
+collection.
+
+#### Tag Semantics and Coverage
+
+- **Opaque equality only:** Clients **MUST** treat `tag` as an opaque string and compare
+  tags only for exact string equality. Clients **MUST NOT** parse, order, or infer
+  version chronology from tag values.
+- **Deterministic across replicas and encodings:** For a given service, method, and
+  effective request context (including authorization, negotiated capabilities, and
+  request-context modifiers), servers **SHOULD** compute `tag` deterministically (for
+  example, a content digest or shared revision identifier) so that replicas serving
+  identical definitions emit identical tags regardless of transport framing or
+  compression.
+- **Covered fields:** For list results (`tools/list`, `prompts/list`, `resources/list`,
+  `resources/templates/list`), `tag` covers all advertised definition fields of every
+  entry in the collection&mdash;including names, descriptions, schemas, annotations, and
+  item-level `_meta` (such as `_meta.ui`)&mdash;and excludes response envelope fields
+  (`resultType`, `ttlMs`, `cacheScope`, `tag`, `nextCursor`, and result-level `_meta`).
+  For `server/discover`, `tag` covers `supportedVersions`, `capabilities`, and
+  `instructions`, excluding envelope fields.
+- **Independent of TTL:** A definition `tag` **MUST NOT** extend `ttlMs`. Observing a
+  matching or unchanged `tag` does not reset `t_received` unless the client completes a
+  fresh fetch of the collection.
+
+#### Tag Acquisition and Concurrent Requests
+
+Clients **MUST** obtain definition tags only from discovery or list responses
+(`server/discover`, `tools/list`, `prompts/list`, `resources/list`,
+`resources/templates/list`, or extension list methods). When a server signals staleness
+in `result._meta["io.modelcontextprotocol/staleTags"]` or rejects a request with
+[`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+(`-32030`), `staleTags` **MUST NOT** contain the server's current tag&mdash;each entry
+**MUST** contain only the outdated tag supplied by the client for that method, or `null`
+when the client omitted a tag for that method.
+
+When multiple requests are in flight concurrently, clients **SHOULD** avoid redundant
+refreshes as follows:
+
+- If `staleTags` maps a method to a non-`null` tag value, the client **SHOULD**
+  invalidate and re-fetch that method only if its cached collection still holds that same
+  `tag` value. If an earlier refresh has already updated the cached `tag`, the client
+  ignores the superseded hint.
+- If `staleTags` maps a method to `null`, the client **SHOULD** re-fetch that method only
+  if no refresh of that method has completed since the originating request was prepared.
+
+#### Concurrent Refreshes
+
+Because opaque tags do not establish ordering&mdash;and request completion order alone
+cannot establish which replica serves a newer catalog during a rolling
+deployment&mdash;clients **SHOULD** serialize or single-flight refreshes per cache key
+so that a delayed earlier refresh response cannot overwrite a completed later refresh.
```

### §4 `## Interaction with Notifications` (lines 110–125, post-PR #77 context)

Add immediate cache invalidation on `staleTags` and `-32030`:

```diff
 ## Interaction with Notifications

-TTL and server-push notifications are complementary:
+TTL, definition tags, and server-push notifications are complementary; neither
+notifications nor definition tags extend `ttlMs`:

 - A server **MAY** provide `ttlMs` without advertising `listChanged: true` in its
   capabilities. In this case, the client relies entirely on TTL-based freshness.
 - A server **MAY** advertise `listChanged: true` **and** provide `ttlMs`. In this case,
   the client can use the TTL to avoid unnecessary refetches between notifications, and
   the notification acts as an immediate invalidation signal.

 When a relevant notification is received while a cached response is still fresh, the
 notification **invalidates** the cached response and it should be considered immediately stale.
 If a relevant `list_changed` notification is received while a paginated list fetch is in
 progress, the client **MUST NOT** store the in-progress assembly as a fresh cache entry.
 `notifications/resources/list_changed` invalidates both `resources/list` and
 `resources/templates/list`.
+Receiving `result._meta["io.modelcontextprotocol/staleTags"]` or a
+[`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+(`-32030`) likewise **invalidates** the cached collection for each named method and it
+should be considered immediately stale (subject to the
+[concurrent-request deduplication rules](#tag-acquisition-and-concurrent-requests)).
 For a cached `resources/read` result, the relevant notification is
 [`notifications/resources/updated`](/specification/draft/server/resources#subscriptions) for that
 resource or a sub-resource of it.
```

### §5 `## Interaction with Pagination` (lines 150–173, post-PR #77 context)

Add cross-page `tag` equality and bounded restart rules on top of PR #77's collection-level assembly:

```diff
 - The collection's `cacheScope` is `"public"` only if **every** page specifies
   `"public"`; otherwise the client **MUST** treat the collection as `"private"`.
+- If the server includes `tag` on a paginated list response, every page of a consistent
+  traversal **MUST** carry the same `tag` value, and the server **MUST** maintain a
+  consistent item traversal order for a given `tag` so equal tags across pages cannot
+  hide skipped or duplicated entries. If any continuation page returns a `tag` that
+  differs from page 1's `tag`&mdash;or omits `tag` when page 1 included one, or includes
+  `tag` when page 1 omitted it&mdash;the client **MUST** discard the partial assembly
+  and restart the traversal from the beginning (without `cursor`), applying a bounded
+  retry limit (for example, at most two restarts) to avoid unbounded retries during a
+  rolling deployment.
 - When a cached collection becomes stale, the client **SHOULD** re-fetch from the
   beginning (without a `cursor`). Clients **MUST NOT** re-issue a `cursor` from a cached
   or stale collection to refresh part of it.
```

```diff
-Servers continue to return `ttlMs` and `cacheScope` on every page. Servers **SHOULD**
-return the same `ttlMs` across all pages of a collection.
+Servers continue to return `ttlMs` and `cacheScope` (and `tag`, when used) on every
+page. Servers **SHOULD** return the same `ttlMs` across all pages of a collection.
```

---

## 3. `docs/specification/draft/server/utilities/pagination.mdx`

### §6 `## Implementation Guidelines` (lines 92–97)

```diff
 ## Implementation Guidelines

 1. Servers **SHOULD**:
    - Provide stable cursors
    - Handle invalid cursors gracefully
+   - Maintain a consistent traversal order for a given definition `tag` when returning
+     tags on paginated list results (see
+     [Caching: Interaction with Pagination](/specification/draft/server/utilities/caching#interaction-with-pagination))
```

---

## 4. `docs/specification/draft/basic/index.mdx`

### §1.2.3 `#### Error Codes` (lines 129–136)

```diff
 MCP defines the following error codes:

 | Code     | Name                                                                                                  |
 | -------- | ----------------------------------------------------------------------------------------------------- |
 | `-32020` | [`HeaderMismatch`](/specification/draft/schema#headermismatcherror)                                   |
 | `-32021` | [`MissingRequiredClientCapability`](/specification/draft/schema#missingrequiredclientcapabilityerror) |
 | `-32022` | [`UnsupportedProtocolVersion`](/specification/draft/schema#unsupportedprotocolversionerror)           |
+| `-32030` | [`DefinitionTagMismatch`](/specification/draft/schema#definitiontagmismatcherror)                     |
```

*(Code `-32030` is subject to final registry allocation alongside concurrent SEPs.)*

### §5.1 `### _meta` (lines 348–416)

Update the **Reserved keys** and **Per-request protocol fields** tables, add the ignore-unknown/malformed and protocol-version backward-compatibility rules, and document conditional `io.modelcontextprotocol/staleTags` under **Per-response protocol fields** alongside `io.modelcontextprotocol/subscriptionId` (leaving the `serverInfo` "every result" table unchanged):

```diff
 | Key                                          | Description                                                 | Defined in                                                         |
 | -------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------ |
 | `progressToken`                              | Opts the request into progress notifications                | [Progress](/specification/draft/basic/patterns/progress)           |
 | `io.modelcontextprotocol/protocolVersion`    | Protocol version for a request                              | Per-request protocol fields (below)                                |
 | `io.modelcontextprotocol/clientInfo`         | Client name and version                                     | Per-request protocol fields (below)                                |
 | `io.modelcontextprotocol/clientCapabilities` | Client capabilities relevant to a request                   | Per-request protocol fields (below)                                |
 | `io.modelcontextprotocol/logLevel`           | Minimum log level the server should emit for a request      | [Logging](/specification/draft/server/utilities/logging)           |
+| `io.modelcontextprotocol/knownTags`          | Definition tags used to prepare a request                   | [Caching](/specification/draft/server/utilities/caching)           |
 | `io.modelcontextprotocol/serverInfo`         | Server name and version                                     | Per-response protocol fields (below)                               |
+| `io.modelcontextprotocol/staleTags`          | Client-supplied definition tags that are out of date        | [Caching](/specification/draft/server/utilities/caching)           |
 | `io.modelcontextprotocol/subscriptionId`     | Correlates a notification with its originating subscription | [Subscriptions](/specification/draft/basic/patterns/subscriptions) |
 | `traceparent`, `tracestate`, `baggage`       | OpenTelemetry trace context propagation                     | OpenTelemetry trace context (below)                                |
```

```diff
 | Key                                          | Type                 | Required | Description                                               |
 | -------------------------------------------- | -------------------- | -------- | --------------------------------------------------------- |
 | `io.modelcontextprotocol/protocolVersion`    | `string`             | Yes      | Protocol version for this request (e.g., `"2026-07-28"`)  |
 | `io.modelcontextprotocol/clientInfo`         | `Implementation`     | No       | Client name and version                                   |
 | `io.modelcontextprotocol/clientCapabilities` | `ClientCapabilities` | Yes      | Client capabilities relevant to this request              |
 | `io.modelcontextprotocol/logLevel`           | `LoggingLevel`       | No       | Minimum log level the server should emit for this request |
+| `io.modelcontextprotocol/knownTags`          | `KnownTags`          | No       | Opaque definition tags used to prepare this request       |
```

```diff
 A server **MUST NOT** rely on capabilities the client has not declared. If
 processing a request requires a capability the client did not include in
 `io.modelcontextprotocol/clientCapabilities`, the server **MUST** return a
 [`MissingRequiredClientCapabilityError`](/specification/draft/schema#missingrequiredclientcapabilityerror)
 (`-32021`) whose `data.requiredCapabilities` lists the missing capabilities. On
 HTTP, the response status **MUST** be `400 Bad Request`.

+Servers that do not enforce definition tags **MUST** ignore unknown or malformed
+entries in `io.modelcontextprotocol/knownTags` rather than rejecting the request with
+`-32602` (Invalid params). A server **MUST NOT** return
+[`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+(`-32030`) in response to a request whose `io.modelcontextprotocol/protocolVersion`
+predates the protocol revision that defines `-32030`.
```

```diff
 On notifications delivered via a [`subscriptions/listen`][subscriptions-listen] stream,
 the server **MUST** include `io.modelcontextprotocol/subscriptionId` in `_meta` so the
 client can correlate the notification with the originating subscription request.
+
+When a server accepts a request whose `io.modelcontextprotocol/knownTags` contained
+outdated or missing tags, it **SHOULD** include `io.modelcontextprotocol/staleTags` in
+the result's `_meta` so the client can refresh affected collections without replaying
+the completed operation; see
+[Caching](/specification/draft/server/utilities/caching#definition-tag-field).
```

---

## 5. `docs/specification/draft/server/tools.mdx`

### §3.1 `### Listing Tools` (lines 78–83)

```diff
 ### Listing Tools

 To discover available tools, clients send a `tools/list` request. This operation supports
 [pagination](/specification/draft/server/utilities/pagination) and [caching](/specification/draft/server/utilities/caching).
+Servers **MAY** include a collection definition `tag` covering all advertised `Tool`
+fields — including `name`, `description`, `inputSchema`, `outputSchema`, `annotations`,
+and item-level `_meta` (such as `_meta.ui`) — while excluding
+envelope fields (`resultType`, `ttlMs`, `cacheScope`, `tag`, `nextCursor`, and
+result-level `_meta`).
```

### §3.2 `### Calling Tools` (lines 169–175)

````diff
     "isError": false
   }
 }
 ```

+When a client discovered tools from a tagged `tools/list` (or `server/discover`)
+response, it **MUST** include `io.modelcontextprotocol/knownTags` in `params._meta`
+(for example, `{ "tools/list": "<tag>", "server/discover": "<tag>" }`). Clients **MUST**
+capture and pin `knownTags` when the call is prepared — including across user-approval
+or confirmation prompts — and **MUST NOT** overwrite a prepared request's pinned tags if
+a background cache refresh updates the cached catalog before transmission.
+
+Servers enforcing definition tags **MUST** evaluate `knownTags` before tool lookup, input
+schema validation, and any side effects. If the server cannot honor the referenced
+definitions, it **MUST** reject the request with a
+[`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+(`-32030`) reporting only the client's outdated tags (or `null` when omitted) in
+`error.data.staleTags`. If the server accepts and executes the call despite a stale tag,
+it **SHOULD** include `io.modelcontextprotocol/staleTags` in `result._meta`; clients
+**MUST NOT** replay an already-executed tool call upon receiving `staleTags`.
+
 ### Input Required Tool Results
````

### §7 `## Error Handling` (lines 743–791)

```diff
 1. **Protocol Errors** indicate issues with the request structure itself that models are less likely to be able to fix:
    - Unknown tool
    - Malformed requests (requests that fail to satisfy [CallToolRequest schema](/specification/draft/schema#calltoolrequest))
+   - Definition tag mismatch ([`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror), `-32030`) when the server rejects a call before execution because `io.modelcontextprotocol/knownTags` is stale or missing. Servers **MUST NOT** report definition tag mismatches as tool execution errors (`CallToolResult` with `isError: true`).
    - Server errors
```

---

## 6. `docs/specification/draft/server/prompts.mdx`

### §3.1 `### Listing Prompts` (lines 68–72)

```diff
 ### Listing Prompts

 To retrieve available prompts, clients send a `prompts/list` request. This operation
 supports [pagination](/specification/draft/server/utilities/pagination) and [caching](/specification/draft/server/utilities/caching).
+Servers **MAY** include a collection definition `tag` covering all advertised `Prompt`
+fields (including item-level `_meta`) while excluding envelope fields (`resultType`,
+`ttlMs`, `cacheScope`, `tag`, `nextCursor`, and result-level `_meta`).
```

### §3.2 `### Getting a Prompt` (lines 160–167)

````diff
   }
 }
 ```

 Servers **MAY** also respond to `prompts/get` with an [`InputRequiredResult`](/specification/draft/basic/patterns/mrtr#inputrequiredresult) to indicate that additional input is needed before the prompt can be resolved. This follows the [multi round-trip requests](/specification/draft/basic/patterns/mrtr#multi-round-trip-requests) mechanism. When retrying the request, clients include `inputResponses` and, if provided by the server, `requestState` in the request parameters.

+When a request is prepared from a tagged `prompts/list` (or `server/discover`) response,
+clients **MUST** include pinned `io.modelcontextprotocol/knownTags` in `params._meta`
+and **MUST NOT** overwrite pinned tags on a prepared request if a background cache
+refresh completes before transmission. Servers enforcing definition tags **MUST** check
+`knownTags` before prompt lookup, argument validation, and any side effects, returning
+[`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+(`-32030`) when the referenced definitions cannot be honored. If the server accepts the
+request despite a stale tag, it **SHOULD** include `io.modelcontextprotocol/staleTags`
+in `result._meta`, and clients **MUST NOT** replay the completed request.
+
 ### List Changed Notification
````

### §6 `## Error Handling` (lines 324–331)

```diff
 ## Error Handling

 Servers **SHOULD** return standard JSON-RPC errors for common failure cases:

 - Invalid prompt name: `-32602` (Invalid params)
 - Missing required arguments: `-32602` (Invalid params)
+- Definition tag mismatch: `-32030` ([`DefinitionTagMismatch`](/specification/draft/schema#definitiontagmismatcherror))
 - Internal errors: `-32603` (Internal error)
```

---

## 7. `docs/specification/draft/server/resources.mdx`

### §3.1 `### Listing Resources` (lines 85–89)

```diff
 ### Listing Resources

 To discover available resources, clients send a `resources/list` request. This operation
 supports [pagination](/specification/draft/server/utilities/pagination) and [caching](/specification/draft/server/utilities/caching).
+Servers **MAY** include a collection definition `tag` covering all advertised `Resource`
+fields (including item-level `_meta`) while excluding envelope fields (`resultType`,
+`ttlMs`, `cacheScope`, `tag`, `nextCursor`, and result-level `_meta`).
```

### §3.2 `### Reading Resources` (lines 176–181)

```diff
 Servers **MAY** also respond to `resources/read` with an [`InputRequiredResult`](/specification/draft/basic/patterns/mrtr#inputrequiredresult) to indicate that additional input is needed before the resource can be read. This follows the [multi round-trip requests](/specification/draft/basic/patterns/mrtr#multi-round-trip-requests) mechanism. When retrying the request, clients include `inputResponses` and, if provided by the server, `requestState` in the request parameters.

+When a read request is prepared from tagged `resources/list`,
+`resources/templates/list`, or `server/discover` responses, clients **MUST** include
+pinned `io.modelcontextprotocol/knownTags` in `params._meta` and **MUST NOT**
+overwrite pinned tags on a prepared request after a background refresh. When a client
+reads a resource URI directly without having discovered it from a tagged list response,
+it has no known collection tag to send for that list. Servers
+enforcing definition tags **MUST** check `knownTags` before resource lookup and any side
+effects, returning
+[`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+(`-32030`) when the referenced definitions cannot be honored, or including
+`io.modelcontextprotocol/staleTags` in `result._meta` when accepting a compatible read.
+Servers **MUST NOT** include `tag` on `ReadResourceResult`, which returns resource
+contents rather than a definition collection.
+
 Alternatively, if the scheme of `uri` is `https://`, clients may fetch the resource directly from the web. See the [Common URI Schemes section](#https//) for more information.
```

### §3.3 `### Resource Templates` (lines 181–187)

```diff
 ### Resource Templates

 Resource templates allow servers to expose parameterized resources using
 [URI templates](https://datatracker.ietf.org/doc/html/rfc6570). Arguments may be
 auto-completed through [the completion API](/specification/draft/server/utilities/completion).
 This operation supports [pagination](/specification/draft/server/utilities/pagination) and [caching](/specification/draft/server/utilities/caching).
+Servers **MAY** include a collection definition `tag` covering all advertised
+`ResourceTemplate` fields (including item-level `_meta`) while excluding envelope fields
+(`resultType`, `ttlMs`, `cacheScope`, `tag`, `nextCursor`, and result-level `_meta`).
```

### §7 `## Error Handling` (lines 421–426)

```diff
 ## Error Handling

 If the requested resource does not exist, servers **MUST** return a JSON-RPC error with
 code `-32602` (Invalid Params). Servers **SHOULD** return `-32603` for internal errors.
+If a server rejects `resources/read` before execution due to stale or missing
+`io.modelcontextprotocol/knownTags`, it **MUST** return `-32030`
+([`DefinitionTagMismatch`](/specification/draft/schema#definitiontagmismatcherror)).
```

---

## 8. `docs/specification/draft/server/discover.mdx`

### §1 `## Request` & §2 `## Response` (lines 11–61)

```diff
 ## Request

-The request carries no body parameters beyond the standard `_meta`:
+The request carries no body parameters beyond the standard `_meta`. At startup or
+reconnect, clients with persisted cached collections **MAY** include
+`io.modelcontextprotocol/knownTags` in `params._meta` (covering `server/discover` and/or
+list methods such as `tools/list`, `prompts/list`, `resources/list`, and
+`resources/templates/list`) so the server can report which cached collections are stale
+in a single round trip:
```

```diff
 ## Response

 The server replies with its supported protocol versions, capabilities, and
 identity. This operation supports [caching](/specification/draft/server/utilities/caching).
+When the request includes `io.modelcontextprotocol/knownTags`, servers **MAY** include
+`io.modelcontextprotocol/staleTags` in `result._meta` for any collection whose
+client-supplied tag differs from the server's current tag (reporting only the client's
+outdated tag or `null`, never the server's current tag). Servers **MUST NOT** reject
+`server/discover` itself with
+[`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+(`-32030`), ensuring that clients can always discover current server metadata.
```

```diff
 - **stdio backward-compatibility probe.** On stdio, there is no per-request
   HTTP status code to drive fallback. A client that supports both modern
   (per-request `_meta`) and legacy (`initialize` handshake) servers **SHOULD**
   send `server/discover` first; see
   [stdio: Backward Compatibility](/specification/draft/basic/transports/stdio#backward-compatibility)
   for the fallback rules.
+- **Validating cached definitions.** Clients holding persisted collections from an
+  earlier session can include `io.modelcontextprotocol/knownTags` on `server/discover`
+  to learn which cached collections are stale in a single round trip; see
+  [Caching](/specification/draft/server/utilities/caching#definition-tag-field).
```

### §4.1 `### DiscoverResult` (lines 90–102)

```diff
 - `instructions`: Optional natural-language guidance for LLMs on how to use
   this server effectively
+- `tag`: Optional opaque definition tag covering `supportedVersions`, `capabilities`,
+  and `instructions` (excluding envelope fields `resultType`, `ttlMs`, `cacheScope`,
+  `tag`, and result-level `_meta`).
```

---

## 9. `docs/specification/draft/basic/patterns/mrtr.mdx`

### §1.4.1 `#### Server Requirements (Basic Workflow)` (lines 234–248)

```diff
 1. To prevent replay, servers **SHOULD** include the following inside the integrity-protected `requestState` payload and verify each on receipt:
    - the authenticated principal, rejecting state presented by a different principal.
    - a short expiry (TTL), rejecting state presented after it lapses;
    - an identifier for the originating request, e.g. the method name and a digest of its salient parameters, rejecting state presented on a request that does not match.
+   - when enforcing definition tags, the definition state (or honored `knownTags`) under which the initial request was accepted, rejecting the retry with [`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror) (`-32030`) before side effects if definitions changed incompatibly between round trips.
```

### §1.4.2 `#### Client Requirements (Basic Workflow)` (lines 254–258)

```diff
 1. If an `InputRequiredResult` contains the `requestState` field, the client **MUST** echo back the exact value of that field when retrying the original request.
    Clients **MUST NOT** inspect, parse, modify, or make any assumptions about the `requestState` contents. If the `InputRequiredResult` does not contain a `requestState` field, the client **MUST NOT** include one in the retry.
+1. When retrying a request with `inputResponses` and/or `requestState`, the client **MUST** echo the same pinned `io.modelcontextprotocol/knownTags` sent on the initial request, even if a background cache refresh updated the client's cache in the meantime. If an `InputRequiredResult` carries `io.modelcontextprotocol/staleTags` in `result._meta`, the client **MUST NOT** abort the in-progress multi round-trip exchange; it refreshes its cache separately (subject to the [concurrent-request deduplication rules](/specification/draft/server/utilities/caching#tag-acquisition-and-concurrent-requests)). If a retry is rejected with `-32030` (`DefinitionTagMismatch`), the client **MUST** discard the stale `requestState` and refresh before re-preparing the operation.
 1. The JSON-RPC `id` **MUST** be different between the initial request and the retry, as they are independent requests.
```

---

## 10. `docs/specification/draft/basic/patterns/subscriptions.mdx`

### §1 `## Opening a Stream` (lines 12–17)

```diff
 ## Opening a Stream

 The client sends a `subscriptions/listen` request with a `notifications` filter
 specifying which event types it wants to receive. The server **MUST NOT** send
 notification types the client has not explicitly requested.
+
+When opening or reconnecting a stream, clients **MAY** include
+`io.modelcontextprotocol/knownTags` in `params._meta`. A server (including a stateless
+replica after a rolling-deployment drain) that detects a mismatch between a supplied
+tag and its current collection tag for a subscribed notification type **SHOULD**
+immediately emit the corresponding `notifications/*/list_changed` notification after
+`notifications/subscriptions/acknowledged`.
```

---

## 11. `docs/specification/draft/basic/transports/streamable-http.mdx`

### §6.5 `### Server Validation` (lines 647–658)

Keep `-32020` (`HeaderMismatch`) alone in the `400 Bad Request` header-validation table, and specify definition-tag validation ordering and HTTP status codes (`200 OK` or `409 Conflict`, never `400 Bad Request`) immediately after the `Server Validation` notes:

```diff
 <Note>

 Intermediaries that enforce policy based on mirrored headers (e.g., routing
 or rate-limiting by tenant) **SHOULD** verify that the `MCP-Protocol-Version`
 header indicates a version that requires header–body validation. If the
 version is older or the header is absent, the intermediary **SHOULD** reject
 the request rather than trusting unvalidated header values.

 </Note>

+#### `Mcp-Known-Tags` Request Header
+
+When a Streamable HTTP request includes `params._meta["io.modelcontextprotocol/knownTags"]`
+with one or more entries, the client **MUST** mirror that map in the `Mcp-Known-Tags`
+HTTP request header so L7 load balancers and gateways can route requests to a matching
+replica without parsing the JSON-RPC body. When `knownTags` is absent or empty, the
+client **MUST NOT** send `Mcp-Known-Tags`.
+
+The header value is a comma-separated list of `<method>=<encoded-tag>` pairs (for
+example, `Mcp-Known-Tags: tools/list=L1, server/discover=D1`). Each `<encoded-tag>` uses
+plain ASCII when it consists solely of visible ASCII characters (`0x21`–`0x7E`) excluding
+`"`, `,`, `=`, and `\` and does not start with `=?base64?` and end with `?=`; otherwise
+it **MUST** be encoded using the [Value Encoding](#value-encoding) Base64 sentinel format
+(`=?base64?{Base64EncodedValue}?=`). Parsers split each comma-delimited member on its
+first `=` (`0x3D`) so `=` characters inside `=?base64?...?=` sentinels and Base64
+padding remain part of `<encoded-tag>`. Extension method keys participating in
+`Mcp-Known-Tags` **MUST** use visible ASCII excluding `"`, `,`, `=`, and `\`. Duplicate method
+keys, empty keys, or empty tag values in `Mcp-Known-Tags` are invalid. Servers **MUST** validate that the decoded `Mcp-Known-Tags` header matches
+`params._meta["io.modelcontextprotocol/knownTags"]` (including rejecting requests where
+only one of the header or body field is present) and return HTTP `400 Bad Request` with
+`-32020` (`HeaderMismatch`) on mismatch.
+
+#### Interaction with Definition Tags
+
+When a server enforces both HTTP header validation and
+[definition tags](/specification/draft/server/utilities/caching#definition-tag-field),
+it **MUST** evaluate requests in the following order so that a tool adding or renaming an
+`x-mcp-header` annotation surfaces as a definition mismatch rather than a header
+mismatch:
+
+1. **Standard transport headers** (`MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, and
+   `Mcp-Known-Tags` when present), returning HTTP `400 Bad Request` with `-32020`
+   (`HeaderMismatch`) or `-32022` (`UnsupportedProtocolVersion`) on failure.
+1. **Definition tags** (`params._meta["io.modelcontextprotocol/knownTags"]`), returning
+   HTTP `200 OK` or `409 Conflict` with a JSON-RPC
+   [`DefinitionTagMismatchError`](/specification/draft/schema#definitiontagmismatcherror)
+   (`-32030`) body on failure. Servers **MUST NOT** return `400 Bad Request` for
+   `-32030`, avoiding ambiguity with header-validation failures and
+   [backward-compatibility probing](#backward-compatibility).
+1. **Tool-derived `x-mcp-header` (`Mcp-Param-{Name}`) headers and parameter validation**,
+   returning HTTP `400 Bad Request` with `-32020` (`HeaderMismatch`) on header mismatch.
+
 ## Backward Compatibility
```

---

## 12. `docs/specification/draft/changelog.mdx`

```diff
 1. Update the referenced version of [OAuth Client ID Metadata Document](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document-03) from `draft-ietf-oauth-client-id-metadata-document-00` to `draft-ietf-oauth-client-id-metadata-document-03`. MCP implementations that support Client ID Metadata Documents **MUST** follow this version.
+1. Add optional collection definition `tag` on discovery and list results (`TaggedCacheableResult`), request/result `_meta` keys (`io.modelcontextprotocol/knownTags`, `io.modelcontextprotocol/staleTags`), and standard error code `-32030` (`DefinitionTagMismatch`) to detect and handle definition drift (SEP-XXXX).
```

---

## 13. Extension Intersections (Informative / Follow-Up Coordination)

The following official and experimental extensions intersect with base collection definition tags and should be updated in their respective repositories:

| Extension | Intersection & Required Follow-Up |
| --- | --- |
| **`ext-skills`** | `ListSkillsResult` should opt into `TaggedCacheableResult` (or declare `tag?: string`) so `skills/list` participates in `knownTags`/`staleTags` via `TaggedMethod`'s `string & {}` openness. `GetSkillResult` (`skills/get(uri)`) and `ReadResourceDirectoryResult` (`resources/directory/read(uri)`) remain on `CacheableResult` and omit `tag` because method-only `KnownTags` cannot key parameterized requests. Clarify in `skills.mdx` that `ListSkillsResult.tag` covers enumerated `Skill` metadata and manifests, while per-file `SkillResource.digest` remains the content-integrity check on `resources/read`. |
| **`ext-apps`** | Because `Tool._meta.ui` and `Resource._meta.ui` carry security- and UX-critical metadata (confirmation dialogs, `visibility`, CSP), item-level `_meta` is normatively covered by base collection `tag`s (see §2 and §5 above). When an App view invokes a server tool through the Host (`tools/call`), the Host **SHOULD** attach the pinned `knownTags` under which the tool was discovered and handle `staleTags` / `-32030` refreshes. |
| **`ext-tasks`** | On task-creating `tools/call` (`CreateTaskResult`), the server **MUST** evaluate `knownTags` synchronously before spawning the task (returning `-32030` without creating a task on rejection, or attaching `staleTags` to `CreateTaskResult._meta` when honoring a compatible call). Follow-up task lifecycle methods (`tasks/get`, `tasks/update`, `tasks/cancel`) operate on an already-accepted `taskId` and **MUST NOT** be rejected due to subsequent `tools/list` tag drift, enabling graceful draining; if a server cannot finish draining, it transitions the task to `status: "failed"` with `-32030` in `FailedTask.error`. (Note: `Task.ttlMs` is task retention lifetime, distinct from `CacheableResult.ttlMs`.) |
| **`experimental-ext-variants`** | Per-request `_meta["io.modelcontextprotocol/server-variant"]` changes the effective primitive catalog per request. Both cache keys (`caching.mdx`) and definition `tag` computation/evaluation **MUST** be partitioned by the effective variant selected on that request. |
