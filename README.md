# AI 走线编辑器（AI Spline Editor）

在赛道上拖动 AI 走线和边界，调整影响范围、平滑程度及贴地高度。

这是 Assetto Corsa（神力科莎）Custom Shaders Patch（CSP）Lua 应用的中文独立版。

## 安装方式

可通过 OpenShelf 游戏内伴侣一键热装（[商店详情页](https://openshelf.acmods.cn/apps/csp-ai-spline-editor)）。如需使用 ZIP 安装，请按以下步骤操作。

1. 从 [Releases](https://github.com/AssettoCN/app-csp-ai-spline-editor/releases/tag/v0.3.0-cn.1) 下载 `app-csp-ai-spline-editor-v0.3.0-cn.1.zip`。请使用发布附件中的安装包。
2. 把 ZIP 拖入 Content Manager 确认安装，或将包内的 `apps/` 解压到游戏根目录。安装后，`assettocorsa/apps/lua/csp-ai-spline-editor/` 下应直接包含 `manifest.ini`、`csp-ai-spline-editor.lua`、`icon.png` 和 `LICENSE`，其余文件保持原有相对路径。
3. 进入赛道，在右侧应用栏中打开「AI 走线编辑器」。独立目录 `csp-ai-spline-editor` 可避免覆盖 CSP 自带的 `AISplineEditor`。使用 OpenShelf 伴侣时请安装 CSP 0.3.x（基线 0.3.1 build 4302+）。

## 使用说明与设置项

先备份当前赛道布局 ai/ 目录下的 .ai 文件。打开「AI 走线编辑器」，从列表中选择已有走线，选中轨迹点后拖动控件调整。如果赛道布局没有 `.ai` 走线，应用会显示「未找到 AI 走线」。

- **局部编辑**　用 [ 和 ] 键调整影响范围。勾选「吸附到表面」可让移动后的点贴合物理表面。Ctrl+Q 平滑选区，配合 Shift 可反向操作。
- **重采样和贴地**　右键点击「重采样」调整采样间距，右键点击「贴合地面」设置离地高度。可用 Ctrl+Z 撤销、Ctrl+Y 重做。
- **保存**　Ctrl+S 会写入当前文件。要保留原走线，可右键点击「保存」并选择「另存为…」，先在副本上验证效果。

## 上游来源与许可

- 原作者为 x4fab / AC Modders Team，来自 [ac-custom-shaders-patch/app-csp-defaults 的 AISplineEditor 目录](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/AISplineEditor)。
- 本版同步 [CSP App Shelf 官方安装包 0.3](https://acstuff.club/app/app-loader/app-AISplineEditor-0.3.zip)，中文独立版为 `0.3.0-cn.1`。
- 沿用 [MIT 许可证](LICENSE)。[改动说明与汉化对照表](NOTICE.md) 列出了界面译文及原样保留的文件。
