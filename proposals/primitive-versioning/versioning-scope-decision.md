# Decision: Versioning Scope

- **Status:** Historical Draft (superseded by peer proposals [`XXXX-collection-definition-tags.md`](XXXX-collection-definition-tags.md) and leaf-only [`XXXX-primitive-definition-tags.md`](XXXX-primitive-definition-tags.md); see [`sep-comparison-delta.md`](sep-comparison-delta.md))
- **Authors:** [Kurtis Van Gent](https://github.com/kurtisvg), [Shaun
  Smith](https://github.com/evalstate), [Sam
  Morrow](https://github.com/SamMorrowDrums)
- **Related:** [Problem statement](problem-statement.md), [Interactive proposal
  explainer](primitive-versioning-proposal.html), [Base spec
  changes](spec-changes-base-collection-tags.md), [Per-primitive spec
  changes](spec-changes-per-primitive-tags.md), [Definition Tags
  #57](https://github.com/modelcontextprotocol/transports-wg/pull/57), [List
  Cache Unit #77](https://github.com/modelcontextprotocol/transports-wg/pull/77)

A definition tag lets a client identify the advertised definitions it used to
prepare a request. Rather than treating collection-level tags and
primitive-level tags as mutually exclusive options, this document frames them as
**two composable layers**:

1. **Base mechanism — Collection tags:** An opaque `tag` on cacheable collection
   responses (`tools/list`, `prompts/list`, `resources/list`,
   `resources/templates/list`, `server/discover`, and extension list methods),
   pinned when a request is prepared and echoed on invocations via `knownTags`.
   This is the simplest complete solution: zero per-primitive discovery overhead
   and one check per call.
2. **Optional optimization — Per-primitive tags:** An optional `tag` on
   individual primitives (`Tool`, `Prompt`, `Resource`, `ResourceTemplate`) plus
   a single `primitiveTag` for the invoked primitive on the request (`O(1)` per
   call, never all cached primitive tags). Servers with large, caller-filtered,
   or multi-backend catalogs can add per-primitive tags so isolated edits do not
   invalidate the entire collection or require server-side catalog history.

Clients treat all tags as opaque values. Exact wire names and error codes belong
in the specification proposal, though illustrative spellings from `#57` appear
below for clarity.

The server's `Implementation.version` (`serverInfo`) cannot serve either role:
it is optional diagnostic metadata for the server software, not a record of
advertised definitions. Definitions can change dynamically, per caller, or
behind a gateway without a server release, while unrelated code releases change
the software version without changing any definitions.

## What a match means

Tags are compared for the same service and primitive or collection, in the
relevant caller context. Matching tags must identify the same covered
definitions. For primitive tags to let a new instance recognize an unchanged
tool without prior state, they must also stay stable across replicas and
unrelated deployments. Deterministic content hashes or shared revision
identifiers can provide both properties. Local counters risk assigning the same
tag to different definitions; release-wide identifiers change tags even for
unchanged primitives.

A match establishes agreement only on what the tag covers. Coverage needs to
account for advertised meaning, including descriptions that change an argument's
units and metadata such as `_meta.ui`. A tag cannot detect behavior changes that
the server leaves unadvertised, and caller permissions still need checking.

A mismatch does not establish incompatibility. A new optional argument may leave
older calls valid even though the definition changed. Supporting those calls
requires a compatibility policy whether a server publishes collection tags alone
or per-primitive tags as well.

## Base mechanism: Collection tags

In the base design, `tools/list` returns a single collection tag `L1` covering
the complete list available to the caller (for example, `search` and
`publish_report`). Calls to either tool carry `knownTags: { "tools/list": "L1" }`.

When only collection tags are used, **any change to any advertised definition or
collection membership changes the collection tag** (`L1 -> L2`). Suppose the
service adds a required argument to `publish_report`, moving the list to `L2`:

- A call carrying `L1` exposes that the client prepared the request against an
  older catalog.
- To tell whether an unchanged tool like `search` is still safe to run, the
  server needs an earlier catalog, a compatibility index, or another way to
  interpret `L1`. Servers can precompute or share that index; they need not
  rebuild old catalogs on every call.
- A stateless new replica that knows only `L2` cannot distinguish an unchanged
  tool from a changed one using `L1` alone. [#57's rollout
  example](https://github.com/modelcontextprotocol/transports-wg/blob/sep/definition-digests/proposals/XXXX-definition-tags.md#rolling-deployment)
  notes that ignoring unknown tags avoids a rejection loop during a rolling
  deploy, at the cost of skipping the drift check for unknown tags.
- Even when the server accepts a call to `search` and marks `L1` stale, every
  single-tool edit triggers a full `tools/list` refresh across callers of
  unrelated tools.

For small and medium catalogs—or servers that change catalogs infrequently or
maintain a small compatibility map—collection tags alone are sufficient and add
minimal discovery and client state. This is the scope proposed in
[#57](https://github.com/modelcontextprotocol/transports-wg/blob/sep/definition-digests/proposals/XXXX-definition-tags.md#the-tag-field).

## Optional optimization: Per-primitive tags

Per-primitive tags layer an optional `tag` onto individual definitions alongside
the collection tag—for example, `search` carries `S1` and `publish_report`
carries `P1`, while `tools/list` carries `L1`. On `tools/call` or `prompts/get`,
the client sends both `knownTags` and the single invoked primitive's
`primitiveTag` (never the tags of uninvoked cached primitives).

### When each tag changes

For per-primitive tags to isolate unrelated callers from single-tool edits, the
collection tag and primitive tags change for distinct reasons rather than
hashing full primitive bodies into the collection tag on every edit:

- **Change the collection tag (`L1 -> L2`) when membership or catalog-wide
  selection changes:** A primitive is added, removed, or renamed, pagination
  order changes, or cross-catalog instructions change. Unchanged primitives keep
  their existing primitive tags (`S1`), so a new replica can verify `S1 == S1`
  directly without catalog history while returning `staleTags: { "tools/list":
  "L1" }` so the client refreshes lazily.
- **Change primitive tags (`P1 -> P2`) when editing an individual primitive or
  coupled group in place:** One primitive—or a coupled set of primitives that
  share units, conventions, or untyped outputs—changes its schema, description,
  or `_meta` without changing catalog membership. `L1` stays `L1`. Callers of
  `search` (`L1`, `S1`) match both tags on the server and neither fail nor
  re-fetch `tools/list`, while callers of `publish_report` (`L1`, `P1`) are
  caught before execution (or accepted with a staleness hint if compatible).

**Cold-start trade-off and when to bump both:** Keeping `L1` unchanged during an
in-place edit means a cold-start check that compares only collection `knownTags`
(for example via `server/discover` or `subscriptions/listen`) will not detect
that edit until `ttlMs` expires or the edited primitive is invoked. When a
description edit changes *whether* a model or caller would choose that primitive
over others on cold start, the server should bump `L1 -> L2` as well.

### Discovery size and refresh scope

Discovery responses grow by one tag per tagged entry. For example, a
64-character hex digest in a `tag` field adds roughly 73 bytes per entry in
compact JSON (~730 kB for 10,000 tools before compression); shorter collision-
resistant encodings reduce that overhead proportionally.

Per-primitive tags allow finer call-time checks and avoid unnecessary refreshes,
but do **not** introduce per-primitive fetch or delta RPCs. When a refresh is
needed, the client still re-fetches the collection (`tools/list`), comparing
both the collection tag and per-primitive tags on the cached entry.

## Specification delta: Base vs. optimization

| Protocol surface | Base: Collection tags only | + Optimization: Per-primitive tags |
| --- | --- | --- |
| **Discovery responses** (`tools/list`, `prompts/list`, …) | Optional `tag` on `TaggedCacheableResult` covering list and discovery results (excluding `resources/read`). | Also optional `tag` on `Tool`, `Prompt`, `Resource`, and `ResourceTemplate` (stripped if computing a collection digest). |
| **Invocation request** (`params._meta`) | `knownTags` map (e.g. `{ "tools/list": "L1", "server/discover": "D1" }`) pinned at preparation time. | Same `knownTags`, plus `primitiveTag: "P1"` for the single invoked definition (`O(1)` per call). |
| **Staleness hints & mismatch errors** (`result._meta`, `error.data`) | `staleTags: { "tools/list": "L1" \| null }` on accepted calls or mismatch rejections. | Also `stalePrimitive: { name, tag: "P1" }` when the invoked primitive changed while `L1` stayed `L1`. |
| **Unchanged tool on a new replica** | Requires catalog history or a compatibility index if `L1` changed to `L2`. | Verified directly via stable `primitiveTag` (`S1 == S1`) with no prior catalog state. |
| **Unrelated tool edit in a large catalog** | Bumps `L1 -> L2`; callers of untouched tools receive `staleTags` and re-list (or fail if `L1` is unknown). | `L1` stays `L1`; callers of untouched tools see `L1 == L1` and `S1 == S1` with zero churn. |
| **Client bookkeeping & refresh** | Pin collection tags per prepared call; equal `listTag` means identical definitions. | Pin collection tags + invoked `primitiveTag`; still refresh via `tools/list`, comparing both `listTag` and `primitiveTags`. |

## Tag acquisition, staleness hints, and parallel calls

A single invariant governs how clients learn tags under both layers:

> **Clients obtain tags only by reading definitions** (`tools/list`,
> `prompts/list`, `server/discover`, etc.). Error payloads and staleness hints
> **never** carry the new tag (`L2` or `P2`)—they report only the outdated tag
> that the request supplied (or `null` if a required tag was omitted).

This invariant serves two purposes:

1. **No blind retries:** Because an error never hands back `L2` or `P2`, a
   client cannot swap the new tag into its old payload and retry without reading
   the updated definition first.
2. **Deduplicating parallel calls in flight:** Suppose an agent dispatches two
   parallel calls prepared from `(L1, P1)` after a compatible server update to
   `(L1, P2)`. Both calls succeed and both responses carry `stalePrimitive:
   { name, tag: "P1" }`. If Call 1 finishes refreshing `tools/list` (updating
   the cache to `(L1, P2)`) before Call 2's response arrives, the client only
   needs one equality check: **refresh only if the cache still holds the
   outdated tag named in the hint**. Because the cache now holds `P2 != P1`,
   Call 2's hint is ignored. (Naming `P1` via `stalePrimitive` rather than
   marking `L1` in `staleTags` is essential here: after Call 1 refreshes an
   in-place edit, the cached collection tag is still `L1`, so `staleTags:
   { "tools/list": "L1" }` on Call 2 would falsely match `L1 == L1` and trigger
   a redundant `tools/list`.)

## Why separate fields instead of a composite string

Collection and primitive tags could theoretically be combined into one composite
string on each primitive (such as `"L1:S1"`), echoed as a single field. Keeping
them as **separate fields** (`knownTags` plus `primitiveTag`) is strictly
simpler and avoids four structural problems:

1. **Standalone collection tags are required anyway:** Empty lists, cross-page
   pagination checks, and `server/discover` have no primitive entry on which to
   hang `"L1:S1"`.
2. **Membership edits rewrite every primitive tag:** Embedding `L1` inside each
   tool's opaque tag repeats `L1` across all *N* tools and rewrites all *N*
   primitive tags (`L1:S1 -> L2:S1`) whenever a single unrelated tool is added
   or removed.
3. **Collisions across shared groups:** In progressive-disclosure groups where
   one tool appears in multiple groups with an identical definition, embedding
   group tags produces conflicting strings (`A1:S1` vs. `B1:S1`) on the same
   tool.
4. **Gateway transparency and wire compatibility:** Separate fields let
   list-only clients ignore primitive `tag`s, let list-only servers ignore
   `primitiveTag`, and let gateways forward `primitiveTag` to an executing
   backend without parsing opaque strings.

## Design considerations across both layers

### Missing or ignored tags

Server publication, client participation, and server enforcement are separate
choices. A server may advertise tags (collection-only or collection plus
per-primitive) and later receive a call without them. That request does not
identify which definition the client used.

Servers need to distinguish a missing tag from a supplied tag that cannot be
honored. Accepting an untagged request, or ignoring a supplied tag, provides no
guarantee from this mechanism that execution honors the client's definition.

### Prepared calls and execution

A client must pin and preserve the tags used to prepare a call, including while
the call waits for user approval. A background cache refresh must not overwrite
an already-prepared call's pinned tags with newer tags from the cache.

When enforcing tags, the service must honor the referenced definitions, route to
an implementation that can, or reject **before** execution and side effects. A
successful result carrying a staleness hint (`staleTags` or `stalePrimitive`)
must not cause the client to replay the already-executed operation. Rejection
can prompt a refresh, after which the client may rebuild the call, replan, or
stop; recognizing a mismatch does not guarantee that a compatible backend exists
during an in-flight rollout.

### Caller-specific lists and gateways

A server that filters 500 tools by caller permissions may produce many distinct
collection tags for a single release. Per-primitive tags let the server verify
the invoked definition directly without reconstructing that caller's filtered
collection on every call; checking `knownTags` for list-level staleness on
every call then becomes optional (or served from a cached index), while
`cacheScope: "private"` keeps caller-specific lists isolated in caches.

At a multi-backend gateway, a deployment in backend A can add or remove tools
(changing the combined list tag `L1 -> L2`) while backend B's tools stay
unchanged. Per-primitive tags let B or the gateway verify B's tool tag directly.
If the gateway rewrites tool names or schemas, it must map its advertised
primitive tags to the backend definitions.

In all topologies, verification must apply to the implementation that actually
executes the call: checking a gateway's cached catalog and then dispatching to
an updated, incompatible backend does not protect execution.

### Shared tools and group instructions

In [Groups
#19](https://github.com/modelcontextprotocol/progressive-disclosure-wg/pull/19),
`groups/get(name)` returns group instructions, scoped definitions, and
child-group references. A scoped tool can appear in multiple groups with an
identical definition, and clients register it once.

Suppose groups A and B both contain `search` at `S1`:

| Change | `search` primitive tag | Group tags (`A`, `B`) |
| --- | --- | --- |
| Add another tool to A | `S1` (unchanged) | `A` changes; `B` unchanged |
| Remove `search` from A, keep it in B | `S1` (unchanged) | `A` changes; `B` unchanged |
| Change A's group instructions | `S1` (unchanged) | `A` changes; `B` unchanged |
| Edit `search` in place (membership unchanged) | Becomes `S2` | Unchanged (unless group-level selection guidance also changes) |

Separate primitive tags let `search` keep `S1` in both groups without conflict.
However, a call carrying `S1` and group tag `A1` can reach a server holding `S1`
and `A2` either because A gained an unrelated tool or because A's instructions
changed in a way that affects how `search` was called. Group history or separate
instruction tags can distinguish those two cases; otherwise, a server strictly
enforcing group instructions must reject if it cannot establish compatibility.

Parameterized discovery methods like `groups/get(name)` also need keyed entries
in `knownTags` / `staleTags` (rather than a bare method name) so references to
group `A` and group `B` remain distinct, and need a rule for which group
references accompany a call. Nested child groups are navigation references, so
their contents need not cascade into every parent group's tag.

### Prompts, resources, and skills

- **Prompts:** `prompts/get` can carry `knownTags["prompts/list"]` and, with the
  per-primitive optimization, the named prompt's `primitiveTag`.
- **Resources and templates:** A `resources/read` request may originate from a
  listed `Resource`, a `ResourceTemplate`, or an arbitrary URI supplied by a
  user or tool output. When prepared from a listed `Resource` or
  `ResourceTemplate`, `primitiveTag` (plus template identity if needed) names
  the descriptor used to build the read; direct URIs have no discovered
  descriptor to tag, and `resources/read` responses themselves carry content
  rather than a collection definition tag.
- **Skills:** Definition tags on `skills/list` (and optional per-skill tags)
  detect changes to advertised skill metadata and manifests, while [Skills
  extension
  manifests](https://skills.extensions.modelcontextprotocol.io/specification/beta/skills#integrity-and-verification)
  continue to govern per-file digest and size verification when reading
  referenced skill files.
- **Server instructions:** `server/discover` instructions can affect calls
  without changing any individual primitive, and remain covered by their own
  entry in `knownTags`.

### Pagination and overlapping refreshes

Per [List Cache Unit
#77](https://github.com/modelcontextprotocol/transports-wg/pull/77), the
logical collection—not an individual cursor page—is the cacheable unit. When a
paginated traversal (`tools/list` with `cursor`) returns a collection `tag` on
every page, a tag change mid-traversal exposes that pages came from different
catalog states; the client must discard the partial traversal and restart
without a cursor (with bounded retries). Servers must also keep traversal order
consistent for a given collection tag so equal tags across pages cannot hide
skipped or duplicated entries.

Opaque tags support equality checks, not ordering: they cannot tell a client
which of two refresh responses is newer, and request ordering alone cannot
establish which replica has the latest catalog during a rolling deploy. Clients
should serialize or single-flight refreshes per collection key so a delayed
response cannot overwrite a completed refresh, while preserving existing
[freshness (`ttlMs`) and `cacheScope`
rules](https://modelcontextprotocol.io/specification/draft/server/utilities/caching).

## Relationship to HTTP ETags

HTTP separates cache validation from execution preconditions. `If-None-Match`
supports conditional retrieval; `If-Match` checks a precondition before
execution and uses strong comparison for supplied ETags. Weak ETags cannot
satisfy that comparison. An advisory definition tag therefore does not provide
the same contract as an enforced precondition. See [RFC 9110, Section
13.1](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1).

An HTTP `ETag` describes a selected HTTP representation (for example, a single
catalog page on an HTTP transport), not a transport-agnostic RPC dependency on a
specific tool definition, collection, and discovery instructions—including over
`stdio` where HTTP headers do not exist. Values in an `If-Match` list are
alternatives for one target HTTP resource, not conjunctive conditions across
multiple definitions.

HTTP `ETag` deployments also illustrate two implementation pitfalls that
definition tags must avoid:

- **Replica differences:** [Apache file
  ETags](https://httpd.apache.org/docs/2.4/mod/core.html#fileetag) can depend on
  local timestamps and inode numbers that differ across replicas serving
  identical content. Definition tags must be deterministic across replicas.
- **Representation changes:** [Apache
  compression](https://httpd.apache.org/docs/2.4/mod/mod_deflate.html#deflatealteretag)
  can rewrite HTTP `ETag`s per content encoding. Definition tags operate on MCP
  definitions and must remain invariant across transport framing or compression.

Finally, definition tags do not replace cache keys: authorization, negotiated
capabilities, and server variants still determine cache partitioning, just as
HTTP pairs `ETag` with request matching and
[`Vary`](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.1).

## Reference implementation

An end-to-end implementation spanning both the base collection-tag layer and
the per-tool `primitiveTag` optimization is running across two codebases:

- **Client — [`evalstate/fast-agent`](https://github.com/evalstate/fast-agent)**
  (merged in [PR #1143](https://github.com/evalstate/fast-agent/pull/1143),
  [PR #1144](https://github.com/evalstate/fast-agent/pull/1144)): persists
  tagged `tools/list` catalogs in a salted disk cache (`<home>/cache/mcp-tools/`)
  for zero-round-trip optimistic startup, pins `knownTags` and the invoked
  tool's `primitiveTag` per prepared turn via `ContextVar`
  (`PreparedToolTagContext`) so background refreshes or approval pauses cannot
  overwrite in-flight calls, and handles both `staleTags` hints (refreshing
  without replaying completed calls) and tag-mismatch rejections (refreshing
  before replanning).
- **Server — [`huggingface/hf-mcp-server`](https://github.com/huggingface/hf-mcp-server)**
  (base layer merged in [PR #266](https://github.com/huggingface/hf-mcp-server/pull/266)–[#271](https://github.com/huggingface/hf-mcp-server/pull/271);
  `_meta` facsimile, per-tool `primitiveTag`, and enforcement modes in
  [PR #307](https://github.com/huggingface/hf-mcp-server/pull/307)): computes
  deterministic SHA-256 tags for `tools/list`, `server/discover`, `skills/list`,
  and individual tools, memoizes tags per caller/header selection in the
  stateless HTTP transport, and supports configurable `reject`, `accept-stale`
  (executing when `primitiveTag` matches while attaching `staleTags`), and
  `ignore` modes.

To interoperate without waiting for upstream MCP SDK schema updates, both sides
use `_meta["io.modelcontextprotocol/tag"]` and
`tool._meta["io.modelcontextprotocol/primitiveTag"]` alongside top-level `tag`
so strict Pydantic/Zod response parsers do not strip tags. Remaining alignment
deltas with the separated specification addenda
([base](spec-changes-base-collection-tags.md) and
[per-primitive](spec-changes-per-primitive-tags.md)) are small: decoupling the
server's `tools/list` tag from full `Tool` bodies when `primitiveTag` is active
so in-place single-tool edits keep `L1` unchanged, and emitting/checking
`stalePrimitive` on compatible in-place edits to deduplicate parallel calls.

## Open questions for the specification

- **Canonical coverage:** Which exact primitive fields (including `_meta` keys
  other than the tag itself, annotations, and localized strings) must be covered
  when computing deterministic tags?
- **Participation and enforcement:** Clients `MUST` echo known tags whenever
  the server supplied them on discovery or list responses used to prepare a
  request (and mirror them in `Mcp-Known-Tags` on Streamable HTTP); direct
  requests without prior discovery have no known tag to send. Servers remain
  free to enforce tags strictly (`-32030`), accept with `staleTags`, or omit
  tags altogether.
- **Parameterized context keys:** How should parameterized discovery calls such
  as `groups/get(name)` be keyed inside `knownTags` and `staleTags`, and which
  group references must accompany a call?
- **Template identification on `resources/read`:** When `resources/read` is
  prepared from a `ResourceTemplate`, does `primitiveTag` alone suffice for the
  server to match the template, or should the template URI pattern accompany it?
- **Stateless subscription catch-up:** Should `subscriptions/listen` accept
  `knownTags` on stream open/reconnect so stateless replicas can immediately
  emit `list_changed` when a client reconnects after a rolling-deploy drain?
