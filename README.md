# Giovanni Fabbretti

Software engineer at [Amadeus](https://amadeus.com) (Sophia-Antipolis, France). PhD in computer science (Université Grenoble Alpes / Inria, 2024) on reversible semantics and recovery for distributed systems. I work on **formal verification and the tooling around it**: proof assistants, model checkers and, lately, LLM agents that drive them.

## Selected work

- **[veripp](https://github.com/gfabbretti8/veripp)**: AI-assisted bounded verification for C and C++ functions. It generates a harness from a function's signature, runs the [ESBMC](https://esbmc.org) model checker for eight classes of undefined behaviour and reports the inputs that reach a violation. Published on PyPI, with CI.
- **[reversibility-with-holes-lean](https://github.com/gfabbretti8/reversibility-with-holes-lean)**: a Lean 4 / Mathlib formalization of a chapter of my thesis. It proves the non-cooperative soundness theorem and finds, with machine-checked counterexamples, three claims in the thesis that do not hold as stated, then proves repaired versions. No `sorry`.
- **[formalization-in-maude-of-erlang](https://github.com/gfabbretti8/formalization-in-maude-of-erlang)**: an executable semantics of a fragment of Erlang in Maude, plus a generator that derives a causal-consistent reversible semantics from a forward one (ICFEM 2022).
- **[sci++](https://github.com/gfabbretti8/sci-plus-plus)**: C++ with the keywords in Marchigiano dialect. *Scì*, it compiles.

## Research

Papers on reversible debugging and semantics for Erlang and on behavioural theories for systems with failures and recovery (RC 2021, RC 2022, ICFEM 2022, RC 2024, LMCS 2025). Full list: [gfabbretti8.github.io/publications](https://gfabbretti8.github.io/publications).

## Elsewhere

[Website](https://gfabbretti8.github.io) · [LinkedIn](https://www.linkedin.com/in/giovanni-fabbretti-bb8274147) · [ORCID](https://orcid.org/0000-0003-3002-0697) · [DBLP](https://dblp.org/pid/296/0034.html)
