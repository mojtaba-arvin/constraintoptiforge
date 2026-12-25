# Capability overview

## Capability statement

ConstraintOptiForge is a proposed shared capability for constrained optimization and scenario simulation. It may provide reusable objective and constraint modeling, solver interfaces, scenario evaluation, and reproducible, explainable trade-off outputs to consuming products.

The intent is to avoid duplicating generic optimization and simulation primitives across domain-specific products while keeping domain policy and decisions with each consumer.

## Problem space

Products may need to evaluate alternatives under objectives, constraints, uncertainty, and operational limits. If each consumer implements its own modeling, solver integration, scenario comparison, and result reporting, those capabilities can become inconsistent and expensive to maintain.

The proposed shared capability is intended to explore:
- representing consumer-defined objectives and measures;
- modeling constraints and feasibility conditions supplied by the domain;
- evaluating alternative scenarios under explicit assumptions;
- interfacing with suitable optimization backends;
- supporting simulation when required by the consumer's problem; and
- returning reproducible outputs with enough context for review.

The number and identity of real consumers, the shared maintenance burden, and the value of independent packaging require validation.

## Intended consumers

No concrete adopter is confirmed by this documentation. Candidate consumer categories may include planning and scheduling products, resource-allocation tools, operational decision-support systems, and products with constrained scenario-analysis needs.

A planned consumer mapping is not proof of adoption. Package entry requires at least two concrete consumers and explicit confirmation from the accountable maintainer.

## Reusable capability areas

### Objective modeling

An objective describes what a consuming domain wants to optimize or compare. The objective, units, weights, trade-offs, and interpretation must be supplied or approved by the consumer.

### Constraint modeling

Constraints represent requirements, capacity limits, bounds, and other feasibility conditions. Their meaning and correctness depend on the domain; a shared capability must not silently invent missing rules.

### Optimization interfaces

The concept includes reusable interfaces to optimization backends. Solver selection, supported formulation types, licensing, runtime, and numerical behavior remain open. The proposal does not claim to replace established solver libraries.

### Scenario evaluation and simulation

Some consumers may need to compare scenarios under different inputs or assumptions. The distinction between deterministic optimization, stochastic analysis, and discrete-event simulation requires discovery rather than being assumed as one universal method.

### Explainable and reproducible trade-offs

Future outputs should expose the objective, constraints, inputs, assumptions, method/backend version, feasibility status, and relevant trade-offs. A result is conditional on the supplied model and must not be presented as a universal answer.

## Consumer-owned context and decisions

The consuming product owns:
- domain objectives and success measures;
- domain-specific constraints and policy;
- source data and data permissions;
- interpretation of feasibility and trade-offs;
- approval and execution of any recommended action; and
- oversight of consequential operational, financial, or safety decisions.

The shared capability should provide reusable computation and traceable evidence, not take control of business decisions.

## What is not established yet

This documentation does not select:
- canonical package owner or repository home;
- two confirmed consumers or their adoption commitments;
- supported optimization problem classes;
- mathematical formulation or constraint language;
- solver backend, license, or provider;
- simulation type, randomness model, or evaluation method;
- programming languages, runtimes, package format, or versioning policy;
- technical architecture, data model, or delivery topology; or
- any optimality, feasibility, performance, or business-outcome guarantee.

These remain open discovery and package-governance topics.
