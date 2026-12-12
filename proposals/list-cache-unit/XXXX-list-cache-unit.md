# SEP-XXXX: Collection-Level Caching for Paginated List Results

- **Type**: Standards Track
- **Created**: 2026-12-01
- **Author(s)**: Shaun Smith (@evalstate)
- **Sponsor**: None
- **PR**: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/XXXX

## Abstract

This SEP removes `cursor` from the protocol-level cache key for paginated list operations (`tools/list`, `prompts/list`, `resources/list`, `resources/templates/list`, and paginated extension list methods adopting `CacheableResult`). The cache unit is the complete collection assembled across all pages rather than individual pages. Wire schemas are unchanged: servers continue to return `ttlMs` and `cacheScope` on every page.

## Motivation

The [caching specification](https://modelcontextprotocol.io/specification/draft/server/utilities/caching) currently includes `cursor` in the cache key and treats each page as independently cacheable ([SEP-2549](https://modelcontextprotocol.io/seps/2549-TTL-for-list-results)), while simultaneously warning that pages have no cross-page consistency and advising clients needing a consistent list to re-fetch from the beginning.

Per-page caching fails in practice for three reasons:

1. **Pages are not independent resources.** A `cursor` is an opaque position token with no server-controlled page size and no identity across list mutations. Clients and models consume complete lists, not isolated pages.
2. **Mixed freshness tears collections.** Independent page clocks allow page 1 to remain fresh while page 2 expires; re-fetching page 2 via an old cursor against a modified list produces a hybrid collection that never existed on the server. Slow pagination also inflates effective TTL when clocks reset per page.
3. **Incompatible SDK workarounds.** Implementing `SEP-2549` across official SDKs produced divergent behaviors: the TypeScript SDK already aggregates all pages into a single cache entry (but uses page 1's `ttlMs`/`cacheScope` and starts the clock after the final page); the Python SDK caches page 1 even when `nextCursor` is present while bypassing the cache on continuation pages; the Java SDK refuses to cache any response with `nextCursor`; and the Go and Rust SDKs cache per-cursor pages (requiring synthetic remaining-TTL rewriting when merging lists).

`notifications/*/list_changed` already invalidates whole collections rather than pages. Aligning TTL caching to the same unit resolves these discrepancies without wire changes.

## Specification

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** in this document are to be interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14) ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)).

See [`spec-changes-addendum.md`](spec-changes-addendum.md) for the exact specification and `schema.ts` JSDoc diffs.

### Cache Key

- For single-response operations (`server/discover`, `resources/read`, and non-paginated extensions such as `skills/get`), the cache key remains the request method plus request parameters that affect the result (e.g., `uri`).
- For paginated list operations (`tools/list`, `prompts/list`, `resources/list`, `resources/templates/list`, and paginated extension operations adopting `CacheableResult` such as `skills/list` and `resources/directory/read`), the cache unit is the **complete collection** assembled across all pages. The cache key is the request method plus request parameters that affect the result (such as `uri` on `resources/directory/read` or result-affecting `_meta` selectors), **excluding `cursor`**.
- Clients **MUST NOT** cache a request carrying `cursor` or a response carrying `nextCursor` as a standalone cache entry.
- Multi round-trip retries carrying `inputResponses` or `requestState` remain uncacheable.

### Collection Assembly, Freshness, and Scope

