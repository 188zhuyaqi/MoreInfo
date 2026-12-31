# 更新记录 / Changelog

## 1.1.1

- 可视化 HUD 编辑器增强与修复：
  - 新增原版快捷栏磁吸对齐（支持吸附快捷栏上下边缘、垂直中线与左右边缘，触控阈值优化为 `14px`）。
  - 支持每个装备/副手槽独立切换横向或纵向排布（`slotVerticalMask`，配合底部 5 槽联动勾选框使用，旧配置自动迁移）。
  - 修复自定义模式下调大单槽缩放（如 150%）时原版槽框被压扁且耐久条掉出框外的问题。
- 装备栏视觉与预设优化：
  - 原版装备槽框不透明度提升至 100%（移除 `.65` 半透明系数），图标与边框更清晰扎实。
  - 新增第 5 套内置预设 **快捷栏右侧（副手在左）**，启用时自动将 FPS 与电池温度移至屏幕左下角避免重叠。
  - 优化 **快捷栏两侧纵向** 与 **屏幕右侧纵向** 预设间距：副手统一紧贴快捷栏左侧并在上方显示耐久与警告，两侧纵向盔甲贴近快捷栏边缘向内显示耐久。
- 潜影盒与末影箱预览修复与增强：
  - 潜影盒与末影箱各自新增 **悬停预览弹出方位** 选项（自动 / 光标左上 / 右上 / 左下 / 右下），直接锚定鼠标光标并彻底修复槽位 7 之后摘要卡片左跳的问题。
  - 修复精简/合并卡片底部三段摘要文字（格数 · 类数 · 总数）超出卡片右边界被裁切的问题（动态撑宽卡片 + 自适应底栏字号）。
  - 新增末影箱首次未同步引导提示卡（多人服尚未打开过末影箱时提示“请先打开一次末影箱以同步预览”）。
  - 修复潜影盒/末影箱/副手内的 **时钟、指南针、磁石指针、追溯指针** 显示彩色竖条的问题，改为直接加载原版/材质包对应的独立动态帧条图集（`watch_atlas` / `compass_atlas` / `lodestonecompass_atlas` / `recovery_compass_atlas`）。
- Visual HUD Editor improvements & fix:
  - Adds magnetic snapping to the vanilla hotbar (top/bottom edges, vertical center, and left/right edges) with a smoother `14px` touch snap threshold.
  - Adds per-slot independent Horizontal/Vertical orientation (`slotVerticalMask`, linked with the 5 slot checkboxes, with automatic migration for existing configs).
  - Fixes squashed vanilla slot frames and misaligned durability bars when scaling individual slots up to 150% in Custom mode.
- Equipment HUD opacity & preset improvements:
  - Renders vanilla equipment slot frames at 100% opacity (removing the previous 0.65 alpha) for a solid, crisp look.
  - Adds a 5th built-in preset **Hotbar Right (Offhand Left)** and automatically shifts FPS & battery temperature to the bottom-left corner so they never overlap.
  - Tightens **Split Sides (Vertical)** and **Right Edge (Vertical)** presets: keeps Offhand close to the hotbar's left edge with top durability/warning indicators, and brings Split Sides armor closer to the hotbar edges with inward-facing labels.
- Shulker & Ender Chest preview fixes & enhancements:
  - Adds per-container **Hover preview anchor** options (Auto / Top-left / Top-right / Bottom-left / Bottom-right of cursor) anchored directly to the cursor, fixing the slot-7+ preview jumping issue.
  - Fixes compact/merged footer text overflow by dynamically expanding minimum card width and auto-fitting footer font scale.
  - Shows a clear first-use hint card on unsynced Ender Chests ("Open an Ender Chest once to preview").
  - Fixes rainbow-stripe rendering on **Clock, Compass, Lodestone Compass, and Recovery Compass** inside shulker/ender previews and offhand by binding their native flipbook atlas textures (fully compatible with resource packs).

## 1.1.0

