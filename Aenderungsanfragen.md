# Änderungsanfragen

Wenn ein Task an eine **Architektur- oder Scope-Grenze** stößt, eskaliert er. Statt still weiterzuschreiben, entsteht eine Änderungsanfrage an der Spezifikation.

## Ablauf

1. Der Task steht auf `escalated`. Grund der Eskalation ist sichtbar.
2. Du formulierst den **Vorschlag** (was sich an der Spec ändern soll) und den Schweregrad: kleinere Änderung, Architektur, Sicherheit, Compliance.
3. **Rat fragen** — der Council bewertet mit Empfehlung proceed/reject plus Begründung. Die Entscheidung bleibt bei dir.
4. **Genehmigen** oder **Ablehnen**.
5. Nach Genehmigung schreibt der Rat eine neue Spec-Version. Harte abhängige Tasks werden ersetzt (auch mehrere Ersatz-Tasks pro altem Task). Weiche Abhängigkeiten werden zur erneuten Prüfung markiert.

Die Anwendung ist absturzsicher: eine halb angewendete Migration wird fortgesetzt statt verdoppelt.

## Was danach passiert

- Ungültige Tasks (`invalidated`) nicht von Hand weiterbauen — sie sind durch Ersatz-Tasks abgelöst.
- Tasks auf `needs_revalidation` gezielt neu prüfen.
- Den genehmigten Plan der neuen Spec-Version übernehmen; alte Versuche bleiben archiviert.
