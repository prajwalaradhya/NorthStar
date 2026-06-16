# ADR 004: Offline-first architecture

## Status
Accepted

## Context
Users need reliable access to their productivity data even when they have no internet connection.

## Decision
Design the app to work primarily against local storage and defer synchronization to later phases.

## Consequences
- Data remains available without network access.
- The app can start faster and remain responsive.
- Future sync is architected as a separate layer.
- Offline-first reduces reliance on cloud services for day one value.
