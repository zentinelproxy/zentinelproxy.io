+++
title = "Agent and model traffic"
description = "Zentinel as the transit point for agentic traffic: policy, limits and metrics for MCP tool calls, A2A methods and LLM requests, with the same bounded, explicit behaviour as the rest of the proxy. What works today, and what does not yet."
template = "page.html"
updated = 2026-11-22
+++

More and more of the traffic that crosses a proxy is not a browser asking for a page. It is an agent calling a tool, an agent talking to another agent, or an application sending a prompt that is billed by the token. All three run over HTTP, and all three pass through the same place: the proxy in front of the servers that answer them.

That makes the proxy the transit point for agent traffic, and the one place where every call can be checked, counted and limited without changing the agents or the servers. Zentinel treats these protocols as first-class traffic. It reads what is being invoked, applies the route's policy, and measures it in the protocol's own terms: tools, methods and tokens, not just requests.

This page says what Zentinel does with that traffic today, and, as plainly, [what it does not do yet](#what-it-does-not-do-yet).

## MCP: tool calls

The [Model Context Protocol](https://modelcontextprotocol.io/) is how agents call tools. Zentinel sits in front of one MCP server or several and, for each request:

- **decides from the body.** MCP mirrors the method and tool name into HTTP headers so that intermediaries can route on them. A gateway that trusts those headers enforces policy on what the client *says* it is calling. Zentinel resolves the call from the body and refuses a request whose headers disagree ([why this matters](@/blog/header-says-read-body-says-delete.md)).
- **allows or denies methods and tools** per route, and cuts `tools/list` down to what the route permits, so an agent is not shown a tool it may not call.
- **rate-limits per tool**, with the tool as part of the key (`client-ip-and-mcp-tool`), and exports **metrics per tool**.
- **health-checks the server in MCP**, not just its TCP port.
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

A client sees `docs.search` and `warehouse.query` in one list, from two servers. If one server is down, its tools drop out of the listing and calls to it fail fast; the other server is unaffected.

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

Unknown methods are allowed by default, because the protocol is young and a proxy that refuses every method newer than itself gets in the way of upgrading the agents behind it. Set `unknown-methods "deny"` where you would rather fail closed.

## LLM requests: tokens, not requests

A rate limit that counts requests says little about an API billed by the token. On a route with `service-type "inference"`, Zentinel counts tokens from the provider's response (OpenAI and Anthropic formats, including streamed responses) and applies limits in those units:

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
            key "header:X-API-Key"
        }
        budget {
            limit 10000000
            period "monthly"
            key "header:X-Org-Id"
        }
        routing {
            strategy "least_tokens_queued"
        }
    }
}
```

- **Token rate limits** per key, with a burst allowance.
- **Token budgets** per tenant over an hour, a day or a month.
- **Cost attribution** from per-model prices you configure, exported as metrics.
- **Routing by model name**, with a fallback mapping to another upstream, and load balancing by tokens queued for self-hosted models.

## Content safety runs in agents

Zentinel decides whether a call may be made. Whether its *contents* are safe is a different question, and it is answered outside the dataplane, by an [agent](/#agents): a separate process with its own timeout and failure mode. The [AI gateway agent](https://registry.zentinelproxy.io/ai-gateway/) checks prompts for injection and jailbreak patterns, detects PII, and validates requests against the OpenAI and Anthropic schemas. A slow or crashed safety check cannot take the proxy down, and you choose per route whether its failure blocks the request or lets it through.

## What it does not do yet

A page like this is only useful if it is as clear about the gaps. These are tracked in the open in [zentinel#798](https://github.com/zentinelproxy/zentinel/issues/798):

| Not yet | Tracked in |
|---|---|
| **MCP authorization.** Tool policy is per route, not per caller: Zentinel does not act as an OAuth protected resource for MCP or scope tools per client. | [#793](https://github.com/zentinelproxy/zentinel/issues/793) |
| **A per-tool audit trail.** Tool calls are counted in metrics; there is no audit event per call with the caller's identity. | [#794](https://github.com/zentinelproxy/zentinel/issues/794) |
| **Stream resumption and server-initiated requests** on an endpoint that fronts several MCP servers. | [#795](https://github.com/zentinelproxy/zentinel/issues/795) |
| **A2A at the level of MCP.** Method allow and deny lists only: no per-method rate limits, no agent-card policy. | [#796](https://github.com/zentinelproxy/zentinel/issues/796) |
| **The built-in prompt check on inference routes.** It ran before the body was read, so it never ran; use the AI gateway agent until the fix ships. | [#763](https://github.com/zentinelproxy/zentinel/issues/763) |
| **Provider translation, virtual keys, semantic caching.** Zentinel does not turn one provider's API into another's or issue its own keys. Whether it should is an open design question. | [#797](https://github.com/zentinelproxy/zentinel/issues/797) |
| **Serving non-MCP systems as MCP.** | [#443](https://github.com/zentinelproxy/zentinel/issues/443) |
| **PII redaction** in the AI gateway agent, which today blocks or logs. | [ai-gateway#8](https://github.com/zentinelproxy/zentinel-agent-ai-gateway/issues/8) |

## Further reading

- [A Gateway for Agentic Protocols](@/blog/the-gateway-for-agentic-protocols.md): what shipped for MCP and why.
- [Header Says Read, Body Says Delete](@/blog/header-says-read-body-says-delete.md): the MCP header/body desync and what Zentinel does about it.
- [Agentic configuration reference](https://docs.zentinelproxy.io/configuration/agentic/).
