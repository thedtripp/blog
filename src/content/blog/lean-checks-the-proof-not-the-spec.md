---
title: 'Lean can check AI-written proofs line by line, but not whether you asked the right question'
description: "How a mathematician's six-week sprint with Claude and the Lean theorem prover is being read as a model for verifying AI-assisted work, and the catch that a passing proof still leaves open."
pubDate: 'Dec 28 2026 09:00'
imageHeadline: '6-week Claude proof, checked by Lean'
imageTag: 'Formal verification'
imageExpression: 'squint'
heroImage: '../../assets/post-images/lean-checks-the-proof-not-the-spec.png'
imageTheme: 'purple'
---

[InfoQ's report](https://www.infoq.com/news/2026/12/lean-code-verification/), published Dec 28, 2026, describes a mathematician's work with Claude and the Lean theorem prover, and argues it offers software teams a way to trust AI-generated work without reading all of it by hand. Here is what the report says, and where it stops.

## What happened

According to InfoQ, Levent Alpöge set out to solve the Riemann Hypothesis, a problem he had pursued since his student days, with Anthropic's Claude. He started from a simplified "toy" version of his ideas and guided Claude through a six-week sprint. The report says it ended in a formal proof of the Riemann Hypothesis and the Generalised Riemann Hypothesis, verified by the Lean theorem prover.

The release format is the interesting part. InfoQ says Alpöge joked that an earlier attempt produced a 250,000-plus-page "book" of "slop" whose first theorem noted that the reals are totally ordered. So he released only the machine-checkable Lean formalisation, as a 14-part archive, with a brief four-page remark outlining a rough 20-step timeline from October 6 to November 16, 2026. He said he was releasing the argument before mastering a large neighbourhood around its mathematics, including higher-rank automorphic forms, and expected the proof would likely be simplified quickly once others inspect it.

## Why it matters for engineers

InfoQ's argument is about reliability. Language models can produce plausible output with subtle errors, which normally means exhaustive manual review. Lean is a functional programming language with a dependent type system that compiles to native code. You write specifications and proofs in the same language as production code, and a minimal trusted kernel checks every step at compile time.

The report says this catches whole classes of bugs before the code compiles: out-of-bounds array accesses, off-by-one errors and non-terminating loops. A single proof covers edge cases across every possible input, not just the examples someone remembered to test. Paired with an AI coding assistant, the verifier becomes a fast safety net that flags mistakes immediately.

InfoQ lists teams already working this way:

- AWS uses Lean to formally verify Cedar, its open-source authorisation policy language, and announced Project C2 and Greenlight in December 2026 for continuous, compiler-level verification of cloud operations.
- Aeneas uses Rust's type system to verify Rust programs without direct memory reasoning.
- Max Tegmark announced 80% completion of Signal Shot, an effort to verify the Signal messaging platform.
- Tau Ceti combines human roadmaps with AI contributors checked by Lean's kernel, and Hugging Face added native Lean support in December 2026.

## What I'd take from it

The practical idea is that when the checker is strict and automatic, you stop needing to trust the author, human or model. The cost moves to writing the specification, because the kernel only confirms that the proof follows from it.

InfoQ makes the same point itself: compiling a proof confirms logical validity, not that the specification matches real-world intent or that the result is easy to maintain. A model could prove, flawlessly, a statement that is not the one you cared about. Human comprehension is still needed to simplify, validate and evolve the system.

## Limits

- This is a news summary of one release. The post has not examined the Lean files, and the proof claim is as InfoQ and Alpöge report it. Alpöge himself expects it to be simplified once others inspect it.
- The report gives no numbers on how much review time Lean saves in ordinary software work.
- The examples of teams using Lean are listed by InfoQ without detail on how much of each system is covered.

*This post summarizes InfoQ's article. I have not run any of this myself.*
