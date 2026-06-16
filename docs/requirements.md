# NorthStar Requirements

## Functional Requirements

1. Habit tracking
   - Create, view, update, and delete habits.
   - Record completion and calculate streaks.
   - Support habit frequency and tracking history.

2. Routine management
   - Define routines with multiple activities.
   - Schedule routine reminders.
   - Mark routine activities as complete.

3. To-do management
   - Create, edit, delete, and complete todos.
   - Set due dates, priorities, and search/filter tasks.

4. Goal tracking
   - Define goals with milestones and progress.
   - Track goal status and completion percentage.

5. Journaling & reflection
   - Capture journal entries with mood tracking.
   - Search and review past entries.

6. Notes & quick capture
   - Create, edit, delete, and tag notes.
   - Pin notes for quick access.

7. Expense tracking
   - Add, edit, and categorize expenses.
   - View expense summaries by day and month.

8. Analytics & dashboard
   - Display productivity metrics and summaries.
   - Show habit streaks, goal progress, and upcoming tasks.

9. Local data management
   - Persist application data using SQLite.
   - Implement a repository layer for data access.

10. Notifications
   - Schedule habit, routine, and goal reminders.
   - Provide user control over notification settings.

## Non-functional Requirements

- Offline-first behavior with local storage.
- Privacy-first design: user data stays local until sync is enabled.
- Performance with low memory usage and fast app startup.
- Maintainability using clean architecture and modular code.
- Cross-platform compatibility with React Native and Expo.

## Platform & Environment Requirements

- Android as the initial supported platform.
- Compatibility with physical devices for development and testing.
- Minimal tooling footprint due to limited RAM.

## Constraints

- Limited RAM (8 GB) in the development environment.
- Avoid heavy tooling and concurrent background services.
- Use physical Android device instead of emulator when possible.

## Future Requirements

- User authentication with cloud sync.
- Backend REST APIs and PostgreSQL data storage.
- Dockerized deployment and Kubernetes orchestration.
- CI/CD pipeline for automated testing and deployment.
