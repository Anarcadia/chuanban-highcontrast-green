# Changelog / 更新日志

All notable changes to **`chuanban-green`（松绿记事本）** are documented in this file.

---

## [1.1.2] - 2026-12-19

### Fixed & Improved / 修复与改进
- **Claudian Thinking Effort Slider Fix & Theme Styling（修复 Claudian 思考强度滑块无法交互问题，并完成松绿机械游标配色适配）**:
  - Scoped the global `input[type="range"]` and `::-webkit-slider-thumb` `!important` overrides with `:not(.claudian-effort-slider)` so Claudian's transparent overlay range input retains its full `34px` hit height and `30px` thumb alignment instead of being flattened to `6px`.
  - Added `pointer-events: none` protection on the visual track/thumb layers (`.claudian-effort-track`, `.claudian-effort-thumb`) and styled the effort popover slider with `chuanban-green` pine-green fill/labels, ink-bordered newsprint track, mechanical `30×32px` thumb, and dark-mode parity.

---

## [1.1.1] - 2026-12-12

### Added & Fixed / 新增与修复
- **Obsidian 1.15+ Folder Icon Compatibility Fix（Obsidian 1.15+ 文件夹默认图标兼容修复）**:
  - Updated default folder line-icon & Iconize folder rules to match both `.collapse-icon` (Obsidian 1.15+) and legacy `.nav-folder-collapse-indicator`, enforced `opacity: 1`, and added `.is-collapsed` / `.is-being-dragged-over` selector compatibility.
- **Right-Sidebar Full-Width Docked Status Bar（右下方状态栏：右侧边栏全宽停靠）**:
  - Anchored `.status-bar` across the full width beneath the expanded right sidebar using CSS Anchor Positioning (`--ob-right-sidebar`) with `0px` crisp ink borders so it sits cleanly below Claudian and other right-sidebar panels, automatically restoring when the right sidebar collapses.

---

## [1.1.0] - 2026-12-08

### Added / 新增
- **IBM Carbon Swiss-Grid Claudian Upgrade（Claudian 面板深度升级：宽屏 `1px` 侧栏分界 + IBM Carbon 瑞士直线网格输入区）**:
  - Added permanent `1px` vertical structural divider on `.claudian-session-resizer` (widening to `2px` pine-green on hover/drag), unified `.claudian-session-sidebar` warm newsprint surface, internal divider line, and active session `3px` pine-green accent bar.
  - Upgraded the composer area to the IBM Carbon `0px` sharp grid layout: flush-mounted top tab bar with `2px` pine-green top active indicator, three-tier divided composer (context bar / typewriter editor / bottom tool strip), left `2px` pine-green Dismissible Tags for selection chips and linked files (with `:empty` hidden slot protection and inverted pine-green hover on `×`), and `overflow: visible` + explicit stacking order (`z-index`) so model/slash popovers are never clipped.
- **Default Minimalist Line Icon Kit & Iconize Track Unification（10 枚默认线条图标套件 + 方式 B 文件夹悬停切箭头 + Iconize 轨道整合）**:
  - Added 10 pure-CSS SVG mask icons (`16×16px`, `1.35px` stroke) covering File Explorer (`.md`, `.base`, `.canvas`, `.excalidraw.md`, `.pdf`, images, media), bookmarks, top editor tabs, header breadcrumbs/title, Quick Switcher (`⌘ O`), `[[` link suggest (excluding Command Palette `⌘ P`), and document context-menu icons.
  - Folders show crisp closed/open line icons at rest and smoothly reveal the native collapse chevron on hover; unified `obsidian-icon-folder` (Iconize) icons onto the exact same `-20px` icon track with first-line optical centering, plus a 3-mode `mp-icon-kit` Style Settings toggle.
- **Unified `0px` Empty-State Actions（空标签页快捷动作按钮统一）**:
  - Unified Obsidian 1.15 native `.mod-pill` empty-tab buttons and Excalidraw injected `<button>` entries into equal-width `0px` sharp ivory cards with pine-green hard-shadow hover and crisp monospace hotkey caps.

### Fixed & Improved / 修复与改进
- **Obsidian 1.15.1 Native `Bases` 4-View Rewrite**: Replaced legacy `.bases-th` rules with authentic Obsidian 1.15 `.bases-*` selectors covering Table, Cards, List, Kanban, toolbar views, CTA button, and menus in `0px` sharp newsprint + pine-green styling.
- **Obsidian 1.15.1 Plugin List Toggle Switch Alignment**: Added high-specificity `.setting-group.mod-list .checkbox-container` and `.modal .checkbox-container` overrides with `top: 50% + translate3d(..., -50%, 0)` centering so rectangular mechanical switches never misalign in Community Plugins settings.
- **Editing Mode Syntax Fixes**: Removed background block from `.cm-formatting-list` bullets and scoped `.cm-formatting-quote` (`>`) pine-green inverted badge strictly to active lines in Live Preview and Source Mode (eliminating solid green blocks on inactive Live Preview quote lines).
- **macOS Dark Translucent Ribbon Lock**: Enforced opaque `var(--background-secondary)` and `1px` border on `body.is-translucent .workspace-ribbon.mod-primary`.
- **Bookish Serif Preset Upgrade（书卷衬线模式升级）**:
  - Routed `body.preset-notion-serif` / `.preset-notion-serif` and `body.mp-font-songti` to `'MP Western Serif'` (`Source Serif 4` / `Charter` with cross-OS serif fallbacks) + full-width `Songti SC`, cleared `-webkit-text-stroke` on bold serif text to prevent blurry strokes, locked code blocks & inline code strictly to `var(--font-monospace)`, and refined CJK punctuation fallback.

