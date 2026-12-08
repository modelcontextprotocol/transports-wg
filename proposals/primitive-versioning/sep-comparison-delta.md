# Delta: `XXXX-collection-definition-tags.md` → `XXXX-primitive-definition-tags.md`

For readers who have already reviewed [`XXXX-collection-definition-tags.md`](XXXX-collection-definition-tags.md) (Proposal 1: collection-only), this note summarizes **only** what changes in [`XXXX-primitive-definition-tags.md`](XXXX-primitive-definition-tags.md) (Proposal 2: standalone collection + per-primitive).

Everything in Proposal 1 — `TaggedCacheableResult` across all 5 discovery/list endpoints, `ReadResourceResult` exclusion, `knownTags` / `staleTags`, `-32030`, `Mcp-Known-Tags`, pagination rules, MRTR pinning, `subscriptions/listen` catch-up, and 3-stage HTTP validation ordering — is carried forward verbatim.

---

## 1. Schema Additions & Changes (`schema/draft/schema.ts`)

| Type / Field | Change in Proposal 2 |
| --- | --- |
| `Tool`, `Prompt`, `Resource`, `ResourceTemplate` | Add optional `tag?: string` (`@minLength 1`). Explicitly **not** added to `BaseMetadata`, `PromptArgument`, or `ResourceContents`. |
| `StalePrimitive` *(new)* | `{ name?: string; uri?: string; uriTemplate?: string; tag: string \| null }` — exactly one target identifier (`name`, `uri`, or `uriTemplate`) plus the client's outdated `primitiveTag` (or `null` if omitted). Never holds the server's current tag. |
| `RequestMetaObject` | Add `"io.modelcontextprotocol/primitiveTag"?: string` (`@minLength 1`) and `"io.modelcontextprotocol/resourceTemplate"?: string` (`@format uri-template`, `@minLength 1`). |
| `ResultMetaObject` | Add `"io.modelcontextprotocol/stalePrimitive"?: StalePrimitive`. |
| `TagMismatchErrorData` | `staleTags` changes from required (`staleTags: StaleTags`) to optional (`staleTags?: StaleTags`), and `stalePrimitive?: StalePrimitive` is added. At least one of the two **MUST** be present. |

---

## 2. Normative Rule Changes

### Collection vs. Per-Primitive Change Rates
- **Proposal 1:** Any change to any covered field of any entry in a list **MUST** change the collection `tag`.
- **Proposal 2:** That rule still holds when descriptor `tag`s are omitted (or for untagged entries). When descriptor `tag`s are published alongside a collection `tag`, the two layers can change independently:
  - Membership or traversal-order changes **MUST** change the collection `tag`.
  - Cross-primitive selection changes (for example, renaming or editing descriptions that affect which tool a model chooses) **SHOULD** change the collection `tag`.
  - Isolated in-place edits to a single primitive **MUST** change that primitive's `tag` (`P1 → P2`) and **MAY** leave the collection `tag` (`L1`) unchanged — avoiding catalog-wide invalidation for untouched primitives, with the trade-off that a cold-start `server/discover` carrying only `knownTags` will not observe the edit until `ttlMs` expires or that primitive is called.

### Client Request Pinning (`O(1)` per call)
- Clients **MUST** send `io.modelcontextprotocol/primitiveTag` alongside `io.modelcontextprotocol/knownTags` whenever the invoked `Tool`, `Prompt`, `Resource`, or `ResourceTemplate` carried a `tag`. Only the single invoked primitive's tag is sent — never all cached primitive tags.
- `knownTags` and `primitiveTag` **MUST** be transmitted as separate `_meta` fields (never combined into a composite string like `L1:T1`).
- On `resources/read`, when `params.uri` was constructed by expanding a tagged `ResourceTemplate`, the client **MUST** also send `io.modelcontextprotocol/resourceTemplate` set to that template's `uriTemplate` string.
- All three (`knownTags`, `primitiveTag`, `resourceTemplate`) are pinned together at preparation time, preserved across approval pauses and background refreshes, and echoed verbatim on MRTR retries.

### `resources/read` Template Binding & Precedence
- When `resourceTemplate` is present, the server **MUST** verify that `params.uri` expands from that template, that the read will be dispatched under that template's definition, and that `primitiveTag` matches it. If the template was removed, no longer matches `params.uri`, or the server would route via a different overlapping template, the server treats it as a `stalePrimitive.uriTemplate` mismatch.
- When `resourceTemplate` is omitted alongside `primitiveTag`, the server **MUST** match an exact listed `Resource.uri` first, and only otherwise fall back to its template routing rules.

### Selective Staleness, Concurrent Deduplication, and Bounded Retries
- When an in-place edit keeps `L1` unchanged and changes `P1 → P2`, servers **MUST NOT** include `L1` in `staleTags` — they report only `stalePrimitive`.
- Concurrent-request deduplication checks both `cached.tag === staleTags[method]` and (when `L1` did not change) `cachedDescriptor.tag === stalePrimitive.tag`.
- Bounded `-32030` no-progress retry detection likewise checks both `staleTags` and `stalePrimitive` against the refreshed catalog, so a refresh that keeps `L1` unchanged while advancing `P1 → P2` counts as progress, whereas a split rollout returning `(L1, P1)` again stops retrying.

---

## 3. Streamable HTTP Additions

- **New header `Mcp-Primitive-Tag`:** Singleton request header mirroring `params._meta["io.modelcontextprotocol/primitiveTag"]` whenever present (omitted when absent; multiple header lines or empty values are malformed). Uses the same Streamable HTTP Value Encoding (`VCHAR [ *( SP / HTAB / VCHAR ) VCHAR ]` or `=?base64?...?=`) as `Mcp-Name` and `Mcp-Param-{Name}`.
- **`resourceTemplate` is not mirrored as an HTTP header:** It stays in `params._meta["io.modelcontextprotocol/resourceTemplate"]` only.
- **Stage 1 validation:** Servers validate `Mcp-Primitive-Tag` against `params._meta["io.modelcontextprotocol/primitiveTag"]` alongside `Mcp-Known-Tags` in stage 1 (`400 Bad Request` / `-32020 HeaderMismatch`). Stages 2 (`-32030`) and 3 (`Mcp-Param-*` + method processing) are unchanged.

---

## 4. Reference Implementation & Conformance Additions

- **Prototype:** Adds `huggingface/hf-mcp-server` [PR #307](https://github.com/huggingface/hf-mcp-server/pull/307) (per-tool `primitiveTag` and `accept-stale` execution when `primitiveTag` matches even if `L1` drifted), noting two small remaining prototype deltas (decoupling `tools/list` tag from in-place edits and `stalePrimitive` concurrent dedup).
- **Conformance (`sep-XXXX.yaml`):** Extends the 10 collection checks with per-primitive coverage (`Tool`/`Prompt`/`Resource`/`ResourceTemplate` vs. excluded types), `Mcp-Primitive-Tag` header validation, `independent-in-place-primitive-edit`, and `server-resource-overlap-precedence`.
