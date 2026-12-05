+++
title = "Agent and model traffic"
description = "Zentinel as the transit point for agentic traffic: policy, limits and metrics for MCP tool calls, A2A methods and LLM requests, with the same bounded, explicit behaviour as the rest of the proxy. What works today, and what does not yet."
template = "page.html"
updated = 2026-12-05
+++

More and more of the traffic that crosses a proxy is not a browser asking for a page. It is an agent calling a tool, an agent talking to another agent, or an application sending a prompt that is billed by the token. All three run over HTTP, and all three pass through the same place: the proxy in front of the servers that answer them.

That makes the proxy the transit point for agent traffic, and the one place where every call can be checked, counted and limited without changing the agents or the servers. Zentinel treats these protocols as first-class traffic. It reads what is being invoked, applies the route's policy, and measures it in the protocol's own terms: tools, methods and tokens, not just requests.

This page says what Zentinel does with that traffic today, and, as plainly, [what it does not do yet](#what-it-does-not-do-yet).

## MCP: tool calls

The [Model Context Protocol](https://modelcontextprotocol.io/) is how agents call tools. Zentinel sits in front of one MCP server or several and, for each request:

- **accepts the protocol revisions clients speak.** `2025-03-26`, `2025-06-18`, `2025-11-25` and `2026-07-28` (and a request without the version header, which the specification says to take as `2025-03-26`) all get the same policy. Set `require-validated-version #true` to accept only `2026-07-28` and later.
- **decides from the body.** MCP mirrors the method and tool name into HTTP headers so that intermediaries can route on them. A gateway that trusts those headers enforces policy on what the client *says* it is calling. Zentinel resolves the call from the body and refuses a request whose headers disagree ([why this matters](@/blog/header-says-read-body-says-delete.md)).
- **allows or denies methods and tools** per route, and cuts `tools/list` down to what the route permits, so an agent is not shown a tool it may not call.
- **rate-limits per tool**, with the tool as part of the key (`client-ip-and-mcp-tool`), and exports **metrics per tool**.
- **sends tool calls to the route's [agents](/#agents)** (a WAF, a content scanner, your own) before the server sees them.
- **health-checks the server in MCP**, not just its TCP port.
- **knows who is calling.** A route can be an OAuth protected resource (RFC 9728) that accepts only access tokens from your authorization server, with **grants** by scope, client or subject, each with its own methods and tools. A caller's `tools/list` shows only what its grants allow.
- **holds the upstream credentials.** A static token, or tokens the proxy fetches itself with the OAuth client credentials grant, is sent to the upstream MCP server; the client's own `Authorization` header never is.
- **writes an audit event for every tool call**: the caller, the tool, the decision and the status, never the arguments or the result.
- **presents several servers as one endpoint.** Tools get a declared prefix, the merged `tools/list` shows them side by side, and each call goes to the server that owns the tool.

```kdl
route "mcp" {
    matches { path-prefix "/mcp" }
    upstream "docs"

    mcp {
        upstreams {
            upstream "docs" prefix="docs"
            upstream "warehouse" prefix="warehouse" path="/mcp"
        }
        session-key "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"

        tools {
            deny "warehouse.execute_sql"
        }
    }
}
```

A client sees `docs.search` and `warehouse.query` in one list, from two servers. If one server is down, its tools drop out of the listing; the other server is unaffected. Policy, per-tool limits and agents apply to every call exactly as on a route with one server (since 26.11_11; see [GHSA-22x2-x9p8-m3q4](https://github.com/zentinelproxy/zentinel/security/advisories/GHSA-22x2-x9p8-m3q4) for earlier versions).

Reference: [agentic configuration](https://docs.zentinelproxy.io/configuration/agentic/).

## A2A: agents talking to agents

[Agent2Agent](https://a2a-protocol.org/) carries its method only in the request body, so there are no headers to spoof and policy reads the body directly:

```kdl
route "a2a" {
    matches { path-prefix "/a2a" }
    upstream "agent"

    a2a {
        methods {
            allow "GetTask" "ListTasks"
            deny "CancelTask"
        }
    }
}
```

A2A routes have the same tools as MCP routes: rate limits keyed on the method (`client-ip-and-a2a-method`), metrics per method, an agent card that advertises the proxy's URL and turns off capabilities the route refuses, and a health check that reads the agent card. Unknown methods are allowed by default, because the protocol is young and a proxy that refuses every method newer than itself gets in the way of upgrading the agents behind it. Set `unknown-methods "deny"` where you would rather fail closed.

## LLM requests: tokens, not requests

A rate limit that counts requests says little about an API billed by the token. On a route with `service-type "inference"`, Zentinel estimates a request's tokens from its prompt before it is sent, corrects the count with the usage the provider reports (OpenAI and Anthropic formats, JSON and streamed responses), and applies limits in those units:

```kdl
route "openai-chat" {
    matches {
        path-prefix "/v1/chat/completions"
        method "POST"
    }
    upstream "openai"
    service-type "inference"

    inference {
        provider "openai"
        rate-limit {
            tokens-per-minute 100000
            burst-tokens 20000
        }
        budget {
            limit 10000000
            period "monthly"
        }
        guardrails {
            prompt-injection {
                enabled #true
                agent "ai-gateway"
                action "block"
            }
            pii-detection {
                enabled #true
                agent "ai-gateway"
                action "block"
            }
        }
    }
}
```

- **Token rate limits** per client address or per API key or tenant header (`key "header:<name>"`, hashed), with a burst allowance. The prompt counts: a request that would exceed the limit is refused before it reaches the provider.
- **Token budgets** per client address or tenant over an hour, a day or a month, from the usage the provider reports, optionally carrying unused tokens over.
- **Cost attribution** from per-model prices you configure, exported as metrics.
- **Routing by model name**, taken from the `x-model` header or the request body's `model`.
- **Failover between providers** on a connection error, a status you list or no healthy target, with the model name mapped for the fallback provider, and **least-tokens balancing** across targets.
- **Prompt and PII checks before the provider**, through a guardrail agent: a prompt flagged as an injection attempt, or one carrying personal data, is refused with the status you configure, and the agent's `failure-mode` decides what happens when it cannot answer.

## Content safety runs in agents

Zentinel decides whether a call may be made. Whether its *contents* are safe is a different question, and it is answered outside the dataplane, by an [agent](/#agents): a separate process with its own timeout and failure mode. The `guardrails` block above sends the prompt to one before the provider is contacted. The [AI gateway agent](https://registry.zentinelproxy.io/ai-gateway/) checks prompts for injection and jailbreak patterns, detects PII, and validates requests against the OpenAI and Anthropic schemas. A slow or crashed safety check cannot take the proxy down, and you choose per route whether its failure blocks the request or lets it through.

## What it does not do yet

A page like this is only useful if it is as clear about the gaps. These are tracked in the open in [zentinel#798](https://github.com/zentinelproxy/zentinel/issues/798):

| Not yet | Tracked in |
|---|---|
| **Provider translation, virtual keys, response caching.** Zentinel does not turn one provider's API into another's or issue its own keys. Whether and where it should is an open design question. | [#797](https://github.com/zentinelproxy/zentinel/issues/797) |
| **Serving non-MCP systems as MCP.** | [#443](https://github.com/zentinelproxy/zentinel/issues/443) |
| **PII redaction.** PII is blocked or logged; `action "redact"` is refused when the configuration loads. | [ai-gateway#8](https://github.com/zentinelproxy/zentinel-agent-ai-gateway/issues/8) |

MCP authorization and per-caller tool scoping ([#793](https://github.com/zentinelproxy/zentinel/issues/793)), the per-tool audit trail ([#794](https://github.com/zentinelproxy/zentinel/issues/794)), stream resumption on multiplexed routes ([#795](https://github.com/zentinelproxy/zentinel/issues/795)), A2A parity with MCP ([#796](https://github.com/zentinelproxy/zentinel/issues/796)), per-tenant token limits ([#861](https://github.com/zentinelproxy/zentinel/issues/861)) and fallback model mapping and least-tokens balancing ([#862](https://github.com/zentinelproxy/zentinel/issues/862)) were on this list until 26.11_13 and are done.

## Further reading

- [Agent Traffic Is Traffic](@/blog/agent-traffic-is-traffic.md): what Zentinel does for MCP, A2A and LLM traffic today, and what is being discussed.
- [A Gateway for Agentic Protocols](@/blog/the-gateway-for-agentic-protocols.md): what shipped for MCP and why.
- [Header Says Read, Body Says Delete](@/blog/header-says-read-body-says-delete.md): the MCP header/body desync and what Zentinel does about it.
- [Agentic configuration reference](https://docs.zentinelproxy.io/configuration/agentic/).
