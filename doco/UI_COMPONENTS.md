# UI Components

## App Navigation

- **Bottom Navigation Bar** with 4 tabs:
  1. Items (unified task/event list)
  2. Calendar
  3. Timer
  4. Settings

## Views

### Items View (Unified Tasks/Events)
- ItemList: Scrollable list of items with type indicators
- ItemCard: Individual item card with checkbox, title, type icon, priority badge, time/date
- ItemForm: Modal form for create/edit (toggle between task/event fields)
- FilterBar: Filter by type, status, priority, tags
- SearchBar: Search items by title
- ItemTree: Expandable tree view for nested subtasks

### Calendar View
- CalendarHeader: Month/year selector, view switcher (month/week/day)
- MonthGrid: Calendar month view with item dots
- WeekGrid: Time-slot grid for week view
- DayView: Detailed day schedule
- ItemCard: Item preview card
- ItemForm: Modal for create/edit event

### Timer View
- PomodoroTimer: Circular timer display with start/pause/reset
- TimerControls: Work/short break/long break mode buttons
- SessionHistory: List of completed sessions
- ItemSelector: Optional item association dropdown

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
- TypeBadge: Task/event type indicator
- FAB: Floating action button for create actions
- EmptyState: Shown when lists are empty
- TreeView: Expandable nested item display
