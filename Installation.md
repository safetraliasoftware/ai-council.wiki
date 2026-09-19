# Installation

AI Council läuft unter **Windows 10 oder neuer**. Es gibt keinen macOS- oder Linux-Build.

## Download

Neueste Version: [github.com/safetraliasoftware/ai-council/releases/latest](https://github.com/safetraliasoftware/ai-council/releases/latest)

| Datei | Wann |
|---|---|
| `AI-Council-Setup-0.1.3.exe` | Normale Installation. Zielordner ist wählbar. |
| `AI-Council-0.1.3.exe` | Portable. Kein Installer, direkt starten. |

Zusätzlich liegen `latest.yml` und eine `.blockmap` in der Release — die braucht nur der Auto-Updater, nicht du.

## Nach dem Start

1. Beim ersten Start erscheint die Einrichtung: mindestens einen [Anbieter](Anbieter) hinterlegen (API-Key oder lokaler Agent).
2. Danach landest du in der App. Sprache umstellen geht unter [Einstellungen](Einstellungen).
3. Für Coding und Workflow brauchst du zusätzlich **Git** im PATH, sobald ein Projektordner ins Git soll. Der Coding-Tab selbst kommt ohne Git aus.

## Updates

Die installierte App prüft beim Start gegen GitHub Releases. Neue Versionen werden im Hintergrund geladen. Vor dem Neustart und der Installation erscheint immer eine Rückfrage.

Im Hilfe-Tab kannst du die Suche auch manuell anstoßen. Im Entwicklungsmodus (`npm run dev`) gibt es keine Update-Prüfung.

## Deinstallieren

Beim Setup-Installer: über die Windows-Apps-Liste oder den Uninstaller im Installationsordner. Die portable Datei einfach löschen.

API-Keys und lokale Einstellungen liegen in den Electron-User-Daten dieses Rechners, nicht in der `.exe`.
