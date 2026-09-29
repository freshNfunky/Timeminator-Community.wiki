# Updates

Timeminator kann sich per In-App-Updater aktuell halten, oder du aktualisierst
manuell. In beiden Fällen bleiben `config.php` und `data/` unangetastet.

> **English:** [Updating](Updating)

## In-App-Updater (empfohlen)

- Administratoren sehen den Hinweis **„Update verfügbar"**, sobald eine
  neuere Version im konfigurierten Release-Kanal (standardmäßig GitHub
  Releases) veröffentlicht ist.
- Der Updater lädt das Release-Archiv, lässt `config.php` und `data/`
  unberührt, ersetzt die Anwendungsdateien und führt ausstehende
  Datenbank-Migrationen aus.
- Es wird **immer nachgefragt**, bevor etwas geändert wird, und die aktuelle
  Version wird protokolliert, damit ein Update reproduzierbar ist.

**Voraussetzungen**

- Ausgehendes HTTPS vom Server (um das Release von GitHub zu laden).
- Schreibrechte auf dem Anwendungsverzeichnis (damit Dateien ersetzt werden
  können).

## Manuelles Update

Wenn dein Server keinen Outbound-Zugriff hat oder du volle Kontrolle willst.

1. Neues Release-Archiv aus den
   [Releases](https://github.com/freshNfunky/Timeminator-Community/releases)
   laden.
2. In einen frischen Ordner entpacken — **nicht** einfach überschreiben.
3. Dein bestehendes `config.php` und dein `data/`-Verzeichnis in den neuen
   Ordner kopieren.
4. Ordner (oder Symlink) tauschen, sodass der Webserver den neuen Stand
   ausliefert.
5. App im Browser öffnen — ausstehende Migrationen laufen beim ersten
   Request.

## Vor jedem Update — Backup

Kleiner Aufwand, eine Minute, rettet Tage.

- **`config.php`** — reine PHP-Datei mit Secrets.
- **`data/`** — SQLite-DB und Update-Downloads.
- **MySQL / MariaDB** — Dump der Datenbank:
  ```bash
  mysqldump -u USER -p DBNAME > backup-$(date +%F).sql
  ```

Mindestens ein Backup pro veröffentlichter Version aufheben.

## Versionsverwaltung

Die aktuelle Version liegt in der Datei `VERSION` im Anwendungsverzeichnis.
Der Updater vergleicht sie mit dem Release-Kanal und zeigt ein Diff der
geänderten Dateien, bevor du bestätigst.

## Rollback

- **Manuelle Installation:** Ordner auf die Vorversion zurücktauschen und —
  falls eine Migration lief — das passende DB-Backup einspielen.
- **In-App-Update:** letztes Release-Archiv und Pre-Update-Backup
  griffbereit halten. Beide zurückspielen, um zu rollbacken.

Die Community-Edition liefert keinen One-Click-Rollback — mach Backups
Teil jedes Update-Vorgangs.

## Siehe auch

- [Installation](Installation-DE) — Erst-Setup.
- [Sicherheit](Security-DE) — Hardening nach dem Update.
- [Fehlerbehebung](Troubleshooting-DE) — Updater-Fehler und Lösungen.
