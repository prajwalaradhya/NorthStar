# NorthStar API Design

## API principles

- RESTful resources for core entities.
- Simple, versioned endpoints.
- JSON payloads for data exchange.
- Authentication and authorization in later phases.

## Planned endpoints

### Habits
- `GET /api/v1/habits`
- `GET /api/v1/habits/{id}`
- `POST /api/v1/habits`
- `PUT /api/v1/habits/{id}`
- `DELETE /api/v1/habits/{id}`

### Todos
- `GET /api/v1/todos`
- `GET /api/v1/todos/{id}`
- `POST /api/v1/todos`
- `PUT /api/v1/todos/{id}`
- `DELETE /api/v1/todos/{id}`

### Goals
- `GET /api/v1/goals`
- `GET /api/v1/goals/{id}`
- `POST /api/v1/goals`
- `PUT /api/v1/goals/{id}`
- `DELETE /api/v1/goals/{id}`

### Journal entries
- `GET /api/v1/journal-entries`
- `GET /api/v1/journal-entries/{id}`
- `POST /api/v1/journal-entries`
- `PUT /api/v1/journal-entries/{id}`
- `DELETE /api/v1/journal-entries/{id}`

### Notes
- `GET /api/v1/notes`
- `GET /api/v1/notes/{id}`
- `POST /api/v1/notes`
- `PUT /api/v1/notes/{id}`
- `DELETE /api/v1/notes/{id}`

### Expenses
- `GET /api/v1/expenses`
- `GET /api/v1/expenses/{id}`
- `POST /api/v1/expenses`
- `PUT /api/v1/expenses/{id}`
- `DELETE /api/v1/expenses/{id}`

### Routines
- `GET /api/v1/routines`
- `GET /api/v1/routines/{id}`
- `POST /api/v1/routines`
- `PUT /api/v1/routines/{id}`
- `DELETE /api/v1/routines/{id}`

### Sync endpoints (future)
- `POST /api/v1/sync/push`
- `GET /api/v1/sync/pull`
- `POST /api/v1/sync/conflicts`

### Authentication (future)
- `POST /api/v1/auth/signup`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/refresh`

## Payload contract example

```json
{
  "id": "uuid",
  "title": "Sample Goal",
  "description": "Track progress",
  "targetDate": "2026-12-31",
  "progress": 40,
  "status": "in_progress"
}
```

## Error handling

- Use standard HTTP status codes: 200, 201, 400, 404, 500.
- Return structured error payloads with code and message.

## Future considerations

- Add pagination, filtering, and search parameters.
- Add user-specific resources under `/api/v1/users/{userId}`.
- Implement strong sync semantics for offline/online reconciliation.
