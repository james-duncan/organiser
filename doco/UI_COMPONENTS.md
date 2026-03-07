# UI Components

## App Navigation

- **Bottom Navigation Bar** with 4 tabs:
  1. Tasks
  2. Calendar
  3. Timer
  4. Settings

## Views

### Tasks View
- TaskList: Scrollable list of tasks
- TaskItem: Individual task card with checkbox, title, priority badge, due date
- TaskForm: Modal form for create/edit task
- FilterBar: Filter by status, priority, tags
- SearchBar: Search tasks by title

### Calendar View
- CalendarHeader: Month/year selector, view switcher (month/week/day)
- MonthGrid: Calendar month view with event dots
- WeekGrid: Time-slot grid for week view
- DayView: Detailed day schedule
- EventCard: Event preview card
- EventForm: Modal for create/edit event

### Timer View
- PomodoroTimer: Circular timer display with start/pause/reset
- TimerControls: Work/short break/long break mode buttons
- SessionHistory: List of completed sessions
- TaskSelector: Optional task association dropdown

### Settings View
- SettingsList: Grouped settings items
- NotificationToggle: Enable/disable reminders
- ThemeSelector: Light/dark mode
- DataExport: Export data to JSON

## Common Components

- Button: Primary, secondary, ghost variants
- Input: Text, date, time inputs
- Modal: Reusable modal wrapper
- Badge: Priority/status badges
- FAB: Floating action button for create actions
- EmptyState: Shown when lists are empty
