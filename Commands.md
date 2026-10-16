# Commands

[Overview](English) · [Permissions](Permissions) · [Deutsch](Befehle)

All examples use `/tt`, the alias for `/tracktimer`. `<...>` marks required arguments; `[...]` marks optional arguments. Replace placeholders and do not type the brackets. For alternatives separated by `|`, choose one value. Running `/tt` without arguments displays help.

| Command | Purpose | Permission |
| --- | --- | --- |
| `/tt help` | Show command help. | `tracktimer.command.help` |
| `/tt overview` | Open the event and results overview. | `tracktimer.command.overview` |
| `/tt leave` | Cancel your active race and delete its unfinished data. | `tracktimer.command.leave` |
| `/tt topten <event> [date [time]]` | Display race results in chat. | `tracktimer.command.topten` |
| `/tt editor` | Open the event editor. | `tracktimer.command.editor` |
| `/tt config` | Open the settings GUI. | `tracktimer.command.config` |
| `/tt create <event> <laps> <player\|signal\|traffic_light>` | Create an event. | `tracktimer.command.create` |
| `/tt delete <event>` | Delete an event. | `tracktimer.command.delete` |
| `/tt delete <event> <confirm\|cancel>` | Confirm or cancel the pending operation. | `tracktimer.command.delete` |
| `/tt reset <event>` | Reset an event's race results. | `tracktimer.command.reset` |
| `/tt reset <event> <confirm\|cancel>` | Confirm or cancel the pending operation. | `tracktimer.command.reset` |
| `/tt reload` | Reload configuration, language files and GUI settings. | `tracktimer.command.reload` |
| `/tt convert <sqlite\|mysql> <sqlite\|mysql>` | Copy data between SQLite and MySQL. | `tracktimer.command.convert` |
| `/tt hologram add <event> [date [time]]` | Receive the hologram placement tool. | `tracktimer.command.hologram` |
| `/tt hologram addlive <event>` | Receive the live hologram placement tool. | `tracktimer.command.hologram` |
| `/tt hologram remove` | Receive the hologram removal tool. | `tracktimer.command.hologram` |
| `/tt hologram reload` | Reload hologram settings and update holograms. | `tracktimer.command.hologram` |

## Race types and dates

For `topten` and `hologram add`, **without a date** selects normal player starts (`is_redstone = 0`). **With a date** selects redstone races (`is_redstone = 1`): signal and traffic-light starts share this category. An optional time narrows the selection to a start. Results retain their original race type if the event's start mode is changed later.

Date format: `YYYY-MM-DD`; time format: `HH:mm` or `HH:mm:ss`, using the server's time zone. Tab completion suggests events and redstone start times. In the event overview, left-click on a traffic-light event opens the redstone race selection; shift-left-click opens normal TopTen results.

```text
/tt topten Speedway
/tt topten Speedway 2026-10-06 20:00:00
/tt hologram add Speedway
/tt hologram add Speedway 2026-10-06 20:00:00
```

## Creating events

`laps` must be at least 1. `player` selects an individual player start, `signal` a shared redstone start, and `traffic_light` a traffic-light start.

```text
/tt create Speedway 3 player
/tt create Signaltrack 5 signal
/tt create TrafficLightTrack 5 traffic_light
```

## Deleting and resetting

`delete` and `reset` first request confirmation. Use `confirm` within 30 seconds to perform the operation, or `cancel` to cancel it. `reset` clears results while keeping the event; `delete` removes the event.

```text
/tt reset Speedway
/tt reset Speedway confirm
```

## Holograms and player-only commands

The `hologram` command is available only when a supported hologram provider (CMI or DecentHolograms) is available. `hologram add` gives you the placement tool; `hologram remove` gives you the removal tool.

`hologram addlive` creates a live hologram showing participants, positions, laps and elapsed times. Use the tool to mark the upper-left and lower-right corners. Configure the refresh interval and final standings retention in the config or configuration GUI.

`overview`, `editor`, `config`, `leave`, `hologram add`, `hologram addlive` and `hologram remove` must be used by a player in-game. The other listed commands also work from the console.

## Database copying

`convert` copies data between the configured database connections. Source and destination must differ, for example `/tt convert sqlite mysql`. It does not change the selected database type in the configuration.