- 新增内置 **Minecraft 风格可视化 HUD 编辑器**：无需依赖第三方 HUD 编辑器，直接在游戏画面上拖拽定位与缩放头盔、胸甲、护腿、靴子、副手与药水效果 HUD；支持磁吸对齐线、独立/联动缩放勾选、单槽方向反转（上下/左右翻转耐久数值与警告徽标）、一键整齐对齐、显示开关、原版盔甲/副手轮廓图标与实时一致的药水卡片预览，并跟随中英文设置实时切换。
- 拆分并独立 **末影箱预览** 设置页（替换原“自定义位置”标签页）：末影箱拥有完全独立的开关、场景、缩放、偏移、紧凑/合并模式与键鼠修饰键配置，同时修复了键鼠悬停在末影箱上无法触发预览的问题。
- 优化潜影盒/末影箱精简预览体验：空盒/空箱的 `空 / EMPTY` 提示改为醒目的明黄色；紧凑/合并模式底部新增已用槽位显示（如 `已用 12/27 格` / `12/27 slots`）。
- 修复快捷栏切换至潜影盒或末影箱时原版物品名称提示会短暂闪烁一帧的问题。
- 「隐藏原版右上角效果图标」默认改为开启。
- Adds a built-in **Minecraft OreUI Visual HUD Editor**: drag, resize, align, toggle, and flip Helmet, Chestplate, Leggings, Boots, Offhand, and Status Effects HUD directly over the game screen with magnetic snap guides, per-slot & linked scale checkboxes, per-slot Top/Bottom or Left/Right flip, bundled vanilla empty-slot icons, live-identical Status Effects preview, and instant Chinese/English switching.
- Splits **Ender Chest Preview** into its own independent settings tab (replacing the legacy Custom Positions tab) with full per-container controls and fixes keyboard & mouse hover previews for Ender Chests.
- Polishes compact/merged container previews: highlights the `EMPTY` label in bright yellow and adds occupied slot counts (`X/27 slots`) to the footer summary.
- Fixes a brief one-frame flash of the vanilla hotbar item tooltip when switching to a shulker box or ender chest.
- Enables "Hide vanilla top-right effect icons" by default for fresh installations.

## 1.0.14

- 键鼠修饰键触发（`Shift / Ctrl / Alt`）改为仅对键鼠悬停预览生效，触屏点击潜影盒/末影箱不再受修饰键限制。
- 未按住修饰键悬停时以精简圆角摘要卡片（名称 + 已用格数与总数 + 按键提示）替代原版冗长物品列表；开启非空紧凑/合并模式时，空盒直接显示小巧的 `空 / EMPTY` 提示卡片。
- 装备栏预设槽位间距扩展至 `-4 px ～ 12 px`（支持无槽框图标紧贴），横向顶部耐久数值（像素/普通字体）自动按槽距缩放防重叠。
- Restricts the keyboard modifier trigger (`Shift / Ctrl / Alt`) to keyboard & mouse hover previews so touchscreen taps always open previews normally.
- Replaces the long vanilla item list with a compact rounded summary tooltip (occupied slots, total items, and modifier hint) while the modifier key is not held, and displays a sleek `EMPTY` card for empty boxes in compact/merge modes.
- Extends preset armor slot spacing to `-4 px` – `12 px` for tighter icon-only layouts and adaptively scales top durability labels to prevent overlap.

## 1.0.13

