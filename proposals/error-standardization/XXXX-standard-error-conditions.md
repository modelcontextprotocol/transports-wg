# SEP-XXXX: Standard Error Conditions for MCP

- **Status**: Draft
- **Type**: Standards Track
- **Created**: 2026-12-17
- **Author(s)**: Debanshu Das <debanshu@google.com> (@debanshd)
- **Sponsor**: None
- **Discussion**: https://github.com/modelcontextprotocol/transports-wg/issues/83

## Abstract

Today, an MCP client cannot tell most errors apart. It cannot know if it can
send a failed request again. This SEP gives each common error one standard
definition, with four parts:

1. A name.
2. A JSON-RPC error code.
3. An HTTP status for Streamable HTTP.
4. A retry class: what the client does next.

One error has the same code on all transports. This SEP adds three error
codes, from the range that the specification keeps for MCP:

- `RateLimited`: the client sent too many requests.
- `Unavailable`: the server cannot do work for a short time.
- `RequestTooLarge`: the request is too large.

This SEP also gives one test that tells a server which type of error to send:
a protocol error or a tool error. It also tells a client how to read an HTTP
error status that has no JSON-RPC error.

With these rules, a client selects its next action from the error code alone:
send the request again, change the request, or stop. The client does not
parse error messages.

## Motivation

MCP clients, servers, and intermediaries (HTTP components between them, for
example proxies) cannot identify errors reliably. The 2026-07-28
specification defines only three MCP error codes, in addition to the five
standard JSON-RPC codes. For all other errors, implementations make their own
codes, or they read the message text. Three problems cause most of the
trouble.

### Most errors have no code

The specification uses the standard JSON-RPC codes: `-32700`, and `-32600` to
`-32603`. It defines only three MCP codes:

| Code | Name |
| --- | --- |
| `-32020` | `HeaderMismatch` |
| `-32021` | `MissingRequiredClientCapability` |
| `-32022` | `UnsupportedProtocolVersion` |

Many common errors have no code. Three examples:

- The client sent too many requests.
- The request is too large.
- The server is not available for a short time.

A client cannot identify these errors in the same way on all servers. The
client does not know if it can send the request again, or when.

### HTTP statuses and JSON-RPC codes are not connected

On Streamable HTTP, some errors have only an HTTP status. The transport
specification says that intermediaries "MUST return an appropriate HTTP error
status (e.g., `400 Bad Request`) for validation failures but are not required
to return a JSON-RPC error response".

The specification does not give the JSON-RPC code for each HTTP status. On
STDIO, the same error has no HTTP status. One error can look different on each
transport.

### It is not clear when an error is a protocol error or a tool error

The Tools specification gives two rules:

- A request that does not match the `CallToolRequest` schema is a
  protocol error. The server sends a JSON-RPC error.
- An "input validation error" is a tool error. The server sends a result with
  `isError: true`.

The specification does not say which rule applies to tool arguments that do
not match the `inputSchema` of the tool. Servers make different
decisions. The difference is important for a model. Clients show tool errors
to the model, and the model can then correct its arguments.

## Specification

### 1. Terms

| Term | Meaning |
| --- | --- |
| Error | A condition, defined in this SEP, that causes a request to fail. |
| Protocol error | A JSON-RPC response with an `error` member. |
| Tool error | A `CallToolResult` with `isError: true`. |
| Error table | The table in section 3. Each row defines one error. |
| Retry class | What a client does after an error. Section 2 defines the classes. |
| Intermediary | An HTTP component between the client and the server, for example a proxy. |

### 2. Retry classes: what the client does next

Each error has one retry class. The retry class tells the client the next
action.

| Retry class | Meaning | Client action |
| --- | --- | --- |
| `Never` | The same request will fail again. | Do not send the same request again. Change the request or show the error. |
| `AfterDelay` | The same request can succeed later. | Wait. Then send the same request again. |
| `Unknown` | The server does not know if a second attempt can succeed. | Send the request again only if the operation is safe to do two times. |

If the server gives a delay (`retryAfterMs`, section 7), the client SHOULD
wait for that delay.

A client MUST increase the delay after each new attempt. A client MUST set a
maximum number of attempts.

### 3. Error table

A server MUST send the code from this table for each error. On Streamable
HTTP, a server MUST send the HTTP status from this table.

