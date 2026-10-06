# Install – English

[Overview](English) · [Commands](Commands) · [Permissions](Permissions) · [Deutsch](Install-Deutsch)

## Requirements

- A compatible Paper server. The current TrackTimer version uses Paper API 26.2 and Java 25.
- For setup: operator status or the corresponding [permissions](Permissions).
- Optional: **CMI** or **DecentHolograms** for results holograms and **HeadDatabase** for custom GUI heads. Race timing works without these plugins.

## Installation

1. Stop the server.
2. Place the TrackTimer JAR in the `plugins` folder.
3. Start the server. TrackTimer creates its files in `plugins/TrackTimer`.
4. Check the console log to confirm that TrackTimer started successfully. It also reports the detected hologram provider or that none is available.

TrackTimer defaults to German and a local SQLite database. No extensive configuration is needed to get started. Use `/tt config` to change settings in-game, including the language. To use MySQL/MariaDB, enter the connection details in `config.yml` and restart the server.

## First steps

### 1. Create a track

For a normal track with three laps:

```text
/tt create Speedway 3 player
```

For a track with a shared redstone start:

```text
/tt create Ampelstrecke 3 signal
```

`player` gives each player an individual start time. `signal` uses the shared start time of the redstone signal. `/tt` is the default alias for `/tracktimer`.

### 2. Place triggers

1. Open `/tt editor` and select your track.
2. Select the start trigger tool. Left-click to add the desired start blocks; right-click to remove a placed trigger.
3. Type `exit` in chat to finish the selection. The tool is removed and `exit` is not sent to public chat.
4. Add checkpoints if needed. All blocks placed during one tool selection belong to the same checkpoint. For example, mark four blocks across the track for checkpoint 1. After `exit`, the next selection uses the next higher checkpoint number.
5. Use the finish trigger tool to mark the finish line and end the selection with `exit`.
6. For a redstone track, also place the redstone trigger for the start signal.

### 3. Drive your first lap

In a normal race, the timer starts when you cross a start trigger. In a redstone race, activate the redstone signal first, then cross the start. All participants receive the shared start time.

Pass checkpoints in numerical order. Only then does crossing the finish line count a lap. The run ends once the configured number of laps has been completed.

The running time appears in the boss bar; checkpoint split times appear in the action bar. Use `/tt leave` to cancel your active run.

### 4. View results

`/tt overview` opens the track and results overview. `/tt topten Speedway` displays normal race results in chat. Add a date to select redstone race results. See [Commands](Commands) for syntax and additional commands.

Use `/tt help` to see the commands you have permission to use.
