# API reference

_Generated from docstrings by `tools/gen_api.py` - do not edit by hand._

The code is split into three layers (see `ARCHITECTURE.md`). This page documents the
**data layer** and the **pure logic layer**; both can be used without any GUI.

## Data model

### `Reminder`

One reminder. Fields are validated on creation (see ``__post_init__``) so an invalid object can never exist.

``due_time`` is '' (all day) or 'HH:MM'; ``repeat`` is None/Daily/Weekly/Monthly.

#### `Reminder.status(self, today: 'Optional[date]' = None) -> 'str'`

Return 'Completed', 'Overdue', 'Due today' or 'Upcoming'. A timed reminder becomes Overdue the moment its time passes.

#### `Reminder.due_datetime(self) -> 'datetime'`

Exact moment the reminder is due (all-day reminders count until 23:59:59).

#### `Reminder.days_until(self, today: 'Optional[date]' = None) -> 'int'`

Whole days from ``today`` to the due date (negative when late).

#### `Reminder.days_text(self, today: 'Optional[date]' = None) -> 'str'`

Short human text for the 'When' column, e.g. 'in 2h 15m', 'Tomorrow', '3 days late'.

#### `Reminder.to_dict(self) -> 'dict[str, Any]'`

Plain dict (JSON friendly) with all fields.

#### `Reminder.from_dict(data: 'dict[str, Any]') -> "'Reminder'"`

Build a Reminder from a dict (old files without time/repeat are accepted). Raises KeyError/ValueError on bad data.

## Storage - `ReminderStore`

Data layer: keeps reminders in memory and persists them.

Two interchangeable backends, chosen by the file extension:

* ``.db`` / ``.sqlite`` / ``.sqlite3`` - SQLite (default for the app). Every
  save is one transaction, so a crash can never leave half-written data.
  The schema is versioned with ``PRAGMA user_version`` and has CHECK
  constraints plus an index on ``(due_date, is_completed)``.
* ``.json`` - a plain JSON list (the format of the terminal version).
  Written atomically through a temp file and ``os.replace``.

On first start with a new ``.db`` file the store migrates ``legacy_json``
(if present) or loads ``sample_file`` as demo data. A corrupted file is
moved aside as ``<name>.corrupt-<timestamp>`` and the app starts clean.

Attributes:
    items: the in-memory list of :class:`Reminder` objects.
    load_notes: human-readable messages produced by :meth:`load`.
    last_error: text of the last failed :meth:`save` (empty when fine).

#### `ReminderStore(self, data_file: 'Path', sample_file: 'Optional[Path]' = None, legacy_json: 'Optional[Path]' = None) -> 'None'`

Create a store for ``data_file``. Nothing is read until :meth:`load`.

#### `ReminderStore.load(self) -> 'None'`

(Re)load everything from disk, filling ``items`` and ``load_notes``.

Never raises for bad data: unreadable files are backed up, invalid rows
are skipped and reported in ``load_notes``.

#### `ReminderStore.save(self) -> 'bool'`

Persist ``items``. Returns True on success, False (and sets
``last_error``) on failure - it never raises.

#### `ReminderStore.export_json(self, path: 'Path') -> 'None'`

Write all reminders to ``path`` as JSON (atomic; also used as backup).
Raises ``OSError`` if the file cannot be written.

#### `ReminderStore.next_id(self) -> 'int'`

Smallest unused id above the current maximum.

#### `ReminderStore.get(self, rid: 'int') -> 'Optional[Reminder]'`

Return the reminder with id ``rid`` or None.

#### `ReminderStore.add(self, item: 'Reminder') -> 'None'`

Append ``item`` (call :meth:`save` afterwards to persist).

#### `ReminderStore.remove(self, ids: 'list[int]') -> 'list[Reminder]'`

Remove reminders by id and return the removed objects (for undo).

#### `ReminderStore.complete(self, item: 'Reminder', today: 'Optional[date]' = None) -> 'Optional[Reminder]'`

Mark ``item`` done. A repeating reminder also creates its next
occurrence (returned); otherwise returns None.

#### `ReminderStore.categories(self) -> 'list[str]'`

Built-in categories followed by any custom ones in use.

#### SQLite schema