| Name | JSON-RPC code | HTTP status | Retry class | Use this error when |
| --- | --- | --- | --- | --- |
| `ParseError` | `-32700` | `400` | `Never` | The server cannot parse the message as JSON. |
| `InvalidRequest` | `-32600` | `400` | `Never` | The message is JSON, but it is not a correct JSON-RPC request. |
| `MethodNotFound` | `-32601` | `404` | `Never` | The server does not support the method. This status is not new. |
| `InvalidParams` | `-32602` | `200` | `Never` | The params do not match the request schema. Or, the named tool, prompt, or resource does not exist. |
| `InternalError` | `-32603` | `500` | `Unknown` | The server failed, and the client did not cause the failure. |
| `HeaderMismatch` | `-32020` | `400` | `Never` | The HTTP headers do not match the request body. This code and status are not new. |
| `MissingRequiredClientCapability` | `-32021` | `400` | `Never` | The request needs a client capability that the client did not declare. This code and status are not new. |
| `UnsupportedProtocolVersion` | `-32022` | `400` | `Never` | The server does not support the protocol version of the request. This code and status are not new. |
| `RateLimited` (new) | `-32023` | `429` | `AfterDelay` | The client sent too many requests in a period of time. |
| `Unavailable` (new) | `-32024` | `503` | `AfterDelay` | The server cannot do work at this time, for example during startup. |
| `RequestTooLarge` (new) | `-32025` | `413` | `Never` | The request is larger than the maximum size of the server. |

The HTTP status column has these rules:

- A `4xx` or `5xx` status tells that the error applies to the full HTTP
  request. Intermediaries can read the status, and they do not have to parse
  the body.
- The status `200` tells that the server accepted the HTTP request. Only the
  parameters of the MCP request are not correct. The JSON-RPC error tells the
  client the problem.
- For each status in the table, a server MUST put a JSON-RPC error response in
  the body.
- A server can find an error after it sends the HTTP status, for example in a
  stream of server-sent events. In this condition, the server MUST send only
  the JSON-RPC error.

If no row matches an error, the server MUST obey these rules:

1. If the client caused the error, the server MUST send `InvalidRequest`.
2. For all other errors, the server MUST send `InternalError`.

### 4. Protocol error or tool error: did the tool start?

A server MUST use one test to select the type of error: did the tool start?

If the server cannot identify the operation, the server MUST send a protocol
error. If the server cannot start the operation, the server MUST send a
protocol error. Examples:

- The JSON-RPC message is not correct.
- The method is not known.
- The tool name is not known.
- The request does not match the `CallToolRequest` schema.
- The server failed before the tool started.

If the tool started, and the model can correct the error, the server MUST send
a tool error. Examples:

- The arguments do not match the `inputSchema` of the tool.
- A value is out of range.
- A service that the tool calls returned an error.

If the server failed while the tool ran, and the model cannot correct the
error, the server MUST send an `InternalError` protocol error.

### 5. Transport rules

#### Streamable HTTP

1. The server MUST send the HTTP status from the error table.
2. The server MUST put the JSON-RPC error response in the body.
3. The JSON-RPC error response MUST have the code from the error table.
4. For the `AfterDelay` retry class, the server SHOULD send a `Retry-After`
   header.
5. If the server sends `Retry-After`, the server MUST also send `retryAfterMs`
   in `error.data`. The two values MUST match. Section 7 defines
   `retryAfterMs`.

#### STDIO

1. The server MUST send the JSON-RPC error response.
2. The JSON-RPC error response MUST have the code from the error table.

STDIO has no HTTP status.

#### Other transports

If a transport carries HTTP, it MUST obey the Streamable HTTP rules. All
other transports MUST obey the STDIO rules.

### 6. What a client does with an HTTP error status that has no JSON-RPC error

An intermediary can send an HTTP error status without a JSON-RPC error. If a
client receives this type of response, the client MUST use this table:

| HTTP status | Error |
| --- | --- |
| `400` | `InvalidRequest` |
| `413` | `RequestTooLarge` |
| `429` | `RateLimited` |
| `500` | `InternalError` |
| `502`, `503`, `504` | `Unavailable` |
| Other `4xx` statuses | `InvalidRequest` |
| Other `5xx` statuses | `InternalError` |

Other parts of the specification define the statuses `401`, `403`, and `404`.
Examples are the Authorization specification and the rules for legacy HTTP+SSE
servers. For these statuses, the rules of those parts apply first.

### 7. The `error.data` member

