# Capability scope

## Product boundary

ConstraintOptiForge is a proposed shared capability for reusable objective/constraint modeling, constrained-optimization interfaces, scenario evaluation, and simulation support.

It is not a domain-specific optimizer, a decision authority, or a replacement for established solver backends. The current portfolio disposition is **DEFER standalone repository; PACKAGE/EXTEND by default**.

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

## Package entry criteria

The shared capability should remain with an accountable existing owner unless all package-entry criteria are met:

1. A named accountable maintainer and canonical repository home are assigned.
2. At least two concrete consumers are identified and explicitly confirmed by the maintainer; planning mappings alone do not count.
3. A stable versioned contract, dependency policy, supported runtimes, compatibility, and deprecation strategy are defined.
4. Consumer-facing acceptance tests and conformance fixtures are available.
5. Evidence shows that a package, SDK, adapter, or contract is the smallest suitable distribution form.
6. A separate service is not proposed without evidence of an independent deployment and versioning lifecycle.

## Non-goals and boundaries

- **Not a domain-specific optimizer.** Consumers own domain formulation and constraints.
- **Not a solver replacement.** Established solver backends may remain dependencies.
- **Not guaranteed global optimality.** Results depend on formulation, method, solver, and assumptions.
- **Not guaranteed feasibility.** A model may be infeasible, incomplete, or outside supported conditions.
- **Not an autonomous decision-maker.** Consumers retain approval and action authority.
- **Not a proven deployed package.** This documentation does not establish implementation, adopters, conformance, or operational performance.

## Relationship to implementation

This document does not prescribe a mathematical modeling language, solver, simulation engine, programming language, runtime, package registry, schema, API, database, deployment topology, or release process. Those choices require confirmed consumers and an accountable package owner.
