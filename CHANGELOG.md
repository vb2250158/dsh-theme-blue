# Changelog

## 0.1.0-rc.8.32 (2026-12-29)

- 扩展兼容范围，新增 DSH 0.4.1-alpha.1、Cordis 4.3.1-alpha.1。
- Add DSH 0.4.1-alpha.1, Cordis 4.3.1-alpha.1 to the supported version ranges.

## 0.1.0-rc.8.31 (2026-12-26)

- 兼容目标：DSH 0.4.0-rc.1。保留已有版本范围，验证待完成。
- Compatibility target: DSH 0.4.0-rc.1. Existing version ranges remain; validation is pending.

## 0.1.0-rc.8.30 (2026-12-26)

- 安装清单增加对 DSH 0.4.0-alpha.2、Cordis 4.2.2-alpha.4 的支持，原有版本范围保持不变。
- The manifest adds support for DSH 0.4.0-alpha.2, Cordis 4.2.2-alpha.4 and retains the previous version ranges.

## 0.1.0-rc.8.29 (2026-12-23)

- 插件安装清单新增 Cordis 4.2.2-alpha.3，保留原版本范围。
- The plugin manifest now accepts Cordis 4.2.2-alpha.3. Previous version ranges remain in the manifest.

## 0.1.0-rc.8.28 (2026-12-23)

- 插件安装清单新增 DSH 0.4.0-alpha.1、Cordis 4.2.2-alpha.1，保留原版本范围。
- The plugin manifest now accepts DSH 0.4.0-alpha.1, Cordis 4.2.2-alpha.1. Previous version ranges remain in the manifest.

## 0.1.0-rc.8.27 (2026-12-19)

- 蓝色主题的宿主与依赖版本范围新增 DSH 0.3.0-rc.4。
- The theme now accepts DSH 0.3.0-rc.4 in its engine and peer requirements.

## 0.1.0-rc.8.26 (2026-12-17)

- 蓝色主题支持 DSH 0.3.0-rc.3，保留原有宿主版本和配色。
- Admit DSH 0.3.0-rc.3 and keep earlier host versions and palettes.

## 0.1.0-rc.8.25 (2026-12-15)

- 声明支持 DSH 0.3.0-rc.2 源码 Web，保留已验收宿主和蓝色配色及设置图标。
- Admit DSH 0.3.0-rc.2 source Web and retain previously verified hosts, blue palettes, and settings glyphs.

## 0.1.0-rc.8.24 (2026-12-07)

- 支持 DSH 0.2.3-alpha.4 源码 Web，沿用现有蓝色浅深配色、设置图标和外观偏好。
- Support DSH 0.2.3-alpha.4 source Web with the existing blue palettes, settings glyphs, and appearance preferences.

## 0.1.0-rc.8.23 (2026-11-30)

- 声明支持 DSH 0.2.3-alpha.3 源码 Web。蓝色配色、设置图标和原有宿主支持保持兼容。
- Declare support for DSH 0.2.3-alpha.3 source Web with the existing blue palettes and settings icons. Keep admission for previously verified hosts.

## 0.1.0-rc.8.22 (2026-11-23)

- 声明支持 DSH 0.2.3-alpha.2 源码 Web，并保留原有 rc.1 与 rc.5 安装支持。沿用现有蓝色配色和设置图标。
- Declare support for DSH 0.2.3-alpha.2 source Web and retain installation support for rc.1 and rc.5. Keep the existing blue palettes and settings icons.

## 0.1.0-rc.8.21 (2026-11-19)

- 声明支持验证过的 DSH 0.2.2-rc.5 源码 Web，并保留原有 rc.1 安装支持。
- Declare support for DSH 0.2.2-rc.5 source Web and retain existing rc.1 installation support.

## 0.1.0-rc.8.20 (2026-11-11)

- 补齐主题市场发行说明和当前 DSH 0.2.2-rc.1 宿主版本声明；保留已有蓝色外观与设置图标。
- Add marketplace release metadata and the tested DSH host version without changing the blue palette or settings glyphs.
- 使用真实 Cordis、官方 ThemeRuntime 和 jsdom 验证浅色、深色、停用恢复及再次启用。
- Verify light/dark palettes, disposal restoration and reactivation with real Cordis, the official ThemeRuntime and jsdom.

## 0.1.0-rc.8.19 (2026-11-04)

- 设置导航改用官方图标插槽，修复双图标并保留标签、排序、语言切换及卸载恢复。
- Use the public settings icon slot to show one glyph per row, preserving labels, order, locale changes and disposal.

## 0.1.0-rc.8.18 (2026-11-02)

- 新会话按钮跟随蓝色主题的浅色和深色底色，保留主要按钮颜色及主题停用清理。
- Apply blue light and dark elevated-button fills to the new-session control while retaining primary-button colors and theme disposal.

## 0.1.0-rc.8.17 (2026-10-09)

- 修复弹窗内开关颜色变量失效导致轨道和圆点透明的问题，保留自定义颜色、键盘焦点和禁用状态。
- Fall back to DSH tokens at each switch when inherited colors are invalid, retaining custom colors, focus and disabled states.

## 0.1.0-rc.8.16 (2026-10-09)

- 提高桌宠气泡的文字与背景对比度，保留当前字体和字号。
- Increase contrast between pet bubble text and background while retaining the font and text size.

## 0.1.0-rc.8.15 (2026-10-09)

- 网页桌宠文字改用 DSH 默认字体，碎碎念字号最小 12px。
- Use the DSH default font for web pet text and keep whisper text at least 12px.

## 0.1.0-rc.8.14 (2026-10-09)

- 合并设置滑条样式，同时保留现有品牌去重、设置窗口尺寸及导航图标。
- Merge themed settings switches without replacing the current brand, dialog sizing or navigation icons.

## 0.1.0-rc.8.13 (2026-10-07)

- 与大肥鱼主题同时启用时，避免新版 DSH 的嵌套品牌元素重复绘制鲸鱼图标和标题。
- Show one whale mark and title when the Da Fei Yu theme is enabled with the current DSH sidebar.

## 0.1.0-rc.8.12 (2026-10-07)

- 缩小图标绘制内容约三分之一，增加方框内的留白。
- Reduce icon artwork by one third with a centered, padded viewBox.

## 0.1.0-rc.8.11 (2026-10-07)

- 为插件列表提供中英文名称与说明，并发布独立的 SVG 图标。
- Publish English and Chinese plugin display metadata and a dedicated SVG icon.