- 新增 Minecraft 1.26.71.1 适配（装备栏/副手 HUD、长按详情、双击切副手、药水效果 HUD、潜影盒与末影箱预览均已通过真机测试）。
- 装备栏布局与自定义 HUD 增强：新增 4 套全分辨率自适应内置预设（快捷栏左侧 / 快捷栏两侧纵向 / 饥饿条上方横向 / 屏幕右侧纵向）、5 槽独立自定义 HUD 编辑器（支持横/纵向排布与无闪烁拖拽引导）、预设槽位间距（0–12px）与“无槽框（仅显示图标）”样式；移除冗余偏移滑块并标注置灰仅预设生效项。
- 药水效果 HUD 拖拽引导：在 HUD 编辑器拖动或调整设置时显示清晰引导卡片。
- 潜影盒与末影箱预览增强：新增“空盒时不显示预览”、“仅显示非空槽位”、“合并同类物品”（开启后切换为圆角暗靛紫 Tooltip 内嵌着色格子风格及底部摘要）与“键鼠修饰键触发（关闭 / Shift / Ctrl / Alt）”。
- 全面更新中英文公开说明与 19 张新版实机预览截图。
- Adds Minecraft 1.26.71.1 support (device-tested across armor/offhand HUD, long-press details, double-tap offhand swap, status effects HUD, and shulker/ender chest previews).
- Equipment HUD presets & 5-slot Custom HUD Editor: adds 4 responsive built-in presets (Hotbar Left, Split Sides Vertical, Above Hunger Bar, Right Edge Vertical), independent 5-slot HUD Editor dragging with horizontal/vertical label binding and a flicker-free drag guide, preset slot spacing (0–12px), and No-Frame (icons only) style; removes redundant X/Y offset sliders and marks/disables preset-only toggles in Custom mode.
- Status Effects HUD drag guide: displays a positioning guide card while dragging or adjusting Status Effects HUD settings.
- Shulker Box & Ender Chest preview enhancements: adds Hide preview for empty boxes, Show only non-empty slots, Combine identical items (with rounded Minecraft tooltip style and nested color-matched tray + summary footer), and Keyboard modifier trigger (Off / Shift / Ctrl / Alt).
- Refreshes the bilingual public README with 19 new in-game screenshots.

## 1.0.12

- 修复通过 LeviLauncher 新版商店（Resource Hub → LeviMC）安装 `.mcmod` 时因 `manifest.json` 的 `name` 字段含空格导致 `ERR_PACKAGE_INSTALL_FAILED` 失败的问题，并将 `name` 规范为 `MoreInfo`。
- 更新安装包内 `manifest.json` 的中英文功能简介，并移除 `lip.toml` 中会导致商店按版本筛选受限的 `deps` 声明。
- Fixes `ERR_PACKAGE_INSTALL_FAILED` when installing `.mcmod` from LeviLauncher's Resource Hub (LeviMC) by normalizing `manifest.json`'s `name` field to `MoreInfo` (matching `[A-Za-z0-9][A-Za-z0-9._-]*`).
- Updates the in-package `manifest.json` description and removes the restrictive `deps` block in `lip.toml` so MoreInfo appears cleanly across supported versions in LeviMC.

## 1.0.11

- 装备栏布局增强：新增“副手为空自动对齐快捷栏”、“反转盔甲排列顺序”、“隐藏空装备槽位”与“紧凑排列剩余装备”四项设置（默认关闭，可按需组合开关）。
- 耐久数值与颜色指示器：支持在装备与副手槽上方显示剩余耐久百分比或精确点数（默认像素字体，可切换普通字体；支持全部着色 / 仅黄红着色 / 仅红色着色，并复用黄红百分比阈值）。
- Java 风格药水效果 HUD（默认开启）：支持“剩余时间”和“进度条”两种显示模式、“纵向”和“横向”两种排列方式、半透明圆角贴合卡片、隐藏原版右侧图标开关、HUD 缩放大小调节，并接入 LeviLauncher HUD 编辑器拖拽定位；默认优先加载材质包/原版图标，缺失时自动回退到内置 34 张原版效果图标。
- 末影箱 27 格预览（默认开启）：打开一次末影箱后自动同步并实时更新 27 格内容，关闭后在快捷栏、背包及容器界面选中末影箱即可预览（黑曜石青色面板主题，可在潜影盒预览设置中独立开关）。
- 发布包同时提供 `.levipack`（兼容旧版 LL）与 `.mcmod` + `lip.toml`（兼容新版 LL 的 LeviMC 资源中心）。
- Armor HUD layout options: adds offhand-aware positioning, reverse armor order, hide empty armor slots, and compact remaining slots (all off by default).
- Durability numeric & color indicator: displays remaining durability as percentage or exact points above each slot (pixel font by default with normal-font toggle; All / Yellow & Red / Red Only color modes sharing the yellow/red percentage thresholds).
- Java-style Status Effects HUD (enabled by default): offers Timer and ProgressBar modes, Vertical and Horizontal orientations, unified translucent rounded zero-gap cards, optional hiding of vanilla effect icons, HUD scale control, and LeviLauncher HUD Editor drag positioning, with bundled vanilla effect icon fallbacks.
- Ender Chest 27-slot preview (enabled by default): captures all 27 slots live when opening an Ender Chest and caches them for hotbar, inventory, and container previews in an obsidian-teal theme (toggleable under Shulker Preview settings).
- Dual store distribution: publishes both `.levipack` (legacy LL) and `.mcmod` + `lip.toml` (LeviMC Resource Hub).

