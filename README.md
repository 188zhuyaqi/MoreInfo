<p align="center">
  <img src="assets/icon.png" width="160" height="160" alt="MoreInfo 图标">
</p>

<h1 align="center">MoreInfo</h1>

<p align="center">把常用装备、状态效果、潜影盒/末影箱内容与设备状态直接呈现在 HUD 上，查看信息不再来回打开背包。</p>

<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

MoreInfo 是为 Android 版 LeviLauncher 制作的游戏内信息显示模组。它提供 5 套全分辨率自适应装备栏预设与内置 **Minecraft 风格可视化 HUD 编辑器**（支持自由拖拽、快捷栏磁吸对齐、单槽独立横/纵向与反转、独立/联动缩放），支持耐久条、像素/普通耐久数值、低耐久动态警告、Java 风格药水效果 HUD、FPS 与电池温度显示，以及相互独立的随盒色潜影盒与末影箱预览（支持 27 格原版网格、仅显示非空槽位、合并同类物品、`X/27` 槽位统计、空盒隐藏、光标方位选择与键鼠修饰键触发）。

## 功能

- **多套装备栏布局与独立自定义**：内置 4 套自适应预设（快捷栏左侧 / 快捷栏两侧纵向 / 饥饿条上方横向 / 屏幕右侧纵向），也支持切换为“独立自定义”在 LL HUD 编辑器中分别拖拽头盔、胸甲、护腿、靴子与副手 5 个槽位
- **灵活槽框与排布选项**：支持原版槽框 / 透明槽框 / 无槽框（仅显示图标）、预设槽位间距调节、副手为空自动对齐、反转盔甲顺序、隐藏空盔甲槽与紧凑排列
- **副手双击快捷交互**：显示副手物品，双击副手槽可与当前选中的快捷栏物品互换；空手时双击可将副手物品卸到当前快捷栏槽
- **原版物品图标与精确耐久**：使用游戏原生渲染器保留附魔光效；提供原版比例耐久条（满耐久默认隐藏）、像素/普通字体耐久数值（百分比或精确点数）及可自定义阈值的低耐久警告（黄色 `!` / 红色跳动 `!!!`）
- **长按装备详情**：长按盔甲或副手槽查看物品名称、当前耐久 / 上限与已损耗点数
- **Java 风格药水效果 HUD**：默认开启，支持“显示时间”与“进度条”两种模式、“纵向”与“横向”两种排列、HUD 缩放大小、隐藏原版右上角图标、LL HUD 编辑器拖拽定位（带拖拽引导视图）及内置原版图标兜底
- **潜影盒与末影箱预览**：支持在快捷栏、背包与容器中预览内容与数量，并提供空盒隐藏、仅显示非空槽位、合并同类物品（圆角暗靛紫 Tooltip 内嵌着色格子风格）、鼠标悬停预览与键鼠修饰键触发（`Shift` / `Ctrl` / `Alt`）
- **FPS 与电池温度**：在快捷栏旁实时显示帧率与电池温度，可自由调节字号与位置
- **中英文即时切换与保存**：默认简体中文，可随时切换英文，所有设置即时生效并保存

副手交换只在短时间内连续点击两次副手槽时触发，并使用游戏原版网络库存请求。无法放入副手的物品不会被交换；长按、拖动或多指操作也不会触发交换。

副手装入、替换、空手卸下以及世界与服务器之间的连续切换已在支持版本上完成测试。服务器仍可能按自身规则限制物品操作；请求被拒绝或超时后，MoreInfo 不会自动重试。

## 潜影盒与末影箱预览

- **完整 27 格 & 紧凑 Tooltip 两种风格**：默认展示完整 27 格随盒色面板（支持未染色、16 种染色及末影箱黑曜石青色主题）；开启 **仅显示非空槽位** 或 **合并同类物品** 后，自动切换为圆角暗靛紫 Tooltip 内嵌紧凑格子风格，并在底部显示组数或合并后的种类与总数。
- **空盒隐藏 & 键鼠修饰键触发**：可选开启 **空盒时不显示预览**；外接键鼠玩家可设置 **按住 Shift / Ctrl / Alt** 时才弹出预览（未按住时保留原版提示），触屏玩家保持默认关闭即可。
- **独立场景控制**：快捷栏与背包、容器预览可分别开关；支持“点击外部关闭预览”与“物品栏预览显示时长”（默认 `0` 持续显示），以及 `§` 彩色名称和 OTG 鼠标悬停预览。
- **末影箱同步**：单人世界实时读取；多人服在当前会话打开过一次末影箱后自动同步并实时更新 27 格缓存。

预览内容以客户端实际收到的数据为准；服务器未发送的内容无法预览。

## 效果预览

### 综合全景（两侧无框装备栏 · 横向药水 HUD · 潜影盒合并同类物品）

![综合全景：两侧无框装备栏、横向药水效果 HUD 与潜影盒合并同类物品预览](assets/screenshots/06-shulker-merge-and-hud.jpg)

