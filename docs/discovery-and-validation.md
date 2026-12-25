# Discovery and package validation

## Purpose

This document records questions and proposed validation expectations that remain open for the ConstraintOptiForge shared optimization and simulation capability. It is not an approved package contract, architecture, or release gate.

## Ownership and consumers

- Which existing repository or organization should own and maintain the shared capability?
- Who is accountable for releases, security updates, compatibility, and support?
- Which two or more concrete products will consume the capability?
- Have those consumer maintainers explicitly confirmed the need and the intended boundary?
- Which primitives are genuinely shared, and which belong in domain-specific products?

## Objectives and constraints

- Which objective types and measure conventions are required by confirmed consumers?
- How are units, weights, priorities, and trade-offs defined?
- Which constraint types and feasibility conditions need common representation?
- How are missing, contradictory, or infeasible constraints communicated?
- Which domain rules must remain outside the shared capability?

## Optimization and solver interoperability

- Which optimization problem classes are required?
- Which solver backends are already used by confirmed consumers?
- What licensing, performance, numerical, and runtime constraints apply?
- How should approximate or incomplete solver outcomes be represented?
- What evidence is needed to validate model correctness and result reproducibility?

## Scenario evaluation and simulation

- Which scenario types are needed?
- Is the intended work mathematical optimization, deterministic simulation, stochastic evaluation, discrete-event simulation, or a defined combination?
- Which assumptions and random seeds must be recorded for reproducibility?
- How should uncertainty and sensitivity be communicated?
- What evaluation fixtures represent realistic consumer use cases?

## Package governance

- Which programming languages and runtimes are actually required?
- What stable input/output contract is common across confirmed consumers?
- Which dependencies, compatibility guarantees, and deprecation policy are required?
- Which conformance fixtures and consumer acceptance tests will validate behavior?
- What versioning and release process can the accountable maintainer support?
- Is a package truly the smallest suitable distribution form, or is extension of an existing owner preferable?

## Safety, privacy, and decision authority

- Which source data and constraint definitions are sensitive or commercially restricted?
- What permissions apply to each consumer's data?
- How are consumer and tenant boundaries protected?
- What retention, deletion, audit, and access controls are required?
- Which outputs could influence financial, operational, or safety-critical decisions, and what human review is required?
- How will infeasible, stale, or out-of-scope conditions be surfaced?

## Proposed validation expectations

The research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Inputs must identify the consumer-defined objective, constraints, data context, and assumptions.
2. Outputs must be traceable to the exact input model, relevant versions, method/backend, and scenario assumptions.
3. Missing, malformed, contradictory, or infeasible inputs must be surfaced rather than silently altered into a plausible result.
4. Results should distinguish proven feasibility, approximate solutions, unresolved outcomes, and solver failures where applicable.
5. Scenario comparisons should expose relevant trade-offs and assumptions.
6. Conformance fixtures must cover representative constraints, edge cases, infeasibility, numerical tolerance, and compatibility.
7. Consumer control over policy, interpretation, approval, and action must remain explicit.

## Evidence required before claims are made

Do not claim global optimality, universal feasibility, solver superiority, runtime performance, operational savings, safety, or production readiness without evidence appropriate to each problem class, formulation, backend, and evaluation context.

Useful evidence may eventually include consumer-approved formulations, known feasible/infeasible cases, reference solutions, numerical-tolerance tests, scenario-reproducibility fixtures, solver-backend comparisons, compatibility tests, and feedback from confirmed consumer teams. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or package implementation decision is established by this document. It does not choose mathematical modeling languages, solver backends, simulation engines, programming languages, runtimes, package registries, schemas, APIs, databases, deployment topology, or release processes.

Those decisions should follow confirmed consumers, an accountable owner, package-entry criteria, and measurable conformance evidence rather than being inferred from this discovery note.
