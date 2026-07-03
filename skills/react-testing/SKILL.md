---
name: react-testing
description: "Use when writing React component tests, selecting elements by role/label/text, simulating user events, or testing async UI behavior."
---

# React Testing

Every test is a **user workflow** — arrange the screen like a user encounters it, act from their controls, assert what they see. Queries map to accessibility surface; interactions use `userEvent` which models real typing/clicking/tabbing.

## Quick Start

```tsx
import { render, screen, waitForElementToBeRemoved } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

function setup() {
  const user = userEvent.setup();
  render(<MyForm />);
  return {
    user,
    waitForLoadToFinish: () =>
      waitForElementToBeRemoved(() => screen.getByText(/loading/i)),
  };
}

test("shows success after valid submission", async () => {
  const { user, waitForLoadToFinish } = setup();
  await user.type(screen.getByLabelText(/email/i), "a@b.com");
  await user.click(screen.getByRole("button", { name: /submit/i }));
  await waitForLoadToFinish();
  expect(screen.getByText(/success/i)).toBeVisible();
});
```

## Workflow

1. **Map user workflows** — list every user-visible scenario (loading, empty, success, error, edge). Write them as empty `describe`/`test` blocks.
   *Criterion: every state has a named block, no bodies yet.* See [references/testing-workflow.md](references/testing-workflow.md).
2. **Choose test level** — integration (preferred for UI) > unit (pure logic) > E2E (critical paths).
3. **Write each test as a user workflow** (AAA): `setup()` → `userEvent` → jest-dom matchers.
   *Criterion: no inline `render()`, no inline `userEvent.setup()`, no `beforeEach` for setup.*
4. **Run suite** — tests pass, lint passes, types pass. Match every network call with an MSW handler.
5. **Self-audit** — run Quality Loop below.

## Query Priority

| Priority | Query | When |
|----------|-------|------|
| 1 | `getByRole` + `name` | Matches assistive tech |
| 2 | `getByLabelText` | Form fields |
| 3 | `getByPlaceholderText` | Inputs |
| 4 | `getByText` | Visible text |
| 5 | `getByDisplayValue` | Input values |
| 6 | `getByTestId` | Last resort |

Always use `screen.` queries.

## Setup Pattern

Every test **must** use a `setup()` function for the arrange phase. It encapsulates `render()`, `userEvent.setup()`, mock creation, providers, and loading checkpoints. Pass test-specific config as props.

```tsx
function setup(props?: { disabled?: boolean }) {
  const user = userEvent.setup();
  const onSubmit = vi.fn();
  render(<MyComponent onSubmit={onSubmit} disabled={props?.disabled} />);
  return { user, onSubmit };
}
```

**DON'T** inline `render()` or `userEvent.setup()` in test bodies. If two tests share setup, the function is the abstraction.

## Test Structure

**Naming**: `"should <result> - for <action>"`. Group scenarios under `describe` describing conditions.

**File layout**: co-locate tests next to source (`Button.test.tsx` beside `Button.tsx`). Shared utilities in `src/test-utils.tsx`.

**Async**: `findBy*` to wait for appearance, `waitForElementToBeRemoved` for disappearance. Return `waitForLoadToFinish` from `setup()`. Avoid manual `act`.

**Assertions**: `toBeVisible()` over `toBeInTheDocument()`, `not.toBeInTheDocument()` for removal, `toBeDisabled()`, `toHaveTextContent()`, `toHaveBeenCalledWith()`.

## Quality Loop

Before shipping, verify every item:

- [ ] `setup()` used everywhere — no inline `render()` or `userEvent.setup()`
- [ ] Queries use `getByRole`/`getByLabelText` — no test IDs unless unavoidable
- [ ] Async waits use `findBy*` or `waitForElementToBeRemoved` — no `setTimeout`
- [ ] Assertions use jest-dom — `toBeVisible()`, `toBeDisabled()`, `not.toBeInTheDocument()`
- [ ] No implementation details — no state, DOM structure, or child method assertions
- [ ] No conditionals (`if`/`switch`/ternary) in test code
- [ ] MSW handlers per-test with `server.use()` — no shared mutable handler state
- [ ] `onUnhandledRequest: 'error'` set — no unmatched requests escape
- [ ] Suite, lint, types all pass

## References

- When to plan coverage vs when to write → [references/testing-workflow.md](references/testing-workflow.md)
- Faking API responses and asserting outcomes → [references/msw-mocking.md](references/msw-mocking.md)
- Waiting for elements to appear/disappear → [references/testing-appearance-disappearance.md](references/testing-appearance-disappearance.md)
- File/directory conventions for suites → [references/test-organization.md](references/test-organization.md)
- Copy-safe examples → [EXAMPLES.md](EXAMPLES.md)
