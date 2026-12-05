+++
title = "Agent Traffic Is Traffic: What Zentinel Does for MCP, A2A and LLMs Today"
description = "An agent calling a tool, an agent talking to another agent, a prompt billed by the token: all three cross the proxy. Zentinel now authorizes MCP callers tool by tool, holds the upstream credentials so agents never see them, writes an audit event for every tool call, gives A2A the same policy as MCP, and limits LLM traffic in tokens per tenant with failover between providers. Here is what works today, why it stays small, and what we are still deciding."
date = 2026-12-05
draft = false
[taxonomies]
tags = ["agentic", "mcp", "a2a", "inference", "llm", "security"]
+++

More and more of the requests that cross a reverse proxy were not written by a
person. An agent calls a tool over the Model Context Protocol. Two agents
negotiate a task over Agent2Agent. An application sends a prompt to a model and
pays for it by the token. Each of these runs over HTTP, and each passes through
the same point in the network: the proxy in front of the servers that answer.

That point is where Zentinel lives, and it is the one place where every one of
those calls can be checked, counted, limited and recorded without changing the
agents or the servers behind them. In September we wrote that Zentinel had
[started treating agentic protocols as first-class traffic](@/blog/the-gateway-for-agentic-protocols.md).
Since then the list of things it could not do yet has been worked through,
item by item, in the open in
[zentinel#798](https://github.com/zentinelproxy/zentinel/issues/798). This post
is the result: what you can run today, and what is still on the table.

## MCP: from guarding a server to governing who may call what

A tool call is not like a page view. One call returns a cached string, the next
runs a query against your warehouse. Zentinel understands MCP well enough to
treat them differently.

**It decides from the body.** MCP copies the method and tool name into headers
so intermediaries can route on them. A gateway that trusts those headers
enforces policy on what a client *says* it is calling. Zentinel reads the call
from the body, and refuses a request whose headers disagree with it
([why that matters](@/blog/header-says-read-body-says-delete.md)).

**It knows who is calling.** An MCP route can be an OAuth protected resource. It
publishes its metadata (RFC 9728), answers a request without a token with a
proper challenge, and accepts only access tokens signed by your authorization
server and issued for that route. Then it applies **grants**: by scope, by
client or by subject, each with its own methods and tools. Here a token with
`mcp:read` may list tools, `mcp:call` may also use `search` and `fetch`, and
only `ops:deploy` may deploy.

```kdl
mcp {
    authorization {
        resource "https://tools.example.com/mcp"
        authorization-server "https://auth.example.com"
        jwks-uri "https://auth.example.com/.well-known/jwks.json"
        scopes-supported "mcp:read" "mcp:call" "ops:deploy"
    }
    grant scope="mcp:read" { methods { allow "tools/list"; } }
    grant scope="mcp:call" { tools { allow "search" "fetch"; } }
    grant scope="ops:deploy" { tools { allow "deploy"; } }
}
```

A caller sees only the tools its grants allow: `tools/list` is cut down per
caller, not just per route, so an agent is never shown a tool it may not call. A
call outside its grants gets `403` with an `insufficient_scope` challenge that
names the scope that would allow it.

**Agents never hold your upstream keys.** The proxy can attach the credential an
upstream MCP server needs: a static token from the environment or a file, or
tokens it fetches itself from your authorization server with the OAuth client
credentials grant, cached and renewed before they expire. The client's own
`Authorization` header is never passed upstream. The key to your GitHub or
database MCP server lives in one place, and it is not inside the agent.

**Every tool call leaves a record.** With an audit log configured, each
`tools/call`, `resources/read` and `prompts/get` is written as one event: the
route, the upstream, the tool as the client named it and as the server knows it,
the caller's identity, the decision (allowed, denied, rate limited, refused by an
agent, out of scope) and the status the client got. Arguments and results are
never written. If you want to correlate, add their size or a SHA-256 hash.

**Many servers, one endpoint.** Several MCP servers can sit behind one route,
their tools prefixed so they cannot collide (`docs.search`,
`warehouse.query`). The gateway speaks every protocol revision clients use, from
`2025-03-26` to `2026-07-28`, and talks to each server in the revision that
server agreed to. On a route with authorization, sessions are bound to the
caller they were issued to. A failed server drops out of the merged listing without taking the others down, and tool
calls count towards each server's circuit breaker like any other request.

Underneath all of that, the basics from September still apply: tool allow and
deny lists, rate limits keyed on the tool (`client-ip-and-mcp-tool`), metrics per
tool, health checks that speak MCP rather than just opening a port, and tool
calls sent through the route's [agents](/#agents) before the server sees them.

## A2A: the same policy for agents talking to agents

Agent2Agent carries its method only in the body, so there is nothing to spoof:
Zentinel reads it directly. A2A routes now have what MCP routes have:

- method allow and deny lists, and a choice of whether unknown methods pass
  while the protocol is young;
- rate limits keyed on the method (`client-ip-and-a2a-method`);
- `zentinel_a2a_calls_total` by route, method and decision;
- the agent card can advertise the proxy's URL instead of the agent's, and
  capabilities the route refuses are turned off in it, so a peer is not told
  it can do something it cannot;
