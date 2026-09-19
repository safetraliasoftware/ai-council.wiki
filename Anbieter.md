# Anbieter

AI Council kennt vier Anbieter. Jeder kann per **API**, **lokalem CLI-Agenten** oder **Automatisch** laufen.

| Anbieter | API | CLI | Binary | Anleitung |
|---|---|---|---|---|
| Claude | Anthropic | Claude Code | `claude` | [Quickstart](https://code.claude.com/docs/en/quickstart) |
| ChatGPT | OpenAI | Codex | `codex` | [Codex CLI](https://developers.openai.com/codex/cli) |
| Gemini | Google | Antigravity | `agy` | [Antigravity CLI](https://antigravity.google/docs/cli/getting-started/) |
| Grok | xAI | Grok Build | `grok` | [Grok Build](https://docs.x.ai/build/overview) |

In den Einstellungen gibt es pro Anbieter **Installieren** und **Anmelden**. Das öffnet ein Terminal mit dem offiziellen Befehl; den Rest (Installer, Browser-Login) schließt du dort selbst ab. Der Status in der App aktualisiert sich, sobald die CLI gefunden und — soweit prüfbar — angemeldet ist.

## API-Keys

- Einfügen und auf **testen** klicken. Es gibt keine Formatprüfung — der Test gegen den Anbieter ist die Verifikation.
- Keys werden nur lokal verschlüsselt gespeichert (`safeStorage` im Electron-Hauptprozess) und nie in die Oberfläche zurückgegeben.

## Anmeldestatus der lokalen Agenten

- **Claude Code** und **Grok Build**: echte Prüfung (angemeldet ja/nein).
- **Codex** und **Antigravity**: sobald die CLI gefunden ist, steht der Auth-Status auf `unknown`. Das ist normal — beide CLIs liefern ohne echten Lauf keinen Anmeldestatus.

Wenn eine gerade installierte CLI weiter als „nicht installiert“ gilt: Einstellungen neu öffnen oder die App neu starten, damit der PATH neu gelesen wird. Siehe [FAQ](FAQ).

## Wo welcher Anbieter vorkommt

- [Vergleichen](Vergleichen), [Team](Team), [Council](Council): API- oder lokale Sitze, je nach Backend-Wahl.
- [Coding](Coding) und [Workflow](Workflow)-Implementer/Reviewer/Challenger: immer der lokale CLI-Agent, mit deiner Anmeldung bei diesem Tool.

Grok (xAI) nimmt seit v0.1.3 an allen diesen Pfaden teil. PDFs, GIF und WebP akzeptiert die xAI-API nicht — seit 0.1.4 überspringt Grok diese Dateien mit einem Hinweis, statt den ganzen Lauf abzubrechen.