### 装备栏预设布局与样式

| 快捷栏左侧（精确点数耐久） | 快捷栏左侧（百分比耐久） |
| :---: | :---: |
| ![快捷栏左侧精确点数耐久与低耐久警告](assets/screenshots/01-hud-hotbar-left-points.jpg) | ![快捷栏左侧百分比耐久与原版槽框](assets/screenshots/09-layout-hotbar-left-pct.jpg) |

| 饥饿条上方（原版槽框） | 饥饿条上方（无槽框） |
| :---: | :---: |
| ![饥饿条上方横向布局原版槽框](assets/screenshots/10-layout-above-hunger-frame.jpg) | ![饥饿条上方横向布局无槽框](assets/screenshots/12-layout-above-hunger-noframe.jpg) |

| 快捷栏两侧纵向（无槽框） | 屏幕右侧纵向（无槽框） |
| :---: | :---: |
| ![快捷栏两侧纵向对称布局](assets/screenshots/13-layout-split-sides.jpg) | ![屏幕右侧纵向布局](assets/screenshots/11-layout-right-edge.jpg) |

### 长按查看装备详情

![长按盔甲槽查看精确耐久与损耗点数](assets/screenshots/02-equipment-tooltip.jpg)

### 潜影盒与末影箱预览

| 潜影盒仅显示非空槽位（圆角 Tooltip 风格） | 潜影盒完整 27 格（随盒色主题） |
| :---: | :---: |
| ![潜影盒仅显示非空槽位圆角 Tooltip 风格](assets/screenshots/03-shulker-compact.jpg) | ![黄色潜影盒完整 27 格预览](assets/screenshots/07-shulker-full.jpg) |

| 末影箱仅显示非空槽位（圆角 Tooltip 风格） | 末影箱完整 27 格（黑曜石青色主题） |
| :---: | :---: |
| ![末影箱仅显示非空槽位预览](assets/screenshots/04-ender-chest-compact.jpg) | ![末影箱完整 27 格预览](assets/screenshots/05-ender-chest-full.jpg) |

| 背包 / 容器内选中预览 |
| :---: |
| ![背包内选中潜影盒预览](assets/screenshots/08-shulker-inventory.jpg) |

### Java 风格药水效果 HUD

| 纵向 · 显示时间模式 | 纵向 · 进度条模式 |
| :---: | :---: |
| ![Java 风格药水效果 HUD 纵向时间模式](assets/screenshots/14-effects-vertical-timer.jpg) | ![Java 风格药水效果 HUD 纵向进度条模式](assets/screenshots/15-effects-vertical-bar.jpg) |

| 横向 · 显示时间模式 | 横向 · 进度条模式 |
| :---: | :---: |
| ![Java 风格药水效果 HUD 横向时间模式](assets/screenshots/17-effects-horizontal-timer.jpg) | ![Java 风格药水效果 HUD 横向进度条模式](assets/screenshots/16-effects-horizontal-bar.jpg) |

### 模组设置界面

| 装备栏布局设置 | 潜影盒与末影箱预览设置 |
| :---: | :---: |
| ![装备栏布局方案与设置界面](assets/screenshots/18-settings-armor.jpg) | ![潜影盒与末影箱预览设置界面](assets/screenshots/19-settings-shulker.jpg) |

## 支持版本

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

MoreInfo **1.1.1** 支持以上 9 个版本，包含 5 套装备栏自适应预设（含快捷栏右侧预设及 FPS/温度自动左移、`-4～12px` 间距、100% 不透明槽框与自适应耐久字号）、内置 Minecraft 风格可视化 HUD 编辑器（支持快捷栏磁吸、单槽独立横/纵向与反转、独立/联动缩放）、耐久条/数值/动态警告、Java 风格药水效果 HUD（默认隐藏原版右上角图标）、独立设置的潜影盒与末影箱完整/紧凑/合并/精简摘要预览（含黄色 `空` 提示、`X/27` 槽位统计、未同步引导卡、5 方位光标锚点与时钟/指南针动态贴图支持）、键鼠修饰键触发（仅限悬停，不拦触屏）与可选 Debug 日志。

请安装对应自己 Minecraft 版本的发布包。未列出的游戏版本会被安全拒绝，不会强行加载，以尽量避免闪退。

## 安装

1. 在 LeviLauncher 内打开 **资源中心 → LeviMC** 搜索 **MoreInfo** 直接安装，或前往 [Releases](https://github.com/188zhuyaqi/MoreInfo/releases) 下载最新版本的 `.levipack` / `.mcmod` 安装包。
2. 在 LeviLauncher 中导入并启用 MoreInfo。
3. 完全关闭并重新启动游戏。
4. 进入存档后，在模组菜单中打开 **MoreInfo**，按需调整显示项和界面语言。

如果启动器提示版本不兼容，请先确认你的 Minecraft 完整版本号是否在上面的支持列表中。如之前装过旧版 MoreInfo，请先删除旧版后再重新安装。
