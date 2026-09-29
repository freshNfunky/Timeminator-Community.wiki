# Data Model

The hierarchy is straightforward and stays stable across imports and
schema updates.

> **Deutsch:** [Data-Model-DE](Data-Model-DE)

## Entities

```
Client
  └── Project (has an optional "proof" flag, an optional "track" label)
        └── Task
              └── TimeEntry (start, end, duration; optional evidence + import batch)
```

- **Client** — the invoice recipient / customer.
- **Project** — a piece of work for a client. Carries generic attributes so
  the analysis views work for any set of projects without hardcoding:
  - a "track" grouping label,
  - a per-project "proof" flag (included in the proof view),
  - saved analysis views.
- **Task** — a slice of a project. Bookings hang off tasks so grouping is
  meaningful without forcing everyone into a rigid taxonomy.
- **TimeEntry** — the actual booking: start time, end time, duration, notes.
  Every entry keeps its origin so imports can be rolled back as a whole.

## Denormalization on time entries

Each `TimeEntry` stores its `client_id` and `project_id` in addition to its
`task_id`. Two reasons:

1. **History stability.** If a task is later moved between projects, the
   historic bookings still show the client and project they were entered
   against.
2. **Fast statistics.** The analysis views group by client / project without
   a join per row.

## Roles and permissions

- **admin** — full access, including user management, imports, updater.
- **user** — enter and edit their own time.
- **custom roles** — you can add roles with a subset of permissions. The
  installer seeds the two built-in roles and the full permission set.

Timeminator Pro adds unlimited custom roles with granular permission
inheritance; the Community edition supports custom roles too but without
the Pro's inheritance UI.

## Imports and rollback (schema only, no UI yet)

The schema reserves fields on each time entry so that a future CSV import
can be rolled back as a whole batch:

- an **evidence** field (source row or filename, for auditing), and
- a **batch id** to identify all entries from one import.

A CSV import UI is not part of the Community edition yet — see
[#16](https://github.com/freshNfunky/Timeminator-Community/issues/16).
When it ships, "delete an import" will be safe by design: nothing
hand-entered gets caught in the sweep.

## Analysis views

The reporting is generic — nothing is hardwired to a specific project.

- **Per project / client** — hours grouped and totaled.
- **Time series** — day / week / month buckets.
- **Two-group comparison** — pick any two selectors (e.g. two projects, two
  clients, two tracks) and compare.
- **"Proof" view** — a configurable saved view with an optional cutover date,
  drawing on the per-project proof flag.

Saved views persist per user.

## Schema files

- `schema/mysql.sql` — MySQL / MariaDB.
- `schema/sqlite.sql` — SQLite.

Both are applied automatically by the installer and are safe to rerun on a
fresh database. Migrations for later versions are applied by the in-app
updater.

See also: [Installation](Installation), [Updating](Updating).
