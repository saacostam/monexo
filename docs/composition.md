# Composition

This document explains the composition architecture pattern used to build and coordinate feature modules in the UI layer.

## Feature Islands

- Feature islands are independent React components encapsulating a specific feature.
- Each feature island manages its own lifecycle, including data fetching and mutations using React Query.
- They share a global React Query cache, enabling efficient and consistent data access across features.
- The real unit of composition is the UI feature island as an independently managed UI component.
- It is recommended to pass lifecycle callbacks like `onSuccess`, `onError`, and `onSettled` as dependency injection to control behavior externally.

Here is a simplified example of a feature island component with lifecycle callbacks:

```tsx
import React from "react";
import { useQuery } from "react-query";

export interface CreateExpenseProps {
  onError: (e: unknown) => void;
  onSuccess: () => void;
  onSettled: () => void;
}

export function CreateExpense({ onError, onSuccess, onSettled }: CreateExpenseProps) {
  const { data, error, isLoading } = useQuery("categories", fetchCategories, {
    onError,
    onSuccess,
    onSettled,
  });

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error loading categories</div>;

  return <div>{/* Render UI for creating an expense using categories data */}</div>;
}
```

## Composer with Slots Pattern

- Composers act as coordinators that manage mounting and rendering multiple feature islands.
- They use a slots pattern, where slots are React components passed as `ComponentType<Props>`.
- Slots enable dependency injection by passing components and their props, allowing flexible composition.
- This pattern improves testability by isolating dependencies and enabling mocking individual slots.

Here is a simplified example of a composer using slots to coordinate feature islands:

```tsx
import type { ComponentType } from "react";

// Slot prop type
export type DashboardCoordinatorSlot = ComponentType<{ search: string }>;

// Props with slots
export interface DashboardCoordinatorProps {
  search: string;
  setSearch: (s: string) => void;

  ExpensesBreakdown: DashboardCoordinatorSlot;
  ExpensesStats: DashboardCoordinatorSlot;
  ExpensesTable: DashboardCoordinatorSlot;
}

export function DashboardCoordinator({ search, setSearch, ExpensesBreakdown, ExpensesStats, ExpensesTable, }: DashboardCoordinatorProps) {
  return (
    <>
      <ExpensesStats search={search} setSearch={setSearch} />
      <ExpensesBreakdown search={search} setSearch={setSearch} />
      <ExpensesTable search={search} setSearch={setSearch} />
    </>
  );
}
```

## Goals of Composition

- Enhance modularity and independence of features.
- Simplify testing by reducing hard-coded dependencies and combinatorial mocks.
- Enable flexible assembly of complex UI from independent feature islands.
- Maintain clear ownership and responsibility boundaries.

## Composition Constraints

- Composition primarily occurs at the UI layer.
- Circular dependencies between features must be avoided.
- The layered direction rules from the architecture apply: UI → App → Domain.

## Folder Structure and Prop Usage

- Folder structure follows established conventions for features and layers.
- Heavy prop passing is common to support dependency injection and composition.

This composition pattern supports scalable, maintainable, and testable UI architecture aligned with the overall pragmatic Clean Architecture principles.

---
