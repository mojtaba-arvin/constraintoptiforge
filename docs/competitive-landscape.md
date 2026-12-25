# Competitive landscape

## Research status

This is a preliminary positioning note, not a complete market study, product benchmark, or current feature audit.

The observations below were recorded in research dated **2026-12-16**. They should be re-checked before being used for a current market or purchasing decision.

## Comparable products

| Product | Relevant overlap noted in the research | Differentiation to investigate | First-party reference |
|---|---|---|---|
| Google OR-Tools | Open-source optimization suite for routing, linear/integer, and constraint programming. | Investigate whether a shared scenario/decision framework provides value beyond a solver library. | [Google OR-Tools](https://developers.google.com/optimization) |
| Pyomo | Python-based open-source optimization modeling package. | Compare the intended abstraction boundary, supported runtimes, and consumer-facing contract. | [Pyomo](https://www.pyomo.org/about/) |
| SimPy | Python discrete-event simulation framework. | Clarify the relationship between mathematical optimization and discrete-event simulation rather than conflating them. | [SimPy](https://simpy.readthedocs.io/) |

## Positioning to preserve

The proposal suggests:
1. **Reusable optimization primitives.** Shared objective and constraint modeling across multiple consumers.
2. **Scenario evaluation.** Compare alternatives under explicit inputs and assumptions.
3. **Solver interoperability.** Provide interfaces to established backends rather than claiming to replace them.
4. **Consumer-owned domain policy.** Domain objectives, constraints, and final decisions remain with consumers.
5. **Unresolved delivery form.** Whether the capability belongs within an existing product, a reusable component, a service, or another form remains an open question.

These are positioning hypotheses, not evidence of technical superiority or validated market differentiation.

## Limits of this comparison

The research does not establish feature-by-feature parity, pricing, market share, customer preference, solver performance, global optimality, business outcomes, or legal differentiation. It does not demonstrate a defensible competitive advantage.

Additional competitor discovery and direct interviews with intended consumer maintainers remain open.
