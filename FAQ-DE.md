# FAQ

> **English:** [FAQ](FAQ)

## Allgemein

### Ist Timeminator Community wirklich kostenlos?

Ja — MIT-lizenziert, kein Signup, keine Telemetrie ohne Opt-in. Du kannst
so viele Installationen betreiben wie du willst.

### Was ist der Unterschied zwischen Community und Pro?

Community deckt Zeiterfassung, Kunden / Projekte / Aufgaben und
Statistiken ab. Pro ergänzt Budget-Planung, Angebote, Rechnungen und
Buchhaltungs-Anbindungen auf demselben Datenmodell. Siehe
[Community vs. Pro](Community-vs-Pro-DE).

### Darf ich es kommerziell nutzen?

Ja. MIT erlaubt kommerzielle Nutzung, Modifikation und Weitergabe.

### Meldet es sich nach Hause?

Nur wenn du das beim Setup zulässt (siehe
[Sicherheit → Datenschutz](Security-DE#datenschutz)).
Zeiterfassungs-Daten verlassen deinen Server nie.

## Hosting

### Braucht es einen Datenbank-Server?

Nein — SQLite geht auch. Empfehlung:

- **MySQL / MariaDB** auf Shared oder Managed Hosting (besser bei mehreren
  Benutzern gleichzeitig).
- **SQLite** für lokal oder Single-User-Setups (ohne Infrastruktur).

Gleiche Codebasis für beide.

### Welche PHP-Version?

PHP **8.1 oder neuer** mit PDO. Verifiziert auf 8.1, 8.2, 8.3, 8.4.
PHP 8.5 läuft ebenfalls.

### Funktioniert es auf Shared Hosting?

Ja — das ist die Zielplattform. Kein Composer, kein Build-Step, keine
Shell nötig. Web-Installer + ein Ordner im Document Root reichen.

### Funktioniert es hinter einem Reverse-Proxy?

Ja. Am Proxy `X-Forwarded-Proto` korrekt setzen, damit `secure_cookies`
HTTPS erkennt.

### Braucht es mod_rewrite?

Nein. Der Router nutzt Query Strings und funktioniert ohne Rewrite. Pretty
URLs via `.htaccess` sind zusätzlich aktiv, wenn verfügbar.

## Daten

### Wo werden meine Daten gespeichert?

- **SQLite:** eine einzelne Datei unter `data/` (Standardname
  `timeminator.sqlite`).
- **MySQL / MariaDB:** in der beim Setup konfigurierten Datenbank.

### Wie mach ich ein Backup?

- `config.php` und das Verzeichnis `data/` sichern.
- Für MySQL / MariaDB `mysqldump` verwenden. Siehe
  [Updates — Backup](Updating-DE#vor-jedem-update--backup).

### Kann ich aus einem anderen Tool importieren?

Noch nicht in der Community-Edition. Das Schema reserviert ein
`evidence`-Feld und eine `batch_id` auf jedem Zeit-Eintrag, damit ein
zukünftiger CSV-Import als ganze Charge zurückgerollt werden kann — siehe
[#16](https://github.com/freshNfunky/Timeminator-Community/issues/16). Bis
dahin kannst du die Datenbank direkt füllen, indem du in `time_entries`
insertst.

### Kann ich exportieren?

Ja — Statistik-Sichten können exportiert werden (CSV). Zeit-Einträge lassen
sich pro Projekt / Kunden-Zeitraum exportieren.

## Benutzer und Rollen

### Wie viele Benutzer sind möglich?

Codeseitig unlimitiert. Praktische Grenzen ergeben sich aus Datenbank und
Hardware.

### Kann ich eigene Rollen anlegen?

Ja, mit einer Teilmenge der geseedeten Rechte. Die Pro-Edition ergänzt
unbegrenzte eigene Rollen mit einer Vererbungs-UI.

## Updates

### Wie funktioniert der Updater?

Er vergleicht dein `VERSION` mit dem konfigurierten Release-Kanal
(standardmäßig GitHub Releases), lädt das Archiv und ersetzt die
Anwendungsdateien. `config.php` und `data/` bleiben erhalten. Migrationen
laufen automatisch.

### Was, wenn mein Server kein Outbound-HTTPS hat?

Manuell aktualisieren — siehe [Updates → manuell](Updating-DE#manuelles-update).

## Entwicklung

### Wo melde ich Bugs?

[GitHub Issues](https://github.com/freshNfunky/Timeminator-Community/issues).

### Sind Pull Requests willkommen?

Ja. Bitte die Regel „kein Build-Step, kein Composer" respektieren, damit
das Tool trivial selbst hostbar bleibt.

### Gegen welchen Branch öffne ich PRs?

**`develop`.** `main` ist ausschließlich für Releases.
