# MoreInfo 1.0.11

- 装备栏布局增强：新增“副手为空自动对齐快捷栏”、“反转盔甲排列顺序”、“隐藏空装备槽位”与“紧凑排列剩余装备”四项设置（默认关闭，可按需组合开关）。
- 耐久数值与颜色指示器：支持在装备与副手槽上方显示剩余耐久百分比或精确点数（默认像素字体，可切换普通字体；支持全部着色 / 仅黄红着色 / 仅红色着色，并复用黄红百分比阈值）。
- Java 风格药水效果 HUD（默认开启）：支持“剩余时间”和“进度条”两种显示模式、“纵向”和“横向”两种排列方式、半透明圆角贴合卡片、隐藏原版右侧图标开关、HUD 缩放大小调节，并接入 LeviLauncher HUD 编辑器拖拽定位；默认优先加载材质包/原版图标，缺失时自动回退到内置原版效果图标。
- 末影箱 27 格预览（默认开启）：打开一次末影箱后自动同步并实时更新 27 格内容，关闭后在快捷栏、背包及容器界面选中末影箱即可预览（黑曜石青色面板主题，可在潜影盒预览设置中独立开关）。
- 同时提供 `.levipack` 与 `.mcmod`（搭配 `lip.toml`），兼顾旧版与新版 LeviLauncher（LeviMC 资源中心）。
- Armor HUD layout options: adds offhand-aware positioning, reverse armor order, hide empty armor slots, and compact remaining slots (all off by default).
- Durability numeric & color indicator: displays remaining durability as percentage or exact points above each slot (pixel font by default with normal-font toggle; All / Yellow & Red / Red Only color modes sharing the yellow/red percentage thresholds).
- Java-style Status Effects HUD (enabled by default): offers Timer and ProgressBar modes, Vertical and Horizontal orientations, unified translucent rounded zero-gap cards, optional hiding of vanilla effect icons, HUD scale control, and LeviLauncher HUD Editor drag positioning, with bundled vanilla effect icon fallbacks.
- Ender Chest 27-slot preview (enabled by default): captures all 27 slots live when opening an Ender Chest and caches them for hotbar, inventory, and container previews in an obsidian-teal theme (toggleable under Shulker Preview settings).
- Publishes both `.levipack` and `.mcmod` (with `lip.toml`) for legacy and LeviMC Resource Hub versions of LeviLauncher.