A client assembles a collection by issuing the list request without `cursor` and following `nextCursor` until `nextCursor` is absent (noting per [Pagination](https://modelcontextprotocol.io/specification/draft/server/utilities/pagination) that `""` is a valid cursor, not end-of-results).

- **Freshness (`ttlMs`)**: Each page's effective `ttlMs` is `0` if absent or `<= 0`, and its integer value otherwise. The collection's `ttlMs` is the **minimum** effective `ttlMs` across all received pages. The freshness clock (`t_received`) **MUST** start when the **first** page is received. If effective `ttlMs` is `0` (or `now >= t_received + ttlMs` when pagination finishes), the collection is immediately stale; a refresh yielding `ttlMs == 0` **MUST** evict any previously cached entry for that key.
- **Scope (`cacheScope`)**: The collection's `cacheScope` is `"public"` only if **every** received page explicitly specifies `"public"`; otherwise (if any page is `"private"`, absent, or unrecognized) the client **MUST** treat the collection as `"private"`.

### Expiry, Invalidation, and Incomplete Walks

- **Expiry**: When a cached collection is stale, the client **SHOULD** re-fetch from the beginning (without `cursor`). Clients **MUST NOT** re-issue a `cursor` from a cached or stale collection to refresh part of it.
- **In-flight invalidation**: If a relevant `list_changed` notification arrives while pagination is in progress, the client **MUST NOT** store the resulting assembly as a fresh cache entry.
- **Errors and early stop**: If pagination stops before `nextCursor` is absent (e.g., a UI picker reading only page 1, a client page-count safety cap, a `-32602` invalid-cursor error, or a transport error), the client **MUST** discard the partial assembly for caching purposes and **MUST NOT** store it as the complete collection. On transient transport failures or mid-pagination `-32602` errors during a refresh, a client **MAY** continue serving a previously cached complete collection; clients **SHOULD NOT** serve stale collections on authoritative JSON-RPC errors (such as method-not-found or authorization errors).

### Servers and Intermediaries

- **Servers**: Servers continue to include `ttlMs` and `cacheScope` on every page. Servers **SHOULD** return the same `ttlMs` on every page of a collection, and **MUST** apply the same `cacheScope` to all pages of a list request.
- **Intermediaries**: Shared caches and gateways caching `"public"` results follow the same collection rule. An MCP gateway that assembles upstream pages **MAY** cache the complete `"public"` collection (serving it unpaginated or with gateway-managed cursors). A pass-through JSON-RPC proxy that does not assemble pages **MAY** cache a `"public"` list response only when both request `cursor` and response `nextCursor` are absent.

## Rationale

- **Why not retain per-page caching?** The current spec permits per-page caching and immediately warns that it causes duplicates or gaps unless clients re-fetch from the start. Making the collection the cache unit turns the safe path into the single normative model.
- **Why `min(ttlMs)` from page-1 receipt rather than page 1's metadata?** Anchoring `t_received` to page 1 prevents slow pagination from extending freshness. Taking `min(ttlMs)` and fail-closed `"private"` scope across all pages handles legacy servers that vary `ttlMs` by page and prevents privilege leakage if a non-conformant aggregator mixes `"public"` and `"private"` pages.
- **Why no carve-out for large `resources/list` catalogs?** Servers with very large resource sets are already guided to expose `resources/templates/list` plus `resources/read`. Single-page callers (such as UI pickers) remain free to stop after page 1 without caching it as the complete collection.
- **Orthogonality**: Transport-level HTTP validators (`ETag`, `Cache-Control` on HTTP representations) operate below protocol-level result caching and are unaffected. Scoping protocol caches to complete collections also aligns cleanly with collection-level version tags.

## Backward Compatibility

- **Wire and server compatibility**: No wire format or schema changes. Existing servers interoperate without modification; servers returning varying `ttlMs` across pages are handled safely via `min(ttlMs)`.
- **Normative client change**: Relative to `2026-07-28`, clients that previously cached individual pages by `cursor` must instead cache assembled collections (or, for single-page SDK methods that do not auto-paginate, skip caching whenever `cursor` or `nextCursor` is present).

## Security Implications

Preserving the server `MUST` for uniform `cacheScope` across pages alongside client fail-closed normalization (`"public"` only when every page is `"public"`) ensures user-specific pages are never shared across authorization contexts, even against non-conformant servers or across `"public"`/`"private"` transitions.

## Reference Implementation

- **Prototype baseline**: `@modelcontextprotocol/client` (`packages/client/src/client/client.ts`, `_listAllPages`) already implements collection-level caching with in-flight `list_changed` generation guards (`captureGeneration`) and page-walk caps (`listMaxPages`), requiring only `min(ttlMs)`, fail-closed `cacheScope` reduction across pages, and anchoring `t_received` to page 1 receipt.
- **Conformance checks (`sep-XXXX.yaml`)**:
    1. Client refreshes an expired multi-page list from the beginning (no `cursor`), never re-issuing a prior cursor.
    2. Multi-page response with `ttlMs` `[60000, 1000]` expires at `t_page1 + 1000ms`.
    3. Single-page client call receiving `nextCursor` does not serve page 1 as a cached hit on subsequent calls.
    4. Mid-pagination `-32602` error or in-flight `notifications/tools/list_changed` prevents caching the partial/stale assembly.
    5. Multi-page response with `cacheScope` `["public", "private"]` is isolated to the caller's authorization context.
