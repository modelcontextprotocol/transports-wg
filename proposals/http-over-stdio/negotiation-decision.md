# Negotiating HTTP/2 over STDIO

## Overview

Today, users pick between `stdio` and `streamable-http` in their client configuration.
On `stdio`, legacy STDIO sends newline-delimited JSON-RPC over `stdin` and `stdout`
pipes, while HTTP/2 over STDIO will send cleartext HTTP/2 frames instead.

Because the two wire formats are incompatible, both sides need to agree on framing
before exchanging MCP traffic. In HTTP/2, the client starts by sending a 24-byte
connection preface. A legacy STDIO server cannot parse those bytes as JSON-RPC. Once the
client sends that preface, neither side can recover to legacy STDIO on the same
connection.

[Transports WG PR #55](https://github.com/modelcontextprotocol/transports-wg/pull/55)
explored early ways to solve this problem. That leaves two choices: keep `stdio` and
negotiate framing at startup (Option 1), or select a new `stdio-v2` transport in client
configuration (Option 2).

## Option 1: Negotiate during startup over `stdio`

With Option 1, `stdio` stays the only local transport in client configuration. The
client and server negotiate protocol version when the connection starts. Compatible
peers can then upgrade to HTTP/2 over STDIO on the same pipes without asking users to
touch their configurations.

**Pros**

- Existing `stdio` configurations keep working with no manual edits.
- Compatible clients and servers adopt HTTP/2 over STDIO automatically on the same
  pipes, without restarting the server.
- Keeping a single local transport (`stdio`) avoids adding a third transport to clients
  and SDKs and leaves a clear path to deprecate legacy STDIO later.

**Cons**

- Startup negotiation adds protocol and parser complexity on top of the existing
  stateful-to-stateless MCP handshake. Clients and servers must detect incoming framing,
  preserve buffered bytes during the switch, and handle incompatible peers.
- Probing adds a round trip at startup for multi-version clients. If a legacy server
  exits during fallback, the client may have to restart the process. Restarting adds
  latency and could repeat startup side effects.

## Option 2: Select `stdio-v2` through user configuration

With Option 2, MCP adds a new `stdio-v2` transport alongside `stdio`. Users follow a
server's documentation to choose `stdio-v2` in their client configuration, and the
client speaks HTTP/2 over STDIO from the first byte.

Moving agreement into configuration avoids any startup handshake. Even so, the client's
transport setting does not tell the server process which mode to run. A dual-mode server
would still need a CLI flag, an environment variable, or a separate launch command to
start in HTTP/2 mode.

**Pros**

- Both sides know which framing to expect before launch, so the client always sends the
  HTTP/2 connection preface immediately with no startup probe.
- Implementations avoid mid-connection framing switches and parser handoffs. If the
  client and server disagree, startup fails as a configuration error.
- Existing `stdio` configurations stay on legacy STDIO until a user explicitly changes
  them.

**Cons**

- Users have to update client configurations and server launch commands to migrate, so
  compatible installations never upgrade automatically.
- Pointing a `stdio-v2` configuration at a legacy STDIO server fails instead of
  reverting to legacy STDIO.
- Clients and SDKs have to support three transports (`stdio`, `stdio-v2`, and
  `streamable-http`) during the transition, which makes retiring legacy STDIO harder.
- Dual-mode servers still need an unspecified launch mechanism to start in HTTP/2 mode.

## Recommended decision

The Transport WG voted to keep Option 1: keep `stdio` and negotiate HTTP/2 over STDIO
during startup.

Automatic migration is worth the extra startup logic. Asking users to edit
configurations from `stdio` to `stdio-v2` slows adoption, creates broken configurations
against older servers, and keeps legacy STDIO around much longer. Option 1 upgrades
existing `stdio` configurations automatically without restarting compatible servers and
avoids carrying a third transport across the ecosystem. It also lets HTTP/2-only clients
connect directly.

This decision does not deprecate legacy STDIO immediately, but it creates a clear
deprecation path once adoption grows. The specific startup handshake and wire rules live
in [Transports WG PR #66](https://github.com/modelcontextprotocol/transports-wg/pull/66)
and the
[HTTP/2 over STDIO SEP draft (PR #79)](https://github.com/modelcontextprotocol/transports-wg/pull/79).
