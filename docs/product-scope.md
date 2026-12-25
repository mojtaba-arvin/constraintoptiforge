# Capability scope

## Product boundary

ConstraintOptiForge is a proposed shared capability for reusable objective/constraint modeling, constrained-optimization interfaces, scenario evaluation, and simulation support.

It is not a domain-specific optimizer, a decision authority, or a replacement for established solver backends. No standalone-service, package, or extension decision is established by this document.

## Proposed reusable capability areas

| Area | Intended purpose | Documentation status |
|---|---|---|
| Objective modeling | Represent consumer-defined goals and measures. | Proposed capability; objective semantics and units remain consumer-owned. |
| Constraint modeling | Express bounds, requirements, and feasibility conditions. | Proposed capability; domain meaning and policy remain consumer-owned. |
| Optimization interfaces | Connect reusable models to suitable optimization backends. | Proposed capability; solver choice and problem-class support remain open. |
| Scenario evaluation | Compare candidate scenarios under explicit assumptions. | Proposed capability; scenario semantics and metrics remain open. |
| Simulation support | Evaluate behavior where the consumer's problem requires simulation. | Proposed capability; simulation type and method remain open. |
| Reproducible results | Preserve inputs, assumptions, constraints, and method versions. | Product expectation; exact result contract remains open. |

## Consumer-owned responsibilities

Consumers retain responsibility for domain objectives, domain constraints, source data, business policies, interpretation of feasibility and trade-offs, approval of actions, and operational execution.

A generic solver result is conditional on the supplied model. It must not be treated as proof that the formulation reflects every real-world requirement.

## Product-level expectations

Future outputs should:
- identify the objective, constraints, input assumptions, and relevant versions;
- distinguish feasible, infeasible, approximate, and unresolved outcomes where applicable;
- make trade-offs and limitations visible;
- be traceable and reproducible to a defined level;
- surface malformed, incomplete, or contradictory model inputs; and
- leave decisions and actions with the consuming product and its authorized users.

These are expectations to validate, not measured properties or existing implementation guarantees.

## Open ownership and delivery questions

- Who is accountable for the product concept and its long-term maintenance?
- Which user groups and consuming products have a validated need?
- What evidence would confirm distinct value rather than duplication?
- Which delivery form best matches confirmed use cases, dependencies, lifecycle, and support needs?
- What interfaces, compatibility expectations, and change-management practices would intended users require?
- What evidence, if any, would justify a separately distributed component or independently operated service?

## Non-goals and boundaries

- **Not a domain-specific optimizer.** Consumers own domain formulation and constraints.
- **Not a solver replacement.** Established solver backends may remain dependencies.
- **Not guaranteed global optimality.** Results depend on formulation, method, solver, and assumptions.
- **Not guaranteed feasibility.** A model may be infeasible, incomplete, or outside supported conditions.
- **Not an autonomous decision-maker.** Consumers retain approval and action authority.
- **Not a proven deployed capability.** This documentation does not establish implementation, adopters, conformance, or operational performance.

## Relationship to implementation

This document does not prescribe a mathematical modeling language, solver, simulation engine, programming language, runtime, package registry, schema, API, database, deployment topology, or release process. Those choices require validated user needs and accountable product ownership.
