# FAQ

## Die CLI ist installiert, die App sagt „nicht installiert“

Zurück zur App wechseln — Status und System-PATH werden beim Fokus neu gelesen. Falls es danach immer noch nicht stimmt, die App einmal neu starten.

## Was ist der „erlaubte Bereich“ (Scope) eines Tasks?

Nur die im Task gelisteten Dateien und Ordner darf der Agent ändern. Der Rest des Projekts bleibt geschützt. Volle Rechte (`full`) erweitern Werkzeuge wie die Shell, heben den Scope aber nicht auf.

## Braucht mein Projektordner schon Git?

Im [Workflow](Workflow): nicht unbedingt. Leere Ordner werden eingerichtet. Ordner **mit Dateien, aber ohne ersten Commit** werden abgelehnt — dort einmal `git init` und committen. Der [Coding](Coding)-Tab braucht kein Git.

## Codex/Antigravity zeigen Auth „unknown“

Normal. Diese CLIs liefern ohne echten Lauf keinen Anmeldestatus. Claude Code und Grok Build prüfen die Anmeldung wirklich.

## Verbrauch stimmt nicht mit meinem Abo überein

Der Tab zeigt nur, was AI Council gemessen hat. Restkontingente und Abbuchungen kennt die App nicht. Siehe [Verbrauch](Verbrauch).

## Ein Task ist pausiert — starte ich von vorn?

Nein. Ursache beheben (Limit, Budget, Rechte) und **Nach Pause fortsetzen**. Das setzt am erhaltenen Arbeitsstand an.

## Die App fragt nach erweiterten Rechten

`awaiting_permission` ist vorgesehen, kein Absturz. Einmal volle Rechte für diesen Versuch erteilen oder ablehnen. Der Scope bleibt geprüft.

## Grok nimmt keine PDFs

Die xAI-API lehnt PDFs (und GIF/WebP) ab. Seit 0.1.4 überspringt Grok diese Dateien mit einem Hinweis; die anderen Sitze laufen weiter. Claude, ChatGPT und Gemini können PDFs als Anhang lesen.

## Anhänge

An Vergleich, Team und Council kannst du anhängen:

- eine Datei
- ein Git-Diff eines Ordners
- einen vergangenen Coding- oder Workflow-Lauf

So muss der relevante Stand nicht in die Aufgabe kopiert werden.

## Updates kommen nicht an

Nur die **installierte** App sucht Updates, und nur gegen veröffentlichte GitHub-Releases. Portable und Dev-Modus verhalten sich unterschiedlich; der Hilfe-Tab zeigt die installierte Version und kann die Suche anstoßen.
