# Test File Organization

## Recommended: Co-location

```
src/components/Button/Button.tsx
src/components/Button/Button.test.tsx
```

Discoverable, short imports, moves together on refactor, orphans visible.

## Alternative: `__tests__/` Directory

Use when a module needs multiple test files (e.g., `CheckoutForm.validation.test.tsx`, `CheckoutForm.submission.test.tsx`). Don't use for single-file test modules.

## Alternative: Dedicated `tests/` Directory

For E2E tests (top-level `e2e/`) and cross-module integration suites. Not for component tests.

## Shared Utilities

### Single `src/test-utils.tsx` (Recommended)

Re-export render with providers, `screen`, `userEvent`, and fixtures from one file:

```tsx
import { render, RenderOptions, screen, waitFor, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { MemoryRouter } from 'react-router'

export function renderWithProviders(ui: ReactElement, { route = '/' } = {}) {
  const queryClient = new QueryClient({ defaultOptions: { queries: { retry: false } } })
  const user = userEvent.setup()
  function Wrapper({ children }: { children: React.ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        <MemoryRouter initialEntries={[route]}>{children}</MemoryRouter>
      </QueryClientProvider>
    )
  }
  return { user, queryClient, ...render(ui, { wrapper: Wrapper }) }
}

export { screen, userEvent, waitFor, within }
```

When it grows too large, split into `src/test/` directory with index.ts barrel.

## Fixtures

Prefer factory functions over static JSON:

```ts
export function createUser(overrides?: Partial<User>): User {
  return { id: 'user-1', name: 'Alice', email: 'alice@example.com', role: 'user', ...overrides }
}
```

| Scope | Location |
|---|---|
| Shared across project | `src/test/fixtures/` |
| Specific to one module | `./__fixtures__/` next to module |

## Mock Organization

| Type | Location |
|---|---|
| Module mocks (automock) | `src/__mocks__/` |
| MSW server instance | `src/mocks/server.ts` |
| MSW handlers by domain | `src/mocks/handlers/` |
| Inline mocks for one test file | Top of the test file |
