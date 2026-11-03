## Purpose

Lore Atlas is designed as a maintainable application for organizing and exploring fictional universes.

Its architecture aims to keep the user interface, application workflows, domain rules, and infrastructure concerns separate.

This separation allows the application to evolve without tightly coupling its core functionality to specific frameworks or storage technologies.

## Architectural Approach

Lore Atlas follows a pragmatic layered architecture inspired by Clean Architecture and Hexagonal Architecture principles.

The application is organized into four main layers:

### Presentation

Responsible for rendering the user interface and handling user interactions.

Examples:
- Pages and UI components
- Forms and dialogs
- UI state management
- React hooks

The Presentation layer must not access the database directly.

### Application

Responsible for implementing application use cases and coordinating operations.

Examples:
- Creating and renaming universes
- Creating entities
- Managing relationships
- Attaching media

The Application layer coordinates domain rules and repository operations without depending on specific storage implementations.

### Domain

Contains the core concepts and business rules of Lore Atlas.

Examples:
- Universe
- Entity
- Relationship
- Media
- Domain validation rules

The Domain layer must not depend on React, IndexedDB, or remote APIs.

### Infrastructure

Contains technical implementations of external dependencies.

Examples:
- IndexedDB persistence
- Local media storage
- Repository implementations
- Database migrations
- Remote API integration

Infrastructure implements the contracts required by the application and domain layers.

## Core Architectural Principles

1. **Separation of Concerns** — each layer has a clearly defined responsibility.
2. **Dependency Inversion** — core application logic depends on abstractions rather than concrete infrastructure implementations.
3. **Storage Independence** — business logic must not depend on a specific storage technology.
4. **Testability** — domain rules and application use cases should be testable independently of the UI and database.
5. **Pragmatism** — architectural complexity should grow only when justified by actual application requirements.

## Future Extensibility

The initial implementation uses local storage.

The architecture should allow the introduction of a remote backend without requiring a complete rewrite of the Presentation and Domain layers.

Remote synchronization, authentication, and conflict resolution are considered future capabilities.