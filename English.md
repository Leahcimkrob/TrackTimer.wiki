# TrackTimer – Overview

[Home and language selection](Home) · [Deutsche Übersicht](Deutsch)

TrackTimer is a Paper plugin for race tracks and timed races in Minecraft. It records lap and checkpoint times, manages multiple tracks and displays race results through leaderboards and optional holograms.

## Two race types

**Normal races:** Each player starts their own run by crossing a start trigger. Their timer starts at that moment.

**Redstone races:** A redstone signal starts a shared race. Players who then cross the start trigger receive the signal's start time. This supports group races using a traffic light system.

Results from the two race types are evaluated separately.

## What does TrackTimer offer?

- Multiple tracks with their own lap counts.
- Track management and settings through GUIs.
- Tools for placing start, checkpoint, finish and redstone triggers directly in the world.
- Several trigger blocks for the same checkpoint, for example across the full width of a track.
- Checkpoints in a defined order. The finish line only counts a lap once all required checkpoints have been reached.
- A running timer in the boss bar and checkpoint times in the action bar.
- Leaderboards and personal lap and checkpoint times.
- Optional results holograms that update after completed races.
- German and English text, with SQLite or MySQL/MariaDB storage.

## Using TrackTimer

`/tt` is the default alias for `/tracktimer`. Use `/tt help` to see the commands you have permission to use. `/tt editor` opens track management and `/tt config` opens the settings.

When editing a track, selection tools let you choose the trigger blocks. Type `exit` in chat to finish selecting triggers. Use `/tt leave` to cancel your current run.

## Optional plugins

**CMI or DecentHolograms** is required for holograms. TrackTimer still starts without either plugin; hologram buttons and the hologram command are then unavailable.

**HeadDatabase** supplies the custom heads used in the GUIs and is also optional.

## Requirements

The current version uses **Paper API 26.2** and **Java 25**.

[Project and README](https://github.com/Leahcimkrob/TrackTimer)

## Reference

- [Install and first steps](Install-English)
- [Commands](Commands)
- [Permissions](Permissions)
- [Holograms](Holograms)
- [FAQ](FAQ-English)
