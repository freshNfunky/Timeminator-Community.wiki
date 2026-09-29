# Installation

Zwei Wege: der geführte **Web-Installer** (empfohlen, keine Shell nötig) oder
eine **manuelle Installation** (für Entwickler oder eingeschränkte Hosts).

> **English:** [Installation](Installation)

## Voraussetzungen

- **PHP 8.1 oder neuer** mit PDO.
- Ein Datenbanktreiber aktiv:
  - `pdo_mysql` — MySQL / MariaDB (empfohlen für Hosting), oder
  - `pdo_sqlite` — lokal, ohne Setup.
- **Apache mit `.htaccess`-Support**, oder Nginx mit äquivalenten Regeln
  (siehe [Nginx](Nginx-DE)).
- **Schreibrechte** auf `data/` (SQLite und Update-Downloads) und auf das
  Anwendungsverzeichnis während des Setups (damit der Installer `config.php`
  schreiben kann).

Kein Composer, kein Build-Step, keine externen PHP-Abhängigkeiten.

## Code besorgen

**Release-Archiv (empfohlen für Nicht-Entwickler)**

1. Öffne [Releases](https://github.com/freshNfunky/Timeminator-Community/releases).
2. Lade das aktuelle `timeminator-community-x.y.z.zip` herunter.
3. Entpacke es in einen Ordner auf deinem Webspace, z. B. `timeminator/`
   unter dem Document Root.

**Git-Clone (für Entwickler)**

```bash
git clone https://github.com/freshNfunky/Timeminator-Community.git
cd Timeminator-Community
```

## Web-Installer

1. Mache den Ordner im Browser erreichbar, z. B.
   `https://example.com/timeminator/`.
2. Öffne diese URL. Wenn noch keine Konfiguration existiert, wirst du zu
   `.../install.php` weitergeleitet.
3. Geh durch den Assistenten:
   - **Systemcheck** — PHP-Version, PDO-Treiber, Schreibrechte auf
     `config.php` und `data/`. Fehlende Punkte werden mit Hinweis angezeigt.
   - **Datenbank** — MySQL / MariaDB (Host, Datenbank, Benutzer, Passwort)
     **oder** SQLite (lokale Datei). Der Installer testet die Verbindung.
   - **Schema** — das passende Schema wird angewendet (`schema/mysql.sql`
     oder `schema/sqlite.sql`), Standardrollen und Rechte werden angelegt.
   - **Admin-Konto** — erster Administrator (Benutzername, Anzeigename,
     Passwort). Passwörter werden ausschließlich als bcrypt-Hash gespeichert.
   - **Updates & Registrierung (optional)** — Opt-in für Update-Hinweise.
     Registrierung ist standardmäßig aus; siehe [Sicherheit](Security-DE#datenschutz).
4. Der Installer schreibt `config.php` und sperrt sich anschließend selbst.
   `install.php` läuft nicht erneut, sobald eine Konfiguration existiert.
   Zur Sicherheit kannst du `install.php` nach dem Setup löschen.

Melde dich unter `https://example.com/timeminator/` mit dem Admin-Konto an,
das du gerade erstellt hast.

## Manuelle Installation

Falls du den Web-Installer nicht nutzen willst:

1. **Konfiguration.** Beispiel kopieren und die Datenbanksektion sowie
   `timezone` anpassen:

   ```bash
   cp config.sample.php config.php
   ```

   `db_driver` auf `mysql` oder `sqlite` setzen.

2. **Schema.**

   ```bash
   # MySQL / MariaDB
   mysql -u USER -p DBNAME < schema/mysql.sql

   # SQLite
   sqlite3 data/timeminator.sqlite < schema/sqlite.sql
   ```

3. **Erster Aufruf.** App im Browser öffnen. Wenn noch keine Benutzer
   existieren, bietet der Installer an, den ersten Admin anzulegen und
   Rollen/Rechte zu seeden.

## Lokal (SQLite, ohne Infrastruktur)

Ideal zum Ausprobieren oder Offline-Einsatz auf dem Laptop.

```bash
cp config.sample.php config.php     # db_driver ist bereits 'sqlite'
php -S localhost:8000
```

`http://localhost:8000/` öffnen, kurzes Setup durchlaufen — fertig.
Die Datenbank ist eine einzelne Datei unter `data/`.

## Ordnerstruktur nach der Installation

```
timeminator/
├── config.php           # vom Installer geschrieben, geheim halten
├── data/                # SQLite-DB (falls genutzt), Update-Downloads — schreibbar
├── schema/              # mitgelieferte SQL-Schemas
├── src/                 # Anwendungscode
├── views/               # servergerenderte Templates
├── assets/              # CSS / JS / Bilder (kein CDN, funktioniert offline)
├── index.php            # Einstiegspunkt
├── install.php          # nach dem Setup löschbar
└── VERSION              # aktuelle Version, vom Updater genutzt
```

## Nächste Schritte

- [Updates](Updating-DE) — Installation aktuell halten.
- [Sicherheit](Security-DE) — Hardening-Checkliste für den Produktivbetrieb.
- [Fehlerbehebung](Troubleshooting-DE) — häufige Installationsprobleme.
