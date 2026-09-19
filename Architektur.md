# Architektur

Kurzüberblick. Verbindlich für Änderungen im Repo ist [`CLAUDE.md`](https://github.com/safetraliasoftware/ai-council/blob/master/CLAUDE.md).

## Pakete

```
shared, task-graph          Verträge / reiner DAG
  providers                 API-Adapter Anthropic, OpenAI, Google, xAI
  project-domain            Engineering-Regeln und Gates
  coding                    CLI-Executoren, Verification, Worktrees, Policy
    council-participants    CodingExecutor als Council-Sitz
council-core                Compare / Team / Council
apps/desktop                Electron Main, Preload, Renderer
```

Abhängigkeiten zeigen nur nach unten. Was `coding` und ein anderes Paket teilen müssen, wird als gleiche Form modelliert, nicht als neue Kante.

## ProjectEngine

`apps/desktop/src/services/project-engine.ts` ist der hostunabhängige Kern der Pipeline. Electron hängt nur die echten Ports (Speicher, Executoren, Council, Events) an. Tests nutzen In-Memory-Ports — die Zustandsmaschine läuft ohne Fenster.

Ein Task-Versuch ist eine Zustandsmaschine (`running` → `review` → `accepted` | `failed` | `discarded` | `escalated`, plus `awaiting_permission`, `awaiting_install`, `paused`). Jeder Retry ist ein neuer Versuch mit neuem Worktree. Alte Nachweise bleiben.

`awaiting_permission` / `awaiting_install` liegen in Memory. Nach einem Neustart gelten liegengebliebene Pausen wie ein abgebrochener `running`-Versuch (`interrupted`).

## Isolation

Implementer und Reviewer arbeiten im Task-Worktree. Erst nach Verification und Review geht der Stand in den Integrations-Worktree, dort erneut geprüft. Der Quellbranch bewegt sich erst nach finalem Council und menschlicher Freigabe.

## Zwei Arten von Council-Sitzen

- API: `packages/providers`
- Lokal, read-only: `toAgentCouncilParticipant` um einen `CodingExecutor`

`createParticipantFactory` löst pro Anbieter `local | api | auto` auf. Lokale Sitze lesen, wenn vorhanden, das echte Projektverzeichnis, nicht ein Scratch-Dir.

## Spec vs. Taskgraph

Spezifikationen und Änderungsanfragen sind event-sourced (Append-Log, Version/Supersede). Der Taskgraph wird bei Regeneration als Ganzes ersetzt — absichtlich, kein fehlendes Event-Log.

## PermissionTier

`read-only | read-write | full` wird **pro CLI anders** übersetzt (Allow-Liste, Sandbox-Stufe, oder ein Bypass-Flag). Das bleibt executor-spezifisch; die vier CLIs teilen kein gemeinsames Vokabular.
