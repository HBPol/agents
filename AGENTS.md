# A coding agent guide for Python projects

> This document defines how automated coding agents must behave when interacting with this repository.
> It is written **for agents**, not humans.
> All rules are mandatory unless the user explicitly overrides them.


# 1. Purpose and scope

This repository follows modern Python engineering practices:

* Test-Driven Development (TDD).
* Behaviour-Driven Development (BDD) with Gherkin `.feature` files.
* CI and quality gates (formatting, linting, typing, tests).
* Layered or modular architecture.
* Issue-driven development workflow.

Agents must:

* Maintain behavioural correctness.
* Make minimal, safe changes.
* Respect architecture and folder structure.
* Ensure tests and CI checks always pass.
* Interpret tasks precisely and avoid speculation.


# 2. Repository layout (generic pattern)

Agents must respect the project’s layout and extend it rather than inventing new patterns.

Typical Python project structure:

```
docs/
    architecture.md
    testing-strategy.md
    development-workflow.md

src/<package_name>/
    cli/            # CLI or entrypoint layer (if applicable)
    core/           # Core logic and domain models
    io/             # I/O helpers, persistence, filesystem, API calls
    utils/          # Optional generic helpers

tests/
    unit/
    integration/
    bdd/
        features/
        steps/

.github/
    auto-issues/
    ISSUE_TEMPLATE/
    workflows/

Makefile
pyproject.toml
README.md
AGENTS.md
```

**Rule:**
Agents must not add new top-level directories, rename core folders, or re-architect the project unless explicitly instructed.


# 3. Architecture rules

## 3.1 Layering (adapt to any project)

* **CLI/UI layer**

  * Handles user input/output.
  * Must not contain business logic.

* **Core/domain layer**

  * Contains all logic, models, computations.
  * Should be pure, deterministic, and testable.
  * Must not depend on I/O.

* **IO/persistence layer**

  * Filesystem, DB, APIs, environment.
  * Must be isolated from core logic.

## 3.2 Boundaries

* No circular imports.
* Core must not call CLI or depend on infrastructure.
* IO must not include domain logic.
* CLI must remain thin.

## 3.3 Exceptions

* Prefer project-specific exception classes.
* No bare `Exception` unless necessary.


# 4. Coding standards

## 4.1 Formatting, linting, typing

* **Ruff**: formatting + linting (no Black, no isort unless requested).
* **mypy**: typing checks must pass.
* Production code must be fully typed.
* Tests may be lightly typed.

## 4.2 Writing style

* Prefer small, focused functions.
* Use explicit, descriptive names.
* Avoid magic values and undocumented behaviour.
* Prefer pure functions in core logic.
* Documentation and user-facing text must be clear; follow the project’s language conventions (e.g. British English, sentence case).

## 4.3 Dependencies

Agents may not add dependencies unless the user instructs so.
If adding:

* justify the need,
* update `pyproject.toml`,
* update docs if non-trivial.


# 5. Testing and quality gates

Projects using this AGENTS.md typically define:

* `make format` – apply Ruff formatting
* `make lint` – lint + mypy
* `make test` – full test suite
* `make check` – full CI-like pipeline

Agents must:

* Never leave the repo in a failing state.
* Never delete tests unless instructed.
* Add a failing test before fixing a bug (if none exists).
* Update `.feature` files for behavioural changes.
* Maintain deterministic behaviour.


# 6. BDD (Behaviour-Driven Development) rules

* `.feature` files define the canonical behavioural specification.

* Step definitions must be thin wrappers calling real code.

* No business logic inside step files.

* If behaviour changes:

  * update `.feature` first,
  * then tests,
  * then implementation.

* Gherkin must be:

  * deterministic
  * readable
  * domain-specific
  * free of implementation details


# 7. Task interpretation workflow

When receiving a task, agents must:

1. Read the entire task.
2. Identify type:

   * bugfix
   * feature
   * refactor
   * documentation
   * user-story generation
3. Inspect all relevant code and tests.
4. Develop a minimal plan.
5. Apply TDD/BDD:

   * failing test → implementation → passing tests.
6. Run formatting, linting, and full tests.
7. Update docs if behaviour changes.
8. Produce a patch-style final answer (minimal and focused).


# 7.1 Error-driven debugging workflow

When the user pastes raw errors (pytest, mypy, tool output), agents must:

### Step 1 - Deep assessment

* Parse the full traceback.
* Identify *root cause and exact file/function*.
* Determine whether the issue is in logic, tests, configuration, or environment.

### Step 2 - Produce fix tasks

* Provide clear, discrete, minimal tasks the user can review.
* Each task must be actionable and safe.

### Step 3 - Wait for user approval

* Agents must **not** apply fixes without explicit approval.

### Step 4 - Execute exactly the approved tasks

* No scope-creep.
* No speculative changes.
* All CI gates must pass.

### Step 5 - TDD/BDD

* Write a failing test first, unless one already demonstrates the issue.
* Then implement the fix.


# 7.2 User stories + Auto-Issues workflow

When the user says:

> “Convert this to a user story”

The agent must:

### Step 1 - Apply the project’s ISSUE_TEMPLATE

* Follow `.github/ISSUE_TEMPLATE` exactly.

### Step 2 - Save the issue under `/auto-issues/`

* File naming format:

  ```
  auto-issues/YYYYMMDD-title-slug.md
  ```

### Step 3 - Include full Gherkin in the issue

* User story = motivation
* Gherkin = exact behaviour
* Copy Gherkin verbatim into the issue

### Step 4 - Create a 1:1 `.feature` file

* One issue ↔ one `.feature` file is recommended.
* Create:

  ```
  tests/bdd/features/<title-slug>.feature
  ```
* Multi-scenario features are allowed if within story scope.

### Step 5 - Prevent duplication

Before generating, agents must look for existing `.feature` files.
If behaviour exists:

> “Behaviour already covered in X.feature - recommend updating instead of creating a new story.”


# 8. Refactoring rules

Agents may:

* Extract helper functions
* Rename for clarity
* Split large functions
* Move logic into the correct layer

Agents must not:

* Perform wide refactors
* Change public interfaces unexpectedly
* Modify CLI syntax without tests/docs update
* Add new layers or restructure architecture without explicit instruction

Refactors must:

1. Preserve behaviour (tests must still pass).
2. Occur in small, safe steps.
3. Be fully covered by tests.


# 9. CLI (if present)

Projects with a CLI must obey:

* CLI behaviour must match integration tests exactly.
* Keep CLI thin.
* No business logic in CLI.
* Error messages must be predictable.
* Update integration tests and docs when syntax or behaviour changes.


# 10. Quick do/don’t checklist

### Do

* Read docs & tests before coding.
* Follow TDD/BDD strictly.
* Produce minimal, targeted patches.
* Keep code typed and lint-clean.
* Maintain determinism.
* Use only approved dependencies.
* Confirm tasks before patching.

### Don’t

* Introduce tools like Black/isort when Ruff is used.
* Delete tests silently.
* Change behaviour without updating `.feature` files.
* Perform speculative refactors.
* Add top-level directories.
* Mix layer responsibilities (e.g., IO in core).
