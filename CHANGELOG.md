# Changelog

## [0.4.0] - 2026-12-12

### 修复

- 适配 DSH `0.3.0`：插件在该版本下可正常加载，设置页「打开方式」与左键、右键接管恢复可用；最低支持的 DSH 版本为 `0.3.0-alpha.1`，上限为 `0.3.1` 之前。
- 修复多文件工具卡里的文件名点击后不按左键动作打开的问题，单文件工具卡行为不变。

### Fixed

- Added support for DSH `0.3.0`: the plugin loads in that version again, with the "Direct Open" settings section and left/right-click takeover available; the lowest supported DSH version is `0.3.0-alpha.1`, up to but not including `0.3.1`.
- Fixed multi-file tool cards not opening a file name with the left-click action; single-file tool cards keep their behavior.

## [0.3.3] - 2026-12-07

### 修复

- 修复在 DSH 0.2.3 中插件无法装载的问题（设置页提示「本页面的插件未能完成同步」，报 `ctx.remote.session.canOpenWorkspacePath is not a function`）：文件打开与桌面可用性探测改用 `remote.desktopFiles`，左键打开、右键「在侧边栏查看」恢复。

### Fixed

- Fixed the plugin failing to load on DSH 0.2.3 (the settings page reported that this page's plugins could not finish syncing, with `ctx.remote.session.canOpenWorkspacePath is not a function`): file opening and desktop availability now go through `remote.desktopFiles`, restoring left-click open and the right-click "view in sidebar" action.

## [0.3.2] - 2026-12-01

### 新增

- 设置页显示保存状态：改动后短暂等待即自动保存，期间依次显示「有未保存的修改」「保存中...」「已保存」；刚打开设置页时为空，不显示任何状态。

### 变更

- 设置项不再每次改动立即保存，改为停手片刻后统一写入；关闭或离开页面时会立即写入未保存的改动。

### Added

- The settings page now shows save status: changes are saved shortly after you stop editing, with "Unsaved changes", "Saving...", and "Saved" shown in sequence; nothing is shown when the page is first opened.

### Changed

- Settings are no longer written on every change; they are saved shortly after editing stops, and pending changes are flushed when the page is closed or left.

## [0.3.1] - 2026-11-15

### 修复

- 修复在 DSH 0.2.2-rc.3 中，多文件改动卡的文件行点击后仍进入侧边栏预览、没有按左键动作直接打开的问题；单文件卡片的标题仍保留 DSH 原有的侧边栏 review 行为。

### Fixed

- Fixed multi-file changed-card rows on DSH 0.2.2-rc.3 still opening the sidebar preview instead of following the left-click action. A single-file card header keeps DSH's original review behavior.

## [0.3.0] - 2026-11-07

### 新增

- 支持工具卡中的文件名链接：编辑、写入、Apply Patch 等工具卡里的文件名，左键按当前左键动作处理，右键按当前接管方式处理；可用「工具卡文件名」入口开关单独控制。
- 设置页新增「显示悬停浮层」开关，默认开启。关闭后不再显示文件提及和多文件改动行的插件浮层，卡片内提示文字仍随左键动作切换。

### 修复

- 修复插件菜单与 DSH 原生右键菜单同时出现的问题：原生菜单已经打开时不再叠加插件菜单；插件菜单打开后若原生菜单随后出现，插件菜单会自动关闭。

### Added

- Tool-card file names are now supported: file-name links in edit, write, apply-patch, and similar tool cards follow the current left-click action on left click and the current takeover mode on right click; the new "Tool-card file names" surface switch controls them independently.
- Settings now has a "Show hover overlay" switch, on by default. When off, the plugin no longer draws its overlay for file mentions and multi-file changed rows; in-card hint text still follows the left-click action.

### Fixed

- Fixed the plugin menu and DSH's native context menu appearing together: the plugin menu no longer opens over an already-open native menu, and closes itself if a native menu appears afterwards.

## [0.2.0] - 2026-11-05

### 变更

- 右键改为三档接管方式：接管所有右键菜单、只接管没有原生右键菜单的右键（默认）、不接管任何右键；三种方式可在设置页切换，并可为交付卡片、改动卡片、文件提及分别开关。
- 设置页重整：总开关、左键各入口开关、右键接管方式、右键各入口开关、菜单项开关分组展示；选择「不接管任何右键」时，入口与菜单项开关一并停用。
- 旧版设置自动迁移，不需要重新配置。
- 悬停提示改为在入口上即时显示当前左键动作：交付卡片和改动卡片里的提示文字就地切换，文件提及与多文件改动行使用跟随提示；按住放行修饰键立即恢复「在侧边栏预览」，松开立即切回。

### 新增

- 支持 DSH 0.2.2 的原生文件右键菜单：默认让原生菜单优先，只在原生没有菜单的入口显示插件菜单；需要覆盖原生菜单时可切换接管方式。

### Changed

- Right-click takeover now has three modes: take over all right-click menus, take over only where DSH has no native menu (default), or never take over. Each mode can be selected in Settings and switched per surface (delivered cards, changed-file cards, file mentions).
- The settings page is regrouped: master switch, left-click surface switches, right-click takeover mode, right-click surface switches, and menu items. Choosing "never take over" disables the surface and item switches.
- Existing settings migrate automatically; no reconfiguration is needed.
- Hover hints now show the current left-click action immediately on the entry: delivered cards and changed-file headers update their in-card hint in place, while file mentions and multi-file rows use a following hint. Holding the passthrough modifier restores "preview in sidebar" immediately, and releasing it switches back at once.

### Added

- Supports the DSH 0.2.2 native file context menu: native menus win by default, and the plugin menu appears only where DSH has none. Switch the takeover mode if you want to override the native menu.

## [0.1.0] - 2026-11-03

### 新增

- 左键直接用系统默认程序打开 DSH 的交付文件卡片、改动文件行和正文文件提及；可在设置中改为在文件管理器中定位，或保留 DSH 侧边栏行为。
- 右键菜单提供打开、定位、在 DSH 侧边栏中查看、复制绝对路径和复制相对路径；菜单项可逐项开关。
- 悬停提示随当前左键动作切换；按住放行修饰键时恢复 DSH 原来的「在侧边栏预览」，交付卡片上的可见文案同步切换。
- 设置页提供入口开关、左键修饰键放行、菜单项开关、失败与复制通知、调试日志、设置导入导出和恢复默认。
- 桌面端快捷键 `Ctrl/Cmd + Alt + Shift + O` 可暂停或恢复直接打开；Web 端不设置默认快捷键。

### Added

- Left-click opens DSH delivered-file cards, changed-file rows, and inline file mentions in the system default application. Settings can switch to reveal-in-file-manager or keep the DSH sidebar behavior.
- The right-click menu offers open, reveal, show in the DSH sidebar, copy absolute path, and copy relative path, with per-item toggles.
- Hover text follows the current left-click action; holding the passthrough modifier restores DSH's original “preview in sidebar”, and the visible label on delivered-file cards switches with it.
- The settings page provides surface toggles, left-click modifier passthrough, menu-item switches, failure and copy notifications, debug logging, settings import/export, and reset.
- The desktop shortcut `Ctrl/Cmd + Alt + Shift + O` pauses or resumes direct opening. No default shortcut is assigned on the web.