---

## [1.0.5] - 2026-11-10

### Fixed / 修复
- **Windows Editing Mode Crisp CJK Fallback（修复 Windows 编辑模式默认回退至「等线」导致笔画过细发虚的问题）**:
  - Replaced thin `DengXian` (等线) fallback in `@font-face 'MP Editorial Typewriter Fallback'`, `--mp-font-typewriter-stack`, and `--mp-font-mono-stack` with `Source Han Sans SC` / `Noto Sans CJK SC` and `Microsoft YaHei UI` / `Microsoft YaHei` (微软雅黑), ensuring crisp, solid CJK strokes in Editing Mode while preserving clear contrast against `750 ExtraBold` highlights.
- **Obsidian Native Appearance Font Picker Integration（全面打通 Obsidian 原生「设置 → 外观 → 字体」自定义选择菜单）**:
  - Connected `var(--font-text-override)`, `var(--font-interface-override)`, and `var(--font-monospace-override)` across `--font-text`, `.markdown-source-view.mod-cm6 .cm-content`, and all typography preset classes so custom fonts selected in Obsidian's built-in Appearance menu take effect immediately in both Reading and Editing modes.

---

## [1.0.4] - 2026-11-10

### Added & Changed / 新增与优化
- **Dual-Mode Typography Separation（方案 B：编辑态与阅读态双模式字体职责分离）**:
  - **Reading Mode (`.markdown-rendered`)**: Uses `400 Regular` modern editorial gothic (`vivo Sans` / `OPPO Sans 4.0` / `Sarasa Gothic SC` / `Source Han Sans SC`) for crisp magazine-grade reading, while headings scale to `750 ExtraBold` / `850 Heavy`.
  - **Editing & Source Mode (`.markdown-source-view.mod-cm6`)**: Uses monospace typewriter slab (`Sarasa Mono Slab SC`) with a `3px` deep pine-green active-line ruler bar (`.cm-activeLine`), creating an unmistakable visual shift between drafting and reading.
- **Zero-Install Native OS Dual-CJK Fallback & Native Font Picker Support（零预装裸机原厂黑体分流与 Obsidian 原生字体菜单全面打通）**:
  - When third-party fonts (`vivo Sans` / `Sarasa Mono Slab SC`) are not installed, Reading Mode and Editing Mode automatically route to crisp built-in OS font families: on macOS, `Hiragino Sans GB` (冬青黑体 W3/W6) for Reading vs `SF Mono / Menlo + PingFang SC / Heiti SC` for Editing; on Windows, `Source Han Sans SC / Microsoft YaHei` (微软雅黑) for Reading vs `Cascadia Mono / Consolas + Source Han Sans SC / Microsoft YaHei` (微软雅黑) for Editing, eliminating thin/blurry `DengXian` (等线) fallback in Editing Mode.
  - Connected Obsidian's native `Settings → Appearance → Font` (`--font-text-override`, `--font-interface-override`, `--font-monospace-override`) across both Reading and Editing modes using comma-list resolution (`var(--font-text-override), var(--mp-font-typewriter-stack)`).
