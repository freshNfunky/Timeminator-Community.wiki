# Updating

Timeminator can keep itself current using the in-app updater, or you can
update by hand. Either way `config.php` and `data/` are never touched.

> **Deutsch:** [Updating-DE](Updating-DE)

## In-app updater (recommended)

- Administrators see an **"update available"** notice when a newer version is
  published on the configured release channel (GitHub Releases by default).
- The updater downloads the release archive, keeps your `config.php` and your
  `data/` directory untouched, replaces the application files, and runs any
  pending database migrations.
- You are **always asked** before anything changes, and the current version
  is recorded so an update is reproducible.

**Requirements**

- Outbound HTTPS from the server (to fetch the release from GitHub).
- Write access on the application directory (so files can be replaced).

## Manual update

Use this if the server has no outbound access, or if you prefer full control.

1. Download the new release archive from
   [Releases](https://github.com/freshNfunky/Timeminator-Community/releases).
2. Unzip it into a fresh folder — do **not** overlay in place blindly.
3. Copy your existing `config.php` and your `data/` directory into the new
   folder.
4. Swap the folders (or the symlink) so the web server serves the new copy.
5. Open the app in the browser — pending migrations run on first request.

## Before every update — backup

Small footprint, one minute of work, saves days.

- **`config.php`** — plain PHP file, secrets.
- **`data/`** — SQLite database and update downloads.
- **MySQL / MariaDB** — dump the database:
  ```bash
  mysqldump -u USER -p DBNAME > backup-$(date +%F).sql
  ```

Keep at least one backup per released version.

## Version bookkeeping

The current version lives in the `VERSION` file at the application root.
The updater compares it against the release channel and shows a diff of
changed files before you confirm.

## Rolling back

- **Manual install:** swap the folder back to the previous version and, if a
  migration ran, restore the matching database backup.
- **In-app update:** keep the last release archive and the pre-update backup
  next to it. Restore both to roll back.

The Community edition does not ship a one-click rollback — plan a backup
step around every update instead.

## See also

- [Installation](Installation) — first-time setup.
- [Security](Security) — post-update hardening checklist.
- [Troubleshooting](Troubleshooting) — updater errors and fixes.
