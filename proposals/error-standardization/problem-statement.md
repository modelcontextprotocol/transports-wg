# Problem Statement: Error Standardization

- **Author**: Debanshu Das (@debanshd)
- **Status**: Draft
- **Discussion**: https://github.com/modelcontextprotocol/transports-wg/issues/83

MCP clients, servers, and intermediaries (HTTP components between them, for
example proxies) need consistent, machine-readable errors on all transports.
Today, implementations make their own error codes or read the message text.
This work item is section 4 of the
[March 2027 roadmap](../../roadmaps/2027-March.md#4-error-standardization).

## Problem

The 2026-07-28 specification defines only three MCP error codes, in addition to
the five standard JSON-RPC codes. Three problems follow.

### Most errors have no code

The three MCP codes are `HeaderMismatch` (`-32020`),
`MissingRequiredClientCapability` (`-32021`), and `UnsupportedProtocolVersion`
(`-32022`). Common errors have no code. Examples are a rate limit, a request
that is too large, and a server that is not available for a short time. A
client cannot identify these errors in the same way on all servers. It does not
know if it can send the request again, or when.

### HTTP statuses and JSON-RPC codes are not connected

On Streamable HTTP, some errors have only an HTTP status. The transport
specification says that intermediaries "MUST return an appropriate HTTP error
status (e.g., `400 Bad Request`) for validation failures but are not required
to return a JSON-RPC error response". The specification does not give the
JSON-RPC code for each status. On STDIO, the same error has no HTTP status.
One error can look different on each transport.

### It is not clear when an error is a protocol error or a tool error

The Tools specification sends a request that does not match the
`CallToolRequest` schema as a protocol error (a JSON-RPC error). It sends an
"input validation error" as a tool error (a result with `isError: true`). It
does not say which applies to tool arguments that do not match the tool's
`inputSchema`. The difference is important: clients show tool errors to the
model, and the model can then correct its arguments.

## Requirements

A solution must:

- Give each defined error a name, a JSON-RPC code, an HTTP status where one
  applies, and a retry classification.
- Use the same code for the same error on all transports.
- Use standard JSON-RPC codes where they describe the error correctly.
- Give fallback codes for errors that have no specific definition.
- Define how JSON-RPC errors and HTTP statuses work together, including HTTP
  responses that have no JSON-RPC error.
- Define one clear rule for protocol errors and tool errors.
- Keep error messages as human-readable text that clients do not parse.

## Open questions

- When does an error use a non-200 HTTP status, and when a JSON-RPC error in a
  `200` response?
- Are HTTP status mappings required or recommended?
- Does the specification define the structure of `error.data`?
- How are retry guidance and delays represented?
- How do extensions and implementations allocate codes?

A draft SEP with one possible answer is in
[XXXX-standard-error-conditions.md](XXXX-standard-error-conditions.md).