- **Triple Bold Enhancement & Markdown Syntax Stamp Badges（粗体三重强化与 Markdown 语法印章化）**:
  - Fixed Obsidian's default `--font-text-override: "??"` placeholder bypassing `--font-text-theme`.
  - Styled `strong` and `.cm-strong` with `750 ExtraBold` (`vivoSans-Extrabold` / `Sarasa-Mono-Slab-SC-Bold` + `-webkit-text-stroke: 0.2px currentColor`), deep pine-ink text (`#0D2E1D`), sage-green highlight background (`rgba(194, 219, 200, 0.50)`), and a `1.5px` pine-green bottom rule.
  - Styled `.cm-formatting-quote` (`>`) with a deep pine-green background (`#26593F`) and inverted ivory text (`#F4F2EC`), kept ordinary `.cm-formatting-*` tokens (`**`, `#`, `-`) borderless with a soft sage-green background, merged inline-code backticks (`` ` ``) and code body into a single unbroken `1px` bordered box, and toned down raw `.cm-url` strings to `0.85em` muted monospace.
- **Showcase Screenshot Update（更新 1.0.4 展示主图与推荐字体下载方案说明）**:
  - Updated primary [`screenshot.png`](screenshot.png) (`166.0 KB`) and added recommended font pairing documentation in [`README.md`](README.md).

---

## [1.0.3] - 2026-11-08

### Fixed / 修复
- **Windows / Linux Hidden Frameless `.titlebar` Overlay Fix（修复 Windows/Linux 隐藏标题栏模式下 `.titlebar` 不透明背景遮挡整个顶栏图标）**:
  - Scoped opaque `.titlebar` background & bottom border to `body:not(.is-hidden-frameless) .titlebar`, and explicitly enforced `background: transparent !important; border: none !important; pointer-events: none !important; height: calc(var(--header-height) - 1px) !important` on `body.is-hidden-frameless:not(.starter, .is-popout-modal) .titlebar` while keeping `.titlebar-button-container` interactive.
- **Window Control Safe Space `--frame-left-space` & `--frame-right-space` Preservation（恢复 Windows 右上角 `- □ ×` 窗口按钮与 macOS 红绿灯安全预留区）**:
  - Replaced `padding: 0 !important` / `padding: 0 8px !important` on `.workspace-tab-header-container` with `padding-top: 0 !important; padding-bottom: 0 !important` and explicit `.mod-top-left-space` / `.mod-top-right-space` padding formulas (`calc(8px + var(--frame-right-space, 0px))` on Windows/Linux, `calc(38px + var(--frame-right-space, 0px))` on macOS).
  - Locked `.sidebar-toggle-button` height to `calc(var(--header-height) - 1px) !important` (`35px`) so `position: fixed` secondary toggle buttons in hidden-frameless mode never stretch to `100vh`.
- **Sidebar Icon Inner Padding Reset（消除侧栏小图标内部 `padding: 0 6px` 挤压裁切）**:
  - Reset `.workspace-sidedock / .mod-left-split / .mod-right-split .workspace-tab-header-inner` (`padding: 0 !important; width: 100% !important; height: 100% !important; overflow: visible !important`) so `24×24px` sidebar tab icons center cleanly without clipping.

---

## [1.0.2] - 2026-11-08

### Fixed / 修复
- **Top-Left Ribbon & Sidebar Header `4px` Step Fix（修复左上角窄边栏收起钮与侧栏标签栏 `4px` 断差）**:
  - Locked `--header-height: 36px !important` globally and aligned `.workspace-ribbon`, `.workspace-ribbon::before`, and `.sidebar-toggle-button.mod-left` to `36px` (`border-box`), eliminating the `4px` vertical step caused by Obsidian's native `40px` `--header-height` default.
- **Active Tab `6px` Downward Overflow Fix（修复主工作区绿色激活 Tab 向下溢出 `6px` 压线问题）**:
  - Reset Obsidian's native `.workspace-tab-header-container-inner` offsets (`margin: 5px -6px -1px; padding: 1px 6px 0px`) to `margin: 0; padding: 0; height: 100%`, and locked `.mod-root .workspace-tab-header` to `height: 100%` (`border-box`) so active tabs sit flush above the continuous `1px` bottom grid line (`y = 36px`).
- **Sidebar Icon Button Box Alignment（统一左上角收起钮与侧栏图标按钮尺寸）**:
  - Standardized `.mod-left-split .workspace-tab-header` and `.mod-right-split .workspace-tab-header` icon boxes from `26×26px` to `24×24px` to match `.sidebar-toggle-button .clickable-icon`, ensuring flush horizontal alignment and balanced bottom shadow clearance.

---

## [1.0.1] - 2026-11-08

### Changed / 变更
- **Official Showcase Images（替换官方展示主图并新增视觉图解）**:
  - Updated primary showcase image [`screenshot.png`](screenshot.png) (`134.4 KB`) and added secondary annotated visual breakdown [`screenshot-overview.png`](screenshot-overview.png) (`171.7 KB`) in [`README.md`](README.md).

---

## [1.0.0] - 2026-11-08

### Added / 新增
- **Initial Official Release of `chuanban-green`（松绿记事本首发正式版）**:
  - **Exposed `1px` High-Contrast Grid & `0px` Sharp Corners**: Full Neo-Brutalist Swiss grid across sidebars, tabs, breadcrumbs, tables, and popovers.
  - **3-Tier Warm Newsprint Palette**: `#ECEAE2` (main reading sheet), `#E2DFD5` (sidebars/toolbars), and `#D6D2C6` (outline/deep surface), plus full `.theme-dark` Dark Moss Edition support.
  - **Forest & Sage Green Accents with Hard-Edge Shadows**: `#78AB88` solid active tab blocks, `#26593F` `2px` underline internal links, and `3px 3px 0px #A3C9AE` zero-blur hard shadows.
  - **Mechanical Rectangular Toggles & Sliders**: Integer-pixel rectangular toggle switches and range sliders with `1.5px~2px` micro-chamfers.
  - **Editorial Properties Table & Claudian Deep Integration**: Decoupled button padding, `148px` property label column width, date-picker icon clearance, and full Claudian / Bases / Notebook Navigator / Style Settings compatibility.