## 1.0.10

- 修复盔甲与副手耐久条显示精度问题，改为与基岩版原版一致的连续比例，不再虚高或误导。
- 新增百分比低耐久动态警告：装备或副手耐久低于黄色阈值（默认 30%）时显示静态黄色 `!` 徽章，低于红色阈值（默认 15%）时变为红色 `!!!` 徽章并上下跳动（耐久越低跳动越快）；支持在设置中开关及自定义两个百分比阈值。
- Fixes armor and offhand durability bar accuracy to match Minecraft Bedrock's continuous durability ratio without rounding up or showing misleading slivers.
- Adds percentage-based animated low-durability warnings: shows a static yellow `!` badge at or below the yellow threshold (default 30%) and a bobbing red `!!!` badge at or below the red threshold (default 15%) that moves faster as durability drops, with toggle and threshold sliders in settings.

## 1.0.9

- 新增 Minecraft 1.26.70.3 适配（HUD 装备栏/副手、长按详情、双击切副手与随盒色潜影盒预览均已通过真机测试）。
- Adds compatibility for Minecraft 1.26.70.3 (device-tested for armor/offhand HUD, long-press details, double-tap offhand swap, and color-matched shulker previews).

## 1.0.8

- 修复了在部分材质包和服务器环境下，快捷栏包含独立贴图物品（如时钟）时 HUD 装备栏与潜影盒预览出现贴图错乱的问题；统一将 HUD 绘制移至界面合批完成后执行，提升整体兼容性与稳定性。
- Fixes HUD equipment and shulker preview texture corruption with certain resource packs when standalone-texture items (such as clocks) are in the hotbar, and unifies HUD rendering to run after UI batching finishes for improved compatibility and stability.

## 1.0.7

- 修复了部分材质包在 1.26.60+ 不兼容的问题，并优化了一些引用逻辑。
- Fixed compatibility issues with some resource packs on Minecraft 1.26.60+ and optimized internal asset/reference handling.

## 1.0.6

- 适配 Minecraft 1.26.62.1 和 1.26.66.1。
- Adds compatibility for Minecraft 1.26.62.1 and 1.26.66.1.

## 1.0.5

- 优化底层实现逻辑，提升运行稳定性与兼容性。
- Optimized internal logic for improved stability and compatibility.

## 1.0.4

- 修复了部分材质包不兼容问题。
- Fixed compatibility issues with some resource packs.

## 1.0.3

