# AI Council

Windows-Desktop-App, mit der du **Claude**, **ChatGPT**, **Gemini** und **Grok** gemeinsam beauftragst — als API-Teilnehmer und als lokal angemeldete CLI-Agenten.

Aktuelle Version: **[0.1.3](https://github.com/safetraliasoftware/ai-council/releases/tag/v0.1.3)** (19. September 2026)

- [Installer und portable Version herunterladen](https://github.com/safetraliasoftware/ai-council/releases/latest)
- Quellcode: [safetraliasoftware/ai-council](https://github.com/safetraliasoftware/ai-council)
- Support: [info@safetralia.de](mailto:info@safetralia.de)

## Schnellstart

1. [Installation](Installation) — Setup oder portable `.exe`
2. [Erste Schritte](Erste-Schritte) — mindestens einen Anbieter einrichten
3. Einen Tab wählen: [Vergleichen](Vergleichen), [Team](Team), [Council](Council), [Coding](Coding) oder [Workflow](Workflow)

Die Oberfläche ist auf **Deutsch, English, Français und Español**. Dieselbe Hilfe steht auch im Hilfe-Tab der App.

## Tabs im Überblick

| Tab | Wofür |
|---|---|
| [Vergleichen](Vergleichen) | Mehrere Antworten auf dieselbe Frage nebeneinander |
| [Team](Team) | Anbieter arbeiten nacheinander an einer Aufgabe |
| [Council](Council) | Mehrstufige Diskussion bis zu einer Synthese |
| [Coding](Coding) | Ein Agent schreibt direkt in einem Ordner |
| [Workflow](Workflow) | Spec → Taskgraph → isolierte Ausführung → Freigabe |
| [Verbrauch](Verbrauch) | Gemessene Aufrufe und Laufzeiten |
| [Einstellungen](Einstellungen) | Keys, lokale Agenten, Sprache, Werkstatt-Ordner |

## Anbieter

| Anbieter | API | Lokaler Agent |
|---|---|---|
| Claude | Anthropic | Claude Code (`claude`) |
| ChatGPT | OpenAI | Codex (`codex`) |
| Gemini | Google | Antigravity (`agy`) |
| Grok | xAI | Grok Build (`grok`) |

Details: [Anbieter](Anbieter).

## Was der Workflow tut — und was nicht

Der [Workflow](Workflow) führt ein Projekt von der freigegebenen Spezifikation bis zur menschlichen Release-Freigabe. Jeder Task läuft in einem eigenen Git-Worktree. Die App **pusht und deployed nicht** — Freigabe aktualisiert den lokalen Quellbranch per Fast-forward.

## In English

AI Council is a Windows desktop app that runs Claude, ChatGPT, Gemini and Grok together: side-by-side compare, sequenced team work, multi-round council, single-agent coding, and a spec-to-release engineering pipeline. The in-app Help tab is fully translated; this wiki is written in German.
