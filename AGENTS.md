# Monexo Development Guide

## Entry Point

Start here for any task: [Architecture overview](./docs/architecture.md)

## Common Scenarios

**Adding a new feature:**
- **Architecture**: [Architecture overview](./docs/architecture.md)
- **Folder structure**: [Folder structure](./docs/folder-structure.md)
- **UI composition**: [UI composition](./docs/composition.md)

**Understanding data flow:**
- **Async data**: [Async data fetching](./docs/architecture.md) (see Async section)
- **Error handling**: [Error patterns](./docs/errors.md)
- **External dependencies**: [External dependencies guide](./docs/external-dependencies.md)

**Testing and quality:**
- **Testing strategy**: [Testing guide](./docs/testing.md)
- **Async queries**: [Async query testing](./docs/testing-library-async-query-guidelines.md)
- **Driver pattern**: [Driver pattern](./docs/testing.md) (see Driver section)

**Forms and validation:**
- **Form handling**: [Form patterns](./docs/forms.md)
- **Error mapping**: [Error mapping](./docs/errors.md)
- **Validation**: [Validation schemas](./docs/forms.md) (Zod integration)

## Key Architectural Concepts

- **Layered structure**: Horizontal layers (domain, feature, shared, app) with vertical module organization
- **Feature islands**: Independent UI modules with own data and lifecycle
- **Soft boundaries**: Dependency rules that keep layers separate without hard enforcement
- **Slots pattern**: Flexible component composition for testability
- **Testing diamond**: Unit + integration tests with driver pattern

## Quick Links

- [Folder structure details](./docs/folder-structure.md)
- [External dependencies guide](./docs/external-dependencies.md)
- [UI composition patterns](./docs/composition.md)
- [Error handling patterns](./docs/errors.md)
