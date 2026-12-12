# Addendum: Proposed Specification & Schema Changes

Exact edits to `modelcontextprotocol/modelcontextprotocol` (`draft`) for [SEP-XXXX](XXXX-list-cache-unit.md).

## Summary of Affected Files

| File | Change |
| --- | --- |
| `docs/specification/draft/server/utilities/caching.mdx` | Update **§2 Cache Key**, **§3.1.1 Freshness Calculation**, **§4 Interaction with Notifications**, and **§5 Interaction with Pagination**. |
| `schema/draft/schema.ts` | **No wire/type changes.** Update JSDoc on `CacheableResult` (`ttlMs`, `cacheScope`) so generated `schema.mdx` and `schema.json` do not imply per-page caching on `List*Result` types. |
| `docs/specification/draft/changelog.mdx` | Add one bullet under `## Minor changes` upon acceptance. |
| `docs/specification/draft/server/utilities/pagination.mdx` | **No changes required** (wire examples showing `ttlMs`/`cacheScope` alongside `nextCursor` remain valid). |
| `schema/draft/examples/*-with-cursor-and-ttl.json` | **No changes required** (every page still carries `ttlMs` and `cacheScope` on the wire). |

---

## 1. `docs/specification/draft/server/utilities/caching.mdx`

### §2 `## Cache Key` (lines 27–38)

Remove `or the cursor for paginated list requests` from the cache key definition and exclude `cursor` for paginated list operations:

```diff
 ## Cache Key

-A cached response is identified by the request method together with the request
-parameters that affect the result (for example, the `uri` for `resources/read`, or the
-`cursor` for paginated list requests). Clients **MUST NOT** serve a cached response for
-a request whose method or parameters differ from the request that produced it.
+A cached result is identified by the request method together with the request
+parameters that affect the result:
+
+- For single-response operations (`server/discover`, `resources/read`), the cache key is
+  the request method together with the request parameters that affect the result (for
+  example, `uri` for `resources/read`).
+- For [paginated](/specification/draft/server/utilities/pagination) list operations
+  (`tools/list`, `prompts/list`, `resources/list`, `resources/templates/list`, and any
+  paginated extension operation that adopts `CacheableResult`), the cache unit is the
+  **complete collection** assembled across all pages. The cache key is the request method
+  together with the request parameters that affect the result, **excluding `cursor`**.
+  Clients **MUST NOT** cache a request carrying `cursor` or a response carrying
+  `nextCursor` as a standalone cache entry.
+
+Clients **MUST NOT** serve a cached result for a request whose method or cache-key
+parameters differ from the request that produced it.

 Results produced by retrying a request through the
 [multi round-trip requests](/specification/draft/basic/patterns/mrtr) mechanism&mdash;that
 is, requests carrying `inputResponses` or `requestState`&mdash;**MUST NOT** be cached,
 as they depend on inputs that are not part of the cache key.
```

### §3.1.1 `#### Freshness Calculation` & §3.2 `### Cache Scope Field` (lines 69–102)

Anchor `t_received` for paginated collections, evict on `ttlMs == 0` refresh, qualify stale-on-error, and specify fail-closed `"private"` default when `cacheScope` is absent/malformed:

```diff
 #### Freshness Calculation

-A client records the local time at which the response was received (`t_received`). The
-response is considered **fresh** while:
+A client records the local time at which the response (or, for a paginated list, the
+**first** page of the collection) was received (`t_received`). The cached result is
+considered **fresh** while:

 ```
 now < t_received + ttlMs
 ```

-Once the TTL expires, the response is **stale** and the client **SHOULD** re-fetch on
-next access.
+Once the TTL expires, the cached result is **stale** and the client **SHOULD** re-fetch on
+next access. A refresh whose effective `ttlMs` is `0` **MUST** evict any previously cached
+entry for that cache key.
```

```diff
-Clients **MAY** serve stale responses if errors occur during re-fetching (e.g., network
-issues, server downtime).
+Clients **MAY** serve a previously cached result if transient errors occur during
+re-fetching (e.g., network issues, server downtime, or mid-pagination cursor
+invalidation), and **SHOULD NOT** serve stale results on authoritative JSON-RPC errors
+(such as method-not-found or authorization failures).
```

*(In §3.2 `### Cache Scope Field`, add one sentence below the table: `If cacheScope is absent or unrecognized, clients **MUST** treat it as "private".`)*

### §4 `## Interaction with Notifications` (lines 120–125)

Cover `list_changed` arriving mid-pagination and confirm `resources/templates/list` coverage:

```diff
 When a relevant notification is received while a cached response is still fresh, the
 notification **invalidates** the cached response and it should be considered immediately stale.
+If a relevant `list_changed` notification is received while a paginated list fetch is in
+progress, the client **MUST NOT** store the in-progress assembly as a fresh cache entry.
+`notifications/resources/list_changed` invalidates both `resources/list` and
+`resources/templates/list`.
 For a cached `resources/read` result, the relevant notification is
 [`notifications/resources/updated`](/specification/draft/server/resources#subscriptions) for that
 resource or a sub-resource of it.
```

### §5 `## Interaction with Pagination` (lines 150–173)

Replace per-page caching rules with collection-level assembly, preserving the server `MUST` on `cacheScope`:

