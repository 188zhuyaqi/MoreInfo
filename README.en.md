<p align="center">
  <img src="assets/icon.png" width="160" height="160" alt="MoreInfo icon">
</p>

<h1 align="center">MoreInfo</h1>

<p align="center">Keep essential equipment and device status beside the hotbar—no need to repeatedly open your inventory.</p>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

MoreInfo is an in-game information display mod for LeviLauncher on Android. It shows four equipped armor slots and an offhand slot to the left of the hotbar, displays FPS and battery temperature to the right, provides a Java-style status effects HUD, and offers in-game settings that take effect immediately.
Select a shulker box or ender chest to view all 27 slots and item counts directly.

## Features

- Shows your helmet, chestplate, leggings, and boots beside the hotbar, with optional offhand-aware shifting, reverse armor order, hiding empty slots, and compacting remaining slots
- Shows your offhand item; double-tap the offhand slot to swap it with the currently selected hotbar item
- If the selected hotbar slot is empty, double-tap the offhand slot to move the offhand item into that slot
- Uses the game's item icons and preserves the enchantment glint
- Displays durability bars (hidden by default at full durability), pixel/normal durability values (percentage or exact points), and customizable percentage-based animated low-durability warnings (yellow `!` / bobbing red `!!!`)
- Long-press an armor or offhand slot to view the item's name and exact durability (current / maximum)
- Displays a Java-style Status Effects HUD (Timer & ProgressBar modes, Vertical & Horizontal layouts, HUD scale, optional hiding of vanilla icons, LeviLauncher HUD Editor drag positioning, and bundled vanilla icon fallbacks)
- Displays FPS and battery temperature
- Previews all 27 slots and item counts of a selected shulker box or ender chest in the hotbar, inventory, and containers
- Matches preview panels to the shulker color (with an obsidian-teal theme for ender chests) and supports mouse-hover previews in inventories and containers
- Lets you adjust position, scale, and text size
- Switches between vanilla and transparent slot frames
- Switches the interface between Simplified Chinese and English; Simplified Chinese is the default
- Saves settings immediately without requiring a game restart

Offhand swaps happen only after a double-tap on the offhand slot and use the game's native network inventory request path. Items that vanilla Minecraft does not allow in the offhand are rejected. Long presses, drags, and multi-touch gestures never trigger a swap.

Equip, replacement, empty-hand unequip, and continuous world/server transitions have been tested on supported versions. A server may still enforce its own inventory rules; MoreInfo never automatically retries a rejected or timed-out request.

## Shulker Box Previews

- Preview all 27 slots and item counts in the hotbar, inventory, and containers, with size and position controls.
- Control hotbar and inventory/container previews separately. Enabled previews replace the corresponding vanilla text descriptions.
- Optional **Tap outside to close preview** (off by default): the first outside tap closes only the inventory/container preview and keeps the item selected; the next tap works normally.
- **Hotbar preview duration** uses seconds; the default `0` keeps it visible. Only selected hotbar previews are timed; inventory and container previews are unaffected.
- Supports colored shulker names using `§` formatting codes.
- Empty shulker boxes show an empty grid.
- Preview panels match undyed and all 16 dyed shulker colors, including renamed boxes, while preserving original item colors.

Previews use the data actually received by the client. Contents that a server does not send cannot be previewed.

Hover over a shulker box in the main inventory, its bottom hotbar, or a container to preview it. Moving away hides the preview; the hotbar duration setting does not apply. OTG mouse-hover previews have passed player testing.

## Preview

### Equipment and status information beside the hotbar

![Armor slots, FPS, and battery temperature beside the hotbar](assets/screenshots/01-hud-overview.jpg)

### Long-press equipment details and exact durability

![Equipment long-press tooltip](assets/screenshots/02-equipment-tooltip.jpg)

### Equipment bar settings

![Equipment bar settings](assets/screenshots/03-armor-settings.jpg)

### Status information settings

![FPS and battery temperature settings](assets/screenshots/04-status-settings.jpg)

## Supported Versions

- Minecraft 1.26.44.3
- Minecraft 1.26.45.1
- Minecraft 1.26.50.4
- Minecraft 1.26.52.3
- Minecraft 1.26.60.4
- Minecraft 1.26.62.1
- Minecraft 1.26.66.1
- Minecraft 1.26.70.3
- Android ARM64

MoreInfo **1.0.11** supports all eight Minecraft versions above and includes armor HUD layout options, durability values & animated low-durability warnings, Java-style Status Effects HUD, color-matched shulker & ender chest previews, mouse-hover previews, and optional Debug logs.

Install the release that supports your exact Minecraft version. Unlisted versions are rejected instead of being force-loaded, which helps prevent crashes.

## Installation

1. Install from **Resource Hub → LeviMC** in LeviLauncher, or download the latest `.levipack` / `.mcmod` from [Releases](https://github.com/188zhuyaqi/MoreInfo/releases).
2. Import the package with LeviLauncher and enable MoreInfo for the target instance.
3. Fully close and restart the game.
4. After entering a world, open **MoreInfo** from the mod menu to customize the display and interface language.

If the launcher reports an incompatible version, confirm that your full Minecraft version appears in the supported versions above. Remove any older MoreInfo installation before installing the current release again.

## Notes

- Open **MoreInfo → Debug** in LL's mod menu to enable logging and view its actual location. Logging is off by default. Enabling it records player name, XUID, device details, and mod diagnostics locally; disable it after reproducing an issue and share the log if needed. Logs are never uploaded automatically.
- The temperature reading is the device's **battery temperature**, not its CPU or GPU temperature.
- System status data may be briefly delayed or unavailable on some devices.
- When reporting a problem through [Issues](https://github.com/188zhuyaqi/MoreInfo/issues), include the full versions of Minecraft, LeviLauncher, and MoreInfo, along with a screenshot or relevant logs.

Author: **zhuyaqi**
