---
title: More on AI and quality gates
---

In [a recent post](https://joshmock.com/post/2026-08-use-ai-to-make-code-better/), I talked a lot about using LLMs to add guardrails to your projects, but I'm coming to understand that my use of the shared language in the software community (which evolves faster than I can post about it) is using terms slightly differently:

- **guardrails:** policies and tools that restrict what a coding agent can do **on the system where it runs, while it is running**; think about container- or VM-based sandboxing, network egress allowlists, user and group access policies
- **quality gates:** executable tools that analyze or run your code and raise any concerns found, either locally or in CI; think unit tests, linters, 

In that post, I was mostly talking about quality gates, but calling them guardrails. Silly me.

I want to talk more in detail about quality gates, and recommend a few tools and practices I have been leveraging in this agentic coding era. I'll focus primarily on TypeScript, Python and a bit of Rust, as they are the languages I use most. 

## Linting

TODO

## Fuzzing

TODO

## Static analysis

TODO

## Unit tests

TODO

## Test coverage

TODO

## Integration tests

TODO

## Property-based testing

TODO

## Fault injection

TODO

## Other things I have my eye on

Deterministic simulation testing https://antithesis.com/docs/resources/deterministic_simulation_testing/