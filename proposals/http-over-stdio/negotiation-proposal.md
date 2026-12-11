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
| `2027-03-30` | Proposed stateless HTTP/2 over STDIO, negotiated via Upgrade.           |

Wire messages always use full revision identifiers. When peers share more than one
revision, they pick the newest one: `2027-03-30`, then `2026-07-28`, then `2025-11-25`.

## Proposed design

A multi-version client starts by sending a `2026-07-28` `server/discover` request over
legacy STDIO. If the server advertises `2027-03-30`, either in `supportedVersions` on a
`DiscoverResult` or in `error.data.supported` on `-32022`, the client upgrades the same
pipes to HTTP/2:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: server/discover (2026-07-28) over legacy STDIO
    S->>C: Advertises 2027-03-30 (DiscoverResult or -32022)
    Note over C,S: Client picks 2027-03-30
    C->>S: 24-byte HTTP/2 preface + SETTINGS
    S->>C: HTTP/2 SETTINGS
    Note over C,S: Both acknowledge SETTINGS and run MCP over HTTP/2 (2027-03-30)
```

A server supporting `2027-03-30` must accept the 24-byte [HTTP/2 preface][rfc9113-3.4]
at any time, either at startup or after a legacy JSON-RPC message. Sending that preface
starts the upgrade, and later HTTP/2 requests carry `2027-03-30` in
[per-request metadata][versions].

The upgrade is one-way. Once the client writes any byte of the preface, neither side
returns to legacy STDIO on those pipes. The server only finishes flushing legacy
responses it already had in flight. If the preface is invalid or HTTP/2 startup fails,
the client shuts down the subprocess, and the server closes `stdout` and exits.

### Startup behavior for `2027-03-30`

These startup rules apply to servers and clients that implement the proposed
`2027-03-30` revision. Before responding to the client, a server must stay silent on
`stdout`. All logs and diagnostics belong on `stderr`.

#### Servers

Every server supporting `2027-03-30` accepts a 24-byte HTTP/2 preface starting at byte
zero on `stdin`. How it responds to legacy STDIO requests depends on whether it also
supports older revisions:

- **`2027-03-30`-only servers:** Reject any legacy JSON-RPC request (including
  `server/discover` and `initialize`) with
  [`UnsupportedProtocolVersionError`][version-error] (`-32022`), listing `2027-03-30` in
  `error.data.supported`.
- **Multi-version servers (`2027-03-30` and earlier revisions):** Serve legacy STDIO
  requests for their supported older revisions and include `2027-03-30` in
  `supportedVersions` on `server/discover` (when `2026-07-28` is supported). Reject
  unsupported legacy requests (such as `initialize` when `2025-11-25` is unsupported)
  with `-32022`, listing all supported versions in `error.data.supported`.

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
  earlier launches can be stale. The client checks for `2027-03-30` in
  `supportedVersions` (on a successful response) or `error.data.supported` (on `-32022`).
  If no shared revision is found, it shuts down the subprocess and reports version
  incompatibility.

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
    Outcome -->|"2027-03-30 (result or -32022)"| Preface
    Outcome -->|"Incompatible or other modern error"| Fail
    Init -->|"Error or timeout"| Fail
    Preface -->|"Invalid bytes or timeout"| Fail

    style Existing fill:transparent,stroke:#6b7280,stroke-dasharray:5 5
    style HTTP2 fill:transparent,stroke:#2563eb,stroke-width:2px
```

Common client and server combinations resolve as follows:

| Client supports                          | Server supports                          | Selected     | Outcome                                                         |
| ---------------------------------------- | ---------------------------------------- | ------------ | --------------------------------------------------------------- |
| `2027-03-30`, `2026-07-28`, `2025-11-25` | `2027-03-30`, `2026-07-28`, `2025-11-25` | `2027-03-30` | Upgrade to HTTP/2 over STDIO after discovery.                   |
| `2027-03-30`, `2026-07-28`, `2025-11-25` | `2027-03-30`                             | `2027-03-30` | Server returns `-32022` with `2027-03-30`, and client upgrades. |
| `2027-03-30`, `2026-07-28`, `2025-11-25` | `2026-07-28`, `2025-11-25`               | `2026-07-28` | Continue stateless legacy STDIO.                                |
| `2027-03-30`, `2026-07-28`, `2025-11-25` | `2025-11-25`                             | `2025-11-25` | Fall back to `initialize` and lock onto `2025-11-25`.           |
| `2025-11-25`                             | `2027-03-30`, `2026-07-28`, `2025-11-25` | `2025-11-25` | Send `initialize` directly and stay on `2025-11-25`.            |
| `2027-03-30`                             | `2027-03-30`                             | `2027-03-30` | Start HTTP/2 over STDIO directly at byte zero.                  |
| `2027-03-30`                             | `2026-07-28`, `2025-11-25`               | None         | Shut down the subprocess and report incompatibility.            |
| `2026-07-28`                             | `2027-03-30`                             | None         | Server returns `-32022`, and client shuts down the subprocess.  |
| `2025-11-25`                             | `2027-03-30`                             | None         | Server rejects `initialize` with `-32022`.                      |

When `server/discover` fails or times out, multi-version clients follow `2026-07-28`'s
[`stdio.mdx` Backward Compatibility][stdio-compat] rules rather than adding new fallback
machinery. On `-32022`, clients check `error.data.supported` and upgrade to HTTP/2 if
`2027-03-30` is listed (and never fall back to `initialize`). If a connection falls back
to stateful `2025-11-25`, both peers stay on `2025-11-25` for the lifetime of the
connection.

## Phasing out negotiation in the future

Clients that support only `2027-03-30` skip legacy discovery and send the HTTP/2
preface directly at byte zero. Because `2027-03-30` servers accept that path from the
start, legacy STDIO and the startup `-32022` probe response can enter MCP's formal
deprecation timeline once ecosystem adoption matures.

[stdio-compat]: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/046fa30efd374370afb87ef830bd788eac5f217e/docs/specification/draft/basic/transports/stdio.mdx#backward-compatibility
[versions]: https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning
[rfc9113-3.4]: https://www.rfc-editor.org/rfc/rfc9113.html#section-3.4
[version-error]: https://modelcontextprotocol.io/specification/2026-07-28/schema#unsupportedprotocolversionerror
[upgrade]: https://www.rfc-editor.org/rfc/rfc9110.html#section-7.8
