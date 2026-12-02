+++
title = "One Core of Ten: Why the ModSecurity Agent Stalled Under Load"
description = "Behind Zentinel, the libmodsecurity agent topped out at about 1,400 requests per second on a ten-core machine and used one core to do it. Neither process was busy. The rule evaluation ran on the agent's async workers, and the agent protocol handled one message at a time per connection. Here is how we found both, what we tried that did not work, and what changed in zentinel-agent-modsec 0.4.4 and the next Zentinel release."
date = 2026-12-02
draft = false
[taxonomies]
tags = ["waf", "modsecurity", "agents", "performance", "engineering"]
+++

Zentinel keeps policy out of the proxy. A WAF, an auth check or a rate limiter
runs as an *agent*: a separate process the proxy calls over a Unix socket or
gRPC for each request. The
[ModSecurity agent](https://github.com/zentinelproxy/zentinel-agent-modsec) is
one of them. It hands each request to libmodsecurity, the C++ reference engine,
loaded with the OWASP Core Rule Set (CRS).

Nginx and HAProxy can run ModSecurity too, inside their own worker processes.
A comparison against those setups prompted us to measure the ModSecurity agent
under concurrent load, and the result was not good: throughput levelled off
early, latency grew with every client we added, and past a point requests
started failing. This post is about why.

## The numbers

Everything below ran on one ten-core machine: the load generator
([oha](https://github.com/hatoo/oha)), Zentinel, a small upstream and the
agent. CRS 4 at paranoia level 1 in blocking mode, a clean `GET` with a query
string, ten-second runs. Sharing a machine makes the numbers noisy, by about
15% between runs, so read them as shapes rather than records.

| Setup | 100 concurrent clients | Median latency |
|---|---|---|
| Zentinel, no agent | ~18,500 req/s | 4 ms |
| Zentinel and an agent that does nothing | ~12,000–18,000 req/s | 6 ms |
| Zentinel and the ModSecurity agent | **~1,400 req/s** | 58 ms (p99 ~200 ms) |

The agent hop itself is cheap: an agent that answers "allow" immediately still
leaves the proxy at twelve thousand requests per second or more. CRS is not
free either. libmodsecurity spends a little under a millisecond of CPU on each
of these requests, so ten cores should manage several thousand per second.

What stood out was how throughput behaved as clients were added. With ten
clients the agent did about 2,000 requests per second; with a hundred, about
1,400; with four hundred, about 1,300, and the median request waited 300 to
400 ms.
More load made it slower, not busier.

That also explains the errors. The agent's README showed `timeout-ms 200` in
its example configuration. Once the queue in front of the agent was longer
than 200 ms, calls timed out, and with `failure-mode "closed"` the proxy
refused those requests. Nothing was broken in the usual sense; the agent was
simply queueing.

## Nobody was busy

The first thing to check was who ran out of CPU. Nobody had. At saturation the
agent used about 1.2 cores and the proxy less than half of one. A profile of
the agent showed its ten Tokio worker threads parked, waiting for work, most of
the time. Somewhere, requests were being handled one at a time.

Two places in the path could do that.

**The agent protocol handled one message per connection at a time.** Both agent
servers in `zentinel-agent-protocol`, the Unix socket one and the gRPC one, read
a message, awaited the handler, wrote the reply and only then read the next
message. The proxy multiplexes many requests over each connection and matches
replies by correlation id, so it was ready for more. But the proxy keeps four
connections to an agent, so at most four calls ran at once. And the number of
connections could not be changed: the pool had a setting for it, but nothing
in the KDL configuration reached it.

**The agent did its CPU work on its async workers.** The agent's handler is an
`async fn`, and libmodsecurity is synchronous C++. The evaluation ran directly
inside the handler, on a Tokio worker, for the better part of a millisecond per
request. A worker busy with CRS polls nothing else, including the tasks that
were queued behind it.

## What did not help

Our first guess was the four connections. We patched a local build so the
count could be set, and measured:

| Agent connections | 100 clients |
|---|---|
| 1 | ~1,100 req/s |
| 4 | ~1,400 req/s |
| 16 | ~1,300 req/s |
| 32 | ~1,000–1,400 req/s |

No difference. With 32 connections the agent still sat at about one busy core.
So the connections were a limit, but not the one we were hitting.

To separate the two causes we wrote a test agent that spins for exactly one
millisecond of CPU per request. Doing the spin directly on the async worker,
four connections gave about 2,500 requests per second and 32 gave about 4,200.
Doing it off the worker, 32 connections gave about 5,400. So the synthetic
agent did scale with connections. The ModSecurity agent did not, until its
evaluation moved off the async workers.

## Moving the evaluation off the workers

Tokio has two ways to run blocking work from async code, and a third is easy
to write yourself. We tried all three.

- **`spawn_blocking`** runs the work on Tokio's blocking thread pool. It took
  the agent from about 1,400 to about 3,000 requests per second with four
  connections. But a profile showed time going into a lock inside
  `spawn_blocking` itself: every request spawned a blocking task, and they
  all contended on the pool's spawn path.
- **A fixed pool**, one thread per core reading jobs from a channel, did no
  better in our runs, at around 3,000–4,000 requests per second.
- **`block_in_place`** runs the work on the current worker thread, after
  handing that worker's queued tasks to another thread. Nothing is copied,
  nothing is spawned per request, and the engine's read lock can be held
  across the call. This was the fastest: about 3,800 requests per second at a
  hundred clients and 4,000 at four hundred.

`block_in_place` panics on Tokio's single-threaded runtime, which the agent's
tests use, so the code checks the runtime flavour and evaluates inline there.

The change shipped in
[zentinel-agent-modsec 0.4.4](https://github.com/zentinelproxy/zentinel-agent-modsec/releases/tag/v0.4.4)
([#18](https://github.com/zentinelproxy/zentinel-agent-modsec/pull/18)),
together with a README example that uses `timeout-ms 1000`:

| Clients | 0.4.3 | 0.4.4 |
|---|---|---|
| 10 | ~2,000 req/s | ~2,800 req/s |
| 100 | ~1,400 req/s, p99 ~200 ms | ~3,800 req/s, p99 ~90 ms |
| 400 | ~1,300 req/s, p99 ~530 ms | ~4,000 req/s, p99 ~160 ms |

With 0.4.4 the agent uses about three cores at a hundred clients. The rest of
the machine is busy with the proxy, the upstream and the load generator, so on
this host there is not much more to find.

## Concurrency in the agent protocol

The protocol fix is in Zentinel itself
([#921](https://github.com/zentinelproxy/zentinel/pull/921)) and ships in the
next release. Both agent servers now handle each request or response event in
its own task, up to 256 per connection, and send the replies through a single
writer. A few things had to stay as they were:

- **Order within a request.** The proxy waits for the reply to an event before
  it sends that request's next event, so the headers, body chunks and
  completion of one request still reach the agent in order. Only different
  requests overlap.
- **Configuration.** A `Configure` message is handled before the next event is
  read, so the events after it see the new configuration.
- **Panics.** A handler that panicked used to take the connection's task with
  it, and the proxy failed the call. A panic in a spawned task is caught by
  Tokio instead, and the call would have waited for its timeout. The server
  now catches the panic and ends the connection (or, for gRPC, the stream)
  itself, so the proxy still sees a failed call. An existing test caught this
  before we did.

The same release adds `connections` to agent blocks, from 1 to 64, with 4 as
before.

On our shared machine this change did less for the ModSecurity agent than we
expected, roughly 3,700–4,500 requests per second against 3,800, because the
machine itself was the limit by then. Its effect shows with agents that wait
rather than compute, and on deployments where the agent has cores of its own.
An agent picks it up when it is rebuilt against the new protocol crate; we will
release a ModSecurity agent built that way after the next Zentinel release.

## If you run the ModSecurity agent

- Upgrade to 0.4.4.
- Keep `timeout-ms` at 1000 or more. It covers time spent waiting under load,
  not just the evaluation, and a short timeout turns a burst into refused
  requests when the filter's `failure-mode` is `closed`.
- After the next Zentinel release, try `connections 8` or `16` on the agent
  block if the agent has spare cores.

An in-process WAF like ModSecurity inside Nginx will still do less work per
request than a proxy that calls a separate process: there is a socket hop and
a serialization step each way. That is the price of keeping the WAF out of the
proxy's address space. It should cost a fraction of a millisecond per request, not
nine of the machine's ten cores. Until this week, it did.
