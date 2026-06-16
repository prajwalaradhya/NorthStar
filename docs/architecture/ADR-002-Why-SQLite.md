# ADR 002: Why SQLite

## Status
Accepted

## Context
NorthStar is offline-first and must persist data locally without network connectivity.

## Decision
Use SQLite as the local storage engine.

## Consequences
- Provides reliable local persistence on mobile devices.
- Supports structured queries and indexing for efficient data access.
- Works well with Expo through Expo SQLite.
- Creates a strong foundation for future sync with a backend.
