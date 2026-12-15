# Problem Statement: Required Capabilities

- **Status:** Draft
- **Author:** [@gjz22](https://github.com/gjz22)

A tool's capability requirements are invisible until the call fails.

Since SEP-2575, a client declares its capabilities per request. The `tools/list`
request that decides what the model sees says nothing about what a later
`tools/call` will support. As a result, a tool that needs elicitation or the
tasks extension shows up for every client and fails at call time with `-32021`.
This SEP adds the tool's requirements to the list.

An interactive version of this problem statement, with a sequence diagram you
can switch between scenarios, is in
[required-capabilities-explainer.html](required-capabilities-explainer.html).

## Scenarios

### Login-gated deploy

Assume `deploy_to_production` prompts the user to log in through elicitation and
has no fallback login flow. `list_deployments` needs no login, so it works
everywhere.

```mermaid
sequenceDiagram
    autonumber
    participant Model
    participant Client as Client / harness
    participant Server
    Client->>Server: tools/list
    Server->>Client: deploy_to_production, list_deployments
    Client->>Model: Both tools offered
    Model->>Client: Call deploy_to_production
    Client->>Server: tools/call deploy_to_production
    Server--xClient: -32021 missing capability
    Note over Client: Harness improvises mid-turn
```

1. **`tools/list`** (capabilities here describe `tools/list` only). The client
   asks for tools. Under SEP-2575, the capabilities on this request describe
   **this request**, not later calls.
2. **`deploy_to_production`, `list_deployments`** (nothing says
   `deploy_to_production` needs elicitation). The server returns every tool.
   Neither side knows this client can't run **`deploy_to_production`**.
3. **Both tools offered** (the model plans around what it sees). The harness
   puts both tools in the model's context.
4. **Call `deploy_to_production`** (tokens spent choosing it and writing its
   arguments). The model commits to the tool. The tokens and latency of this LLM
   call produce a call that can never succeed.
5. **`tools/call deploy_to_production`** (`clientCapabilities` lack
   elicitation). Only now does a request carry the capabilities that matter, and
   they don't include **elicitation**.
6. **`-32021` missing capability** (`requiredCapabilities`: elicitation). The
   server fails fast, as the core spec requires. This is a protocol error, not a
   tool result.
7. **Harness improvises mid-turn:** surface jargon, hand the error to the model,
   or drop the call. The failure arrives mid-conversation, and none of the
   options is good.

### Incident root cause

Assume root-cause analysis takes a long time, so `root_cause_analyze_incident`
only runs as a task (tasks extension). `get_incident` works everywhere.

```mermaid
sequenceDiagram
    autonumber
    participant Model
    participant Client as Client / harness
    participant Server
    Client->>Server: tools/list
    Server->>Client: root_cause_analyze_incident, get_incident
    Client->>Model: Both tools offered
    Model->>Client: Plan: get_incident, then root_cause_analyze_incident
    Client->>Server: tools/call root_cause_analyze_incident
    Server--xClient: -32021 missing capability
    Note over Client: Harness improvises mid-turn
```

1. **`tools/list`** (capabilities here describe `tools/list` only). The client
   asks for tools. Under SEP-2575, the capabilities on this request describe
   **this request**, not later calls.
2. **`root_cause_analyze_incident`, `get_incident`** (nothing says
   `root_cause_analyze_incident` needs the tasks extension). The server returns
   every tool. Neither side knows this client can't run
   **`root_cause_analyze_incident`**.
3. **Both tools offered** (the model plans around what it sees). The harness
   puts both tools in the model's context.
4. **Plan: `get_incident`, then `root_cause_analyze_incident`** (step 1 runs and
   spends turns; step 2 hits the wall). The model commits to the tool. The
   tokens and latency of this LLM call produce a call that can never succeed.
5. **`tools/call root_cause_analyze_incident`** (`clientCapabilities` lack the
   tasks extension). Only now does a request carry the capabilities that matter,
   and they don't include **the tasks extension**.
6. **`-32021` missing capability** (`requiredCapabilities`: the tasks
   extension). The server fails fast, as the core spec requires. This is a
   protocol error, not a tool result.
7. **Harness improvises mid-turn:** surface jargon, hand the error to the model,
   or drop the call. The failure arrives mid-conversation, and none of the
   options is good.

## The request that shapes the plan is not the request that needs the capability

Under SEP-2575, client capabilities travel on each request as
`io.modelcontextprotocol/clientCapabilities`, scoped to "this request." The
capabilities on one request say nothing about another.

So `tools/list` carries nothing about what `tools/call` will support, and the
tool list carries nothing about what each tool requires.

Only **hard** requirements cause trouble. A **hybrid** tool, one that uses
elicitation if the call declares it and otherwise falls back (for example, by
returning a login URL), already works with per-request capabilities.

### Each request speaks only for itself

| Request      | Capabilities           | Decides               |
| ------------ | ---------------------- | --------------------- |
| `tools/list` | none relevant          | what the model sees   |
| `tools/call` | whatever this call has | whether the tool runs |

The server can't tell from `tools/list` what the call will support. The client
can't tell from the list which tools need what.

## Improvising mid-turn has no good outcome

When `-32021` arrives, the turn is already underway. Every option the harness
has costs something, and the costs get worse the longer a client runs.

### Baseline: wasted tokens and latency

The LLM call that picked the tool and wrote its arguments produced a call that
could never succeed. In a multi-step plan, every step before the failing one is
wasted too.

### Worse: no clean recovery

- **Pass the error on.** `-32021` is a protocol error, not a tool result, and
  the spec only says a client _may_ show it to the model. The model or the user
  sees capability jargon in whatever form the harness invents.
- **Start over without the tool.** The model re-plans, and everything spent so
  far is paid again.
- **Drop the call silently.** The model believes the step happened.

### Worst: ad hoc memory nobody can undo

To avoid failing again, a harness starts keeping its own list of tools it can't
call.

- Nothing tells it when to remove an entry, whether the author drops the
  requirement or the client gains the capability.
- Does it retry after every `ttlMs`? What if the server sets no TTL?
- Each client invents its own rules, so the same server behaves differently from
  client to client.

## If the protocol stays silent, implementers fill the gap themselves

Clients and servers will solve this anyway, outside the spec, in ways that don't
interoperate.

### Treating `tools/list` capabilities as a promise for `tools/call`

A client declares `elicitation` on `tools/list` and the server filters on it.
That isn't what the spec says: capabilities are "relevant to this request." The
server can't verify that the later call will match, and it breaks for a client
whose capabilities differ from request to request.

### Inventing private `_meta` fields

Vendors add their own requirement annotations or request hints for filtering.
These don't interoperate, servers end up supporting several of them, and each
may have to change as the protocol evolves.

Either way, the ecosystem converges on conventions with no interoperability
guarantee. A standard mechanism gives everyone one target instead.

## Definition Tags: every factor a tool list varies on multiplies the tags

[Definition Tags](https://github.com/modelcontextprotocol/transports-wg/pull/57)
(#57, Shaun Smith) is a separate proposal, and it applies however this problem
is solved. A tag names one version of a server's tool list.

Client capabilities could become one more factor the list varies on. How this
problem is handled decides whether they do, and so how many tags a server ends
up with.

### What a tag is

- An opaque string on the `tools/list` result, next to `ttlMs` and `cacheScope`.
  It covers the complete list the caller can see.
- The client echoes it as `knownTags` on `tools/call`. The server can ignore it,
  honor it, honor it and signal `staleTags`, or reject the call as stale.
- The server MUST compute it with the same "authorization and tool-selection
  context" it used to build the list.

### What makes a tool list vary

| Factor                                                                                              | Does the list vary on it?                                                                                                                         | Effect on tags                                                                                                                      |
| --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Deployment or configuration                                                                         | Yes, over time                                                                                                                                    | A new tag per change. This is what tags are built for.                                                                              |
| Authorization (which user)                                                                          | Often: servers filter tools per user                                                                                                              | One tag per distinct set of visible tools                                                                                           |
| Language ([SEP-2792](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2792), open) | When titles and descriptions are translated                                                                                                       | One tag per language                                                                                                                |
| Protocol version                                                                                    | Yes: the version on each request sets which fields a tool definition can carry, and whether tools that rely on newer protocol features are listed | One tag per supported version whose list differs                                                                                    |
| Client capabilities                                                                                 | Depends on how this problem is handled                                                                                                            | If the server shapes the list by capability: one tag per capability set, multiplied by every factor above. If not: no new versions. |

### How it multiplies (hypothetical server mid-rollout)

**4 tags:** 2 deployments × 2 permission levels.

| Deployment | admin | member |
| ---------- | ----- | ------ |
| v1         | tag   | tag    |
| v2         | tag   | tag    |

**12 tags:** × 3 capability sets: none, elicitation, elicitation + tasks.

| Deployment · role | no caps | elicitation | elicit + tasks |
| ----------------- | ------- | ----------- | -------------- |
| v1 · admin        | tag     | tag         | tag            |
| v1 · member       | tag     | tag         | tag            |
| v2 · admin        | tag     | tag         | tag            |
| v2 · member       | tag     | tag         | tag            |

### Why more tags is a cost

**Servers that honor old tags hold more versions.** A server keeping old
definitions alive, to finish a rollout or let a task complete, has to keep every
old variant, not one old list.

**Checking a tag needs a context.** On `tools/call`, the server compares the
client's tag with the current one for the same context. If capabilities are part
of that context, which ones count: the call's, or the ones sent on the earlier
`tools/list`? If they differ, the tag never matches, and the client is told to
refresh even though nothing changed.

## Sources

- [transports-wg #31, Required Capabilities for Tools](https://github.com/modelcontextprotocol/transports-wg/pull/31)
  (with its tool-list variance analysis)
- [transports-wg #57, Definition Tags](https://github.com/modelcontextprotocol/transports-wg/pull/57)
- [SEP-2575](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2575)
- [SEP-2549](https://modelcontextprotocol.io/seps/2549-TTL-for-list-results)

Field names such as `requiredCapabilities`, `knownTags`, and `staleTags` are
draft spellings. The wire layout is still open.
