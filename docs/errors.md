# Errors

This document describes the error handling model and patterns used throughout the application layers.

## Domain-Level Errors

A single domain error abstraction, `DomainError`, is used to represent failures originating from the domain or external dependencies like API clients or adapters.

### DomainError Characteristics

- Contains a domain-specific error type, akin to HTTP status codes (e.g., `BAD_REQUEST`, `NOT_FOUND`, `UNAUTHORIZED`).
- Includes a user-facing message (`userMsg`) safe to display in the UI.
- Optionally includes field-level error details for granular validation feedback.
- Treated as data, allowing full context logging and consistent user messaging.

### Creating and Throwing Domain Errors

Domain errors are typically created and thrown by API clients or adapters when receiving error responses:

```typescript
throw new DomainError({
  type: DomainErrorType.UNAUTHORIZED,
  userMsg: "You are not authorized to perform this action.",
  msg: `HTTP 401 Unauthorized: ${errorDetails}`,
  fields: [
    { name: "email", message: "Invalid email format." },
  ],
});
```

Business logic should avoid throwing errors and instead represent invalid states explicitly.

## Error Handling in the UI Layer

### Query Errors

For async data fetching (queries), errors are handled by rendering an error component that:

- Displays a user-friendly message
- Provides a retry mechanism
- Logs the error for diagnostics

Example:

```tsx
<QueryError
  msg="Unable to load data."
  retry={refetchFunction}
  error={errorObject}
  where="Component.query.isError"
/>
```

### Mutation Errors

Mutation errors trigger notifications with user-friendly messages:

```typescript
function onMutationError(error: unknown) {
  const msg = getErrorCopy(error, "Operation failed.");
  notificationAdapter.notify({
    type: "error",
    title: "Error",
    msg,
  });
}
```

### Form Errors

Forms use validation libraries for inline field errors and may show root-level errors for general failures.

User-friendly messages are extracted using `getErrorCopy`:

```tsx
{rootErrorMessage && <Alert color="red" title={rootErrorMessage} />}
<TextInput error={errors.name?.message} />
```

A helper utility maps `DomainError`s to form errors. It sets a root error for the overall message and inline errors for specific fields:

```typescript
FormUtils.handleApiErrors({
  error,
  setError,
});
```

This allows domain errors with rich context to be properly represented in forms.


## Error Boundaries

Unexpected errors that are not domain errors fall through to an error boundary component which:

- Catches errors in the React component tree
- Logs error and stack trace
- Renders a fallback UI with a friendly message

Example:

```tsx
class MainErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError(error: Error) {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error("Caught error:", error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <FallbackUI />;
    }
    return this.props.children;
  }
}
```

## Logging and Observability

- Both domain errors and unexpected errors should be logged with full context.
- User messages should never expose sensitive information.
- Domain error types guide categorization and handling.

## Extensibility

- `DomainErrorType` usually mirrors HTTP status codes but is a domain-specific abstraction.
- New error types can be added as needed following this pattern.

---

This model promotes clear error semantics, consistent user messaging, and robust error handling across layers.
