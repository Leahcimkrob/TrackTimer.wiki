# Berechtigungen

[Übersicht](Deutsch) · [Befehle](Befehle) · [English](Permissions)

Diese Standardwerte sind in `paper-plugin.yml` definiert. Ein Berechtigungsplugin kann sie überschreiben. **Alle** bedeutet, dass alle Spieler die Berechtigung standardmäßig erhalten; **OP** bedeutet, dass sie standardmäßig Serveroperatoren erhalten.

| Permission | Zugriff | Standard |
| --- | --- | --- |
| `tracktimer.*` | Alle unten aufgeführten TrackTimer-Befehlsberechtigungen. | OP |
| `tracktimer.command.help` | Hilfe anzeigen. | OP |
| `tracktimer.command.overview` | Strecken- und Ergebnisübersicht öffnen. | Alle |
| `tracktimer.command.leave` | Aktuellen Lauf abbrechen und dessen laufende Daten löschen. | Alle |
| `tracktimer.command.topten` | Rennergebnisse im Chat anzeigen. | Alle |
| `tracktimer.command.editor` | Streckenverwaltung öffnen. | OP |
| `tracktimer.command.config` | Einstellungs-GUI öffnen. | OP |
| `tracktimer.command.create` | Strecke erstellen. | OP |
| `tracktimer.command.delete` | Strecke löschen. | OP |
| `tracktimer.command.reset` | Rennergebnisse einer Strecke zurücksetzen. | OP |
| `tracktimer.command.reload` | Konfiguration, Sprachdateien und GUI-Einstellungen neu laden. | OP |
| `tracktimer.command.convert` | Daten zwischen SQLite und MySQL kopieren. | OP |
| `tracktimer.command.hologram` | Hologramme erstellen, entfernen und neu laden. | OP |

Die drei standardmäßig für alle freigegebenen Berechtigungen sind `tracktimer.command.overview`, `tracktimer.command.leave` und `tracktimer.command.topten`.

Die Hilfeliste und Befehlsvorschläge richten sich nach den Berechtigungen des Absenders. Die Übersicht bietet den Zugang zum Editor nur mit `tracktimer.command.editor` an. Die Hologramm-Berechtigung macht die Funktion nicht verfügbar, wenn kein Provider verfügbar ist.

