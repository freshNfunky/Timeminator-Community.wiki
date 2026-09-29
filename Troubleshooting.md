# Troubleshooting

Common problems and how to fix them. If your issue isn't listed here, open
a [GitHub Issue](https://github.com/freshNfunky/Timeminator-Community/issues)
with your PHP version, database driver, and the exact error message.

> **Deutsch:** [Troubleshooting-DE](Troubleshooting-DE)

## Installer

### "PDO driver missing"

**Cause:** neither `pdo_mysql` nor `pdo_sqlite` is loaded.

**Fix:** enable one in your PHP configuration.

- Debian / Ubuntu: `sudo apt install php-mysql php-sqlite3 && sudo systemctl reload php8.x-fpm`
- Shared hosting: enable the PHP extension in the hosting control panel.

Then reload the installer.

### "Cannot write `config.php`"

**Cause:** the application root is not writable by the web server user.

**Fix (temporary, for setup only):**

```bash
chmod 775 /path/to/timeminator
chown -R www-data:www-data /path/to/timeminator   # user depends on your setup
```

After setup, set the root back to `755` and keep only `data/` writable.

### "Cannot write to `data/`"

**Fix:**

```bash
chmod 775 /path/to/timeminator/data
chown www-data:www-data /path/to/timeminator/data
```

### "Database connection failed"

- Double-check host, port, database name, user, password.
- On managed MySQL, verify the client IP is allowed.
- For SQLite, verify `data/` is writable **and** the SQLite driver is
  present (`php -m | grep -i sqlite`).

### "install.php refuses to run"

By design — once `config.php` exists, the installer locks itself. To rerun:

1. Back up your data.
2. Remove or rename `config.php`.
3. Reload `install.php`.

## Runtime

### Blank page / HTTP 500

- Check the PHP error log (path depends on your server; often
  `/var/log/php_errors.log` or the hosting panel).
- Verify `config.php` syntax with `php -l config.php`.
- Verify PHP version: `php -v` must be **8.1 or newer**.

### "CSRF token invalid" on every form

- Session cookies are being dropped. Common causes:
  - `secure_cookies = true` but the site is served over plain HTTP.
  - Behind a reverse proxy that does not forward `X-Forwarded-Proto`.
  - Session cookie name collides with another app on the same domain —
    change `session_name` in `config.php`.

### Login works but the timer does not start

- The browser probably blocks third-party cookies or the site is embedded
  in an iframe with `SameSite=None`. Open Timeminator in its own tab.
- Check the browser console for JS errors and file a bug with the message.

### Statistics look empty

- Verify the date range filter (default is often "this month").
- Confirm the entries have a project and client assigned — imports without
  a mapping can show as unassigned.

## Updater

### "Update download failed"

- Outbound HTTPS from the server is required. Test with
  `curl -I https://api.github.com`.
- If the server has no outbound access, switch to
  [manual update](Updating#manual-update).

### "Update applied but the site now shows an old version"

- OPcache is serving stale files. Clear it:
  - `sudo service php8.x-fpm reload` (or restart PHP-FPM), or
  - `opcache_reset();` on a temporary script.
- If a CDN sits in front, purge it.

### "Migration failed"

- Restore your pre-update database backup ([Updating → backup](Updating#before-every-update--backup)).
- Open a GitHub Issue with the migration name and the exact error.

## Nginx

### `config.php` returns its contents

Your deny block is not matching. Common causes:

- Location block order — `location ~ \.php$` matched first. Move deny
  blocks above it, or use `location = /config.php` (exact match wins).
- The vhost is not the one being served — verify with
  `nginx -T | grep server_name`.

See [Nginx](Nginx) for the full sample.

## Still stuck?

Open an issue with:

- PHP version (`php -v`)
- Database driver and version
- Web server (Apache / Nginx) and version
- The exact error message, plus the last 20 lines of the PHP error log.
