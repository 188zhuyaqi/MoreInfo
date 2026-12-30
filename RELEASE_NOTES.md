# MoreInfo 1.0.14

- **键鼠修饰键与触屏操作分离**：`Shift / Ctrl / Alt` 修饰键触发改为**仅对键鼠悬停预览生效**，触屏点击潜影盒或末影箱不再受修饰键限制。
- **潜影盒精简摘要卡片 & 空盒 `空 / EMPTY` 提示**：
  - 开启键鼠修饰键且未按住修饰键悬停潜影盒/末影箱时，不再回退显示原版冗长物品列表，改为展示精简圆角摘要卡片（名称 + 已用格数与物品总数 + 金色按键提示），按住修饰键后即时展开预览。
  - 在开启“仅显示非空槽位”或“合并同类物品”（且未隐藏空盒）时，空潜影盒/空末影箱直接显示小巧的圆角 `空` / `EMPTY` 提示卡片。
- **装备栏负间距与耐久文字自适应**：预设槽位间距范围扩展至 **`-4 px ～ 12 px`**，方便无槽框模式把装备图标贴得更紧；横向排列且槽位紧凑时，顶部像素/普通耐久文字自动按相邻槽距等比缩放，避免重叠。

---

- **Separate keyboard modifier from touch controls**: The `Shift / Ctrl / Alt` modifier trigger now applies **only to keyboard & mouse hover previews**, so touchscreen taps always open previews normally without holding a key.
- **Compact shulker summary tooltip & `EMPTY` label**:
  - Hovering over a shulker box or ender chest with a modifier enabled (while the key is not held) now shows a compact rounded summary tooltip (box name, occupied slots & total item count, and a gold modifier hint) instead of the long vanilla text list, expanding immediately when the modifier key is held.
  - Empty shulker boxes and ender chests in non-empty compact or stack-merging mode (when hide-empty is off) now display a sleek compact `EMPTY` label card.
- **Negative armor slot spacing & adaptive durability labels**: Extends the preset slot spacing slider to **`-4 px` – `12 px`** for tighter icon-only layouts, and automatically scales top durability labels (both pixel and normal fonts) to fit the actual horizontal slot pitch without overlapping.
