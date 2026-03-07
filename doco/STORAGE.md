# Storage Layer

## IndexedDB via Dexie.js

All data stored locally using IndexedDB for offline-first capability.

## Repository Interface

```typescript
interface ITaskRepository {
  getAll(): Promise<Task[]>;
  getById(id: string): Promise<Task | undefined>;
  create(task: Omit<Task, 'id'>): Promise<Task>;
  update(id: string, task: Partial<Task>): Promise<Task>;
  delete(id: string): Promise<void>;
  getByStatus(status: TaskStatus): Promise<Task[]>;
  getByPriority(priority: Priority): Promise<Task[]>;
}
```

## Database Schema

```typescript
interface OrganiserDB {
  tasks: Task;
  events: Event;
  timeEntries: TimeEntry;
  pomodoroSessions: PomodoroSession;
  tags: Tag;
}
```

## Future Cloud Sync

Repository pattern allows swapping local implementation:

```
┌─────────────────┐
│  Domain Layer  │
└────────┬────────┘
         │
    ┌────▼────┐
    │ ITaskRepo│  ← Interface
    └────┬────┘
         │
    ┌────┴────┐
    │         │
┌───▼───┐ ┌───▼───┐
│Local  │ │Cloud  │  ← Implementations
│ Repo  │ │ Repo  │
└───────┘ └───────┘
```

Storage interface uses UUIDs for all entities to prevent sync conflicts.
