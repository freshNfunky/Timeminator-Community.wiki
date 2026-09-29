# Installation

Two paths: the guided **web installer** (recommended, no shell required) or
a **manual install** (for developers or restricted hosts).

> **Deutsch:** [Installation-DE](Installation-DE)

## Requirements

- **PHP 8.1 or newer** with PDO.
- One database driver enabled:
  - `pdo_mysql` — MySQL / MariaDB (recommended for hosting), or
  - `pdo_sqlite` — local, zero-setup mode.
- **Apache with `.htaccess` support**, or Nginx with equivalent rules
  (see [Nginx](Nginx)).
- **Write access** to `data/` (SQLite and update downloads) and to the
  application root during setup (so the installer can write `config.php`).

No Composer, no build step, no external PHP dependencies.

## Get the code

**Release archive (recommended for non-developers)**

1. Go to [Releases](https://github.com/freshNfunky/Timeminator-Community/releases).
2. Download the latest `timeminator-community-x.y.z.zip`.
3. Unzip into a folder on your web space (for example `timeminator/` under
   your document root).

**Git clone (for developers)**

```bash
git clone https://github.com/freshNfunky/Timeminator-Community.git
cd Timeminator-Community
```

## Web installer

1. Make the folder reachable in a browser, for example
   `https://example.com/timeminator/`.
2. Open that URL. If no configuration exists yet, you are redirected to
   `.../install.php`.
3. Step through the wizard:
   - **Requirements check** — PHP version, PDO drivers, write access to
     `config.php` and `data/`. Missing items are shown with hints.
   - **Database** — MySQL / MariaDB (host, database, user, password) **or**
     SQLite (a local file). The installer tests the connection first.
   - **Schema** — the correct schema is applied (`schema/mysql.sql` or
     `schema/sqlite.sql`), default roles and permissions are seeded.
   - **Admin account** — first administrator (username, display name, password).
     Passwords are stored only as bcrypt hashes.
   - **Updates & registration (optional)** — opt-in to update notices.
     Registration is off by default; see [Security](Security#privacy).
4. The installer writes `config.php` and then locks itself. `install.php`
   refuses to run again once a configuration exists. For extra safety you
   may delete `install.php` after setup.

Log in at `https://example.com/timeminator/` with the admin account you
just created.

## Manual installation

If you cannot or do not want to use the web installer:

1. **Config.** Copy the sample and edit the database section and `timezone`:

   ```bash
   cp config.sample.php config.php
   ```

   Set `db_driver` to `mysql` or `sqlite`.

2. **Schema.**

   ```bash
   # MySQL / MariaDB
   mysql -u USER -p DBNAME < schema/mysql.sql

   # SQLite
   sqlite3 data/timeminator.sqlite < schema/sqlite.sql
   ```

3. **First run.** Open the app in a browser. If no users exist yet, the
   installer will offer to create the first admin and seed roles and
   permissions.

## Local mode (SQLite, zero infrastructure)

Great for trying it out or for offline use on a laptop.

```bash
cp config.sample.php config.php     # db_driver is already 'sqlite'
php -S localhost:8000
```

Open `http://localhost:8000/`, finish the short setup, and you are tracking
time. The database is a single file under `data/`.

## Folder layout after install

```
timeminator/
├── config.php           # written by installer, keep secret
├── data/                # SQLite DB (if used), update downloads — keep writable
├── schema/              # bundled SQL schemas
├── src/                 # application code
├── views/               # server-rendered templates
├── assets/              # CSS / JS / images (no CDN, works offline)
├── index.php            # entry point
├── install.php          # can be deleted after setup
└── VERSION              # current version, used by the updater
```

## Next steps

- [Updating](Updating) — keep the installation current.
- [Security](Security) — hardening checklist for production use.
- [Troubleshooting](Troubleshooting) — common install issues.
