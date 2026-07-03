# React Testing Examples

Copy-safe patterns for common scenarios.

## Form Validation

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { LoginForm } from './LoginForm'

function setup() {
  const user = userEvent.setup()
  const onSubmit = vi.fn()
  render(<LoginForm onSubmit={onSubmit} />)
  return { user, onSubmit }
}

describe('LoginForm', () => {
  describe('when email is missing', () => {
    test('should show validation error - for submit with empty form', async () => {
      const { user } = setup()
      await user.click(screen.getByRole('button', { name: /log in/i }))
      expect(screen.getByText(/email is required/i)).toBeVisible()
    })
  })

  describe('when credentials are valid', () => {
    test('should call onSubmit with form data - for valid submission', async () => {
      const { user, onSubmit } = setup()
      await user.type(screen.getByLabelText(/email/i), 'user@example.com')
      await user.click(screen.getByRole('button', { name: /log in/i }))
      expect(onSubmit).toHaveBeenCalledWith({ email: 'user@example.com', password: 'secret123' })
    })
  })
})
```

## Async States with MSW

```tsx
import { render, screen, waitForElementToBeRemoved } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { http, HttpResponse } from 'msw'
import { server } from '@/mocks/server'
import { UserList } from './UserList'

function setup() {
  render(<UserList />)
  return {
    waitForLoadToFinish: () =>
      waitForElementToBeRemoved(() => screen.getByText(/loading/i)),
  }
}

describe('UserList', () => {
  describe('when API returns users', () => {
    test('should display user names - after data loads', async () => {
      server.use(http.get('/api/users', () =>
        HttpResponse.json([{ id: 1, name: 'Alice' }]),
      ))
      const { waitForLoadToFinish } = setup()
      await waitForLoadToFinish()
      expect(screen.getByText('Alice')).toBeVisible()
    })
  })

  describe('when the API fails', () => {
    test('should show error message - on network failure', async () => {
      server.use(http.get('/api/users', () => HttpResponse.error()))
      const { waitForLoadToFinish } = setup()
      await waitForLoadToFinish()
      expect(screen.getByText(/failed to load/i)).toBeVisible()
    })
  })
})
```

## Multiple Providers

```tsx
import { render, screen, waitForElementToBeRemoved } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { MemoryRouter } from 'react-router'
import { Dashboard } from './Dashboard'

function setup(route = '/dashboard') {
  const user = userEvent.setup()
  const queryClient = new QueryClient({ defaultOptions: { queries: { retry: false } } })
  function Wrapper({ children }: { children: React.ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        <MemoryRouter initialEntries={[route]}>{children}</MemoryRouter>
      </QueryClientProvider>
    )
  }
  render(<Dashboard />, { wrapper: Wrapper })
  return { user, queryClient, waitForLoadToFinish: () =>
    waitForElementToBeRemoved(() => screen.getByText(/loading/i)),
  }
}

describe('Dashboard', () => {
  test('should show welcome message - for authenticated user', async () => {
    const { waitForLoadToFinish } = setup()
    await waitForLoadToFinish()
    expect(screen.getByText(/welcome/i)).toBeVisible()
  })
})
```
