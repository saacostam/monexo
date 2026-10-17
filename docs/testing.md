# Testing Strategy and Practices

## Architectural Testing Strategy

Our testing approach follows a **testing diamond** strategy:

- **Unit tests** focus on domain logic, verifying business rules and invariants in isolation.
- **Integration tests** validate application behavior and UI interactions, mocking only external dependencies at well-defined boundaries.
- **End-to-end (e2e) tests** cover critical user flows with full system integration but are less common due to higher maintenance overhead.

```
   Unit Tests
      /\
     /  \
    /    \
   /      \
Integration Tests
```

Integration tests simulate realistic user flows close to end-to-end tests but remain resilient and maintainable by mocking external systems via dependency injection.

Tests are typically organized according to a layered folder structure to promote clarity and ownership.


## Dependency Injection and Mocking

We use **dependency inversion** to abstract external dependencies behind interfaces. This creates clear boundaries between application code and external systems.

- Dependencies are injected via context providers or similar mechanisms.
- In tests, utilities wrap components or modules with required providers and allow easy overriding of dependencies. For example:

```ts
function renderWithProviders(ui, { providers, ...options } = {}) {
  // Wrap ui with required context providers for dependencies
  // Allow overriding mocks or fakes as needed
  return render(ui, { wrapper: ProvidersWrapper, ...options });
}
```

- Mocks typically provide full default implementations with overrides to customize behavior per test.

This pattern avoids direct mocking of implementation details and promotes test resilience.


## Driver Pattern for UI Testing

The driver pattern encapsulates common UI queries and interactions, improving test readability and intent.

- Base driver classes define reusable query methods.
- Feature-specific drivers extend base drivers to add feature-relevant queries.

Example:

```ts
class BaseDriver {
  getSubmitButton() {
    return screen.getByRole('button', { name: /submit/i });
  }

  async findContent() {
    return await screen.findByTestId('content');
  }
}

class FeatureDriver extends BaseDriver {
  getFeatureRow(identifier: string) {
    return screen.getByText(identifier);
  }

  async findLoadingIndicator() {
    return await screen.findByTestId('loading-indicator');
  }
}
```

The driver pattern encourages explicit query usage and helps avoid anti-patterns like nested polling or unnecessary retries.


## Testing Best Practices

- Always mock external dependencies via dependency injection abstractions, not directly.
- If tests become brittle or complex, consider refactoring with dependency inversion or component decomposition.
- Cover both **happy** and **sad** paths to ensure robust behavior.
- End-to-end (e2e) tests are also valuable for critical user flows but are less common due to higher maintenance overhead.


### Testing with UI Composition Slots

UI composition using slots enables flexible injection of mock components during testing, reducing the need to mock deeply nested child components.

This approach enhances test isolation, speed, and maintainability by allowing smaller pieces of the UI to be tested independently.

Example:

```tsx
// Mock components to replace slots
function MockExpensesStats({ search }: { search: string }) {
  return <div data-testid="mock-stats">Stats for: {search}</div>;
}

function MockExpensesTable({ search }: { search: string }) {
  return <div data-testid="mock-table">Table for: {search}</div>;
}

function TestDashboard() {
  const [search, setSearch] = React.useState("");

  return (
    <DashboardCoordinator
      search={search}
      setSearch={setSearch}
      ExpensesStats={MockExpensesStats}
      ExpensesBreakdown={() => <div data-testid="mock-breakdown">Mock Breakdown</div>}
      ExpensesTable={MockExpensesTable}
    />
  );
}
```

This approach ensures tests are maintainable, realistic, and fast while preserving clear architectural boundaries.
