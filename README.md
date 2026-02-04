# Habit Tracker 🎯

A beautiful, minimal habit tracker with streak counting and visual calendar. Built for tracking daily habits with a dark, modern interface.

## Features

### Habit Management
- **Custom Habits:** Add your own habits dynamically (not limited to defaults)
- **Delete Habits:** Remove habits you no longer want to track
- **Reorder Ready:** Habits persist in the order you add them

### Daily Tracking
- **Quick Check-off:** Click to mark habits complete for today
- **Visual Streaks:** See current streak and longest streak for each habit
- **Completion Rate:** Track your success percentage per habit

### Calendar History
- **30-Day Grid:** Visual month view with color-coded days
  - 🟢 Green = All habits complete
  - 🟠 Orange = Partial completion
  - 🔴 Red = Missed day
  - ⚪ Gray = Future dates
- **Month Navigation:** Browse previous months with Previous/Next buttons
- **Edit Past Days:** Click any day to view or edit habit completion

### Stats Dashboard
- **Total Completions:** Lifetime habit completions
- **Best Streak:** Your longest streak across all habits
- **Success Rate:** Overall completion percentage

### Data Management
- **JSON Export:** Backup your habits and history to a JSON file
- **JSON Import:** Restore from backup or migrate data
- **Data Validation:** Validates imported data format (supports both array and object formats)
- **localStorage Persistence:** Data auto-saves locally

### Design
- **Dark Theme:** Modern dark UI with gradient accents
- **Responsive:** Works on desktop and mobile
- **Smooth Animations:** Transitions and hover effects
- **Toast Notifications:** Feedback for user actions

## How to Use

1. Open [`index.html`](https://milohoffman002.github.io/habit-tracker/) in any browser
2. Click "+ Add Habit" to create custom habits
3. Check off habits as you complete them
4. Use the calendar to view history and edit past days
5. Export your data periodically as backup

## Keyboard Shortcuts

- **Escape:** Close modal or add habit form
- **Enter:** Add habit (when in input field)

## Data Format

The app supports importing/exporting JSON in two formats:

**New Format (recommended):**
```json
{
  "habits": [
    {"id": "habit_123", "name": "Read 30 min"}
  ],
  "data": {
    "2026-02-03": ["habit_123"]
  }
}
```

**Legacy Format:**
```json
[
  {"id": "habit_123", "name": "Read 30 min"}
]
```

## Tech Stack

- HTML5
- CSS3 (CSS variables, flexbox, grid)
- Vanilla JavaScript (no frameworks)
- LocalStorage persistence

Single file, zero dependencies, works offline.

## License

[MIT License](./LICENSE)
