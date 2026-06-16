# NorthStar Database Design

## Data storage strategy

Phase 1 uses local SQLite storage inside the mobile app. Phase 2 introduces a Spring Boot backend with PostgreSQL.

## Entity model

### Habit
- id: string
- name: string
- description: string
- frequency: string
- streak: number
- createdAt: string
- updatedAt: string

### Todo
- id: string
- title: string
- description: string
- priority: string
- dueDate: string
- completed: boolean
- createdAt: string
- updatedAt: string

### Goal
- id: string
- title: string
- description: string
- targetDate: string
- progress: number
- status: string
- createdAt: string
- updatedAt: string

### JournalEntry
- id: string
- title: string
- content: string
- mood: string
- createdAt: string
- updatedAt: string

### Note
- id: string
- title: string
- content: string
- tags: string
- pinned: boolean
- createdAt: string
- updatedAt: string

### Expense
- id: string
- amount: number
- category: string
- date: string
- notes: string
- createdAt: string
- updatedAt: string

### Routine
- id: string
- name: string
- schedule: string
- activities: string
- createdAt: string
- updatedAt: string

## Tables and indexes

- `habits` table with index on `name` and `createdAt`
- `todos` table with index on `dueDate`, `priority`, `completed`
- `goals` table with index on `status` and `targetDate`
- `journal_entries` table with index on `createdAt`
- `notes` table with index on `tags` and `pinned`
- `expenses` table with index on `date` and `category`
- `routines` table with index on `schedule`

## Repository layer

The repository layer will expose CRUD operations for each entity and unify data access across local and future remote stores.

## Sync considerations

- Use local timestamps and conflict metadata for future sync.
- Keep the app usable when SQLite is the only available storage.
- Prepare entity models for eventual REST mapping.
