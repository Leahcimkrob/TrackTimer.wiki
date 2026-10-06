# Permissions

[Overview](English) · [Commands](Commands) · [Deutsch](Berechtigungen)

These defaults are declared in `paper-plugin.yml`. A permissions plugin can override them. **Everyone** means the permission is granted to all players by default; **OP** means it is granted to server operators by default.

| Permission | Access | Default |
| --- | --- | --- |
| `tracktimer.*` | All TrackTimer command permissions listed below. | OP |
| `tracktimer.command.help` | Show command help. | OP |
| `tracktimer.command.overview` | Open the event and results overview. | Everyone |
| `tracktimer.command.leave` | Cancel your active race and delete its unfinished data. | Everyone |
| `tracktimer.command.topten` | Display race results in chat. | Everyone |
| `tracktimer.command.editor` | Open the event editor. | OP |
| `tracktimer.command.config` | Open the settings GUI. | OP |
| `tracktimer.command.create` | Create an event. | OP |
| `tracktimer.command.delete` | Delete an event. | OP |
| `tracktimer.command.reset` | Reset an event's race results. | OP |
| `tracktimer.command.reload` | Reload configuration, language files and GUI settings. | OP |
| `tracktimer.command.convert` | Copy data between SQLite and MySQL. | OP |
| `tracktimer.command.hologram` | Create, remove and reload holograms. | OP |

The three permissions granted to everyone are `tracktimer.command.overview`, `tracktimer.command.leave` and `tracktimer.command.topten`.

The help list and command suggestions depend on the sender's permissions. The overview offers editor access only with `tracktimer.command.editor`. Hologram permissions do not make the feature available when no provider is available.

