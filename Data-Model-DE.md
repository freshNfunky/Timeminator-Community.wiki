# Datenmodell

Die Hierarchie ist geradlinig und bleibt über Importe und Schema-Updates
hinweg stabil.

> **English:** [Data Model](Data-Model)

## Entitäten

```
Kunde (Client)
  └── Projekt (mit optionalem „Proof"-Flag, optionalem „Track"-Label)
        └── Aufgabe (Task)
              └── Zeit-Eintrag (Start, Ende, Dauer; optional Evidence + Import-Batch)
```

- **Kunde** — Rechnungsempfänger / Auftraggeber.
- **Projekt** — Arbeit für einen Kunden. Trägt generische Attribute, damit
  die Analyse-Sichten für jeden Projekt-Satz funktionieren, ohne fest
  verdrahtet zu werden:
  - ein „Track"-Gruppierungslabel,
  - ein Projekt-„Proof"-Flag (in der Proof-Sicht enthalten),
  - gespeicherte Analyse-Sichten.
- **Aufgabe** — ein Slice eines Projekts. Buchungen hängen an Aufgaben,
  sodass Gruppierung sinnvoll ist, ohne alle in eine starre Taxonomie zu
  zwingen.
- **Zeit-Eintrag** — die eigentliche Buchung: Start, Ende, Dauer, Notizen.
  Jeder Eintrag behält seinen Ursprung, damit Importe komplett zurückgerollt
  werden können.

## Denormalisierung auf Zeit-Einträgen

Jeder `Zeit-Eintrag` speichert zusätzlich zur `task_id` auch `client_id`
und `project_id`. Zwei Gründe:

1. **Historien-Stabilität.** Wenn eine Aufgabe später zwischen Projekten
   verschoben wird, zeigen historische Buchungen weiterhin den Kunden und
   das Projekt an, gegen die sie erfasst wurden.
2. **Schnelle Statistiken.** Die Analyse-Sichten gruppieren nach Kunde /
   Projekt ohne einen Join pro Zeile.

## Rollen und Rechte

- **admin** — voller Zugriff inkl. Benutzerverwaltung, Importe, Updater.
- **user** — eigene Zeit erfassen und bearbeiten.
- **eigene Rollen** — mit einer Teilmenge der Rechte. Der Installer seedet
  die zwei eingebauten Rollen und den vollständigen Rechte-Satz.

Timeminator Pro ergänzt unbegrenzte eigene Rollen mit granularer
Rechtevererbung; Community unterstützt eigene Rollen ebenfalls, aber ohne
die Pro-Vererbungs-UI.

## Importe und Rollback (nur Schema, noch keine UI)

Das Schema reserviert Felder auf jedem Zeit-Eintrag, damit ein zukünftiger
CSV-Import als ganze Charge zurückgerollt werden kann:

- ein **Evidence**-Feld (Quellzeile oder Dateiname, für Audit), und
- eine **Batch-ID**, mit der alle Einträge eines Imports identifiziert
  werden.

Eine CSV-Import-UI ist in der Community-Edition noch nicht enthalten —
siehe [#16](https://github.com/freshNfunky/Timeminator-Community/issues/16).
Sobald sie ausgeliefert wird, ist „Import löschen" per Design sicher:
Hand-erfasstes wird nicht mitgerissen.

## Analyse-Sichten

Das Reporting ist generisch — nichts ist auf ein bestimmtes Projekt fest
verdrahtet.

- **Pro Projekt / Kunde** — Stunden gruppiert und summiert.
- **Zeitreihen** — Tag / Woche / Monat.
- **Zweigruppen-Vergleich** — zwei beliebige Selektoren wählen (z. B. zwei
  Projekte, zwei Kunden, zwei Tracks) und vergleichen.
- **„Proof"-Sicht** — eine konfigurierbare gespeicherte Sicht mit
  optionalem Umstellungsdatum, gestützt auf das Projekt-Proof-Flag.

Gespeicherte Sichten sind pro Benutzer.

## Schema-Dateien

- `schema/mysql.sql` — MySQL / MariaDB.
- `schema/sqlite.sql` — SQLite.

Beide werden vom Installer automatisch angewendet und können auf einer
frischen Datenbank gefahrlos erneut ausgeführt werden. Migrationen für
spätere Versionen laufen über den In-App-Updater.

Siehe auch: [Installation](Installation-DE), [Updates](Updating-DE).
