+++
title = "Zentinel in 2026, and What Comes Next"
description = "What you can run with Zentinel at the end of 2026: a proxy with 24 agents, a WAF in Rust that loads the stock OWASP Core Rule Set, and a gateway for MCP, A2A and LLM traffic. How the year went, who built it, and what we want to work on in 2027."
date = 2026-12-27

[taxonomies]
tags = ["release", "roadmap", "community", "agentic", "security"]
+++

Zentinel started 2026 as version 26.01_0, a young reverse proxy under another
name. It ends the year at 26.12_24, after 121 releases and with 13 outside
contributors. This post covers what you can do with it today, how it got there,
and what we want to work on in 2027.

## What you can run today

The core is a reverse proxy with routing, load balancing, caching, health checks
and TLS, configured in KDL, and we consider it ready for production. It gets its
certificates through ACME, with HTTP or DNS challenges, and renews them in the
window your certificate authority suggests. Before you deploy a change,
`zentinel lint` tells you about settings that would have no effect.

Inspection runs outside the core, in [agents](https://registry.zentinelproxy.io/):
separate processes that you can update, restart and limit on their own.
`zentinel bundle install` fetches the 24 agents we ship as one pinned set, among
them a WAF, authentication, bot management, content scanning, GraphQL and SPIFFE.
You can also write your own, with SDKs for Rust, Go, Python, TypeScript, Kotlin,
Elixir and Haskell.

If you use ModSecurity rules, you can keep them.
[zentinel-modsec](https://github.com/zentinelproxy/zentinel-modsec) is our engine
for them in Rust. It loads the stock OWASP Core Rule Set v4 and needs no C
library. Two posts describe
[what it took](@/blog/pure-rust-modsecurity-crs-v4.md) and
[what the rewrite gained](@/blog/zero-cost-until-you-clone.md).

The largest addition of the year is the gateway for agents and models. Zentinel
reads MCP and A2A calls from the request body, decides who may call which tool,
holds the upstream credentials so that agents never see them, and writes an audit
event for each tool call. LLM traffic can be limited in tokens per tenant, with
virtual keys and a fallback to another provider when one fails.
[Agent Traffic Is Traffic](@/blog/agent-traffic-is-traffic.md) goes through it
with examples. For systems that do not speak MCP yet, the new
[zentinel-mcp-server](https://github.com/zentinelproxy/zentinel-mcp-server) offers
HTTP APIs and read only SQL queries as MCP tools behind a Zentinel route.

And if you run more than a few proxies, the
[control plane](@/blog/introducing-control-plane.md) compiles and signs their
configuration, rolls it out in batches with health gates and records every change.

## How the year went

| When | What |
|---|---|
| January | First CalVer release, version 2 of the agent protocol, sticky sessions, DNS challenges for ACME |
| February | [Sentinel becomes Zentinel](@/blog/sentinel-is-now-zentinel.md), signed releases with a software bill of materials, `zentinel bundle`, the control plane |
| March to July | Pingora 0.8, certificates per host name from ACME, configuration split across files, the Core Rule Set v4 on our own engine |
| August | MCP and A2A in the core, service discovery through DNS, Consul and Kubernetes, configuration checks across every block |
| September and October | Several MCP servers behind one route, Pingora 0.9, OCSP stapling, WebSocket inspection |
| November | MCP authorization with grants per caller, audit trail, response bodies streamed to agents |
| December | Virtual keys, response cache for inference, HTTPS listeners in the Gateway API controller, PROXY protocol, zentinel-mcp-server |

The [changelog](https://github.com/zentinelproxy/zentinel/blob/main/CHANGELOG.md)
has every release, with upgrade notes where you need to act.

## Who built it

In the proxy and the ModSecurity engine, 13 people outside the project had 162
pull requests merged this year.
[@dai-yamashita](https://github.com/dai-yamashita) contributed 91 of them,
most to the proxy itself.
[@phihos](https://github.com/phihos) contributed 43 to zentinel-modsec, most of
them to bring it closer to ModSecurity on the Core Rule Set.

Thank you also to
[@Curious-r](https://github.com/Curious-r),
[@PQCrypta](https://github.com/PQCrypta),
[@Fexiven](https://github.com/Fexiven),
[@Fizcko](https://github.com/Fizcko),
[@trawor](https://github.com/trawor),
[@timgoh0](https://github.com/timgoh0),
[@enezmeric](https://github.com/enezmeric),
[@ChrisJr404](https://github.com/ChrisJr404),
[@wprimadi](https://github.com/wprimadi),
[@TechnologyClassroom](https://github.com/TechnologyClassroom) and
[@DorianNiemiecSVRJS](https://github.com/DorianNiemiecSVRJS), and to everyone who
opened an issue.

## What we want to work on in 2027

These are directions without dates. Each has an open issue where you can follow
the work or argue for something else.

We want you to be able to upgrade Zentinel without dropping a connection. The
code that hands the listening sockets to a new binary exists. We still have to
measure an upgrade under sustained load on Linux and document it as a procedure
([#126](https://github.com/zentinelproxy/zentinel/issues/126)). Smaller changes
should not need a full reload either: the core can already apply and validate a
single change, such as a new upstream target, and the next step is an interface
that accepts such changes and reports them
([#127](https://github.com/zentinelproxy/zentinel/issues/127)).

We also want every queue, buffer and cache in the proxy to have a limit that you
can see and set ([#128](https://github.com/zentinelproxy/zentinel/issues/128)).
Large uploads belong to the same work. Bodies already stream to agents in chunks,
and for 100 MB and more we want flow control, so that the agent sets the pace and
memory use stays flat
([#833](https://github.com/zentinelproxy/zentinel/issues/833)).

For people who come from Apache, a contributor has written a parser that converts
`.htaccess` rules to Zentinel configuration. It is in review
([#294](https://github.com/zentinelproxy/zentinel/issues/294)).

HTTP/3 depends on QUIC support in Pingora, the framework under Zentinel, so we
cannot say when it comes
([#93](https://github.com/zentinelproxy/zentinel/issues/93)). Translation between
model providers and semantic caching are not planned for the core
([#797](https://github.com/zentinelproxy/zentinel/issues/797)).

## Try it, or tell us what is missing

The [quick start](https://docs.zentinelproxy.io/) takes you from an empty
directory to a running proxy. If you already run Zentinel, tell us in the
[discussions](https://github.com/zentinelproxy/zentinel/discussions) which of the
points above matters most to you.
