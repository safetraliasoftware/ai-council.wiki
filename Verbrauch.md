# Verbrauch

Der Tab **Verbrauch** zeigt, was **diese App selbst gemessen** hat: Aufrufe, Dauer, gemeldete Tokens und gemeldete Kosten je Lauf.

Das ist **kein** Restkontingent eines Abos und keine Abbuchungsvorschau. Dafür gibt es keine verlässliche Quelle in den Anbieter-CLIs. Fehlt ein Messwert, bleibt er unbekannt — er wird nicht geschätzt.

## Was du siehst

- Bis zu 200 letzte Läufe, filterbar nach Projekt oder „freie Aufträge“.
- Phasen (Entwurf, Kritik, Implementierung, …), Anbieter bzw. Agent, Status.
- Ein Teilnehmeraufruf kann mehrere interne Modellaufrufe enthalten.

Council- und Coding-Messwerte werden ab dieser Programmgeneration gespeichert. Ältere Task-Messwerte erscheinen, soweit sie schon vorlagen.

Während eines Council- oder Workflow-Laufs gibt es zusätzlich eine kompakte Verbrauchsanzeige am Lauf selbst.

## Taskbudgets

Unabhängig von der Anzeige setzt der Workflow **harte Limits** je Task (Aufrufe, aktive Minuten, Korrekturen). Aktive Zeit zählt Agenten und Prüfungen, nicht das Warten auf deine Freigabe. Ist das Budget leer, pausiert der Task, bis du das Limit speicherst.
