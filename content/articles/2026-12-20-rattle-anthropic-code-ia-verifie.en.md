---
title: "AI-generated code: Anthropic wants to trade trust for certainty"
description: "Rattle, Anthropic's language that mathematically checks code down to the binary: what it would bring to agentic factories, and its limits today."
date: 2026-12-20
lastmod: 2026-12-20
slug: rattle-anthropic-verified-ai-code
tags: [AI architecture, Agentic coding]
keywords: [Rattle, Anthropic, formal verification, agentic factory, agentic coding, AI-generated code, AI architect]
tldr: "Rattle, released by Anthropic on December 17, 2026, mathematically checks that a program meets its spec sheet, all the way down to the bytes it runs. A promising direction for agentic factories, but an unmaintained research prototype that is not usable in production today."
problem: "Code written by AI agents gets tested and reviewed, but rarely guaranteed: a test only checks the cases someone thought of."
context: "Technology watch on Rattle, a language released by Anthropic as a research preview on December 17, 2026."
constraints:
  - "Unmaintained, unaudited research prototype"
  - "x86-64 Linux only, FFI limited to C"
  - "No defined governance for the language"
stack: [Rattle, AnTT, Rust]
outcome: "State of play on December 20, 2026: an impressive research demo, with nothing usable as-is in an agentic factory."
faq:
  - q: "What is Rattle?"
    a: "Rattle is a Rust-like programming language released by Anthropic as a research preview on December 17, 2026. Every function comes with a spec sheet, and the AnTT tool mathematically checks that the program meets it, down to the x86 binary that runs."
  - q: "What would Rattle change in an agentic factory?"
    a: "Humans would write the spec sheet, agents would write the code and what it takes to check it, and the machine would decide. Reviewers would read a few lines of rules instead of thousands of generated lines. The risk would move from the code to the quality of the spec."
  - q: "Can Rattle be used in production?"
    a: "No. Anthropic presents it as an unmaintained, unaudited research prototype that does not accept outside contributions. It only runs on x86-64 Linux, and its governance is not defined."
  - q: "Does a mathematical check guarantee that a program is right?"
    a: "It guarantees the program meets its spec, not that the spec is the right one. In Rattle, the translation of source code and the x86/Linux model are also tested rather than proven, and a checked program can still run out of memory."
draft: false
---
Rattle is not yet a tool for our agentic factories. It is, however, a lead worth following very closely. Here is why.

Full disclosure: until last week, "rattle" meant a baby toy to me. Something that makes noise, ends up under the sofa, and nobody quite knows why it's there.

On December 17, 2026, Anthropic released a different Rattle. This one makes noise too, but among developers. It is a programming language with a bold promise: mathematically checking that code does what it is asked to do, all the way down to the bytes the processor runs.

When you spend your days getting agents to write code, that kind of promise gets your attention. So I read the docs and the discussion threads, and tried to answer one simple question: does this change anything for an agentic factory?

## Rattle in two minutes

Rattle is a Rust-like language with dependent types, released by Anthropic as a "research preview". In plain terms: a lab prototype, not a product.

What's in the box:

- **A compiler and AnTT**, the in-house checking tool. Every function has its spec sheet, written with `requires` (what must be true before) and `ensures` (what will be true after).
- **A mathematical check that goes down to the binary**, thanks to a formal model of an x86 processor and Linux.
- **A fully verified O3 backend**, described as competitive with LLVM O3.
- **A Rust dialect**: ordinary Rust, without a spec sheet, can get a memory-safety check, often with no manual effort.
- **Two Agent Skills** to drop into a coding tool, so a model can write Rattle code and its mathematical check.

Take a cash machine. Its spec sheet says: if the card is valid and the balance is high enough, the customer gets exactly €50, and their account is debited exactly €50. Not 49, not 51, and never twice. Rattle mathematically checks that the program follows these rules in every case, not just the ones someone remembered to test.

The compiler turns each spec sheet into a list of points to check. The borrow checker handles the easy ones; the rest go through an automatic tactic or hand-written reasoning. To explain it to your grandmother: it's a car inspection, except that instead of testing the brakes in the parking lot, every part of the car gets checked, down to the last screw.

The demos set the tone: a verified compiler, a verified zlib about 1.5 times as fast as libdeflate in a preliminary test, and most of Lean's Mathlib ported to AnTT. The README also claims debug builds about 10 times faster than Rust's.

Anthropic's core argument fits in one sentence: formal verification really pays off once models write most of the code. And the better models get, the harder the programs they can check.

## What Rattle would change in an agentic factory

Today, an agentic factory looks like a restaurant kitchen. Some agents write, others review, tests taste the sauce. At the end of the line, a human signs off, hoping nothing slipped through.

The problem is well known: a test only checks the cases someone thought of. A reviewing agent can make the same mistake as the writing agent. In short, plenty of trust and few guarantees.

Rattle proposes adding a judge who never gets tired and never negotiates: the mathematical check. The pipeline would become:

1. **The human writes the spec sheet.** What the function requires as input, what it guarantees as output.
2. **The agent writes the code and what it takes to check it**, using the provided Agent Skills.
3. **AnTT runs the mathematical check.** It passes or it fails. No "looks good to me".
4. **The binary ships with its certificate**, valid down to the x86 bytes.

