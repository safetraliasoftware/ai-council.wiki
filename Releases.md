# Releases

Alle Builds: [github.com/safetraliasoftware/ai-council/releases](https://github.com/safetraliasoftware/ai-council/releases)

Die App aktualisiert sich gegen diese Releases. Es gibt jeweils den NSIS-Installer (`AI-Council-Setup-x.y.z.exe`) und die portable Datei (`AI-Council-x.y.z.exe`).

## 0.1.4 — 19. September 2026

Aktuell. [Release-Seite](https://github.com/safetraliasoftware/ai-council/releases/tag/v0.1.4)

- Runtime **Electron 44.4.3** (38er-Linie abgelaufen)
- Portable-Build bietet kein Installer-Update mehr an
- Onboarding nur mit mindestens einem einsatzbereiten Anbieter; gespeicherter API-Key gilt auch bei „Automatisch“
- Vergleich/Council wählen nur lauffähige Sitze vor; PATH wird nach CLI-Installation neu gelesen
- Grok überspringt von xAI nicht akzeptierte Dateitypen, statt den Lauf abzubrechen
- Vergleich mit PDF: Codex ohne falsche Befehls-Warnung; Anhänge liegen für lokale Agenten im Arbeitsverzeichnis
- Dialoge, Update-Neustart, Worktrees nach Übernehmen, usage.db und Event-Log robuster

## 0.1.3 — 19. September 2026

[Release-Seite](https://github.com/safetraliasoftware/ai-council/releases/tag/v0.1.3)

- **Grok (xAI)** als vierter Anbieter: API und lokaler Agent Grok Build (`grok`)
- **Onboarding** beim ersten Start
- Grok in Vergleich, Team, Council, Coding und Workflow (Implementer/Reviewer)
- Stabilere Läufe: Events gehen beim Tab-Wechsel nicht verloren, Coding friert nicht ein, Pause/Fortsetzen, Änderungsanfragen und verworfene Versuche robuster
- Klarere Fehler (u. a. PDF-Ablehnung bei xAI, Git ohne erzwungenes GPG-Signieren)

## 0.1.1 — 18. September 2026

[Release-Seite](https://github.com/safetraliasoftware/ai-council/releases/tag/v0.1.1)

- Oberfläche auf Deutsch, English, Français, Español
- Auto-Update gegen GitHub Releases

## 0.1.0 — 18. September 2026

Erste veröffentlichte Version: Vergleich, Team, Council, Coding, Workflow mit Claude, ChatGPT und Gemini.
