# Folder Structure

This document explains the folder structure conventions and architectural layering used in this codebase. It aims to provide clarity on organization, responsibilities, and pragmatic trade-offs to help developers navigate and extend the project effectively.

---

## Top-Level `src` Structure

This section provides an overview of the top-level organization of the `src` folder, describing its key subfolders and their typical contents.

The `src` folder is organized into two primary subfolders:

- **features/**: Contains vertical feature modules, each with their own horizontal layers and submodules.
- **shared/**: Contains reusable shared code, utilities, adapters, components, and other cross-cutting concerns.

There is also a `tests/` folder at the top level, mainly for test setup, shared utilities, and initialization.

Inside both `features/` and `shared/`, the concepts of horizontal layering and module/submodule organization apply consistently.

This top-level division helps separate feature-specific code from generic, reusable infrastructure and utilities, improving clarity and maintainability.

---

## Conceptual Overview

The folder structure is organized along two key dimensions:

- **Horizontal Layers:** These separate concerns by technical role, roughly aligning with a clean architecture approach adapted for React frontend.
- **Vertical Modules:** These group code by feature or domain entity, improving locality, discoverability, and ownership.

Together, these dimensions create a clear yet flexible organization of the code.

---

## Horizontal Layers

The horizontal layers represent major technical responsibilities:

- **Domain:** Business rules and interfaces, framework-agnostic and side-effect free.
- **Infrastructure (Infra):** Implementations of external dependencies, API clients, adapters.
- **App:** Orchestration layer containing React hooks, async logic, context consumers.
- **UI:** React components responsible for rendering and user interaction.
- **Test (pseudo-layer):** Shared drivers and mock factories supporting tests, providing reusable test utilities.

This layering is a deliberate compromise for frontend React development, where some boundary bleeding (e.g., React usage in App, UI, and Infra) is inevitable.

---

## Vertical Modules and Soft Boundaries

Vertical slicing groups related code by feature or domain entity, often as modules with submodules.

- Modules co-locate domain, app, UI, infra, and test code related to a specific feature.
- Boundaries between modules are **soft**, relying on developer discipline rather than strict enforcement.
- This organization encourages ownership and makes code easier to find and understand.

---

## Example Folder Structure

```plaintext
src/features/category/
├── core/
│   ├── app/
│   ├── domain/
│   ├── infra/
│   └── test/  # Shared drivers and mock factories
├── create/
│   ├── ui/
│   └── test/
├── delete/
│   ├── ui/
│   └── test/
├── manage-category/
│   ├── app/
│   ├── ui/
│   └── test/
├── stats/
│   ├── ui/
│   └── test/
├── table/
│   ├── ui/
│   └── test/
└── update/
    ├── ui/
    └── test/
```

- Each submodule groups related code by feature and layer.
- `core/` includes full horizontal layers: `app/`, `domain/`, `infra/`, plus `test/`.
- Other submodules have mostly UI and test folders.
- The `test/` pseudo-layer holds shared drivers and mock factories to support tests.
- Actual test files are colocated with the code they test, not inside `test/` folders.
- This structure supports clear separation of concerns and easy navigation.


---

## Naming and Organization Principles

- Folder names correspond to features or technical layers.
- Use clear, consistent naming to indicate responsibility (e.g., `domain/`, `app/`, `ui/`, `infra/`).
- Group related files tightly to reduce navigation overhead.
- Keep feature modules focused and cohesive.

---

## Caveats and Trade-offs

- Horizontal layering in frontend React projects is less common and adds verbosity.
- Boundaries are soft; no linting or tooling enforces structure.
- React’s nature causes some cross-layer bleeding, accepted pragmatically.
- Developer discipline is key to maintaining clarity and prevent architectural erosion.

---

## Summary

This folder structure balances clean architectural principles with frontend pragmatism. It facilitates clarity, testability, and maintainability while embracing React’s realities.

For a broader architectural context, see [index.md](./index.md).
