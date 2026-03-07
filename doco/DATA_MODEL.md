# Data Model

## Unified Item Interface

Tasks and Events are now the same entity. An item can be:
- A todo/checklist item (task)
- A scheduled event with time range

```typescript
interface Item {
  id: string;                // UUID
  parentId: string | null;   // UUID of parent item (for nested subtasks)
  title: string;
  description: string;
  type: ItemType;            // 'task' | 'event'
  status: ItemStatus;        // 'pending' | 'in_progress' | 'completed'
  priority: Priority;        // 'high' | 'medium' | 'low' | 'none'

  // Scheduling (for events)
  startTime: Date | null;    // null for tasks
  endTime: Date | null;      // null for tasks
  allDay: boolean;           // true for all-day events

  // Recurrence (for events)
  recurrence: Recurrence | null;

  // Reminders
  reminder: number | null;   // minutes before, null for tasks

  // Metadata
  location: string;
  color: string;
  tags: string[];

  // Timestamps
  createdAt: Date;
  updatedAt: Date;
}

type ItemType = 'task' | 'event';
type ItemStatus = 'pending' | 'in_progress' | 'completed';
type Priority = 'high' | 'medium' | 'low' | 'none';

interface Recurrence {
  type: 'daily' | 'weekly' | 'monthly' | 'yearly';
  interval: number;
  endDate: Date | null;
}
```

### Nested Subtasks

Subtasks are now stored as child items with `parentId` referencing the parent item:

```typescript
// Parent task
{
  id: "parent-uuid",
  parentId: null,
  title: "Main Task",
  type: "task",
  status: "in_progress",
  // ...
}

// Subtask (nested under main task)
{
  id: "child-uuid",
  parentId: "parent-uuid",
  title: "Subtask 1",
  type: "task",
  status: "pending",
  // ...
}
```

### Item Type Examples

**Task (todo):**
```typescript
{
  id: "1",
  parentId: null,
  title: "Buy groceries",
  type: "task",
  startTime: null,
  endTime: null,
  allDay: false,
  // ...
}
```

**Event:**
```typescript
{
  id: "2",
  parentId: null,
  title: "Team Meeting",
  type: "event",
  startTime: "2024-01-15T10:00:00",
  endTime: "2024-01-15T11:00:00",
  allDay: false,
  // ...
}
```

## TimeEntry

```typescript
interface TimeEntry {
  id: string;
  itemId: string | null;     // Links to Item (task or event)
  description: string;
  startTime: Date;
  endTime: Date | null;
  duration: number;          // minutes
  createdAt: Date;
}
```

## PomodoroSession

```typescript
interface PomodoroSession {
  id: string;
  itemId: string | null;     // Links to Item (task or event)
  type: 'work' | 'short_break' | 'long_break';
  duration: number;          // minutes
  completed: boolean;
  startedAt: Date;
  completedAt: Date | null;
}
```

## Tag

```typescript
interface Tag {
  id: string;
  name: string;
  color: string;
}
```

## Relationships

- Item 1:N Item (self-referencing for nested subtasks)
- Item N:1 Tag (many-to-many via junction table)
- TimeEntry N:1 Item (optional)
- PomodoroSession N:1 Item (optional)
