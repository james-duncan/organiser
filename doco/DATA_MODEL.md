# Data Model

## Entities

### Task
```typescript
interface Task {
  id: string;              // UUID
  title: string;
  description: string;
  priority: Priority;     // 'high' | 'medium' | 'low'
  status: TaskStatus;     // 'pending' | 'in_progress' | 'completed'
  dueDate: Date | null;
  tags: string[];
  subtasks: Subtask[];
  createdAt: Date;
  updatedAt: Date;
}

interface Subtask {
  id: string;
  title: string;
  completed: boolean;
}
```

### Event
```typescript
interface Event {
  id: string;              // UUID
  title: string;
  description: string;
  startTime: Date;
  endTime: Date;
  location: string;
  recurrence: Recurrence | null;
  reminder: number | null; // minutes before
  color: string;
  createdAt: Date;
  updatedAt: Date;
}

interface Recurrence {
  type: 'daily' | 'weekly' | 'monthly' | 'yearly';
  interval: number;
  endDate: Date | null;
}
```

### TimeEntry
```typescript
interface TimeEntry {
  id: string;
  taskId: string | null;
  description: string;
  startTime: Date;
  endTime: Date | null;
  duration: number;        // minutes
  createdAt: Date;
}
```

### PomodoroSession
```typescript
interface PomodoroSession {
  id: string;
  taskId: string | null;
  type: 'work' | 'short_break' | 'long_break';
  duration: number;        // minutes
  completed: boolean;
  startedAt: Date;
  completedAt: Date | null;
}
```

### Tag
```typescript
interface Tag {
  id: string;
  name: string;
  color: string;
}
```

## Relationships

- Task 1:N Subtask
- Task N:1 Tag (many-to-many via junction table)
- TimeEntry N:1 Task (optional)
- PomodoroSession N:1 Task (optional)
