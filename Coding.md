# Coding

Ein einzelner, **lokal angemeldeter** CLI-Agent arbeitet direkt in einem Ordner, den du vorgibst.

Das ist kein API-Call über AI Council. Es läuft Claude Code, Codex, Antigravity oder Grok Build mit deiner bestehenden Anmeldung.

## Wann

Kleine, klar umrissene Änderung an vorhandenem Code, ohne Spec und Taskgraph. Für ein richtiges Projekt mit Prüfung und Freigabe ist der [Workflow](Workflow) der vorgesehene Weg.

Aus Coding kannst du die letzte Antwort als Aufgabentext an den Workflow übergeben.

## Ablauf

1. Executor wählen und Verfügbarkeit prüfen.
2. Arbeitsverzeichnis setzen. **Git ist hier nicht nötig.**
3. Rechte wählen (`read-only`, `read-write` oder `full` — die genaue Umsetzung hängt vom jeweiligen CLI-Agenten ab).
4. Aufgabe formulieren und starten.

Während des Laufs siehst du den Strom der Agenten-Ereignisse. Du kannst abbrechen. Nachfrage-Nachrichten setzen dieselbe Sitzung fort, sofern der Agent das unterstützt.

## Rechte

`full` erlaubt unter anderem Shell-Befehle, je nach CLI. Der Agent bleibt an den Ordner gebunden, den du gewählt hast; das ersetzt keine Sandbox für Effekte außerhalb dieses Ordners.
