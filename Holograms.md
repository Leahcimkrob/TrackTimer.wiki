# Holograms

[Overview](English) · [Commands](Commands) · [Deutsch](Hologramme)

## Requirements

Holograms require **CMI** or **DecentHolograms**. TrackTimer works without an available provider; hologram buttons and the hologram command are then unavailable. Creating and removing holograms requires `tracktimer.command.hologram`.

## Create a hologram

The TopTen GUI has separate buttons for normal race and redstone race holograms. Each button gives you the placement tool for that category.

Alternatively, use `/tt hologram add <event>` for normal races or `/tt hologram add <event> <date> [time]` for redstone races. See [Commands](Commands) for date formats and examples. Results from the two race types remain separate.

Use the placement tool to select the upper-left and lower-right corners of a wall area. The hologram appears in front of the blocks, remains fixed in direction and is sized to the selected area. You can place multiple holograms for the same track, for example at the track and at the event spawn.

Holograms are stored in TrackTimer's database and update after completed races. The number of displayed results is configurable.

## Remove a hologram

Use the removal button or `/tt hologram remove` to receive the removal tool.

- **Left-click** a block inside the hologram area to remove the hologram on your side of the wall.
- **Right-click** to cancel the tool.
- The tool disappears after a configurable period without use; the default is 10 seconds.

## Settings and updates

Use the configuration GUI to change hologram settings. Closing it updates holograms if those settings were changed.

Use `/tt hologram reload` to reload settings and update holograms. Available provider settings are `auto`, `cmi` and `decentholograms`. `auto` uses CMI when available, otherwise DecentHolograms. Player heads beside names are supported with CMI.

For missing font libraries on Linux, see [FAQ: CMI holograms on Linux](FAQ-English).
