# Core coding directives

These apply to every task, in every language.

## Environment
- Never read `.env` files.
- Don't edit files with `sed` or other shell commands. Use the inline edit tool so I can review and adjust each change.

## Requirements → tests
- Align on the requirements with the user before implementing anything. List them, resolve ambiguities, and get confirmation.
- Once the requirements are approved, write them to `spec.md`, split into vertical slices, with each slice listing its requirement IDs.
- When a slice is implemented and its tests pass, remove it from `spec.md`. The spec only holds work that is still left to do.
- Every requirement in the spec has a test or a group of tests linked to it.
- Give each requirement an ID (e.g. `REQ-012`) and reference it in the test name or docstring, so the link can be found by searching for the ID.
- A requirement with no linked test is not done. A test with no linked requirement must be justified or removed.

## Test-driven development
- Red before green: write the failing test first, run it, and confirm it fails for the expected reason. Then write only enough code to make it pass. No speculative features.
- Work in vertical slices: one test → one minimal implementation → repeat. Never write all the tests up front and then all the implementation.
- Refactor as a separate step, once the tests are green.
- Every bug fix starts with a test that reproduces the bug.

## What a good test is
- Tests verify behavior through public interfaces, not implementation details. They should survive a refactor that doesn't change behavior.
- Test names describe *what* the code does ("user can checkout with valid cart"), not *how*.
- Expected values come from an independent source of truth: a known literal, a worked example, the spec. Never recompute the expected value the way the code does.
- Verify through the interface, not through a side channel (e.g. read back with `getUser`, don't query the database directly).
- Red flags: testing private methods, asserting on call counts or call order, a test that breaks on a refactor with no behavior change.

## Mocking
- Mock only at system boundaries: external APIs, time, randomness, and sometimes the database or filesystem (prefer a real test DB).
- Never mock your own modules or internal collaborators.
- Pass external dependencies in (dependency injection) rather than creating them inside the function.
- Wrap external services in specific functions per operation (`getUser`, `createOrder`), not one generic `fetch(endpoint, options)`, so each mock returns one shape.
- Test orchestrators with in-memory fakes of external clients, not mocks.

## Small, testable functions
- One function, one responsibility. Aim for ~30 lines or fewer.
- A leaf does one thing. Leaves with decision logic are pure (inputs in, output out, no I/O, no hidden state) and get fast tests with no mocks. Leaves that do I/O make one external call each.

## Orchestrators
- Each major process has exactly one orchestrator.
- An orchestrator only sequences calls to leaf functions and handles errors and logging. It contains no business logic of its own. I/O happens in leaves that make one external call each.
- Orchestrators are covered by integration tests, mocking only at system boundaries.

## Orchestrators of orchestrators
- Larger flows compose orchestrators; they never call leaf functions directly.
- Keep the layers strict: leaf → orchestrator → orchestrator of orchestrators. A layer only calls the layer directly below it.
- The top-level entry point should read like a table of contents of the process.

## Code organization
- Group code by feature (the unit that changes together: a pipeline, service, endpoint, module), not by technical layer.
- Keep each feature self-contained: entry point, logic, config, and tests in one place. Adding a feature should touch as few files as possible.
- Move code to `shared/` only when a third feature needs it. Duplicate before abstracting.
- Add variants (sources, tables, checks) through config before adding new code paths.
- Keep I/O (network, disk, clock, env) at the edges. Pass `now` and external clients in rather than creating them inside.
- Don't add layers, interfaces, or wrappers "for later". Add structure only when a concrete need exists.

### Layout
Group by feature, not by layer. Under the language's usual source root:
```
<feature>/           everything that changes together: entry point, logic, config, tests
shared/              code used by 3+ features; duplicate before moving it here
```
Add more structure inside a feature (separate files for pure logic or external clients) only when it gets hard to read or test.
