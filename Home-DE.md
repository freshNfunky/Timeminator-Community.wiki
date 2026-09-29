# Timeminator Community — Wiki

Selbstgehostete, projektbasierte Zeiterfassung für Freelancer und kleine Teams.
Läuft auf gewöhnlichem PHP-Shared-Hosting (Apache + MySQL / MariaDB) oder
lokal ganz ohne Infrastruktur (SQLite). Kein Composer, kein Build-Step, keine
externen Abhängigkeiten.

> **English:** [Home](Home)

---

## Loslegen

- [Installation](Installation-DE) — Web-Installer, manuelle Installation, lokal mit SQLite
- [Updates](Updating-DE) — In-App-Updater und manuelles Update
- [Nginx](Nginx-DE) — Beispiel-Konfiguration für Nicht-Apache-Setups

## Dokumentation

- [Sicherheit](Security-DE) — Hardening-Checkliste
- [Datenmodell](Data-Model-DE) — Kunden → Projekte → Aufgaben → Zeit-Einträge
- [FAQ](FAQ-DE) — häufige Fragen
- [Fehlerbehebung](Troubleshooting-DE) — häufige Fehler und Lösungen
- [Community vs. Pro](Community-vs-Pro-DE) — Funktionsvergleich

## Projekt

- Quellcode: [freshNfunky/Timeminator-Community](https://github.com/freshNfunky/Timeminator-Community)
- Releases: [Releases-Seite](https://github.com/freshNfunky/Timeminator-Community/releases)
- Bugs & PRs: [Issues](https://github.com/freshNfunky/Timeminator-Community/issues)
- Lizenz: MIT

## Was Community enthält

- Login mit rollenbasierten Rechten (Admin, User, eigene Rollen).
- Live-Start/Stop-Timer plus manuelle Buchungen.
- Kunden, Projekte, Aufgaben, Zeit-Einträge mit denormalisierter Historie.
- Statistiken: Stunden pro Projekt / Kunde, Zeitreihen, Zweigruppen-Vergleich,
  eine gespeicherte, vollständig generische „Proof"-Sicht.
- Web-Installer, In-App-Updater (gegen GitHub Releases).
- MySQL / MariaDB **oder** SQLite aus derselben Codebasis.

Brauchst du Budget-Planung, Angebotserstellung, Rechnungen oder Buchhaltungs-
Anbindungen? Siehe [Community vs. Pro](Community-vs-Pro-DE).
