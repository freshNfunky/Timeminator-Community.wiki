# Timeminator Community — Wiki

Self-hosted, project-based time tracking for freelancers and small teams.
Runs on ordinary PHP shared hosting (Apache + MySQL / MariaDB) or locally with
zero infrastructure (SQLite). No Composer, no build step, no external
dependencies.

> **Deutsch:** [Home-DE](Home-DE)

---

## Get started

- [Installation](Installation) — web installer, manual install, local SQLite
- [Updating](Updating) — in-app updater and manual updates
- [Nginx](Nginx) — sample configuration for non-Apache setups

## Documentation

- [Security](Security) — hardening checklist
- [Data Model](Data-Model) — clients → projects → tasks → time entries
- [FAQ](FAQ) — common questions
- [Troubleshooting](Troubleshooting) — common errors and fixes
- [Community vs. Pro](Community-vs-Pro) — feature comparison

## Project

- Source: [freshNfunky/Timeminator-Community](https://github.com/freshNfunky/Timeminator-Community)
- Releases: [Releases page](https://github.com/freshNfunky/Timeminator-Community/releases)
- Bug reports & PRs: [Issues](https://github.com/freshNfunky/Timeminator-Community/issues)
- License: MIT

## What Community includes

- Login with role-based permissions (admin, user, custom roles).
- Live start / stop timer plus manual bookings.
- Clients, projects, tasks, time entries with denormalized history.
- Statistics: hours per project / client, time series, two-group comparison,
  a saved fully generic "proof" view.
- Web installer, in-app updater (against GitHub Releases).
- MySQL / MariaDB **or** SQLite from the same code base.

Need budget planning, quoting, invoicing, or accounting connectors? See
[Community vs. Pro](Community-vs-Pro).
