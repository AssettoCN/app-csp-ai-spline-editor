# AI 走线编辑器的上游来源与改动说明

- 上游仓库为 [ac-custom-shaders-patch/app-csp-defaults](https://github.com/ac-custom-shaders-patch/app-csp-defaults)，取自 [`AISplineEditor/`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/AISplineEditor)。
- 固定提交为 [`7b9a279919ecc44cf0903dbb30547c53d03a2561`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/commit/7b9a279919ecc44cf0903dbb30547c53d03a2561)。
- 原作者为 x4fab / AC Modders Team。原始 [MIT 许可证](LICENSE) 保留 `Copyright (c) 2023 AC Modders Team`。

## 改动清单

1. 将主脚本 `AISplineEditor.lua` 改名为 `csp-ai-spline-editor.lua`，对应独立安装目录 `apps/lua/csp-ai-spline-editor/`。
2. 更新应用元数据和窗口名称。保留 `[CORE]`、窗口 ID、入口、尺寸、标志及其他配置。
3. 翻译主脚本中的用户界面文案，保留原有逻辑、参数、格式占位符、存储键、路径和显式 ImGui 标识。保留走线数据格式、编辑操作、备份路径和快捷键。
4. 增加中文使用说明与本文件。安装包只包含应用文件和上游许可。

## 未改动文件

根目录 `LICENSE` 与上游仓库根目录原文逐字节一致。以下文件与上游 `AISplineEditor/` 中的对应文件逐字节一致。

`AISpline.lua`、`CubicInterpolatingLane.lua`、`icon.png`

## manifest.ini 对照

| 行号 | 字段 | 上游 | 中文独立版 |
| --- | --- | --- | --- |
| 2 | `NAME` | `AI Spline Editor` | `AI 走线编辑器` |
| 3 | `AUTHOR` | `x4fab` | `x4fab / AssettoCN 汉化` |
| 4 | `VERSION` | `0.2` | `0.2.0-cn.1` |
| 5 | `DESCRIPTION` | `Edit AI splines by dragging things around with your mouse.` | `在赛道上拖动 AI 走线和边界，调整影响范围、平滑程度及贴地高度。` |
| 7 | `URL` | `https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/main/AISplineEditor` | `https://github.com/AssettoCN/app-csp-ai-spline-editor` |
| 21 | `NAME` | `AI Spline Editor` | `AI 走线编辑器` |

## csp-ai-spline-editor.lua 汉化对照

行号对应上述固定提交的主脚本。表中保留换行转义和格式占位符。

| 行号 | 原文 | 译文 |
| --- | --- | --- |
| 253 | `AI spline saved` | `已保存 AI 走线` |
| 260 | `Failed to save AI spline` | `保存 AI 走线失败` |
| 305 | `Back` | `返回` |
| 338 | `Save` | `保存` |
| 343 | `Save as %s (Ctrl+S)\nUse context menu to save a new spline\n\nYou can use Traffic Planner tool to quickly create a new spline by exporting lane as a spline` | `保存到 %s (Ctrl+S)\n右键打开菜单可另存走线\n\n也可用 Traffic Planner 将车道导出为样条，快速创建新走线` |
| 347 | `Save as…` | `另存为…` |
| 351 | `AI splines` | `AI 走线` |
| 367 | `Undo` | `撤销` |
| 376 | `Redo` | `重做` |
| 386 | `Range: %.1f m` | `范围 %.1f m` |
| 388 | `Use buttons [ and ] to change range` | `使用 [ 和 ] 键调整范围` |
| 394 | `Snap to surfaces` | `吸附到表面` |
| 398 | `Snap spline to physics surfaces after shifting` | `移动后将走线吸附到物理表面` |
| 402 | `Preserve sides` | `保持边界` |
| 407 | `Locks spline movement in othrogonal direction%s` | `限制走线沿垂直于行进方向的移动%s` |
| 407 | `\nThis spline doesn’t have sides` | `\n这条走线没有边界` |
| 410 | `Resample` | `重采样` |
| 427 | `Use context menu to adjust density` | `右键打开菜单调整采样密度` |
| 431 | `Resize on resample` | `重采样时调整大小` |
| 434 | `Resample density: %.1f m` | `采样间距 %.1f m` |
| 440 | `Snap to ground` | `贴合地面` |
| 448 | `Use context menu to adjust density` | `右键打开菜单调整离地高度` |
| 452 | `Hover above ground: %.2f m` | `离地高度 %.2f m` |
| 457 | `Soften selected` | `平滑选区` |
| 485 | `Ctrl+Q\nClick while holding Shift for a reverse operation` | `Ctrl+Q\n按住 Shift 点击可反向操作` |