```sql
CREATE TABLE IF NOT EXISTS reminders (
    id           INTEGER PRIMARY KEY,
    title        TEXT    NOT NULL CHECK (length(title) BETWEEN 1 AND 100),
    due_date     TEXT    NOT NULL,
    due_time     TEXT    NOT NULL DEFAULT '',
    category     TEXT    NOT NULL DEFAULT 'Other',
    priority     TEXT    NOT NULL DEFAULT 'Medium' CHECK (priority IN ('High', 'Medium', 'Low')),
    is_completed INTEGER NOT NULL DEFAULT 0 CHECK (is_completed IN (0, 1)),
    repeat       TEXT    NOT NULL DEFAULT 'None'
                 CHECK (repeat IN ('None', 'Daily', 'Weekly', 'Monthly')),
    created_at   TEXT    NOT NULL DEFAULT ''
);
CREATE INDEX IF NOT EXISTS idx_reminders_due ON reminders (due_date, is_completed);
```

## Pure functions

### `validate_title(raw: 'str') -> 'str'`

Collapse whitespace and return a valid title (1-100 chars). Raises ValueError.

### `validate_category(raw: 'str') -> 'str'`

Return a clean category (blank -> 'Other'; known names keep their spelling). Raises ValueError if too long.

### `validate_priority(raw: 'str') -> 'str'`

Normalise to High / Medium / Low (accepts h/m/l and 1/2/3; blank = Medium). Raises ValueError.

### `validate_repeat(raw: 'str') -> 'str'`

Normalise to None / Daily / Weekly / Monthly. Raises ValueError for anything else.

### `parse_date(raw: 'str', today: 'Optional[date]' = None) -> 'date'`

Accept YYYY-MM-DD, DD/MM/YYYY, DD-MM-YYYY, DD.MM.YYYY, 'today', 'tomorrow'.

### `parse_time(raw: 'str') -> 'str'`

Return 'HH:MM' (24h) or '' when empty. Accepts 17:30, 5pm, 5:30 pm, 17.

### `parse_bool(raw: 'Any') -> 'bool'`

True for yes/true/1/done/completed (any case), False otherwise.

### `fmt_span(seconds: 'float', with_seconds: 'bool' = False) -> 'str'`

Format a number of seconds as '2h 05m', '10 min' or '<1 min' (optionally with seconds).

### `next_occurrence(d: 'date', repeat: 'str') -> 'date'`

Date of the next repeat after ``d`` (month-end safe: Jan 31 + monthly -> Feb 28).

### `parse_quick_add(text: 'str', now: 'Optional[datetime]' = None) -> 'dict[str, Any]'`

Understand a plain-English line such as
   'Submit report tomorrow 5pm !high #work'  or  'Gym every day 6am'.
Never raises: always returns title/due/time/priority/category/repeat.

### `due_alarms(items: 'list[Reminder]', now: 'datetime', fired: 'set', snoozed: 'dict') -> 'list[Reminder]'`

Timed reminders whose alarm should ring right now.

### `filter_reminders(items: 'list[Reminder]', keyword: 'str' = '', category: 'str' = 'All', priority: 'str' = 'All', status: 'str' = 'All', today: 'Optional[date]' = None) -> 'list[Reminder]'`

Return reminders matching a keyword (title or category), category, priority and status ('Active' = not completed).

### `compute_summary(items: 'list[Reminder]', today: 'Optional[date]' = None) -> 'dict[str, Any]'`

Aggregate totals, status counts, averages, completion rate, per-category / per-priority counts, 7-day forecast and the next items due.

### `export_csv(items: 'list[Reminder]', path: 'Path', today: 'Optional[date]' = None) -> 'None'`

Write all reminders to a CSV file sorted by due date.

### `export_markdown(items: 'list[Reminder]', path: 'Path', today: 'Optional[date]' = None) -> 'None'`

Write a Markdown report: summary table plus the full reminder table.

### `export_text(items: 'list[Reminder]', path: 'Path', today: 'Optional[date]' = None) -> 'None'`

Write a plain-text audit log with a warning line when something is overdue.

### `export_ics(items: 'list[Reminder]', path: 'Path') -> 'int'`

Write active (not completed) reminders as an iCalendar file that Google
Calendar, Outlook and Apple Calendar can import. Timed reminders get a
30-minute event with an alarm at the start; repeats become RRULEs.
Returns how many events were written.

### `import_csv(path: 'Path', existing: 'list[Reminder]', start_id: 'int') -> 'tuple[list[Reminder], list[str], int]'`

Read a CSV file. Returns (new reminders, error messages, duplicates skipped).
Required columns: title, due_date. Optional: category, priority, is_completed, due_time, repeat.
