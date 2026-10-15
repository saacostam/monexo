# External Dependencies

This document explains how external dependencies are abstracted, injected, and consumed in this frontend React/TypeScript codebase. The goal is to protect business logic, clarify boundaries, and reduce coupling by following dependency inversion principles and using explicit dependency injection.

---

## What Not to Abstract or Mock

While many external dependencies benefit from abstraction and injection, some are better used directly without indirection:

- Utility and UI libraries such as React Hook Form, Zod, and React Query are stable, well-encapsulated, and designed to be used directly.
- Small or stable utility libraries like `uuid`, `date-fns`, or `dayjs` generally do not require abstraction.
- Libraries that provide declarative or compositional APIs with minimal side effects.
- Avoid over-abstraction for simplicity and maintainability.

For external services with complex APIs, side effects, or multiple implementations (e.g., Sentry, Datadog, analytics providers), adapters and dependency injection are recommended.

---

## Conceptual Overview

External dependencies include third-party libraries, API clients, and persistence abstractions. We organize these abstractions into three layers:

- **Adapters:** Wrap third-party libraries and normalize APIs. Framework-independent, reusable, and placed under `shared/adapters`. Each feature defines its own adapter interface in its domain folder.
- **Clients:** Encapsulate feature-specific API communication and asynchronous methods. They may include authentication or session details and live mainly in `shared/clients`.
- **Repositories:** Abstract persistence mechanisms (e.g., local storage, web DB).

The domain layer defines contracts (interfaces) for these abstractions. The infrastructure layer implements them. The application layer consumes them through React hooks.

Dependency injection uses React context providers at the UI layer to supply concrete implementations to the rest of the app.

---

## Multi-Adapter Aggregation and Injection Pattern

This section illustrates how multiple feature adapters are aggregated and injected via the core adapters context and provider.

### 1. Feature Adapter Interface Definition

```ts
// shared/adapters/error-monitoring/domain/error-monitoring-adapter.interface.ts

export interface ErrorMonitoringAdapter {
  report(
    error: unknown,
    ctx: {
      where: string;
    },
  ): void;
}
```

Each feature defines its adapter interface separately to encapsulate its external dependency.

### 2. Core Aggregated Adapters Interface

```ts
// shared/adapters/core/domain/adapters-interface.ts

import type { ErrorMonitoringAdapter } from "@/shared/adapters/error-monitoring/domain/error-monitoring-adapter.interface";

export interface Adapters {
  errorMonitoringAdapter: ErrorMonitoringAdapter;
  // ...other adapters aggregated here
}
```

The core Adapters interface groups all feature adapters.

### 3. Feature Adapter Implementation

```ts
// shared/adapters/error-monitoring/infra/mock-error-monitoring-adapter.ts

import type { ErrorMonitoringAdapter } from "@/shared/adapters/error-monitoring/domain/error-monitoring-adapter.interface";

export function useMockErrorMonitoringAdapter(): ErrorMonitoringAdapter {
  return {
    report: (error: unknown, ctx: { where: string }) => {
      console.log(`Mock report of error in ${ctx.where}:`, error);
    },
  };
}
```

### 4. Core Context and Hook

```ts
// shared/adapters/core/app/adapters-context.ts

import React from "react";
import type { Adapters } from "@/shared/adapters/core/domain/adapters-interface";

export const AdaptersContext = React.createContext<Adapters | null>(null);

export const useAdapters = (): Adapters => {
  const ctx = React.useContext(AdaptersContext);
  if (!ctx) {
    throw new Error("useAdapters must be used within AdaptersProvider");
  }
  return ctx;
};
```

### 5. Core Provider with Dependency Injection

```tsx
// shared/adapters/core/ui/adapters-provider.tsx

import React, { type PropsWithChildren, useMemo } from "react";
import { AdaptersContext } from "@/shared/adapters/core/app/adapters-context";
import { useMockErrorMonitoringAdapter } from "@/shared/adapters/error-monitoring/infra/mock-error-monitoring-adapter";

export function AdaptersProvider({ children }: PropsWithChildren) {
  const errorMonitoringAdapter = useMockErrorMonitoringAdapter();

  const adapters = useMemo(
    () => ({
      errorMonitoringAdapter,
      // ...other adapters
    }),
    [errorMonitoringAdapter],
  );

  return <AdaptersContext.Provider value={adapters}>{children}</AdaptersContext.Provider>;
}
```

### 6. Usage Example

```tsx
import React, { useEffect } from "react";
import { useAdapters } from "@/shared/adapters/core/app/adapters-context";

export function ExampleComponent() {
  const { errorMonitoringAdapter } = useAdapters();

  useEffect(() => {
    errorMonitoringAdapter.report(new Error("Example error"), { where: "ExampleComponent" });
  }, [errorMonitoringAdapter]);

  return <div>Error monitoring adapter example</div>;
}
```

### 7. App Root Orchestration

```tsx
// src/App.tsx

import React from "react";
import { AdaptersProvider } from "@/shared/adapters/core/ui/adapters-provider";
import { ExampleComponent } from "./somepath/ExampleComponent";

export function App() {
  return (
    <AdaptersProvider>
      <ExampleComponent />
    </AdaptersProvider>
  );
}
```

---

## Summary

This pattern modularizes external dependency abstractions per feature adapter, aggregates them in a core Adapters interface, and injects implementations via a shared React context provider.

This protects domain logic from direct coupling, improves testability, and enables flexible, centralized dependency management.

The same approach applies to clients and repositories with their own interfaces and providers.
