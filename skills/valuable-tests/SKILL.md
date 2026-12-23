---
name: valuable-tests
description: "Use when creating, changing, or reviewing maintained automated tests. Optimize for regression value, precision, determinism, and maintenance cost. Skip manual validation and test-infrastructure-only work."
---

# Valuable Tests

Tests pin intended behavior: each fails when that behavior breaks and survives any refactor that preserves it. Maximize confidence per maintenance cost.

Preserve explicit validation requirements and public contracts.

## Test logic, not the source

Tests check what the code decides, computes, or changes. An assertion that restates the source checks nothing.

Keep an assertion only if a logic bug could fail it. If only an edit to the restated text, value, or structure could, delete it, even inside a good test. Never update it to match the edit.

Examples, not a complete list:

| Do not assert | Assert instead |
|---|---|
| Wording of messages, prompts, labels, or logs | The resulting behavior; when logic selects or fills the text, only the part that shows the selection or data |
| Error messages | Error type or code, or else the data that identifies the failure; and the resulting state |
| Constants, config, schemas, lists, or ordering copied from the source | The behavior they control, including that a default or limit takes effect |
| Internal calls, a mock's configured return value, or the test's own fixture data | The result or effect visible to the caller |
| Absence of removed code or text | Nothing |

Exceptions: keep assertions on exact text or order that a program outside the codebase parses (a model is not one), on access restrictions, and on leaks of secrets or private data.

## Select tests

- Use risk-based test selection. Each test must protect against a distinct, in-scope regression.
- Stop when an additional test would duplicate an existing failure signal or address only speculative risk.

## Test at deep interfaces

Test behavior through the deep interface its callers use: a small surface hiding substantial behavior. Do not test the helpers, wrappers, or internal modules behind it.

- Extend the existing tests at that interface before adding a new test file.
- Test an internal unit directly only when its logic is complex and its failure cases are impractical to reach through the interface.
- Give shallow code, such as pass-throughs, wiring, mapping, and configuration, no tests of its own.
- When interface tests cover the changed behavior, delete the shallower tests that duplicate them.
- Reserve E2E for critical behavior that no module interface can exercise.

## Design cases

Write one test per behavior, not per function, branch, or field. Merge fragments that pin the same behavior; split a test that pins several, keeping each at the same deep interface.

After the implementation works, break the behavior each new test pins, confirm the test fails, then restore the code.

Treat one representative as sufficient for an equivalence partition. Add boundary values, combinations, or transition sequences only when they change the expected outcome or protect against a selected regression risk. When callers share logic, cover its cases once and each caller's connection to it once.

## Assert contracts

- Assert the smallest observable contract that distinguishes the behavior. Multiple assertions are valid only when they jointly define that contract.
- When asserting a failure or that something did not happen, also assert evidence that the code reached that point.
- A test's name claims only what its assertions prove.
- Derive expected results independently; do not reproduce production logic.
- Assert interactions, side effects, and post-failure state only when they are contractual.

## Isolate setup

- Run expensive setup, such as cold imports, builds, migrations, and server startup, in setup hooks, outside every test's timeout. A test's time budget covers only the behavior it exercises.
- Keep the inputs and state that explain a case visible in its test.
- Reuse existing fixtures and helpers before writing new ones.

## Control dependencies

- Use the real implementation for everything behind the interface. Replace only external dependencies whose behavior the test does not claim to verify. A test double cannot validate the implementation it replaces.
- Inject faults at the external dependency that would cause them, not by stubbing internal code.
- Do not widen production interfaces or add indirection solely for testing.

## Preserve signal

- Tests must be deterministic and order-independent. Control nondeterminism at its source.
- Wait for conditions, not time: synchronize on the signal or observable state that marks completion. A timeout bounds a failure; it never synchronizes. Drive backoff, polling, and expiry with a controlled clock instead of waiting them out.
- Treat a flaky or timing-out test as a bug. Find the race, missing readiness signal, or misplaced setup before changing the test; the cause may be in production code. Never fix it by raising a timeout, retrying, or skipping.
- Make failures identify the violated contract and minimal triggering context.
- Treat coverage metrics and test counts as diagnostics, never targets.
