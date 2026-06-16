# ADR 005: Repository Pattern

## Status
Accepted

## Context
The app needs a clean separation between business logic and persistence as it evolves from local storage to sync-enabled backend storage.

## Decision
Use the Repository Pattern for data access.

## Consequences
- Decouples UI and domain code from SQLite implementation details.
- Eases future migration to remote APIs.
- Simplifies testing by allowing mock repository implementations.
- Encourages consistent CRUD interfaces across entities.
