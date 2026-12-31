<p align="center">
  <img src="assets/icon.png" width="160" height="160" alt="MoreInfo icon">
</p>

<h1 align="center">MoreInfo</h1>

<p align="center">Keep equipment, status effects, shulker & ender chest contents, and device stats right on your HUD—no need to repeatedly open your inventory.</p>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

MoreInfo is an in-game information display mod for LeviLauncher on Android. It provides 5 responsive equipment HUD presets plus a built-in **Minecraft OreUI Visual HUD Editor** (drag, hotbar magnetic snap, per-slot horizontal/vertical & flip, per-slot/linked scale), accurate durability bars, pixel/normal durability values, animated low-durability warnings, a Java-style status effects HUD, FPS & battery temperature readouts, and independently configurable color-matched shulker box & ender chest previews (with full 27-slot grid, non-empty compact mode, stack merging, `X/27` slot counts, empty-box hiding, cursor anchor selection, and keyboard modifier triggers).

## Features

- **4 Responsive Equipment Presets & 5-Slot Custom HUD Editor**: Built-in presets for Hotbar Left, Split Sides (vertical), Above Hunger Bar (horizontal), and Right Edge (vertical), plus Custom mode to drag Helmet, Chestplate, Leggings, Boots, and Offhand independently in LeviLauncher's HUD Editor
- **Flexible Frame & Layout Controls**: Switch between Vanilla, Transparent, and No-Frame (icons only) styles; customize preset slot spacing, offhand-aware shifting, reverse armor order, hide empty armor slots, and compact remaining slots
- **Double-Tap Offhand Swapping**: Shows your offhand item; double-tap the offhand slot to swap it with the selected hotbar item, or unequip it into an empty selected hotbar slot
- **Native Item Icons & Durability Indicators**: Uses Minecraft's native item renderer with enchantment glint; displays continuous vanilla-ratio durability bars (hidden at full durability by default), pixel/normal durability values (percentage or exact points), and customizable animated low-durability warnings (yellow `!` / bobbing red `!!!`)
- **Long-Press Equipment Details**: Long-press any armor or offhand slot to inspect its item name, exact durability (current / max), and damage taken
- **Java-Style Status Effects HUD**: Enabled by default with Timer and Progress Bar modes, Vertical and Horizontal layouts, HUD scaling, optional hiding of vanilla top-right icons, LeviLauncher HUD Editor drag positioning (with drag guide), and bundled vanilla icon fallbacks
- **Shulker Box & Ender Chest Previews**: Previews contents and counts in the hotbar, inventory, and containers, with hide-empty-box, show-non-empty-only, combine-identical-items (rounded dark-purple tooltip with nested colored tray), mouse-hover previews, and keyboard modifier triggers (`Shift` / `Ctrl` / `Alt`)
- **FPS & Battery Temperature**: Displays live FPS and battery temperature beside the hotbar with customizable size and position
- **Instant Bilingual UI**: Switch between Simplified Chinese and English anytime; settings apply and save immediately without restarting

Offhand swaps happen only after a double-tap on the offhand slot and use the game's native network inventory request path. Items that vanilla Minecraft does not allow in the offhand are rejected. Long presses, drags, and multi-touch gestures never trigger a swap.

Equip, replacement, empty-hand unequip, and continuous world/server transitions have been tested on supported versions. A server may still enforce its own inventory rules; MoreInfo never automatically retries a rejected or timed-out request.

## Shulker Box & Ender Chest Previews

- **Full 27-Slot & Compact Tooltip Styles**: Defaults to a full 27-slot color-matched panel (undyed, all 16 dyed colors, and obsidian-teal for Ender Chests). Enabling **Show only non-empty slots** or **Combine identical items** switches to a rounded Minecraft-style tooltip with a nested colored item tray and a footer summary (stack count or merged types & total items).
- **Empty-Box Hide & Keyboard Modifier Trigger**: Optionally hide previews for empty boxes; keyboard & mouse players can require holding **Shift / Ctrl / Alt** to show previews (falling back to vanilla tooltips otherwise). Touch players can leave it Off.
- **Per-Context Controls**: Toggle hotbar and inventory/container previews independently, with optional **Tap outside to close preview**, **Hotbar preview duration** (`0` = always visible), `§` colored names, and OTG mouse-hover previews.
- **Ender Chest Sync**: Live in single-player; in multiplayer, automatically captures and updates all 27 slots once you open an Ender Chest in the current session.

Previews use the data actually received by the client. Contents that a server does not send cannot be previewed.

## Preview

### Overview (Split-Sides No-Frame HUD · Horizontal Status Effects · Merged Shulker Preview)

![Overview: split-sides no-frame armor HUD, horizontal status effects HUD, and merged shulker box preview](assets/screenshots/06-shulker-merge-and-hud.jpg)

### Equipment Layout Presets & Styles

