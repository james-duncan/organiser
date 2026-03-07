# Storage Layer

## IndexedDB via Dexie.js

All data stored locally using IndexedDB for offline-first capability.

## Repository Interface

```typescript
interface IItemRepository {
  getAll(): Promise<Item[]>;
  getById(id: string): Promise<Item | undefined>;
  create(item: Omit<Item, 'id'>): Promise<Item>;
  update(id: string, item: Partial<Item>): Promise<Item>;
  delete(id: string): Promise<void>;
  getByType(type: ItemType): Promise<Item[]>;
  getByStatus(status: ItemStatus): Promise<Item[]>;
  getByPriority(priority: Priority): Promise<Item[]>;
  getByParentId(parentId: string): Promise<Item[]>;  // Get subtasks
  getRootItems(): Promise<Item[]>;  // Items without parent
}
```

## Database Schema

```typescript
interface OrganiserDB {
  items: Item;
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
    │ IItemRepo│  ← Interface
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
