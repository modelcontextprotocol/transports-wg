# Schema changes for Primitive Definition Tags

This patch implements the schema changes in [SEP-XXXX: Primitive Definition Tags](XXXX-primitive-definition-tags.md). It applies directly to [the MCP draft schema at `583690ba`](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/583690ba12fa3fd1c30a316495151226ac37f090/schema/draft/schema.ts).

| Where | Change |
| --- | --- |
| `Tool`, `Prompt`, `Resource`, `ResourceTemplate` | Add an optional `tag` to the definition. List results, discovery results and resource contents have no tag of their own. |
| `RequestMetaObject` | Add `io.modelcontextprotocol/primitiveTag`. A call prepared from a tagged definition carries that one tag, unchanged across round trips. |
| `ResultMetaObject` | Add `io.modelcontextprotocol/stale`. The only value is `true`; otherwise omit the field. The marker applies to the request, not the cached content. |
| `DefinitionTagMismatchError` | Report rejection before execution with `-32030` (provisional). No `error.data` is required. |

`ResourceLink` currently extends `Resource`. Without the `Omit` below, adding `Resource.tag` would also add it to links returned by tools and prompts. A client reading a URI directly from a link has no pinned definition.

## Patch

The [invocation rules](XXXX-primitive-definition-tags.md#pinning-the-tag-to-a-request) determine when to send the tag. The schema checks its format. The [Streamable HTTP binding](XXXX-primitive-definition-tags.md#streamable-http-binding-mcp-primitive-tag) specifies how to check the matching `Mcp-Primitive-Tag` header.

```diff
diff --git a/schema/draft/schema.ts b/schema/draft/schema.ts
--- a/schema/draft/schema.ts
+++ b/schema/draft/schema.ts
@@ -96,6 +96,16 @@ export interface RequestMetaObject extends MetaObject {
    * Servers MUST NOT infer capabilities from prior requests.
    */
   "io.modelcontextprotocol/clientCapabilities": ClientCapabilities;
+  /**
+   * The opaque tag of the definition used to prepare this call. Keep the
+   * same tag on every round trip. On Streamable HTTP, this value must
+   * match the Mcp-Primitive-Tag request header.
+   *
+   * @minLength 1
+   * @maxLength 256
+   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
+   */
+  "io.modelcontextprotocol/primitiveTag"?: string;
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
+ * honor the supplied definition tag or a required tag was missing.
+ *
+ * @category Errors
+ */
+export const DEFINITION_TAG_MISMATCH = -32030;

 /**
  * Returned when a server rejects a request because the values in the HTTP
@@ -525,6 +549,24 @@
   };
 }

+/**
+ * The call did not run. Refresh the relevant definitions before preparing
+ * another call. The error code is sufficient; no error data is required.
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
+   * Opaque tag for this resource definition, not its contents.
+   *
+   * @minLength 1
+   * @maxLength 256
+   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
+   */
+  tag?: string;
+
   _meta?: MetaObject;
 }

@@ -1503,6 +1554,15 @@ export interface ResourceTemplate extends BaseMetadata, Icons {
    * Optional annotations for the client.
    */
   annotations?: Annotations;
+
+  /**
+   * Opaque tag for this template, not for an expanded URI.
+   *
+   * @minLength 1
+   * @maxLength 256
+   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
+   */
+  tag?: string;

   _meta?: MetaObject;
 }
@@ -1668,6 +1728,15 @@ export interface Prompt extends BaseMetadata, Icons {
    */
   arguments?: PromptArgument[];

+  /**
+   * Opaque tag for this prompt definition, including its arguments.
+   *
+   * @minLength 1
+   * @maxLength 256
+   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
+   */
+  tag?: string;
+
   _meta?: MetaObject;
 }

@@ -1717,7 +1786,7 @@
  *
  * @category Content
  */
-export interface ResourceLink extends Resource {
+export interface ResourceLink extends Omit<Resource, "tag"> {
   type: "resource_link";
 }

@@ -2025,6 +2094,15 @@ export interface Tool extends BaseMetadata, Icons {
    * Display name precedence order is: `title`, `annotations.title`, then `name`.
    */
   annotations?: ToolAnnotations;
+
+  /**
+   * Opaque tag for this tool definition.
+   *
+   * @minLength 1
+   * @maxLength 256
+   * @pattern ^[A-Za-z0-9._~:+/=-]{1,256}$
+   */
+  tag?: string;

   _meta?: MetaObject;
 }
diff --git a/schema/draft/examples/DefinitionTagMismatchError/definition-tag-mismatch.json b/schema/draft/examples/DefinitionTagMismatchError/definition-tag-mismatch.json
new file mode 100644
--- /dev/null
+++ b/schema/draft/examples/DefinitionTagMismatchError/definition-tag-mismatch.json
@@ -0,0 +1,8 @@
+{
+  "jsonrpc": "2.0",
+  "id": 2,
+  "error": {
+    "code": -32030,
+    "message": "Definition tag mismatch"
+  }
+}
```

## Verification

Save the diff as `primitive-tags.patch`. From the root of the specification repository at the revision above, with dependencies installed, run:

```sh
git apply --check primitive-tags.patch
git apply primitive-tags.patch
npm run generate:schema
npm run check:schema
```

The generator updates `schema/draft/schema.json` and `docs/specification/draft/schema.mdx`. The [wire examples](XXXX-primitive-definition-tags.md#wire-examples) illustrate the four messages to check:

| Example | Generated type | What to verify |
| --- | --- | --- |
| List response | `ListToolsResultResponse` | The tool may omit its tag. Both the descriptor tag and the request tag accept 1–256 characters from the same ASCII alphabet. |
| Invocation | `CallToolRequest` | A single string is valid. An empty string, `null`, a map or a 257-character tag is invalid. |
| Rejection | `DefinitionTagMismatchError` | The example validates without `error.data`. A different error code does not match this type. |
| Accepted call | `CallToolResultResponse` | The stale marker may be absent. If present, `false` and `"true"` are invalid. |
