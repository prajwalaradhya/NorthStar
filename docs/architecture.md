# NorthStar Architecture

## Overview

NorthStar is built as a monorepo with a React Native / Expo frontend and a future Java Spring Boot backend. The architecture is centered around offline-first local storage and a clean separation between UI, domain, and persistence.

## Architectural principles

- Offline-first design
- Clean Architecture with layered separation
- Repository Pattern for data access
- Interface-driven dependencies
- Dependency Inversion Principle
- Single responsibility and modular components

## Frontend architecture

- UI layer: React Native screens and components
- State layer: Zustand stores for app state and domain state
- Repository layer: data access abstractions for habits, todos, goals, notes, journals, expenses
- Persistence layer: SQLite via Expo SQLite
- Services: notification scheduling, date handling, sync orchestration

## Data flow

1. User interacts with UI.
2. UI dispatches state changes and domain commands.
3. Repository layer persists and loads data from SQLite.
4. Services maintain offline behavior and prepare sync payloads.
5. Future sync layer exchanges data with Spring Boot APIs.

## Technology stack

- React Native + Expo for mobile UI
- TypeScript for typed code quality
- Zustand for lightweight state management
- Expo SQLite for local persistence
- Expo Notifications for reminders
- Day.js for date and time operations

## Future backend architecture

- Java 21 LTS and Spring Boot 3.x
- Maven 3.9.x build ecosystem
- PostgreSQL as primary persistent storage
- REST API design for sync, auth, and data access

## Deployment architecture

- Docker containers for frontend and backend
- Docker Compose for local development
- Kubernetes for production orchestration
- AWS infrastructure for cloud deployment

## Component boundaries

- `frontend/`: mobile application assets and source code
- `backend/`: Java service implementation and API design
- `docs/`: architecture, requirements, planning, and workflow documentation
- `kubernetes/`: cluster manifests and deployment config

## Risk mitigation

- Keep feature scope small for MVP delivery.
- Use repository abstractions to isolate storage concerns.
- Build offline-first behavior before sync.

## Notes

The architecture is designed to support incremental evolution from a local-first mobile app to a synchronized cloud-enabled system.
