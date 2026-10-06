# TrackTimer – Übersicht

[Startseite und Sprachauswahl](Home) · [English overview](English)

TrackTimer ist ein Paper-Plugin für Rennstrecken und Zeitrennen in Minecraft. Es erfasst Rundenzeiten und Checkpoint-Zeiten, verwaltet mehrere Strecken und zeigt Rennergebnisse in Bestenlisten und optionalen Hologrammen an.

## Zwei Rennarten

**Normale Rennen:** Jeder Spieler startet seinen eigenen Lauf beim Überqueren des Start-Triggers. Die Zeit beginnt für diesen Spieler zu zählen.

**Ampel-Rennen:** Ein Redstone-Signal gibt den gemeinsamen Start frei. Spieler, die anschließend den Start-Trigger überqueren, erhalten die Startzeit des Signals. So lassen sich gemeinsame Rennen mit einer Ampelanlage durchführen.

Die Ergebnisse beider Rennarten werden getrennt ausgewertet.

## Was bietet TrackTimer?

- Mehrere Rennstrecken mit jeweils eigener Rundenanzahl.
- Streckenverwaltung und Einstellungen über GUIs.
- Werkzeuge zum Setzen von Start-, Checkpoint-, Ziel- und Redstone-Triggern direkt in der Welt.
- Mehrere Triggerblöcke für denselben Checkpoint, beispielsweise über die gesamte Streckenbreite.
- Checkpoints in festgelegter Reihenfolge. Die Ziellinie zählt eine Runde erst nach allen erforderlichen Checkpoints.
- Laufende Zeit in der Bossbar und Checkpoint-Zeiten in der Actionbar.
- Bestenlisten sowie persönliche Runden- und Checkpoint-Zeiten.
- Optionale Ergebnis-Hologramme, die sich nach abgeschlossenen Rennen aktualisieren.
- Deutsche und englische Texte sowie Speicherung mit SQLite oder MySQL/MariaDB.

## Bedienung

`/tt` ist der Standardalias für `/tracktimer`. Mit `/tt help` siehst du die Befehle, für die du eine Berechtigung hast. `/tt editor` öffnet die Streckenverwaltung und `/tt config` die Einstellungen.

Beim Bearbeiten einer Strecke erhältst du Werkzeuge, mit denen du die Triggerblöcke auswählst. Mit `exit` im Chat beendest du die Trigger-Auswahl. Deinen laufenden Versuch kannst du mit `/tt leave` abbrechen.

## Optionale Plugins

**CMI oder DecentHolograms** wird für die Hologramm-Funktion benötigt. Ohne beide Plugins startet TrackTimer weiterhin; Hologramm-Buttons und der Hologramm-Befehl sind dann nicht verfügbar.

**HeadDatabase** stellt die besonderen Köpfe in den GUIs bereit und ist ebenfalls optional.

## Voraussetzungen

Die aktuelle Version verwendet **Paper API 26.2** und **Java 25**.

[Zum Projekt und zur README](https://github.com/Leahcimkrob/TrackTimer)

## Nachschlagen

- [Install und erste Schritte](Install-Deutsch)
- [Befehlsübersicht](Befehle)
- [Berechtigungen](Berechtigungen)
- [Hologramme](Hologramme)
- [FAQ](FAQ-Deutsch)
