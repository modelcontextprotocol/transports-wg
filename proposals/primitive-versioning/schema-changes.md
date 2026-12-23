# Version Tags for MCP Primitives: Schema Changes

This patch implements the schema changes in [SEP-XXXX: Version Tags for MCP Primitives](XXXX-version-tags-for-mcp-primitives.md). It applies directly to [the MCP draft schema at `583690ba`](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/583690ba12fa3fd1c30a316495151226ac37f090/schema/draft/schema.ts).

| Where | Change |
| --- | --- |
| `Tool`, `Prompt`, `Resource`, `ResourceTemplate` | Add an optional `versionTag` to the definition. List results, discovery results and resource contents have no version tag of their own. |
| `RequestMetaObject` | Add `io.modelcontextprotocol/versionTag`. If the descriptor includes `versionTag`, the client sends that value unchanged on every round trip. |
| `ResultMetaObject` | Add `io.modelcontextprotocol/stale`. The only value is `true`; otherwise omit the field. The marker applies to the request, not the cached content. |
| `VersionTagMismatchError` | Report rejection before execution with `-32030` (provisional). No `error.data` is required. |

`ResourceLink` currently extends `Resource`. Without the `Omit` below, adding `Resource.versionTag` would also add it to links returned by tools and prompts. A client reading a URI directly from a link has no pinned definition.

## Patch

The [invocation rules](XXXX-version-tags-for-mcp-primitives.md#pinning-the-version-tag-to-a-request) determine when to send the version tag. The schema checks its format. The [Streamable HTTP binding](XXXX-version-tags-for-mcp-primitives.md#streamable-http-binding-mcp-version-tag) specifies how to check the matching `Mcp-Version-Tag` header.

```diff
diff --git a/schema/draft/schema.ts b/schema/draft/schema.ts
--- a/schema/draft/schema.ts
+++ b/schema/draft/schema.ts
@@ -96,6 +96,16 @@ export interface RequestMetaObject extends MetaObject {
    * Servers MUST NOT infer capabilities from prior requests.
    */
   "io.modelcontextprotocol/clientCapabilities": ClientCapabilities;
+  /**
+   * Opaque version tag from the descriptor used to prepare this call.
+   * Keep it unchanged across round trips. On Streamable HTTP, it must
+   * match the Mcp-Version-Tag request header.
+   *
+   * @minLength 1
+   * @maxLength 256
+   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
+   */
+  "io.modelcontextprotocol/versionTag"?: string;
   /**
    * The desired log level for this request. Optional.
    *
@@ -155,6 +165,12 @@ export interface ResultMetaObject extends MetaObject {
    * security decisions.
    */
   "io.modelcontextprotocol/serverInfo"?: Implementation;
+  /**
+   * The server accepted the call, but the client should refresh the
+   * definitions used to prepare it. Do not repeat the call. Omit this
+   * field otherwise and remove it before caching the result.
+   */
+  "io.modelcontextprotocol/stale"?: true;
 }

 /**
@@ -448,6 +464,14 @@
  * @category Errors
  */
 export const UNSUPPORTED_PROTOCOL_VERSION = -32022;
+
+/**
+ * The server rejected the call before execution because it could not
+ * honor the supplied version tag or the client omitted a required one.
+ *
+ * @category Errors
+ */
+export const VERSION_TAG_MISMATCH = -32030;

 /**
  * Returned when a server rejects a request because the values in the HTTP
@@ -525,6 +549,24 @@
   };
 }

+/**
+ * The call did not run. Refresh the relevant definitions before preparing
+ * another call. The error code is sufficient; no error data is required.
+ *
+ * @example Version tag mismatch
+ * {@includeCode ./examples/VersionTagMismatchError/version-tag-mismatch.json}
+ *
+ * @category Errors
+ */
+export interface VersionTagMismatchError extends Omit<
+  JSONRPCErrorResponse,
+  "error"
+> {
+  error: Error & {
+    code: typeof VERSION_TAG_MISMATCH;
+  };
+}
+
 /* Empty result */
 /**
  * A result that indicates success but carries no data.
@@ -1471,6 +1513,15 @@ export interface Resource extends BaseMetadata, Icons {
    */
   size?: number;

+  /**
+   * Opaque version tag for this resource definition, not its contents.
+   *
+   * @minLength 1
+   * @maxLength 256
+   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
+   */
+  versionTag?: string;
+
   _meta?: MetaObject;
 }

@@ -1503,6 +1554,15 @@ export interface ResourceTemplate extends BaseMetadata, Icons {
    * Optional annotations for the client.
    */
   annotations?: Annotations;
+
+  /**
+   * Opaque version tag for this template, not for an expanded URI.
+   *
+   * @minLength 1
+   * @maxLength 256
+   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
+   */
+  versionTag?: string;

   _meta?: MetaObject;
 }
@@ -1668,6 +1728,15 @@ export interface Prompt extends BaseMetadata, Icons {
    */
   arguments?: PromptArgument[];

+  /**
+   * Opaque version tag for this prompt definition, including its arguments.
+   *
+   * @minLength 1
+   * @maxLength 256
+   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
+   */
+  versionTag?: string;
+
   _meta?: MetaObject;
 }

@@ -1717,7 +1786,7 @@
  *
  * @category Content
  */
-export interface ResourceLink extends Resource {
+export interface ResourceLink extends Omit<Resource, "versionTag"> {
   type: "resource_link";
 }

@@ -2025,6 +2094,15 @@ export interface Tool extends BaseMetadata, Icons {
    * Display name precedence order is: `title`, `annotations.title`, then `name`.
    */
   annotations?: ToolAnnotations;
+
+  /**
+   * Opaque version tag for this tool definition.
+   *
+   * @minLength 1
+   * @maxLength 256
+   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
+   */
+  versionTag?: string;

   _meta?: MetaObject;
 }
diff --git a/schema/draft/examples/VersionTagMismatchError/version-tag-mismatch.json b/schema/draft/examples/VersionTagMismatchError/version-tag-mismatch.json
new file mode 100644
--- /dev/null
+++ b/schema/draft/examples/VersionTagMismatchError/version-tag-mismatch.json
@@ -0,0 +1,8 @@
+{
+  "jsonrpc": "2.0",
+  "id": 2,
+  "error": {
+    "code": -32030,
+    "message": "Version tag mismatch"
+  }
+}
```

## Verification

Save the diff as `version-tags.patch`. From the root of the specification repository at the revision above, with dependencies installed, run:

```sh
git apply --check version-tags.patch
git apply version-tags.patch
npm run generate:schema
npm run check:schema
```

The generator updates `schema/draft/schema.json` and `docs/specification/draft/schema.mdx`. The [wire examples](XXXX-version-tags-for-mcp-primitives.md#wire-examples) illustrate the four messages to check:

| Example | Generated type | What to verify |
| --- | --- | --- |
| List response | `ListToolsResultResponse` | `Tool.versionTag` is optional. It accepts 1–256 characters from the same ASCII alphabet as `io.modelcontextprotocol/versionTag` in request metadata. |
| Invocation | `CallToolRequest` | `io.modelcontextprotocol/versionTag` accepts a single string. An empty string, `null`, a map or a 257-character string is invalid. |
| Rejection | `VersionTagMismatchError` | The example validates without `error.data`. A different error code does not match this type. |
| Accepted call | `CallToolResultResponse` | The stale marker may be absent. If present, `false` and `"true"` are invalid. |
