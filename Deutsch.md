# TrackTimer – Übersicht

**Dokumentiert Version 1.3.1** · [Projekt auf GitHub](https://github.com/Leahcimkrob/TrackTimer)

[Startseite und Sprachauswahl](Home) · [English overview](English)

TrackTimer ist ein Paper-Plugin für Rennstrecken und Zeitrennen in Minecraft. Es erfasst Rundenzeiten und Checkpoint-Zeiten, verwaltet mehrere Strecken und zeigt Rennergebnisse in Bestenlisten und optionalen Hologrammen an.

## Startmodi und Ergebnisse

**Spielerstart:** Jeder Spieler startet seinen eigenen Lauf beim Überqueren des Start-Triggers. Die Zeit beginnt für diesen Spieler zu zählen.

**Signalstart:** Ein Redstone-Signal gibt den gemeinsamen Start frei. Spieler, die anschließend den Start-Trigger überqueren, erhalten die Startzeit des Signals.

**Ampelstart:** Ein Redstone-Signal startet eine Ampelsequenz mit fünf Lichtern. Nach dem zufälligen Countdown wird der Start freigegeben. Wer vorher die Startlinie überquert, löst einen Frühstart aus und die Sequenz wird abgebrochen.

Spielerstarts werden als normale Rennen ausgewertet. Signal- und Ampelstarts gehören gemeinsam zur Kategorie **Redstone-Rennen**. Ein Event kann zwischen den Startmodi umgestellt werden; die gespeicherten Ergebnisse bleiben ihrer Startart zugeordnet.

## Was bietet TrackTimer?

- Mehrere Rennstrecken mit jeweils eigener Rundenanzahl.
- Streckenverwaltung und Einstellungen über GUIs.
- Werkzeuge zum Setzen von Start-, Checkpoint-, Ziel-, Signal- und Ampeltriggern direkt in der Welt.
- Redstone-Rennen nach Startzeit auswählen und in TopTen-GUIs, im Chat sowie in Ergebnis-Hologrammen ansehen.
- Livehologramme für normale und Redstone-Rennen.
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