- 修复测试版切换彩色潜影盒时的闪退，修正颜色编号读取所使用的内部对象类型。
- Fixes a development-build crash when selecting colored shulker boxes by correcting the internal object type used to read their color value.
- 潜影盒预览面板随盒子颜色变化，覆盖未染色和全部 16 种染色；彩色边框搭配同色系深色底板，物品图标保持原色，快捷栏、背包、容器与鼠标悬停预览保持一致。
- Shulker preview panels follow the box color, including undyed and all 16 dyed variants. Colored borders and dark matching backgrounds preserve original item colors across hotbar, inventory, container, and mouse-hover previews.
- LL 的 MoreInfo 设置中新增独立 Debug 分组，提供日志开关与实际保存目录。默认关闭，开启后将玩家名称、XUID、设备及模组诊断写入本机日志，便于复现问题。
- Adds a Debug category to MoreInfo's LL settings, with a logging switch and the actual log location. Off by default; when enabled, player name, XUID, device details, and mod diagnostics are recorded locally to help reproduce issues.
- 补充背包主区域、背包内快捷栏和容器的原版槽位鼠标悬停预览，移开后隐藏，不受快捷栏显示时长限制；OTG 鼠标悬停预览已由玩家实测通过。
- Adds native slot-hover shulker previews in the main inventory, its bottom hotbar, and containers, hiding on mouse exit and ignoring the hotbar duration. OTG mouse-hover previews have passed player testing.

## 1.0.2

- 新增 Minecraft 1.26.60.4 支持，并修复新版经典界面下快捷栏装备与状态信息不显示的问题。
- Adds Minecraft 1.26.60.4 support and fixes missing equipment/status information in its updated classic UI.
- 新增潜影盒 27 格内容预览，支持快捷栏、背包及其他容器，可调整大小与位置，并分别控制两类预览的显示。
- Adds 27-slot shulker box previews in the hotbar, inventory, and containers, with scale/position controls and separate visibility switches.
- 预览启用时替换对应的原版文字说明；修复名称与数量闪烁，支持 `§` 彩色名称，空盒子正常显示空格子。
- Enabled previews replace corresponding vanilla descriptions. Fixes title/count flicker, supports `§` colored names, and renders empty boxes as empty slots.
- 新增可选“点击外部关闭预览”（默认关闭），在背包和容器中保留物品选中状态，下一次点击正常执行原版操作。
- Adds optional “Tap outside to close preview” (off by default), preserving the selected item in inventory/container screens so the next tap works normally.
- 新增“物品栏预览显示时长”（秒，默认 `0` 持续显示），仅对快捷栏选中预览计时；背包、容器及鼠标悬浮预览不受影响。
- Adds “Hotbar preview duration” in seconds, defaulting to `0` for persistent display. Inventory, container, and mouse-hover previews are unaffected.

## 1.0.1

- 新增 Minecraft 1.26.52.3 适配，单人世界与服务器中的显示、副手交互及连续操作均已通过真机测试。
- Adds Minecraft 1.26.52.3 compatibility, device-tested for rendering, offhand interaction, and repeated operations in both single-player and multiplayer.
- 新增游戏内语言设置，支持简体中文与英文并即时切换，默认使用简体中文。
- Adds an in-game language setting for instant switching between Simplified Chinese and English, defaulting to Simplified Chinese.

## 1.0.0

- 首个稳定版本：装备栏、副手槽、精确耐久、FPS、电池温度及游戏内设置均已完成。
- 新增副手双击装入、替换和空手卸下，使用游戏原版库存请求流程。
- 修复连续操作及切换世界或服务器后副手交互失效的问题。
- 三个支持版本均已完成本机测试，并验证测试服务器与世界切换流程。
- First stable release with armor/offhand HUD, exact durability, FPS, battery temperature, and in-game settings.
- Adds native double-tap offhand equip, replacement, and empty-hand unequip.
- Fixes repeated operations and world/server transition handling on all three supported versions.

## 0.0.20

- 启用全新的 MoreInfo 图标和公开介绍页面。
- 支持 Minecraft 1.26.44.3、1.26.45.1 与 1.26.50.4。
- 在快捷栏左侧显示四个装备槽与原版物品图标、附魔光效和耐久条。
- 长按装备槽可查看装备名称与精确耐久。
- 在快捷栏右侧显示 FPS 与电池温度。
- 提供位置、缩放、字号、耐久条和槽框样式等游戏内设置。
- 未知或不匹配的游戏版本会停止加载对应功能，避免使用错误适配。
