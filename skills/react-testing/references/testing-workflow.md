# Testing Workflow

## Phase 1: Map User Workflows

Walk through the feature as a user. For each scenario, note:
- What the user sees on first load
- What actions they take (click, type, navigate)
- What feedback they receive (success, error, loading, empty)
- Edge cases (no data, invalid input, timeout, permission denied)

Write scenarios in plain language. Don't write test code yet.

### Risk-based prioritization

Focus on high-risk gaps:
- **HIGH** — blocks core workflow, visible to user (payment, auth, data loss)
- **MEDIUM** — edge case with fallback (empty list, permission denied)
- **LOW** — cosmetic or rarely reached

### Validate with user

When scope is broad or high-risk, present scaffolded blocks to the user before writing:

```
Here's the proposed test coverage for LoginForm:

When form is empty:
  - should show validation errors on submit
  - should keep submit button disabled
When credentials are valid:
  - should call onSubmit with form data
  - should show loading state during submission
...
Does this cover all scenarios you care about?
```

## Principles

These rules govern when to bend the patterns in SKILL.md:

1. **Tests are user workflows, not implementation checks** — a test should survive a refactor that preserves user-visible outcomes. Assert what users see, not how the code produces it.
2. **Tests are deterministic** — no `if`/`switch`/ternary in test code. If one is needed, split into two tests. `waitForLoadToFinish` asserts a loading state exists — if not, the test should fail immediately.
3. **No shared mutable state between tests** — `setup()` over `beforeEach`. Exception: `server.use()` inside a `describe`'s `beforeEach` for MSW handlers is acceptable because `server.resetHandlers()` in test setup provides isolation.
4. **Mocks go at the true boundary** — network is the right boundary for UI tests (use MSW). Real providers, routers, stores surface integration bugs. Module mocks only for hard boundaries (browser APIs, time, auth SDKs, feature flags).
5. **Loading states are part of the user workflow** — assert the loading checkpoint, then the result. Return `waitForLoadToFinish` from `setup()`.
6. **Avoid Hasty Abstractions (AHA)** — a helper is useful when it removes incidental setup and makes the scenario easier to read. It's harmful when it hides behavior, couples unrelated tests, or requires jumping multiple files. Prefer small, local `setup()` functions.
7. **Snapshots are small and intentional** — serialized config, error format, tiny primitives only. Large UI snapshots become update-by-reflex noise.

## Strategy: Match Test Level to Confidence Need

| Level | What it covers | When to use |
|---|---|---|
| Static | Syntax, types, lint | Always — caught before runtime |
| Unit | Pure logic, reducers, formatters | Branches hard to reach via UI |
| Integration | Components, providers, workflows | **Preferred for most UI** |
| E2E | Full system: login, routing | Critical paths only |

Integration tests give the best return: real component composition with providers and stores, without full browser cost.

## Mocking Strategy

- **Network boundary** — MSW handlers. Declare the response, assert the UI outcome. Never replicate server business logic. Assert request payloads only when the body is the meaningful contract (checkout, destructive actions).
- **Real providers** — render with real QueryClient, MemoryRouter, store. They surface integration bugs.
- **Module mocks** — for hard boundaries only: `IntersectionObserver`, `Date`, analytics SDKs, feature flags.

See [references/msw-mocking.md](references/msw-mocking.md) for handler patterns.

## Existing Projects

When adding tests to a low-coverage project, start with the most valuable use cases. Add tests around bugs being fixed, critical flows, and areas likely to change. One clear render helper + readable tests are more valuable than broad but brittle coverage.
