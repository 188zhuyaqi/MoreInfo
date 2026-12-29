# MoreInfo 1.0.13

- **新增 Minecraft 1.26.71.1 适配**：已完成 1.26.71.1 全部原生接口适配与真机验证（装备栏/副手 HUD、长按详情、双击切副手、药水效果 HUD、潜影盒与末影箱预览）。
- **装备栏布局与自定义 HUD 增强**：
  - 新增 4 套全分辨率自适应内置预设：**快捷栏左侧（默认）**、**快捷栏两侧纵向**、**饥饿条上方横向**、**屏幕右侧纵向**，并均保留副手显示。
  - 新增 **独立自定义（HUD 编辑器）** 模式，支持在 LeviLauncher HUD 编辑器中独立拖拽头盔、胸甲、护腿、靴子与副手 5 个槽位，支持横向/纵向排布与无闪烁拖拽引导视图，修复小游戏服/主菜单误显引导框问题。
  - 新增 **预设槽位间距（0–12px）** 与 **无槽框（仅显示图标）** 槽框样式；移除冗余的装备栏水平/垂直偏移滑块，并为仅预设生效的选项增加清晰标注与自动置灰。
- **药水效果 HUD 拖拽引导**：在 HUD 编辑器拖动药水效果绿框或调整相关设置时显示清晰引导卡片，便于定位。
- **潜影盒与末影箱预览增强**：
  - 新增 **空盒时不显示预览**、**仅显示非空槽位** 与 **合并同类物品** 三项可选开关。
  - 开启“仅显示非空槽位”或“合并同类物品”时，自动切换为 **圆角暗靛紫原版 Tooltip 内嵌着色格子** 风格，并在底部显示组数或合并后的种类与物品总数。
  - 新增 **键鼠修饰键触发**（`关闭 / Shift / Ctrl / Alt`），外接键鼠玩家可设置为仅按住修饰键时显示预览，未按住时保留原版提示。
- **文档与截图更新**：全面更新中英文公开说明与 19 张新版实机预览截图。

---

- **Minecraft 1.26.71.1 support**: Adds full native compatibility for 1.26.71.1, device-tested across armor/offhand HUD, long-press item details, double-tap offhand swap, status effects HUD, and shulker/ender chest previews.
- **Equipment HUD presets & 5-slot Custom HUD Editor**:
  - Adds 4 responsive built-in presets (**Hotbar Left**, **Split Sides Vertical**, **Above Hunger Bar**, and **Right Edge Vertical**), all preserving the offhand slot.
  - Adds **Custom (HUD editor)** mode to drag Helmet, Chestplate, Leggings, Boots, and Offhand independently in LeviLauncher's HUD Editor with horizontal/vertical label binding and a steady flicker-free drag guide (no longer appears on menus or minigame servers without a vanilla hotbar).
  - Adds **Slot spacing (0–12px)** for presets and a **No frame (icons only)** frame style; removes redundant X/Y offset sliders and marks/disables preset-only toggles in Custom mode.
- **Status Effects HUD drag guide**: Displays a clear positioning guide card while dragging the Status Effects HUD in LeviLauncher's HUD Editor.
- **Shulker Box & Ender Chest preview enhancements**:
  - Adds optional **Hide preview for empty boxes**, **Show only non-empty slots**, and **Combine identical items** toggles.
  - Enabling non-empty compact or stack-merging mode switches to a **rounded Minecraft tooltip frame with a nested color-matched item tray** and a footer summary (stack count or merged types & total items).
  - Adds **Keyboard modifier trigger** (`Off / Shift / Ctrl / Alt`) so keyboard & mouse players can require holding a modifier key to open previews (falling back to vanilla tooltips otherwise).
- **Updated docs & screenshots**: Refreshed the bilingual public README with 19 new in-game screenshots.
