# MoreInfo 1.1.1

- **可视化 HUD 编辑器增强与修复**：
  - 支持磁吸对齐原版快捷栏（上下边缘、垂直中线与左右边缘），对齐副手与装备更轻松。
  - 支持每个槽位独立控制「横向 / 纵向」排布（可单独把副手设为纵向放左侧，其余盔甲保持横向，并支持底部 5 槽联动勾选）。
  - 修复自定义模式下放大单槽缩放（如 150%）时原版槽框被压扁、耐久条掉出框外的 Bug。
- **装备栏 100% 不透明 & 预设升级**：
  - 装备栏原版槽框改为 100% 完全不透明，视觉更清晰扎实。
  - 新增 **快捷栏右侧（副手在左）** 预设，并自动将 FPS / 电池温度移至屏幕左下角避免重叠。
  - 优化 **快捷栏两侧纵向** 与 **屏幕右侧纵向** 预设：副手紧贴快捷栏左侧并在上方显示耐久/警告，两侧纵向盔甲更贴近快捷栏。
- **潜影盒与末影箱预览体验修复**：
  - 新增 **悬停预览弹出方位**（自动 / 光标左上 / 右上 / 左下 / 右下），直接锚定鼠标光标并彻底修复槽位 7 之后预览框左跳的问题。
  - 修复精简/合并卡片底栏文字（`已用 X/27 格 · Y 类 · Z 个`）超出右边框被裁切的问题。
  - 末影箱尚未同步时展示醒目的首次使用引导提示卡（提示打开一次末影箱即可同步预览）。
  - 修复潜影盒/末影箱/副手中的 **时钟、指南针、磁石指针、追溯指针** 彩条贴图异常，完整支持原版与材质包动态指针贴图。

---

- **Visual HUD Editor improvements & scaling fix**:
  - Adds magnetic snapping to the vanilla hotbar's top/bottom edges, vertical center, and left/right edges.
  - Adds per-slot independent Horizontal/Vertical durability orientation (works with the 5 linked slot checkboxes).
  - Fixes squashed vanilla slot frames and misaligned durability bars at high Custom slot scales (e.g., 150%).
- **100% opaque Armor HUD & preset upgrades**:
  - Vanilla equipment slot frames now render at 100% opacity for a solid, crisp look.
  - Adds a **Hotbar Right (Offhand Left)** preset that automatically moves the FPS & battery temperature readout to the bottom-left corner.
  - Tightens **Split Sides (Vertical)** and **Right Edge (Vertical)** presets so Offhand sits close to the hotbar's left edge with top durability/warning labels and Split Sides armor aligns closely above the hotbar edges.
- **Shulker & Ender Chest preview polish**:
  - Adds **Hover preview anchor** options (Auto / Top-left / Top-right / Bottom-left / Bottom-right of cursor) for both Shulker Boxes and Ender Chests, fixing the slot-7+ preview jumping bug.
  - Fixes compact/merged preview footer text overflow with dynamic card width + auto-fit footer text scaling.
  - Displays a first-use hint card on unsynced Ender Chests ("Open an Ender Chest once to preview").
  - Fixes rainbow-stripe texture corruption on **Clock, Compass, Lodestone Compass, and Recovery Compass** inside container previews and offhand by loading their native dynamic atlas textures (resource-pack compatible).
