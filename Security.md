# Security

Timeminator is designed to sit on ordinary shared hosting without a lot of
ceremony, but a few settings decide whether that is safe.

> **Deutsch:** [Security-DE](Security-DE)

## Built-in protections

- **Password hashing** — PHP `password_hash` (bcrypt).
- **CSRF tokens** on all forms.
- **Prepared statements** for every query (PDO).
- **Output escaping** on all rendered values.
- **Session hardening** — configurable session cookie name so it does not
  collide with other apps on the same domain; `httpOnly` set, `secure` when
  `secure_cookies` is on.
- **Sensitive files denied** — the shipped `.htaccess` blocks web access to
  `config.php`, the `data/` directory, and the schema files.

## Hardening checklist (production)

Do all of these before the site is reachable from the public internet.

- [ ] **HTTPS only.** Redirect port 80 → 443. Get a certificate from
      Let's Encrypt or your host.
- [ ] **`secure_cookies` = true** in `config.php`.
- [ ] **Verify the deny rules.** Request these URLs — none of them may return
      the file's contents:
      - `https://example.com/timeminator/config.php`
      - `https://example.com/timeminator/data/timeminator.sqlite`
      - `https://example.com/timeminator/schema/mysql.sql`
- [ ] **Delete `install.php`** after setup. The installer locks itself once
      a configuration exists, but removing the file is one less attack
      surface.
- [ ] **Filesystem permissions.**
      - `config.php` — readable by the web server user, not world-readable.
      - `data/` — writable by the web server user only.
      - Everything else — read-only for the web server user.
- [ ] **Strong admin password.** The one you set in the installer is the
      only line of defense on the login form.
- [ ] **Unique session cookie name** if you host multiple PHP apps under the
      same domain.
- [ ] **Backups.** See [Updating — Before every update](Updating#before-every-update--backup).

## Nginx

There is no `.htaccess` on Nginx. Deny `config.php`, `data/`, `*.sql`,
`*.sqlite`, and route everything else to `index.php`. See
[Nginx](Nginx) for a full sample.

## Privacy

Timeminator can, on an **opt-in** basis, register an installation (contact
email, site domain, version) with the maintainer so you can be told about
updates and security notices.

- Off by default.
- Asked for explicitly during setup.
- Can be turned off at any time in the admin area.
- The endpoint is configurable, so you can point it at your own service or
  disable it entirely.

**No time-tracking data ever leaves your server.**

## Reporting a vulnerability

Open a **private** GitHub Security Advisory on the repository, or email the
maintainer directly. Please do not open a public issue for vulnerabilities.

See also: [Troubleshooting](Troubleshooting), [Updating](Updating).
