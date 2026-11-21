+++
title = "Zero-Cost Until You Clone: What Rewriting ModSecurity in Rust Bought Us"
description = "zentinel-modsec is a ModSecurity engine written from scratch in Rust, and it runs the stock OWASP Core Rule Set. Against a tiny ruleset it is several times faster than libmodsecurity. Against the full CRS the lead is much smaller, and for months a single .to_vec() was spending two thirds of every request copying rules. Here is what the rewrite actually bought, where Rust did not make it fast for free, and why the number we watch most closely is not a benchmark."
date = 2026-11-21
draft = true
[taxonomies]
tags = ["waf", "modsecurity", "rust", "performance", "engineering"]
+++

<!-- DRAFT. Every figure marked [[MEASURE …]] is re-measured on a quiet
machine before this is published; the surrounding claims depend on them. -->

Zentinel runs ModSecurity rules in two ways. The
[ModSecurity agent](https://github.com/zentinelproxy/zentinel-agent-modsec)
hands each request to libmodsecurity, the C++ reference implementation of the
SecLang rule language. The
[ZentinelSec agent](https://github.com/zentinelproxy/zentinel-agent-zentinelsec)
runs [zentinel-modsec](https://github.com/zentinelproxy/zentinel-modsec)
instead: an engine we wrote from scratch in Rust, with no C or C++ underneath
it and `#![deny(unsafe_code)]` at the top of the crate. It loads the stock
[OWASP Core Rule Set](https://coreruleset.org/) (CRS) and evaluates it.

Rewriting a security engine that already exists is the kind of project that
deserves a hard look at whether it pays for itself. This week zentinel-modsec
reached [0.7.0](https://github.com/zentinelproxy/zentinel-modsec/releases/tag/v0.7.0),
and most of what landed in it came from people outside the project. It is a
good moment to say what the rewrite bought, and where Rust did not make it
fast on its own.

## Why not just wrap the C++ library?

We do wrap it, and the ModSecurity agent stays. It is the reference: when the
two engines disagree, libmodsecurity is usually right, and having both behind
the same proxy makes the disagreement easy to see.

Wrapping it has a cost that does not show up in a benchmark. The agent binary
is small, but every host that runs it needs libmodsecurity 3.0.13 or later,
built against PCRE2. This month Ubuntu's runner images stopped shipping
`libpcre3-dev`, and the agent's CI could not install its dependencies until a
contributor rebuilt the library against PCRE2
([zentinel-agent-modsec#10](https://github.com/zentinelproxy/zentinel-agent-modsec/pull/10)).
Nothing in our code had changed. Every operator who builds the library
themselves has the same problem in their own pipeline.

zentinel-modsec has no system dependency. The ZentinelSec agent is one binary
that `zentinel bundle install zentinelsec` drops into place, on Linux and
macOS, with nothing else to install. For an agent that sits in the request
path of every request, that matters more to us than any single benchmark.

## Where the speed comes from

The engine does most of its work once, when the rules load:

- **Rules are compiled at load time.** Each `SecRule` becomes a compiled
  structure: variables resolved to collection lookups, transformations to a
  function list, operators to ready-to-run matchers. Nothing is re-parsed per
  request.
- **Regexes are compiled once and cached.** `@rx` patterns and regex key
  selections such as `ARGS:/^user/` compile on first use and are shared by
  every request after that. The one exception is a pattern that contains a
  `%{…}` macro, which has to be expanded per request.
- **No FFI in the hot path.** `@detectSQLi` runs in Rust, with no C call per
  argument. [[REVISE once #84's port lands: until now it was an approximation
  of libinjection, not a port; see the section on #84.]]
- **Bodies are scanned with SIMD-accelerated search.** Multipart bodies are
  split with `memchr::memmem` since
  [#67](https://github.com/zentinelproxy/zentinel-modsec/pull/67).

On a small ruleset, that shows. Our comparison benchmark
(`benches/libmodsec_compare.rs`) runs both engines on the same rules through
request phases 1 and 2:

| Small ruleset | zentinel-modsec | libmodsecurity 3 |
|---|---|---|
| Clean request | [[MEASURE 1.34 µs]] | [[MEASURE 5.65 µs]] |
| SQL injection detected | [[MEASURE 1.40 µs]] | [[MEASURE 16.03 µs]] |
| Body processing | [[MEASURE 1.45 µs]] | [[MEASURE 12.91 µs]] |

That table is also a correction. An earlier version claimed 10 to 30 times;
the benchmark had never reached the detection rule on either engine, so it
was timing an empty hot path. We wrote about that in
[Benchmarks Should Be Able to Fail](@/blog/benchmarks-should-be-able-to-fail.md),
and every benchmark since then checks that the rules actually fire before it
times anything.

## The full rule set tells a different story

A handful of rules is not what anyone deploys. The number that matters is the
full CRS, around 700 rules, on an ordinary request. Until this week we did not
have a like-for-like measurement of that, so we wrote one
([zentinel-modsec#[[PR]]](https://github.com/zentinelproxy/zentinel-modsec)):
both engines load the same CRS 4.25.0 checkout and run the same three
requests through connection, headers, body and logging. Before timing, each
engine has to block a SQL injection and a disallowed method and let the three
requests through. That check caught a mistake in the harness on its first
run: we were reading libmodsecurity's verdict after the logging phase instead
of after phase 2, where a connector reads it, and the attacks looked allowed.

| Full CRS 4.25.0 (698 rules) | zentinel-modsec 0.7.0 | libmodsecurity 3.0.16 |
|---|---|---|
| `GET /products?category=books` | [[MEASURE]] | [[MEASURE]] |
| Form `POST` | [[MEASURE]] | [[MEASURE]] |
| JSON `POST` | [[MEASURE]] | [[MEASURE]] |

[[MEASURE: one paragraph on the ratio. Preliminary runs on a loaded machine
put it near 1-2x, far from the small-ruleset 4-11x. Say plainly which it is
and why the gap narrows: most of the time is now spent evaluating several
hundred rules, which both engines must do.]]

## Zero-cost, until you clone

For most of this year, the full-CRS number was much worse, and the reason fit
in one line.

Rust's abstractions are called zero-cost: iterators, borrows and generics
compile down to what you would have written by hand. The language does not
promise that your code is cheap. It promises that the expensive parts are
written down. A `.clone()` or a `.to_vec()` is a copy you can see.

Here is the line, from the loop that evaluates each phase:

```rust
// Clone rules to avoid borrow conflicts with mutable self
let rules: Vec<CompiledRule> = self.ruleset.rules_for_phase(phase).to_vec();
```

The transaction needs to mutate itself while it walks the phase's rules, and
the borrow checker will not let it hold a shared borrow of `self.ruleset` at
the same time. Copying the rules out makes the error go away. It also copies
every compiled rule of the phase, on every request, and the CRS has almost 700
of them.

The fix, from [Philipp Hossner](https://github.com/phihos) in
[#75](https://github.com/zentinelproxy/zentinel-modsec/pull/75), is three
lines:

```rust
// Keep the immutable ruleset alive independently of mutable transaction state.
let ruleset = Arc::clone(&self.ruleset);
let rules = ruleset.rules_for_phase(phase);
```

The ruleset was already behind an `Arc`. Cloning the `Arc` costs one atomic
increment and gives the loop its own handle to the rules, so it can borrow them
while the transaction mutates itself. On his full-CRS harness
([#69](https://github.com/zentinelproxy/zentinel-modsec/pull/69)), a `GET`
went from 783 µs to 245 µs, a form `POST` from 891 µs to 322 µs, and a JSON
`POST` from 927 µs to 355 µs. He also added a test, with a counting allocator,
that fails if skipped rules start allocating copies again.

The copy had been there since the engine's first commit, in January. No microbenchmark could have
found it: with three rules, copying three rules is free. It took a benchmark
with the real rule set, and someone who read the profile. That is the lesson
we take from it. Rust made the cost visible and made the fix small. It did not
make the code fast, and it did not tell us to look.

## Fast is worth nothing if it is wrong

A WAF that is quick because it skips work is not a WAF. So the number we watch
most closely is not a timing. It is how much of the CRS's own regression suite
the engine passes.

The CRS project ships thousands of test cases: a request, and the rule IDs
that must or must not fire for it. zentinel-modsec's CI runs all of them
against a pinned CRS commit and compares the pass count with a constant,
`MIN_PASSING`, for an exact match. A pull request that loses a passing case
fails. So does one that gains a case without raising the constant, so an
improvement cannot be lost silently later.

| | Passing (of 5,184) |
|---|---|
| Before the 2026 evaluation fixes | 4,080 |
| 0.5.0 | 4,806 |
| 0.6.0 | 4,900 |
| 0.7.0 | 4,949 |

The reference for every disputed case is the ModSecurity v3 source, not
another reimplementation. Where we knowingly differ from it, the difference is
written down in
[`docs/v3-compatibility.md`](https://github.com/zentinelproxy/zentinel-modsec/blob/main/docs/v3-compatibility.md),
with the v3 file it was checked against. Input that v3 would not accept but
that is harmless to accept is accepted with a warning at load time, never
silently.

## Built in the open

Much of 0.7.0 came from people who run the engine:

- [Philipp Hossner](https://github.com/phihos) compared zentinel-modsec with
  Coraza on CRS 4.25.0 and turned what he found into a series of pull requests:
  the full-CRS benchmark (#69), the borrowed rules (#75), and fixes to numeric
  operators, score arithmetic, configuration includes and rule loading
  ([#68](https://github.com/zentinelproxy/zentinel-modsec/issues/68) tracks the
  series).
- [Fizcko](https://github.com/Fizcko) added `ctl:ruleRemoveByTag`,
  `ctl:ruleRemoveTargetByTag` and `UNIQUE_ID`
  ([#67](https://github.com/zentinelproxy/zentinel-modsec/pull/67)), the
  tag-based runtime exclusions that CRS rule exclusions and plugins rely on.
- [PQCrypta](https://github.com/PQCrypta), who use the engine in their own
  proxy, found that regex key selections compared case-sensitively
  where v3 does not
  ([#83](https://github.com/zentinelproxy/zentinel-modsec/pull/83)), and that
  `@detectSQLi` flags ordinary crawler User-Agents that libinjection itself
  lets through
  ([#84](https://github.com/zentinelproxy/zentinel-modsec/issues/84)).
- [dai-yamashita](https://github.com/dai-yamashita) kept the libmodsecurity
  agent building, and made it report which rule blocked a request.

Several of these were found by comparing engines. That is the point of keeping
both, and of measuring one against the other.

## What is left

235 of the 5,184 CRS cases still fail, and 41 are skipped because the test
harness cannot yet drive them. The `@detectSQLi` false positives in #84 are the
most visible open problem, because a false positive blocks a real request. The
known differences from v3 are listed, with the v3 source location for each, in
the compatibility document.

The goal for zentinel-modsec is easy to state and hard to finish: the same
verdicts as libmodsecurity on the CRS suite, with no C underneath, at a speed
we measured on the real rule set. The benchmarks in this post are in the
repository, and so is the conformance gate. If you run the engine and see it
disagree with libmodsecurity, that is the most useful bug report we can get.
