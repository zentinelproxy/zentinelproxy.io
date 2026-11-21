+++
title = "Zero-Cost Until You Clone: What Rewriting ModSecurity in Rust Bought Us"
description = "zentinel-modsec is a ModSecurity engine written from scratch in Rust that runs the stock OWASP Core Rule Set. On a handful of rules it is six to nine times faster than libmodsecurity; on the full CRS, about three times. For most of this year a single .to_vec() spent two thirds of every request copying rules, and our libinjection turned out not to be libinjection at all. Here is what the rewrite bought, where Rust did not make it fast for free, and why the number we watch most closely is not a benchmark."
date = 2026-11-21
draft = false
[taxonomies]
tags = ["waf", "modsecurity", "rust", "performance", "engineering"]
+++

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
deserves a hard look at whether it pays for itself. Today zentinel-modsec
reached [0.8.0](https://github.com/zentinelproxy/zentinel-modsec/releases/tag/v0.8.0),
the ZentinelSec agent
[0.5.0](https://github.com/zentinelproxy/zentinel-agent-zentinelsec/releases/tag/v0.5.0)
ships it, and much of what landed in both came from people outside the project.
It is a good moment to say what the rewrite bought, and where Rust did not make
it fast, or right, on its own.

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
macOS, with nothing else to install. For an agent that sits in the path of
every request, that matters more to us than any single benchmark.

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
- **libinjection is ported, not linked.** As of 0.8.0, `@detectSQLi` is a
  line-by-line Rust port of libinjection, so it never crosses an FFI boundary.
  Until 0.8.0 it was something else, which is its own section below.
- **Bodies are scanned with SIMD-accelerated search.** Multipart bodies are
  split with `memchr::memmem` since
  [#67](https://github.com/zentinelproxy/zentinel-modsec/pull/67).

On a small ruleset, that shows. Our comparison benchmark
(`benches/libmodsec_compare.rs`) runs both engines on the same few rules
through request phases 1 and 2, on an Apple M4 with libmodsecurity 3.0.16:

| A few rules | zentinel-modsec 0.8.0 | libmodsecurity 3.0.16 |
|---|---|---|
| Clean request | 0.61 µs | 5.76 µs |
| SQL injection in the query | 1.98 µs | 15.21 µs |
| SQL injection in a form body | 1.93 µs | 12.31 µs |

Six to nine times. That table is also a correction. An earlier version claimed
10 to 30 times; the benchmark had never reached the detection rule on either
engine, so it was timing an empty hot path. We wrote about that in
[Benchmarks Should Be Able to Fail](@/blog/benchmarks-should-be-able-to-fail.md),
and every benchmark since then checks that the rules actually fire before it
times anything.

## The full rule set tells a different story

A handful of rules is not what anyone deploys. The number that matters is the
full CRS, around 700 rules, on an ordinary request. Until this week we did not
have a like-for-like measurement of that, so we wrote one
([zentinel-modsec#90](https://github.com/zentinelproxy/zentinel-modsec/pull/90)):
both engines load the same CRS 4.25.0 checkout and run the same three
requests through connection, headers, body and logging. Before timing, each
engine has to block a SQL injection and a disallowed method and let the three
requests through. That check caught a mistake in the harness on its first
run: we were reading libmodsecurity's verdict after the logging phase instead
of after phase 2, where a connector reads it, and the attacks looked allowed.

| Full CRS 4.25.0 (698 rules) | zentinel-modsec 0.8.0 | libmodsecurity 3.0.16 |
|---|---|---|
| `GET` with a query | 106 µs | 345 µs |
| Form `POST` | 132 µs | 424 µs |
| JSON `POST` | 146 µs | 446 µs |

About three times, not six to nine. Most of a request's time now goes into
evaluating several hundred rules, and both engines have to do that work. A
small ruleset flatters whichever engine has less overhead per request; the full
rule set measures the engine. These are medians of three runs on the same
machine, and they moved by less than five percent between runs.

This morning the gap was smaller. 0.7.0, released earlier today, takes 146 µs
for the same `GET`, 191 µs for the form and 213 µs for the JSON body; 0.8.0
takes about 30% less on all three. Most of that came from four pull requests
by [Philipp Hossner](https://github.com/phihos), each found in a profile
([#91](https://github.com/zentinelproxy/zentinel-modsec/pull/91) to
[#94](https://github.com/zentinelproxy/zentinel-modsec/pull/94)), and some
from the libinjection port further down. The largest of his stopped building a `"ARGS:name"` string and copying the value for every
argument a rule looks at, only to throw both away when the operator does not
match. That was 28 to 30 percent of a request. Which brings us to the biggest
copy of all.

## Zero-cost, until you clone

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

The fix, also from Philipp, in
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

The copy had been there since the engine's first commit, in January. No
microbenchmark could have found it: with three rules, copying three rules is
free. It took a benchmark with the real rule set, and someone who read the
profile. That is the lesson we take from it. Rust made the cost visible and
made the fix small. It did not make the code fast, and it did not tell us to
look.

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
| 0.8.0 | 4,969 |

The reference for every disputed case is the ModSecurity v3 source, not
another reimplementation. Where we knowingly differ from it, the difference is
written down in
[`docs/v3-compatibility.md`](https://github.com/zentinelproxy/zentinel-modsec/blob/main/docs/v3-compatibility.md),
with the v3 file it was checked against. Input that v3 would not accept but
that is harmless to accept is accepted with a warning at load time, never
silently.

The pass count is a good gate. It is not the whole truth, and the last week
showed us where it ends.

## It was not libinjection

CRS detects SQL injection with `@detectSQLi`, which in ModSecurity is
libinjection: a tokenizer that folds a value into a short fingerprint, and a
list of about 8,000 fingerprints that mean SQL. Our README said we had a pure
Rust port of it.

We did not. When [PQCrypta](https://github.com/PQCrypta) reported that CRS
942100 blocked ordinary crawlers on their proxy
([#84](https://github.com/zentinelproxy/zentinel-modsec/issues/84)), we found
that `src/libinjection/sqli.rs` ran 30 regular expressions, then a tokenizer of
its own, and flagged a value if any short slice of the token string appeared in
a hand-written list of about 50 entries. `Mozilla/5.0 (` tokenized to a
fragment on that list, and under the stock CRS that one match was enough to
block AhrefsBot, PetalBot and other crawlers. libinjection itself lets every
one of them through.

The CRS pass count had not caught it, because the regression suite tests the
requests its authors wrote, and none of them is a crawler. It took someone
running the engine on real traffic.

0.8.0 replaces the file with a line-by-line port of libinjection v4.0.2, the
version ModSecurity v3 itself uses, keeping C's names for every function and
C's quirks where they decide a verdict, down to signed `char` and the byte past
the end of the string. The fingerprint table is generated from libinjection's
own header by a script in the repository. We compiled the C library, fed both
449,487 inputs (libinjection's own test data plus 300,000 generated ones), and
they agree on the verdict and the fingerprint for every one.

The real thing is also faster than the approximation. On a mix of ordinary
values, crawler User-Agents and injections, the port takes 340 to 450 ns per
call where the old code took 860 to 1,100, in five alternating rounds: about
2.7 times faster. It flags exactly the injections; the old code also flagged
two of the crawlers.
Getting it right and getting it fast were the same change.

## Built in the open

Much of 0.7.0 and 0.8.0 came from people who run the engine:

- [Philipp Hossner](https://github.com/phihos) compared zentinel-modsec with
  Coraza on CRS 4.25.0 and turned what he found into a series of pull requests:
  the full-CRS benchmark (#69), the borrowed rules (#75), the profile-driven
  work in #91 to #94, and fixes to numeric operators, score arithmetic,
  configuration includes and rule loading
  ([#68](https://github.com/zentinelproxy/zentinel-modsec/issues/68) tracks the
  series).
- [Fizcko](https://github.com/Fizcko) added `ctl:ruleRemoveByTag`,
  `ctl:ruleRemoveTargetByTag` and `UNIQUE_ID`
  ([#67](https://github.com/zentinelproxy/zentinel-modsec/pull/67)), the
  tag-based runtime exclusions that CRS rule exclusions and plugins rely on.
- [PQCrypta](https://github.com/PQCrypta), who use the engine in their own
  proxy, found that regex key selections compared case-sensitively where v3
  does not ([#83](https://github.com/zentinelproxy/zentinel-modsec/pull/83),
  17 more CRS cases in 0.8.0), and reported the crawler false positives that
  led to the libinjection port.
- [dai-yamashita](https://github.com/dai-yamashita) kept the libmodsecurity
  agent building, and made it report which rule blocked a request.

Several of these were found by comparing engines. That is the point of keeping
both, and of measuring one against the other.

## What is left

215 of the 5,184 CRS cases still fail, and 41 are skipped because the test
harness cannot yet drive them. `@detectXSS` is still an approximation of
libinjection, not a port, and is next. Parsing rules is no faster than
libmodsecurity's, a one-off cost at load that we have not optimized. And the
remaining known differences from v3, such as case folding beyond ASCII in regex
key selections, are listed with the v3 source location for each in the
compatibility document.

The goal for zentinel-modsec is easy to state and hard to finish: the same
verdicts as libmodsecurity, with no C underneath, at a speed we measured on the
real rule set. The benchmarks in this post are in the repository, and so is
the conformance gate. If you run the engine and see it disagree with
libmodsecurity, that is the most useful bug report we can get. Much of this
release started as one.