```diff
 ## Interaction with Pagination

-When a list result is [paginated](/specification/draft/server/utilities/pagination), each
-page is an independently cacheable response&mdash;consistent with how HTTP
-`Cache-Control` treats paginated resources.
-
-- Each page response carries its own `ttlMs` value. The freshness clock for each page
-  starts at the time that page was received.
-- Servers **MAY** return different `ttlMs` values on different pages (e.g., a longer TTL
-  for early pages of a stable list, a shorter TTL for the final page).
-- When a cached page expires, the client **SHOULD** re-fetch that page using its cursor.
-- There is no cross-page consistency guarantee. If the underlying data changes between
-  page fetches, clients may observe duplicates or gaps.
-- Clients that require a consistent snapshot of the full list **SHOULD** re-fetch from
-  the beginning (without a cursor).
-- If a cursor becomes invalid (e.g., the server returns an error for a previously valid
-  cursor), the client **SHOULD** discard all cached pages and re-fetch from the
-  beginning.
+When a list result is [paginated](/specification/draft/server/utilities/pagination), the
+cache unit is the **complete collection** assembled across all pages rather than
+individual pages:
+
+- A client assembles a collection by issuing the list request without a `cursor` and
+  following `nextCursor` until `nextCursor` is absent.
+- The collection's effective `ttlMs` is the **minimum** effective `ttlMs` across all
+  received pages (treating absent or negative values as `0`), and its freshness clock
+  (`t_received`) **MUST** start when the **first** page is received.
+- The collection's `cacheScope` is `"public"` only if **every** page specifies
+  `"public"`; otherwise the client **MUST** treat the collection as `"private"`.
+- When a cached collection becomes stale, the client **SHOULD** re-fetch from the
+  beginning (without a `cursor`). Clients **MUST NOT** re-issue a `cursor` from a cached
+  or stale collection to refresh part of it.
+- If pagination stops before `nextCursor` is absent (for example, when a caller only
+  reads the first page, or when an invalid-cursor `-32602` or transport error occurs),
+  the client **MUST** discard the incomplete assembly for caching purposes and **MUST NOT**
+  store it as the complete collection.
+- Shared caches and gateways follow the same rule: an assembling MCP gateway **MAY**
+  cache a complete `"public"` collection, whereas a pass-through proxy that does not
+  assemble pages **MAY** cache a `"public"` list response only when both request `cursor`
+  and response `nextCursor` are absent.

+Servers continue to return `ttlMs` and `cacheScope` on every page. Servers **SHOULD**
+return the same `ttlMs` across all pages of a collection.
 Servers **MUST** apply the same `cacheScope` to all response pages for a given list
 request. For example, if the first page of a `tools/list` response has
 `cacheScope: "private"`, all subsequent pages for that request **MUST** also be
 `"private"`.
```

---

## 2. `schema/draft/schema.ts` (JSDoc Only — No Wire Changes)

`CacheableResult` is marked `@internal` (`schema/draft/schema.ts:1080`), so TypeDoc and JSON Schema generation copy its field descriptions onto `ListToolsResult`, `ListPromptsResult`, `ListResourcesResult`, and `ListResourceTemplatesResult` in `docs/specification/draft/schema.mdx` and `schema/draft/schema.json`. Updating the JSDoc avoids telling implementers to "cache this response" per page:

```diff
 export interface CacheableResult extends Result {
   /**
    * A hint from the server indicating how long (in milliseconds) the
-   * client MAY cache this response before re-fetching. Semantics are
-   * analogous to HTTP Cache-Control max-age.
+   * client MAY consider the cached result fresh before re-fetching.
+   * Semantics are analogous to HTTP `Cache-Control: max-age`.
    *
-   * - If 0, The response SHOULD be considered immediately stale,
-   *   The client MAY re-fetch every time the result is needed.
+   * - If 0, the result SHOULD be considered immediately stale;
+   *   the client MAY re-fetch every time the result is needed.
    * - If positive, the client SHOULD consider the result fresh for this many
-   *   milliseconds after receiving the response.
+   *   milliseconds after receipt (for paginated lists, from receipt of the
+   *   first page using the minimum `ttlMs` across all pages of the assembled
+   *   collection).
    *
    * @minimum 0
    */
   ttlMs: number;

   /**
-   * Indicates the intended scope of the cached response, analogous to HTTP
+   * Indicates the intended scope of the cached result, analogous to HTTP
    * `Cache-Control: public` vs `Cache-Control: private`.
    *
-   * - `"public"`: The response does not contain user-specific data. Any
+   * - `"public"`: The result does not contain user-specific data. Any
    *   client or intermediary (e.g., shared gateway, caching proxy) MAY cache
-   *   the response and serve it across authorization contexts.
-   * - `"private"`: The response MAY be cached and reused only within the
+   *   the result and serve it across authorization contexts.
+   * - `"private"`: The result MAY be cached and reused only within the
    *   same authorization context. Caches MUST NOT be shared across
    *   authorization contexts (e.g., a different access token requires a
    *   different cache).
-   *
    */
   cacheScope: "public" | "private";
 }
```

*(Run `npm run prep` in `modelcontextprotocol/modelcontextprotocol` to regenerate `schema/draft/schema.json` and `docs/specification/draft/schema.mdx`.)*

---

## 3. `docs/specification/draft/changelog.mdx`

```diff
 ## Minor changes
+
+- Change the cache unit for paginated list operations (`tools/list`, `prompts/list`,
+  `resources/list`, `resources/templates/list`) from individual pages to the complete
+  assembled collection, excluding `cursor` from the cache key (SEP-XXXX).
```
