# Negotiate HTTP/2 over STDIO through Upgrade

This proposal builds on the [problem statement](problem-statement.md) and
[communication channel decision](communication-channel-decision.md).

When moving from **legacy STDIO** (newline-delimited JSON-RPC) to **HTTP/2 over STDIO**
(cleartext HTTP/2 over `stdin` and `stdout`), peers need to negotiate framing on the
`stdio` transport.

Inspired by [HTTP/1.1 Upgrade][upgrade], this design switches framing on the existing
subprocess pipes rather than adding a new `stdio-v2` transport name. Existing `stdio`
client configurations keep working without manual edits, and compatible servers switch
without restarting. The full HTTP/2 wire binding is separate work.

## Relevant versions of MCP

Negotiation bridges three MCP protocol revisions on `stdio`:

| Revision     | Framing on `stdio`                                                      |
| ------------ | ----------------------------------------------------------------------- |
| `2025-11-25` | Stateful legacy STDIO (`initialize` and `notifications/initialized`).   |
| `2026-07-28` | Stateless legacy STDIO (`server/discover` and per-request metadata).    |
| `2027-03-30` | Proposed stateless HTTP/2 over STDIO, with startup discovery supported. |

Wire messages always use full revision identifiers. When peers share more than one
revision, they pick the newest one: `2027-03-30`, then `2026-07-28`, then `2025-11-25`.

## Proposed design

A multi-version client starts by sending a `2026-07-28` `server/discover` request over
legacy STDIO (**bootstrap discovery**). If the server advertises `2027-03-30` in
`supportedVersions`, the client upgrades the same pipes to HTTP/2:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: server/discover (2026-07-28) over legacy STDIO
    S->>C: supportedVersions includes 2027-03-30
    Note over C,S: Client picks 2027-03-30
    C->>S: 24-byte HTTP/2 preface + SETTINGS
    S->>C: HTTP/2 SETTINGS
    Note over C,S: Both acknowledge SETTINGS and run MCP over HTTP/2 (2027-03-30)
```

There is no separate upgrade RPC. Once the server advertises `2027-03-30`, it must
accept the 24-byte [HTTP/2 preface][rfc9113-3.4], and sending that preface starts the
switch. Later HTTP/2 requests carry `2027-03-30` in [per-request metadata][versions].

The switch is one-way, because moving back from binary HTTP/2 frames to line-delimited
JSON-RPC would make framing ambiguous. Once the client writes any byte of the preface,
neither side returns to legacy STDIO on those pipes. The server only finishes flushing
legacy responses it already had in flight.

### Startup behavior for `2027-03-30`

These startup rules apply to servers and clients that implement the proposed
`2027-03-30` revision. During startup, a server must not write unsolicited bytes to
`stdout` before its first solicited response or `SETTINGS` frame. Diagnostics stay on
`stderr`.

#### Servers

Every server supporting `2027-03-30` (including a `2027-03-30`-only server) must accept
two startup inputs on `stdin`:

1. **Direct HTTP/2:** A 24-byte HTTP/2 preface starting at byte zero.
2. **Bootstrap discovery:** A legacy STDIO `server/discover` request using `2026-07-28`,
   even if the server does not serve ordinary `2026-07-28` requests. A `2027-03-30`-only
   server answers with `supportedVersions` declaring only `2027-03-30`.

Accepting bootstrap discovery lets multi-version clients probe safely and upgrade on the
same pipes. If a `2027-03-30`-only server receives any other legacy request (including
`initialize`), it returns [`UnsupportedProtocolVersionError`][version-error] (`-32022`).
The error lists its supported versions in `error.data.supported`, and the server does
not switch framing. A server supporting `2026-07-28` without `2025-11-25` rejects legacy
`initialize` with `-32022` the same way.

#### Clients

A `2027-03-30` client chooses its first message based on whether it also supports older
revisions:

- **`2027-03-30`-only clients** should skip discovery and send the 24-byte HTTP/2
  preface and `SETTINGS` directly. They enforce a bounded deadline for the server's
  complete initial `SETTINGS` frame. If non-HTTP/2 bytes arrive first, the client shuts
  down the subprocess and reports version incompatibility. If the deadline expires, it
  shuts down the subprocess and reports a startup timeout.
- **Multi-version clients** (supporting `2027-03-30` and an older revision) should probe
  each running server process with `2026-07-28` `server/discover` first. Sending the
  preface first would block same-pipe fallback to legacy STDIO, and cached results from
  earlier launches can be stale. If discovery finds no shared revision, the client shuts
  down the subprocess and reports version incompatibility.

### Switching safely

A clean parser handoff depends on four simple rules:

- **When to switch:** A client can switch at any time between messages, at a **message
  boundary** (byte zero, or right after a legacy message's trailing `LF` byte). That
  includes right after discovery or later during stateless `2026-07-28` exchanges.
  Clients must not send ordinary `2026-07-28` requests unless the server advertised
  `2026-07-28`.
- **Drain before sending the preface (client):** Before sending any preface byte, the
  client finishes reading all pending legacy responses. If legacy `subscriptions/listen`
  streams are open, the client sends `notifications/cancelled` for each and waits up to
  a bounded deadline for each closing response. If a stream is still open when that
  deadline expires, the client stays on legacy STDIO and does not send the preface.
- **Handoff and validation (server):** The server keeps accepting legacy JSON-RPC until
  the preface arrives. Before switching parsers, it flushes all pending legacy responses
  (including trailing `LF` bytes) and preserves any buffered or partial bytes. When
  buffered bytes could still match either JSON-RPC or the 24-byte preface, the server
  waits within a bounded read timeout for enough bytes to decide. It validates the full
  24-byte preface before sending `SETTINGS`.
- **Failure handling:** After sending the preface, the client waits up to a bounded
  deadline for the server's initial `SETTINGS` frame. Any invalid or truncated preface,
  unexpected EOF, or HTTP/2 startup failure ends the connection. The client shuts down
  the subprocess, and the server closes `stdout` and exits.

## Compatibility and `2025-11-25` fallback

The flowchart below contrasts the existing legacy STDIO handshake with the new HTTP/2
over STDIO path.

```mermaid
flowchart TD
    Start{"Client supports<br/>older revisions?"}

    subgraph Existing["Existing legacy STDIO (2026-07-28 / 2025-11-25)"]
        Discover["server/discover (2026-07-28)"] --> Outcome{"Outcome"}
        Outcome -->|"2026-07-28"| LegacyStateless["Stateless legacy STDIO<br/>(2026-07-28)"]
        Outcome -->|"2025-11-25, error, or timeout<br/>(if 2025-11-25 supported)"| Init["Fallback: initialize (2025-11-25)"]
        Init -->|"Success"| LegacyStateful["Stateful legacy STDIO<br/>(locked to 2025-11-25)"]
    end

    subgraph HTTP2["New: HTTP/2 over STDIO (2027-03-30)"]
        Preface["HTTP/2 handshake"] --> Active["HTTP/2 over STDIO<br/>(2027-03-30)"]
    end

    Fail["Shut down subprocess and report failure"]

    Start -->|"Yes"| Discover
    Start -->|"No (2027-03-30 only)"| Preface
    Outcome -->|"2027-03-30"| Preface
    LegacyStateless -.->|"Later upgrade"| Preface
    Outcome -->|"Modern error or incompatible"| Fail
    Init -->|"Error or timeout"| Fail
    Preface -->|"Invalid bytes or timeout"| Fail

    style Existing fill:transparent,stroke:#6b7280,stroke-dasharray:5 5
    style HTTP2 fill:transparent,stroke:#2563eb,stroke-width:2px
