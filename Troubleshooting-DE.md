# Fehlerbehebung

Häufige Probleme und wie du sie löst. Wenn dein Problem hier nicht steht,
öffne ein [GitHub Issue](https://github.com/freshNfunky/Timeminator-Community/issues)
mit PHP-Version, Datenbanktreiber und der exakten Fehlermeldung.

> **English:** [Troubleshooting](Troubleshooting)

## Installer

### „PDO-Treiber fehlt"

**Ursache:** weder `pdo_mysql` noch `pdo_sqlite` ist geladen.

**Lösung:** einen davon in deiner PHP-Konfiguration aktivieren.

- Debian / Ubuntu: `sudo apt install php-mysql php-sqlite3 && sudo systemctl reload php8.x-fpm`
- Shared Hosting: PHP-Erweiterung im Hosting-Panel aktivieren.

Anschließend Installer neu laden.

### „`config.php` kann nicht geschrieben werden"

**Ursache:** das Anwendungsverzeichnis ist für den Webserver-User nicht
schreibbar.

**Lösung (temporär, nur für Setup):**

```bash
chmod 775 /pfad/zu/timeminator
chown -R www-data:www-data /pfad/zu/timeminator   # User je nach Setup
```

Nach dem Setup den Root auf `755` zurücksetzen und nur `data/` schreibbar
lassen.

### „`data/` nicht beschreibbar"

**Lösung:**

```bash
chmod 775 /pfad/zu/timeminator/data
chown www-data:www-data /pfad/zu/timeminator/data
```

### „Datenbankverbindung fehlgeschlagen"

- Host, Port, Datenbankname, Benutzer, Passwort prüfen.
- Bei Managed MySQL: Client-IP in der Freigabe?
- Für SQLite: ist `data/` schreibbar **und** der SQLite-Treiber vorhanden
  (`php -m | grep -i sqlite`)?

### „install.php verweigert den Start"

Beabsichtigt — sobald `config.php` existiert, sperrt sich der Installer
selbst. Neu starten:

1. Daten sichern.
2. `config.php` entfernen oder umbenennen.
3. `install.php` neu laden.

## Betrieb

### Leere Seite / HTTP 500

- PHP-Error-Log prüfen (Pfad je nach Server; oft
  `/var/log/php_errors.log` oder im Hosting-Panel).
- Syntax von `config.php` prüfen: `php -l config.php`.
- PHP-Version prüfen: `php -v` muss **8.1 oder neuer** sein.

### „CSRF-Token ungültig" bei jedem Formular

- Session-Cookies werden verworfen. Häufige Ursachen:
  - `secure_cookies = true`, aber die Seite läuft über HTTP.
  - Hinter einem Reverse-Proxy, der `X-Forwarded-Proto` nicht durchreicht.
  - Session-Cookie-Name kollidiert mit einer anderen App auf derselben
    Domain — `session_name` in `config.php` ändern.

### Login klappt, aber der Timer startet nicht

- Der Browser blockiert vermutlich Drittanbieter-Cookies oder die Seite
  läuft in einem iframe mit `SameSite=None`. Timeminator in eigenem Tab
  öffnen.
- Browser-Konsole auf JS-Fehler prüfen und Bug mit Meldung melden.

### Statistiken sind leer

- Datumsbereichs-Filter prüfen (Standard oft „aktueller Monat").
- Bestätigen, dass die Einträge Projekt und Kunde zugewiesen haben —
  Importe ohne Mapping können als „nicht zugewiesen" auftauchen.

## Updater

### „Update-Download fehlgeschlagen"

- Ausgehendes HTTPS ist Pflicht. Test:
  `curl -I https://api.github.com`.
- Kein Outbound-Zugriff? Auf
  [manuelles Update](Updating-DE#manuelles-update) wechseln.

### „Update angewendet, aber die Site zeigt weiterhin die alte Version"

- OPcache liefert alte Dateien. Leeren:
  - `sudo service php8.x-fpm reload` (oder PHP-FPM neu starten), oder
  - `opcache_reset();` in einem temporären Skript.
- Wenn ein CDN davor sitzt, purgen.

### „Migration fehlgeschlagen"

- Pre-Update-DB-Backup zurückspielen ([Updates → Backup](Updating-DE#vor-jedem-update--backup)).
- GitHub Issue mit Migrations-Name und exakter Fehlermeldung öffnen.

## Nginx

### `config.php` liefert Dateiinhalt

Dein Deny-Block greift nicht. Häufige Ursachen:

- Reihenfolge der Location-Blöcke — `location ~ \.php$` matcht zuerst.
  Deny-Blöcke davor stellen oder `location = /config.php` verwenden
  (Exact-Match gewinnt).
- Falscher vhost wird ausgeliefert — prüfen mit
  `nginx -T | grep server_name`.

Siehe [Nginx](Nginx-DE) für das komplette Beispiel.

## Immer noch nicht gelöst?

Issue öffnen mit:

- PHP-Version (`php -v`)
- Datenbanktreiber und Version
- Webserver (Apache / Nginx) und Version
- Exakte Fehlermeldung plus letzte 20 Zeilen des PHP-Error-Logs.
