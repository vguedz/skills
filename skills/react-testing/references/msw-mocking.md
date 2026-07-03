# MSW Server Mocking

## One Rule

Declare the response. Assert the UI outcome. Never assert the request shape.

```
DO:  "When GET /users returns [{name: 'Alice'}], the page shows Alice"
DON'T: "The page called GET /users with correct query params"
```

Request assertions are implementation details — they break when you change HTTP client, add/remove params, refactor the data layer, or switch from REST to GraphQL. Response-driven tests survive all of these.

## Setup

```ts
// src/mocks/server.ts
import { setupServer } from 'msw/node'
const handlers = [ /* common defaults */ ]
export const server = setupServer(...handlers)
```

```ts
// src/test/setup.ts
import { server } from '@/mocks/server'
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

`onUnhandledRequest: 'error'` — never leave unmatched requests. If the component makes a call you didn't handle, the test fails immediately.

## Patterns

### Declare handlers per test with `server.use()`

```ts
test('shows users after fetch', async () => {
  server.use(http.get('/api/users', () =>
    HttpResponse.json([{ id: 1, name: 'Alice' }]),
  ))
  render(<UserList />)
  expect(await screen.findByText('Alice')).toBeVisible()
})
```

### Response types

```ts
// Valid data
server.use(http.get('/api/users', () => HttpResponse.json([{ id: 1, name: 'Alice' }])))
// Empty
server.use(http.get('/api/users', () => HttpResponse.json([])))
// Error status
server.use(http.get('/api/users', () => HttpResponse.json({ error: 'Server error' }, { status: 500 })))
// Network error
server.use(http.get('/api/users', () => HttpResponse.error()))
```

## Anti-patterns

| Don't | Do |
|---|---|
| Assert request payload with a spy in the resolver | Assert the UI outcome |
| Replicate server validation logic in the handler | Declare the exact response the test needs |
| Shared mutable state (`let shouldFail`) to switch handler behavior | Separate `server.use()` per test |
| `onUnhandledRequest: 'bypass'` | Always `'error'` |

Exception to "don't assert request": when the request body is the meaningful contract (checkout payload, destructive action where no visible outcome proves data was sent). Prefer asserting user-visible outcomes first.
