# 11 — Implementation Minimalism

## 1. Purpose

Keep implementations simple, focused, and easy to review.

The goal is to solve the actual requirement with the smallest reasonable change set, without sacrificing correctness, readability, or maintainability.

Prefer straightforward code over speculative abstractions, unnecessary indirection, and excessive documentation.

This rule applies to all implementation, refactoring, and maintenance tasks.

## 2. Solve Current Requirements, Not Hypothetical Futures

Implement what the current requirements actually need.

- Do not introduce abstractions, frameworks, extension points, registries, or plugin mechanisms solely for hypothetical future requirements.
- Do not generalize a solution beyond its current use cases without concrete evidence that generalization is necessary.
- Do not add configuration options for scenarios that are not currently required.
- Do not introduce compatibility layers for functionality that has no existing compatibility contract.
- Do not anticipate possible future backends, providers, protocols, or implementations unless they are explicitly in scope.
- Do not retain obsolete code solely because it might become useful later.

When a future requirement actually materializes, design for it based on its real constraints.

Do not confuse extensibility with maintainability. A smaller implementation with clear responsibilities is often easier to extend than a speculative framework.

## 3. Prefer Existing Mechanisms

Before introducing new code or abstractions:

- Inspect the existing implementation and its complete call flow.
- Search for existing utilities, interfaces, constructors, and library capabilities that already solve the problem.
- Reuse existing abstractions when their semantics match the requirement.
- Follow established project conventions instead of creating parallel mechanisms.
- Avoid duplicating validation, normalization, parsing, configuration, authentication, or dispatch logic.

Do not implement a second version of functionality that the existing codebase or dependency already provides.

Do not introduce an abstraction merely to hide a small amount of straightforward code.

However, do not force reuse when existing behavior is incompatible with the requirement or introduces unnecessary coupling.

## 4. Minimize Code Changes

Prefer the smallest complete implementation.

- Modify only files necessary to fulfill the task.
- Avoid unrelated refactoring.
- Avoid broad renaming or restructuring without a concrete need.
- Do not add wrapper methods that merely forward calls without providing meaningful behavior.
- Do not duplicate logic between layers.
- Do not add defensive branches for impossible or unsupported states without a demonstrated need.
- Do not preserve redundant compatibility code without an actual compatibility requirement.
- Do not add dependencies when existing project capabilities are sufficient.

A small implementation must still preserve correctness, type safety, security boundaries, and existing behavior.

Do not remove necessary safeguards simply to reduce line count.

## 5. Documentation and Comments

Keep source-code documentation proportional to its value.

### 5.1 Docstrings

- Do not add docstrings to every class, method, or function by default.
- Do not write docstrings that merely repeat the function name, signature, or obvious implementation.
- Do not add boilerplate descriptions of straightforward getters, setters, wrappers, or simple internal helpers.
- Add docstrings only when they communicate information that cannot be understood reasonably from the implementation and its interface.

Docstrings are appropriate when they clarify:

- Non-obvious public API contracts.
- Important behavioral guarantees or limitations.
- Complex algorithms or non-trivial invariants.
- Important side effects or resource ownership.
- Non-obvious lifecycle or concurrency requirements.
- Requirements that callers must understand to use an interface correctly.

Follow existing repository conventions where public API documentation is explicitly required.

### 5.2 Comments

Prefer self-explanatory code.

Add short comments only when they clarify something that would otherwise be ambiguous, such as:

- Why a seemingly unusual implementation is necessary.
- A non-obvious library behavior or workaround.
- An important invariant or architectural boundary.
- A subtle ordering, lifecycle, or concurrency constraint.
- A non-obvious security consideration.

Avoid:

- Comments that restate the code.
- Comments that explain obvious control flow.
- Long narrative explanations of straightforward implementations.
- Comments that duplicate information already expressed by names and types.

Comments should explain why, not simply describe what.

## 6. Abstraction and Responsibility Boundaries

Use abstractions only when they solve a real problem.

- Keep responsibilities in the layer that owns the corresponding behavior.
- Do not move backend-specific logic into generic layers merely to make implementations appear uniform.
- Do not introduce generic dispatch mechanisms when a direct call or existing interface is sufficient.
- Do not create base classes for only hypothetical future implementations.
- Do not create additional layers that only forward data between existing layers.
- Do not mix unrelated responsibilities into a facade or coordinator.

Prefer a small number of clear responsibility boundaries over a large hierarchy of abstractions.

When multiple implementations genuinely exist, introduce only the shared interface needed to support their actual common contract.

## 7. Tests

Tests should verify meaningful behavior and protect important contracts.

- Add or update tests for the behavior changed by the task.
- Reuse existing fixtures and test utilities.
- Avoid creating elaborate test frameworks for a small implementation.
- Do not duplicate coverage without a clear reason.
- Do not weaken assertions merely to make tests pass.
- Do not retain tests for functionality that has intentionally been removed.
- Prefer testing observable behavior over private implementation details, except when testing a critical internal invariant.

Keep test code focused and proportional to the implementation.

## 8. Decision Rule

When deciding whether to introduce code, documentation, or an abstraction, ask:

1. Is it required by the current task?
2. Does the existing codebase or dependency already provide this behavior?
3. Does it solve a demonstrated problem?
4. Does it introduce more complexity than it removes?
5. Will removing it compromise correctness, safety, or an existing contract?

If something is not required, does not solve a demonstrated problem, and only anticipates hypothetical future needs, do not introduce it.

If a short implementation is sufficient, prefer it over a generalized framework.

## 9. Completion Standard

The implementation should be:

- Correct.
- Readable.
- Type-safe.
- Consistent with existing project conventions.
- Limited to the requested scope.
- Free of unnecessary abstractions and boilerplate.
- Easy to review.

The objective is not to minimize line count at any cost.

The objective is to minimize unnecessary code and complexity while preserving the quality and correctness of the implementation.