| Hotbar Left (Exact Points) | Hotbar Left (Percentage) |
| :---: | :---: |
| ![Hotbar left with exact durability points and low-durability warning](assets/screenshots/01-hud-hotbar-left-points.jpg) | ![Hotbar left with percentage durability and vanilla frame](assets/screenshots/09-layout-hotbar-left-pct.jpg) |

| Above Hunger Bar (Vanilla Frame) | Above Hunger Bar (No Frame) |
| :---: | :---: |
| ![Above hunger bar preset with vanilla frame](assets/screenshots/10-layout-above-hunger-frame.jpg) | ![Above hunger bar preset without frame](assets/screenshots/12-layout-above-hunger-noframe.jpg) |

| Split Sides Vertical (No Frame) | Right Edge Vertical (No Frame) |
| :---: | :---: |
| ![Split sides vertical layout](assets/screenshots/13-layout-split-sides.jpg) | ![Right edge vertical layout](assets/screenshots/11-layout-right-edge.jpg) |

### Long-Press Equipment Details

![Long-press tooltip showing exact durability and damage](assets/screenshots/02-equipment-tooltip.jpg)

### Shulker Box & Ender Chest Previews

| Shulker Non-Empty Compact (Rounded Tooltip) | Shulker Full 27-Slot (Color-Matched) |
| :---: | :---: |
| ![Compact non-empty shulker preview in rounded tooltip style](assets/screenshots/03-shulker-compact.jpg) | ![Full 27-slot yellow shulker box preview](assets/screenshots/07-shulker-full.jpg) |

| Ender Chest Non-Empty Compact (Rounded Tooltip) | Ender Chest Full 27-Slot (Obsidian-Teal) |
| :---: | :---: |
| ![Compact non-empty ender chest preview](assets/screenshots/04-ender-chest-compact.jpg) | ![Full 27-slot ender chest preview](assets/screenshots/05-ender-chest-full.jpg) |

| Inventory / Container Preview |
| :---: |
| ![Shulker box preview in inventory](assets/screenshots/08-shulker-inventory.jpg) |

### Java-Style Status Effects HUD

| Vertical · Timer Mode | Vertical · Progress Bar Mode |
| :---: | :---: |
| ![Java-style Status Effects HUD vertical timer mode](assets/screenshots/14-effects-vertical-timer.jpg) | ![Java-style Status Effects HUD vertical progress bar mode](assets/screenshots/15-effects-vertical-bar.jpg) |

| Horizontal · Timer Mode | Horizontal · Progress Bar Mode |
| :---: | :---: |
| ![Java-style Status Effects HUD horizontal timer mode](assets/screenshots/17-effects-horizontal-timer.jpg) | ![Java-style Status Effects HUD horizontal progress bar mode](assets/screenshots/16-effects-horizontal-bar.jpg) |

### In-Game Settings

| Equipment Layout Settings | Shulker & Ender Chest Preview Settings |
| :---: | :---: |
| ![Equipment layout settings](assets/screenshots/18-settings-armor.jpg) | ![Shulker & Ender Chest preview settings](assets/screenshots/19-settings-shulker.jpg) |

## Supported Versions

- Minecraft 1.26.44.3
- Minecraft 1.26.45.1
- Minecraft 1.26.50.4
- Minecraft 1.26.52.3
- Minecraft 1.26.60.4
- Minecraft 1.26.62.1
- Minecraft 1.26.66.1
- Minecraft 1.26.70.3
- Minecraft 1.26.71.1
- Android ARM64

MoreInfo **1.1.1** supports all nine Minecraft versions above and includes 5 responsive armor HUD presets (including Hotbar Right with automatic left-aligned FPS/temperature, `-4` to `12 px` spacing, 100% opaque slot frames, and adaptive durability labels), a built-in Minecraft OreUI Visual HUD Editor (hotbar snap, per-slot horizontal/vertical & flip, per-slot/linked scale), durability bars/values/animated warnings, Java-style Status Effects HUD (hides vanilla top-right icons by default), independently configurable shulker & ender chest previews (full/compact/merged/summary with yellow `EMPTY` label, `X/27 slots` counts, unsynced Ender Chest hint, 5 cursor anchor quadrants, and native animated clock/compass textures), hover-only keyboard modifier triggers (touch unaffected), and optional Debug logs.

Install the release that supports your exact Minecraft version. Unlisted versions are rejected instead of being force-loaded, which helps prevent crashes.

## Installation

1. Install directly from **Resource Hub → LeviMC** in LeviLauncher (search **MoreInfo**), or download the latest `.levipack` / `.mcmod` from [Releases](https://github.com/188zhuyaqi/MoreInfo/releases).
2. Import the package with LeviLauncher and enable MoreInfo for the target instance.
3. Fully close and restart the game.
4. After entering a world, open **MoreInfo** from the mod menu to customize the display and interface language.

If the launcher reports an incompatible version, confirm that your full Minecraft version appears in the supported versions above. Remove any older MoreInfo installation before installing the current release again.
