# Sicherheit

Timeminator ist so gebaut, dass es auf gewöhnlichem Shared-Hosting ohne
viel Aufwand betrieben werden kann — aber ein paar Einstellungen
entscheiden, ob das wirklich sicher ist.

> **English:** [Security](Security)

## Eingebaute Schutzmechanismen

- **Passwort-Hashing** — PHP `password_hash` (bcrypt).
- **CSRF-Tokens** auf allen Formularen.
- **Prepared Statements** für jede Query (PDO).
- **Output-Escaping** auf allen gerenderten Werten.
- **Session-Hardening** — konfigurierbarer Session-Cookie-Name (kein
  Konflikt mit anderen Apps auf derselben Domain), `httpOnly` gesetzt,
  `secure` bei aktivem `secure_cookies`.
- **Sensitive Dateien gesperrt** — die mitgelieferte `.htaccess` blockt
  den Web-Zugriff auf `config.php`, das `data/`-Verzeichnis und die
  Schema-Dateien.

## Hardening-Checkliste (Produktiv)

Alle Punkte durchgehen, bevor die Seite öffentlich erreichbar ist.

- [ ] **Nur HTTPS.** Port 80 → 443 umleiten. Zertifikat via Let's Encrypt
      oder dein Host.
- [ ] **`secure_cookies` = true** in `config.php`.
- [ ] **Deny-Regeln prüfen.** Diese URLs aufrufen — keine darf den
      Dateiinhalt zurückgeben:
      - `https://example.com/timeminator/config.php`
      - `https://example.com/timeminator/data/timeminator.sqlite`
      - `https://example.com/timeminator/schema/mysql.sql`
- [ ] **`install.php` nach dem Setup löschen.** Der Installer sperrt sich
      selbst, sobald `config.php` existiert — die Datei zu entfernen
      reduziert die Angriffsfläche.
- [ ] **Dateirechte.**
      - `config.php` — für den Webserver-User lesbar, nicht world-readable.
      - `data/` — nur für den Webserver-User schreibbar.
      - Alles andere — für den Webserver-User read-only.
- [ ] **Starkes Admin-Passwort.** Das im Installer gesetzte Passwort ist
      die einzige Barriere am Login.
- [ ] **Eindeutiger Session-Cookie-Name**, wenn mehrere PHP-Apps unter
      derselben Domain laufen.
- [ ] **Backups.** Siehe [Updates — Backup](Updating-DE#vor-jedem-update--backup).

## Nginx

Auf Nginx gibt es keine `.htaccess`. `config.php`, `data/`, `*.sql`,
`*.sqlite` sperren und alles andere an `index.php` routen. Ein komplettes
Beispiel steht unter [Nginx](Nginx-DE).

## Datenschutz

Timeminator kann auf **Opt-in-Basis** eine Installation (Kontakt-E-Mail,
Site-Domain, Version) beim Maintainer registrieren, damit du über Updates
und Sicherheits-Hinweise informiert werden kannst.

- Standardmäßig aus.
- Wird beim Setup explizit gefragt.
- Kann im Admin-Bereich jederzeit deaktiviert werden.
- Der Endpoint ist konfigurierbar — du kannst auf einen eigenen Dienst
  zeigen oder komplett deaktivieren.

**Zeiterfassungs-Daten verlassen deinen Server nie.**

## Schwachstellen melden

Öffne ein **privates** GitHub Security Advisory im Repository oder schreib
den Maintainer direkt an. Bitte kein öffentliches Issue für
Schwachstellen.

Siehe auch: [Fehlerbehebung](Troubleshooting-DE), [Updates](Updating-DE).
