# Architecture

Single-file app (`reminder_app.py`), three clearly separated layers. Only the top layer imports Tkinter's widgets,
so layers 1 and 2 are unit-tested headlessly (see `test_app.py`).

```
┌──────────────────────────────────────────────────────────────┐
│ 3. PRESENTATION  - class ReminderApp (Tkinter / ttk)         │
│    form · table · Quick add · charts · alarm popups          │
│    1-second "live engine": clock, status changes, alarms     │
└───────────────▲──────────────────────────────────────────────┘
                │ calls (never the other way round)
┌───────────────┴──────────────────────────────────────────────┐
│ 2. LOGIC  - pure functions, no I/O, no GUI                   │
│    validate_* · parse_date/time · parse_quick_add            │
│    filter_reminders · compute_summary · due_alarms           │
│    next_occurrence · export_csv/md/txt/ics · import_csv      │
└───────────────▲──────────────────────────────────────────────┘
                │
┌───────────────┴──────────────────────────────────────────────┐
│ 1. DATA  - Reminder (dataclass) + ReminderStore              │
│    SQLite backend (default)  |  JSON backend (.json path)    │
│    migration · corrupt-file backup · atomic/transactional    │
└──────────────────────────────────────────────────────────────┘
```

## Key design decisions

| Decision | Why |
|---|---|
| **SQLite by default** | Transactions make every save all-or-nothing; CHECK constraints and an index on `(due_date, is_completed)` protect and speed up the data; `PRAGMA user_version` gives a clean path for future schema migrations. It is in the standard library, so there are still **zero dependencies**. |
| **JSON backend kept** | Same `ReminderStore` API; chosen by file extension. Used for the terminal-version format, backups (`File > Backup all data as JSON`) and tests. |
| **One-time migration** | First start with a new `.db` imports `reminders.json` automatically and leaves the JSON untouched. |
| **Validate on construction** | `Reminder.__post_init__` validates every field, so an invalid reminder object cannot exist anywhere in the program. |
| **Never crash on bad data** | Corrupt DB/JSON is moved to `*.corrupt-<time>`, invalid rows are skipped and reported, failed saves return `False` with `last_error` instead of raising. |
| **Pure logic layer** | Status, summaries, alarms, parsing and exports take plain values (`today`, `now`) - deterministic and easy to test. |
| **Live engine** | One `after(1000)` heartbeat (wrapped in try/finally so it can never die) updates the clock, detects status changes (Upcoming → Due today → Overdue), rings alarms once, and refreshes only when something changed. |
| **Responsive UI** | Below 1100 px the form panel collapses (toggle button) and the Summary tab reflows from 3 to 2 columns; charts are drawn from the real canvas size. |

## Data flow for "add a reminder"

`Quick add / form` → `parse_quick_add` / `validate_*` → `Reminder(...)` (validated) → `ReminderStore.add` →
`ReminderStore.save` (one SQLite transaction) → `ReminderApp.refresh` (table, counters, charts).

## Scalability notes

* Queries are in-memory list filters (O(n)); fine for tens of thousands of reminders. The `due_date` index and the
  SQL schema are ready if filtering is ever pushed into SQL.
* Saves upsert all rows in one transaction; for very large data sets switch `save()` to track dirty ids.
* Everything is local-first by design (privacy, no setup). `.ics` export connects it to Google / Apple / Outlook calendars.

## Testing

`python test_app.py` - 150+ checks, no display required. Tkinter is replaced by a tiny fake module so the real
`ReminderApp` code (form handling, tick/alarm engine, layout switching, exports) runs headlessly in CI.
