# FAQ

> **Deutsch:** [FAQ-DE](FAQ-DE)

## General

### Is Timeminator Community really free?

Yes — MIT-licensed, no signup, no telemetry unless you opt in. You can
self-host as many installations as you like.

### What is the difference between Community and Pro?

Community covers time tracking, clients / projects / tasks, and statistics.
Pro adds budget planning, quoting, invoicing, and accounting connectors on
top of the same data model. See [Community vs. Pro](Community-vs-Pro).

### Can I use it commercially?

Yes. MIT permits commercial use, modification, and redistribution.

### Does it phone home?

Only if you opt in during setup (see [Security → Privacy](Security#privacy)).
Time-tracking data never leaves your server.

## Hosting

### Does it need a database server?

No — SQLite works too. Recommended:

- **MySQL / MariaDB** on shared or managed hosting (better for concurrent
  users).
- **SQLite** for local use or single-user setups (zero infrastructure).

Same code base for both.

### Which PHP version?

PHP **8.1 or newer** with PDO. Verified on 8.1, 8.2, 8.3, and 8.4. PHP 8.5
runs fine.

### Does it work on shared hosting?

Yes — that is the target. No Composer, no build step, no shell required.
Web installer + a folder in your document root is enough.

### Does it work behind a reverse proxy?

Yes. Set `X-Forwarded-Proto` correctly at the proxy so `secure_cookies`
detects HTTPS.

### Does it need mod_rewrite?

No. The router uses query strings and works without rewrite. Pretty URLs
via `.htaccess` are still enabled when available.

## Data

### Where is my data stored?

- **SQLite:** a single file under `data/` (default name `timeminator.sqlite`).
- **MySQL / MariaDB:** in the database and user you configured during setup.

### How do I back it up?

- Copy `config.php` and the `data/` directory.
- For MySQL / MariaDB run `mysqldump`. See [Updating — backup](Updating#before-every-update--backup).

### Can I import from another tool?

Not yet in the Community edition. The schema reserves an `evidence` field
and a `batch_id` on each time entry so a future CSV import can be rolled
back as a whole batch — see
[#16](https://github.com/freshNfunky/Timeminator-Community/issues/16). Until
then you can seed the database directly by inserting into `time_entries`.

### Can I export?

Yes — statistics views can be exported (CSV). Time entries can be exported
per project / client range.

## Users and roles

### How many users can I have?

No limit in the code. Practical limits depend on your database and hardware.

### Can I create custom roles?

Yes, with a subset of the seeded permissions. The Pro edition adds unlimited
custom roles with a permission-inheritance UI.

## Updates

### How does the updater work?

It compares your `VERSION` against the configured release channel (GitHub
Releases by default), downloads the archive, and replaces application
files. `config.php` and `data/` are preserved. Migrations run automatically.

### What if my server has no outbound HTTPS?

Update manually — see [Updating → Manual update](Updating#manual-update).

## Development

### Where do I report bugs?

[GitHub Issues](https://github.com/freshNfunky/Timeminator-Community/issues).

### Are pull requests welcome?

Yes. Please keep the "no build step, no Composer" constraint so the tool
stays trivial to self-host.

### Which branch do I open PRs against?

**`develop`.** `main` is release-only.