- a health check that reads the agent card and can require the skills you
  expect.

## LLM requests: limits in the unit you are billed in

Counting requests says little about an API billed by the token. On an inference
route Zentinel estimates a request's tokens from the prompt before it is sent,
corrects the count with the usage the provider reports (OpenAI and Anthropic
formats, plain and streamed), and applies limits in tokens.

```kdl
inference {
    provider "openai"
    rate-limit {
        tokens-per-minute 100000
        key "header:x-api-key"
    }
    budget {
        limit 10000000
        period "monthly"
        key "header:x-api-key"
        missing-key "reject"
    }
}
```

- **Per tenant, not per address.** Limits and budgets can be keyed on an API key
  or tenant header. Its value is hashed before it is used as a key or logged.
- **Budgets** per hour, day or month, with carry-over if you want it.
- **Cost** per model from prices you set, exported as metrics.
- **Routing by model**, from a header or the body's `model`.
- **Failover between providers.** When the primary refuses a connection, times
  out, answers with a status you list, or has no healthy target, the request goes
  to the next provider, with the model name mapped to what that provider calls
  it, before any of the response reaches the client. Least-tokens balancing
  sends a request to the target with the fewest tokens queued, rather than
  counting requests.
- **Prompt and PII checks before the provider**, through a guardrail agent. A
  prompt flagged as an injection attempt, or one carrying personal data, is
  refused before it reaches the provider.

Every one of these has an end-to-end test that proves it takes effect. That
sentence would be odd anywhere else. It is here because in November we found two
inference settings that were accepted in configuration and did nothing, and we
would rather tell you we fixed that than have you find out.

## Why it stays small

Most products that call themselves AI gateways grow by absorbing things. A
translation layer here, a semantic cache there, a dashboard, a model catalogue.
Zentinel has a [manifesto](@/manifesto.md) that argues against exactly that, and
the agentic work follows it.

**The core decides; agents judge.** Whether a call may be made (who is calling,
which tool, how many tokens) is decided in the proxy, with bounded memory,
explicit limits and a clear failure for each case. Whether its *contents* are
safe is a different question, answered outside the dataplane by an agent: a
separate process with its own timeout and its own failure mode. A slow or
crashed content check cannot take the proxy down, and you choose per route
whether its failure blocks the request or lets it through.

**Nothing is inferred from what a client claims.** The tool, the method and the
model come from the body, not from headers a client controls. Attacker-supplied
names are reduced to what the route's own configuration knows before they reach
a metric label, so a client calling random tool names cannot flood your metrics.

**Secrets stay out of logs, audit events and the config endpoint.** Tokens,
client secrets and session ids are never written. Tenant keys are hashed. The
audit trail records what happened, not what was said.

**Gaps are written down.** The [agentic page](@/agentic.md) has a table of what
Zentinel does not do yet, with an issue for each row. When a setting is parsed
but not applied, we say so at load and in the changelog.

## What is next

Some of what remains is straightforward work. Some of it is a real decision
about what a proxy should be, and we are making those decisions in public.

**In the AI gateway agent.** PII can be blocked or logged today. Redacting it,
replacing the personal data and letting the rest of the prompt through, is the
missing third option
([ai-gateway#8](https://github.com/zentinelproxy/zentinel-agent-ai-gateway/issues/8)).
We are also tightening how the agent treats a body it cannot read as an AI
request, so that its route's failure mode decides rather than the agent
([ai-gateway#10](https://github.com/zentinelproxy/zentinel-agent-ai-gateway/issues/10)).

**Under discussion: provider translation, virtual keys and response caching**
([#797](https://github.com/zentinelproxy/zentinel/issues/797)). These are the
features that usually define an AI gateway. The question for each is not whether
it is useful (it is) but where it belongs:

- *Virtual keys*, gateway-issued keys mapped to a tenant, a budget and an
  upstream credential, so a client never holds a provider key. This builds on
  things the core already does (per-tenant budgets, proxy-held credentials for
  MCP), which makes it a candidate for the core and the control plane.
- *Exact-match response caching* is cheap and bounded. *Semantic caching* needs
  embeddings, a vector store and judgement about when two prompts are "the
  same". That is a different product, and it does not belong in a proxy.
- *Provider translation*, one client API served by any provider including tool
  calls and streaming, is large and changes every month. If we do it, it belongs
  in an agent or a separate component that can move at that speed without taking
  the proxy's stability with it.

**Under discussion: serving MCP, not just guarding it**
([#443](https://github.com/zentinelproxy/zentinel/issues/443)). Most context
worth giving an agent is not an MCP server yet: a filesystem, a SQL database, a
search index, an internal API. Today each needs a bespoke server, usually an
unguarded process with broad credentials. The proposal is a config-declared MCP
server whose tools and resources come from pluggable sources, with Zentinel's MCP
policy applied from the first request. Serving inverts what a proxy does, so it
would run as an agent or a separate mode, not in the request path.

If you run agent traffic, or plan to, these are the issues where your use case
changes the answer. Tell us there. And if what you need is already in the list
above, the [agentic configuration reference](https://docs.zentinelproxy.io/configuration/agentic/)
is where to start.