- For the `AfterDelay` retry class, a server MAY send `error.data.retryAfterMs`.
- The value of `retryAfterMs` is a number of milliseconds. The value MUST be an
  integer that is zero or more.
- The client SHOULD wait for this number of milliseconds before it sends the
  request again.
- A client MUST ignore each member of `error.data` that it does not know.
- If the specification already defines `error.data` members for an error,
  those members do not change. An example is `supported` for
  `UnsupportedProtocolVersion`.
- If an implementation adds its own member, the name MUST start with a
  namespace that the implementation owns. An example is
  `"com.example/requestId"`.

### 8. The `error.message` member

- The `error.message` member is text for humans.
- A client MUST NOT use the text of `error.message` to make decisions.
- A server MAY translate `error.message` into a different language.
- A server MUST NOT change `code` or `error.data` because of the language.

### 9. New codes

- The MCP specification adds new codes in sequence, from the range `-32020` to
  `-32099`.
- Each new code MUST have a row in the error table.
- Extensions and implementations MUST NOT use codes from `-32768` to `-32000`
  for their own errors. The 2026-07-28 specification has the same rule.
- An implementation MUST NOT give a different meaning to a code from the error
  table.

## Rationale

### One table for all transports

One table gives one error the same code on all transports. A client can then
use the same logic for STDIO and for Streamable HTTP. A table is also easy to
test. The conformance suite can make one check for each row.

### HTTP statuses

This SEP keeps each HTTP status that the 2026-07-28 specification defines. It
adds statuses only for errors that the specification does not define. Examples
are a rate limit, a server that is not available, and a body that is too
large. HTTP components, for example load balancers and retry libraries, can
use these statuses.

This SEP sends `InvalidParams` with the status `200`. The server accepted the
HTTP request, and only the MCP parameters are not correct. Some HTTP libraries
and intermediaries can change or replace the body of a `4xx` response. With
the status `200`, the JSON-RPC error can go to the client without changes.

### Why arguments that do not match `inputSchema` are tool errors

The Tools specification tells clients to show tool errors to the model. If the
model sees the error, the model can correct its arguments. A protocol error
often stops the operation before the model sees the cause. The test "did the
tool start?" gives the model the most information.

### Alternatives

- **Only HTTP statuses, and no new JSON-RPC codes.** STDIO has no HTTP status.
  This alternative does not connect HTTP statuses to JSON-RPC codes.
- **A retry flag in each error response.** With a flag, each server can make a
  different decision for the same error. A retry class in the table gives one
  decision for each error. Intermediaries can also use the table.
- **A new code for each current error.** Many errors fit the current
  JSON-RPC codes. A new code is necessary only if clients must do a different
  action.

## Backward Compatibility

- The new codes `-32023`, `-32024`, and `-32025` apply only to the protocol
  revision that has this SEP.
- JSON-RPC permits codes that the receiver does not know. If an older client
  receives a new code, the client shows a general error.
- The rules for HTTP statuses can change the status of some errors. A server
  MUST apply these rules only if the negotiated revision has this SEP.
- Section 4 can change some protocol errors to tool errors. An example is
  arguments that do not match `inputSchema`. Some servers send
  `InvalidParams` for these arguments at this time. These servers must change.
- A server MUST apply section 4 only if the negotiated revision has this SEP.
- Section 6 changes only clients. It does not change servers.

## Security Implications

- `error.message` and `error.data` can show internal data, for example file
  paths. A server SHOULD NOT put internal data in errors.
- `retryAfterMs` and `Retry-After` can show the limits of a server. If a server
  keeps its limits private, it MAY omit these values.
- A server can send a very large `retryAfterMs` value. A client SHOULD set a
  maximum delay.
- An incorrect retry decision can cause too many requests. The rules in section
  2 decrease this risk.

## Reference Implementation

Not available at this time. The SEP process requires a prototype in two SDKs.
The plan is a prototype in the Go SDK and in one more SDK. Each row of the
error table will have a conformance check. Each MUST in the Specification
section will also have a conformance check.

## Open Questions

1. Must servers obey the HTTP status column, or is the column a
   recommendation?
2. Is `200` the correct status for `InvalidParams`? Or must the status be
   `400`?
3. Is `500` the correct status for `InternalError`? A server often finds an
   internal error after it starts a stream. Then the server cannot change the
   status.
4. Does MCP need more new codes? Examples are a timeout in the server and an
   operation that the client cancels.
5. Must the specification define a structure for all of `error.data`? Or must
   it define only `retryAfterMs`?
