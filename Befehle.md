# Befehle

[Übersicht](Deutsch) · [Berechtigungen](Berechtigungen) · [English](Commands)

Alle Beispiele verwenden `/tt`, den Alias für `/tracktimer`. `<...>` kennzeichnet Pflichtangaben, `[...]` optionale Angaben. Platzhalter ersetzen und die Klammern nicht eingeben. Bei Alternativen mit `|` genau einen Wert auswählen. `/tt` ohne weitere Angaben zeigt die Hilfe.

| Befehl | Funktion | Permission |
| --- | --- | --- |
| `/tt help` | Hilfe anzeigen. | `tracktimer.command.help` |
| `/tt overview` | Strecken- und Ergebnisübersicht öffnen. | `tracktimer.command.overview` |
| `/tt leave` | Aktuellen Lauf abbrechen und dessen laufende Daten löschen. | `tracktimer.command.leave` |
| `/tt topten <event> [date [time]]` | Rennergebnisse im Chat anzeigen. | `tracktimer.command.topten` |
| `/tt editor` | Streckenverwaltung öffnen. | `tracktimer.command.editor` |
| `/tt config` | Einstellungs-GUI öffnen. | `tracktimer.command.config` |
| `/tt create <event> <laps> <player\|signal\|traffic_light>` | Strecke erstellen. | `tracktimer.command.create` |
| `/tt delete <event>` | Strecke löschen. | `tracktimer.command.delete` |
| `/tt delete <event> <confirm\|cancel>` | Angefragten Vorgang bestätigen oder abbrechen. | `tracktimer.command.delete` |
| `/tt reset <event>` | Rennergebnisse einer Strecke zurücksetzen. | `tracktimer.command.reset` |
| `/tt reset <event> <confirm\|cancel>` | Angefragten Vorgang bestätigen oder abbrechen. | `tracktimer.command.reset` |
| `/tt reload` | Konfiguration, Sprachdateien und GUI-Einstellungen neu laden. | `tracktimer.command.reload` |
| `/tt convert <sqlite\|mysql> <sqlite\|mysql>` | Daten zwischen SQLite und MySQL kopieren. | `tracktimer.command.convert` |
| `/tt hologram add <event> [date [time]]` | Werkzeug zum Platzieren eines Hologramms erhalten. | `tracktimer.command.hologram` |
| `/tt hologram addlive <event>` | Werkzeug zum Platzieren eines Livehologramms erhalten. | `tracktimer.command.hologram` |
| `/tt hologram remove` | Hologramm-Löschwerkzeug erhalten. | `tracktimer.command.hologram` |
| `/tt hologram reload` | Hologramm-Einstellungen neu laden und Hologramme aktualisieren. | `tracktimer.command.hologram` |

## Rennarten und Datum

Bei `topten` und `hologram add` werden **ohne Datum** normale Spielerstarts ausgewählt (`is_redstone = 0`). **Mit Datum** werden Redstone-Rennen ausgewählt (`is_redstone = 1`): Signal- und Ampelstarts verwenden dieselbe Kategorie. Eine optionale Uhrzeit grenzt die Auswahl auf einen Start ein. Die gespeicherte Rennart bleibt dabei maßgeblich, auch wenn der Startmodus des Events später geändert wurde.

Datumsformat: `YYYY-MM-DD`; Zeitformat: `HH:mm` oder `HH:mm:ss`, in der Zeitzone des Servers. Die Tab-Vervollständigung schlägt vorhandene Events und Redstone-Startzeiten vor. In der Eventübersicht öffnet Linksklick bei Ampel-Events die Redstone-Auswahl; Shift-Linksklick öffnet die normalen TopTen.

```text
/tt topten Speedway
/tt topten Speedway 2026-10-06 20:00:00
/tt hologram add Speedway
/tt hologram add Speedway 2026-10-06 20:00:00
```

## Strecken erstellen

`laps` muss mindestens 1 sein. `player` steht für den individuellen Spielerstart, `signal` für den gemeinsamen Redstone-Start und `traffic_light` für den Ampelstart.

```text
/tt create Speedway 3 player
/tt create Signalstrecke 5 signal
/tt create Ampelstrecke 5 traffic_light
```

## Löschen und Zurücksetzen

`delete` und `reset` fragen zuerst nach einer Bestätigung. Mit `confirm` innerhalb von 30 Sekunden wird der Vorgang ausgeführt, mit `cancel` abgebrochen. `reset` entfernt die Ergebnisse und behält die Strecke; `delete` löscht die Strecke.

```text
/tt reset Speedway
/tt reset Speedway confirm
```

## Hologramme und Spielerbefehle

Der Befehl `hologram` ist nur verfügbar, wenn ein unterstützter Hologramm-Provider (CMI oder DecentHolograms) verfügbar ist. `hologram add` gibt das Platzierungswerkzeug, `hologram remove` das Löschwerkzeug.

`hologram addlive` erstellt ein Livehologramm mit Teilnehmern, Platzierung, Runde und Gesamtzeit. Platziere es mit dem Werkzeug durch Markieren der oberen linken und unteren rechten Ecke. Das Aktualisierungsintervall und die Anzeigedauer der letzten Ergebnisse stellst du über Config oder Config-GUI ein.

`overview`, `editor`, `config`, `leave`, `hologram add`, `hologram addlive` und `hologram remove` müssen von einem Spieler im Spiel ausgeführt werden. Die anderen aufgeführten Befehle sind auch über die Konsole nutzbar.

## Datenbank kopieren

`convert` kopiert Daten zwischen den konfigurierten Datenbankverbindungen. Quelle und Ziel müssen unterschiedlich sein, beispielsweise `/tt convert sqlite mysql`. Der ausgewählte Datenbanktyp in der Konfiguration wird dadurch nicht geändert.

