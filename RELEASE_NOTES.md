# MoreInfo 1.1.0

- **内置 Minecraft 风格可视化 HUD 编辑器**：在「常规」设置中点击「打开可视化 HUD 编辑器」，关闭悬浮窗后即可直接在游戏画面上拖拽定位头盔、胸甲、护腿、靴子、副手与药水效果 HUD；支持磁吸对齐线、单槽独立缩放 + 5 槽联动勾选、单槽方向反转（上下/左右翻转耐久数值与警告徽标）、一键整齐对齐、显示开关与中英文实时切换，内置原版空槽位轮廓图标与真实一致的药水卡片预览。
- **独立「末影箱预览」设置页 & 修复末影箱键鼠悬停**：移除了已被可视化编辑器替代的「自定义位置」标签页，改为独立的「末影箱预览」标签页，拥有与潜影盒完全解耦的全套配置（总开关、快捷栏/背包开关、缩放、偏移、紧凑/合并、键鼠修饰键等），并修复了外接键鼠悬停末影箱无法正常触发预览的问题。
- **精简卡片黄色 `空 / EMPTY` 与 `X/27` 槽位统计**：空盒/空箱精简卡片上的 `空 / EMPTY` 改为醒目的明黄色；紧凑/合并预览底部新增已用槽位显示（如 `已用 12/27 格 · 5 类 · 1153 个` / `12/27 slots`）。
- **修复快捷栏切换原版提示一闪而逝**：从第一帧起即刻拦截原版物品栏上方名称提示，切换至潜影盒或末影箱时不再闪烁。
- **默认隐藏原版右上角药水图标**：新安装或重置默认设置后自动开启「隐藏原版右上角效果图标」，避免与 MoreInfo 药水 HUD 重叠。

---

- **Built-in Minecraft OreUI Visual HUD Editor**: Tap **Open Visual HUD Editor** under General settings and close the floating menu to drag and resize Helmet, Chestplate, Leggings, Boots, Offhand, and Status Effects HUD directly over the game screen. Includes gold magnetic snap guides, independent + 5-slot linked scale checkboxes, per-slot **Flip** (Top↔Bottom / Left↔Right for durability values & warnings), one-tap alignment, visibility toggles, bundled vanilla slot outline icons, live-identical Status Effects preview, and instant bilingual switching.
- **Independent Ender Chest Preview tab & KBM hover fix**: Replaces the redundant Custom Positions tab with a dedicated **Ender Chest** settings tab (fully decoupled visibility, hotbar/inventory toggles, scale, offsets, compact/merge modes, and keyboard modifier trigger) and fixes keyboard & mouse hover previews for Ender Chests.
- **Yellow `EMPTY` label & `X/27 slots` footer**: Highlights the `EMPTY` label in bright yellow on empty compact/summary cards, and displays occupied slots (e.g., `12/27 slots`) in compact and merged preview footers.
- **Eliminates vanilla hotbar tooltip flash**: Suppresses the vanilla selected-item tooltip from frame 1 when switching to a shulker box or ender chest in the hotbar.
- **Hide vanilla top-right effect icons by default**: Enabled by default on fresh installs / settings reset so vanilla icons don't duplicate the Status Effects HUD.