```

Common client and server combinations resolve as follows:

| Client supports                          | Server supports                          | Selected     | Outcome                                                 |
| ---------------------------------------- | ---------------------------------------- | ------------ | ------------------------------------------------------- |
| `2027-03-30`, `2026-07-28`, `2025-11-25` | `2027-03-30`, `2026-07-28`, `2025-11-25` | `2027-03-30` | Upgrade to HTTP/2 over STDIO after discovery.           |
| `2027-03-30`, `2026-07-28`, `2025-11-25` | `2027-03-30`                             | `2027-03-30` | Upgrade to HTTP/2 over STDIO after bootstrap discovery. |
| `2027-03-30`, `2026-07-28`, `2025-11-25` | `2026-07-28`, `2025-11-25`               | `2026-07-28` | Continue stateless legacy STDIO.                        |
| `2027-03-30`, `2026-07-28`, `2025-11-25` | `2025-11-25`                             | `2025-11-25` | Fall back to `initialize` and lock onto `2025-11-25`.   |
| `2025-11-25`                             | `2027-03-30`, `2026-07-28`, `2025-11-25` | `2025-11-25` | Send `initialize` directly and stay on `2025-11-25`.    |
| `2027-03-30`                             | `2027-03-30`                             | `2027-03-30` | Start HTTP/2 over STDIO directly at byte zero.          |
| `2027-03-30`                             | `2026-07-28`, `2025-11-25`               | None         | Shut down the subprocess and report incompatibility.    |
| `2025-11-25`                             | `2027-03-30`                             | None         | Server rejects `initialize` with `-32022`.              |

When `server/discover` fails or times out, multi-version clients delegate fallback to
`2026-07-28`'s [`stdio.mdx` Backward Compatibility][stdio-compat] rules. Reusing that
single-timeout fallback keeps HTTP/2 negotiation scoped to the preface switch. It avoids
adding overlapping startup RPC logic to every SDK.

- **Modern errors stop fallback:** On `-32022` (`UnsupportedProtocolVersionError`),
  `-32020`, or `MissingRequiredClientCapabilityError`, the server already speaks modern
  MCP. Clients do not fall back to `initialize`. They shut down the subprocess and
  report bootstrap incompatibility.
- **Other errors or timeout:** Clients supporting `2025-11-25` fall back to stateful
  `initialize`. They reuse the running process when possible, or restart it with bounded
  retries if the server exited. Clients without `2025-11-25` shut down the subprocess
  and report startup failure.
- **Lock-in on `2025-11-25`:** Once `initialize` returns a valid `InitializeResult`
  selecting `2025-11-25`, both peers stay on `2025-11-25` for the lifetime of the
  connection. The client must not send an HTTP/2 preface afterward, and the server
  treats unexpected preface bytes as a framing error instead of switching. Locking onto
  `2025-11-25` avoids undefined teardown between a stateful session and stateless
  `2027-03-30`.

## Phasing out negotiation in the future

Clients that support only `2027-03-30` skip bootstrap discovery and send the HTTP/2
preface directly at byte zero. Because `2027-03-30` servers accept that path from the
start, legacy STDIO and bootstrap discovery can enter MCP's formal deprecation timeline
once ecosystem adoption matures.

[stdio-compat]: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/046fa30efd374370afb87ef830bd788eac5f217e/docs/specification/draft/basic/transports/stdio.mdx#backward-compatibility
[versions]: https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning
[rfc9113-3.4]: https://www.rfc-editor.org/rfc/rfc9113.html#section-3.4
[version-error]: https://modelcontextprotocol.io/specification/2026-07-28/schema#unsupportedprotocolversionerror
[upgrade]: https://www.rfc-editor.org/rfc/rfc9110.html#section-7.8