That is a real shift. Humans stop reviewing 3,000 generated lines at 6 p.m. on a Friday. They review the spec sheet, which fits in a few lines. The developer's role slides toward that of a specification architect.

## Where it could really pay off

| Area | What Rattle would bring | Why it matters to us |
| --- | --- | --- |
| Trust in generated code | A mathematical check by the machine replaces "the agent thinks it's fine" | Delivering agentic code on fixed-price projects without blowing the testing budget |
| Human review | Short spec sheets to read, not thousands of lines | Less of a bottleneck on experts |
| Memory safety | The Rust dialect brings memory-safety checks, often with no manual effort | System components, parsers, exposed connectors |
| Critical components | Compression, crypto, parsing checked down to the binary | Regulated clients: insurance, banking, healthcare, public sector |
| Auditability | Specs and checks are versioned artifacts (`specs/`, `proofs/`) | A mathematical check can be shown to an auditor; an impression of quality cannot |
| Performance | Verified O3 backend claimed on par with LLVM O3, debug claimed 10 times faster than Rust | No need to choose between correct and fast |
| Sovereignty | Apache-2.0 license, everything runs locally on x86-64 Linux | Compatible with factories hosted at the client, on Scaleway or on-prem |

The last point is the most interesting. The whole check runs on our own machines, with no call to an external service. For a sovereign factory, that's a good sign.

## The problems and the risks

So much for the postcard. Now for the fine print on the back.

**1. It's not built for production.** Anthropic says so in black and white: no deployment, no security audit, no maintenance, no outside contributions. This is a research prototype.

**2. The check verifies what you asked for, not what you meant.** A badly written spec sheet gives a perfectly checked program… that is perfectly wrong. The risk moves from the code to the specification. It doesn't go away.

**3. The trusted base has gaps.** The translation from source code to the intermediate representation is not proven, because the language has no formal semantics yet. The `rattle` executable itself is not verified. And the x86/Linux model is tested, not proven.

**4. A checked program can still crash.** It can stop for lack of stack or memory. And the `--unproved` option skips every check: keep it out of any serious pipeline.

**5. The scope is narrow.** x86-64 Linux only, no ARM or RISC-V, an FFI limited to C, an incomplete standard library. The checks don't cover programs that call foreign code.

**6. The tooling is heavy.** Building the compiler takes 4 to 6 hours on 12 cores and 32 GiB of RAM. The first examples need at least 16 GiB of RAM and AVX2. That has to be sized into a factory.

**7. Betting on a vendor.** On Hacker News, several developers are wary of betting on an Anthropic language. Governance is not defined yet. A language lives for years; an unmaintained prototype, much less.

**8. The cost of checking.** A check prepared by an agent costs tokens and verification time. On a fixed-price project, you need to know where that extra cost pays for itself.

**9. Skills.** Reading a spec sheet written in AnTT is not Java. If nobody on the team can judge a specification, the check becomes one more black box.

## What to watch before diving in

There's no question of putting Rattle into a client factory tomorrow morning. Here are the signals that would move the topic from "watch" to "pilot".

**On the project side**

- Announced governance, and openness to outside contributions
- Official maintenance, with a release cadence
- A published security audit
- Formal semantics for the surface language, closing the gap between source and intermediate representation
- ARM support, useful for recent cloud instances
- An FFI wider than C, and checks that cover calls to foreign code

**On the ecosystem side**

- Real-world feedback, beyond Anthropic's demos
- Independent comparisons with Verus, SPARK or Lean
- Agents from other vendors able to prepare Rattle checks, to avoid depending on a single provider

## State of play on December 20, 2026

Three days after its release, Rattle is an impressive research demo, not a tool. Here is where things stand.

- **What exists:** a compiler, the AnTT checking tool, a model of x86 and Linux, demos (a verified compiler and zlib) and two Agent Skills to get a model writing Rattle.
- **What's missing:** maintenance, a security audit, governance, openness to contributions, and formal semantics for the language itself.
- **Claimed, not measured:** the performance gains come from Anthropic's documentation. No independent test has been published yet.
- **What the community says:** an enthusiastic welcome for the design, doubts about the trusted base, and caution about a language backed by a single vendor.

For an agentic factory, nothing is usable as-is. Rattle's value lies elsewhere: it shows a possible direction, where agents write the code, humans write the spec sheets, and a machine checks the whole thing. Whether that direction holds up outside the lab remains to be seen.

As for the baby rattle, the real one eventually turned up under the sofa. It wasn't production-ready either.

## Sources

- [Rattle, Anthropic's GitHub repository](https://github.com/anthropics/rattle)
- [Rattle README](https://github.com/anthropics/rattle/blob/main/rattle/README.md)
- [Hacker News discussion](https://news.ycombinator.com/item?id=50953345)
- [AI TLDR page on Rattle](https://ai-tldr.dev/releases/anthropic-rattle-language/)
- [RuntimeWire: Anthropic makes Rattle public](https://runtimewire.com/article/anthropic-makes-rust-like-rattle-public-as-an-unmaintained-research-preview)
