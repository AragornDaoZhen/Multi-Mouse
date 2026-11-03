# v1.0.1 — Windows 多鼠标独立光标

让 Windows 同时使用多个物理鼠标，每个鼠标拥有独立的光标和点击。
Use multiple physical mice simultaneously on Windows — each with its own cursor and click target.

---

## 下载 / Download

| 文件 | 说明 |
|------|------|
| `multimouse.exe` | 主程序 / Main program — 双击运行，关闭控制台窗口即退出 / double-click to start, close the console to exit |
| `multimouse-settings.exe` | 设置面板 / Settings panel — 可视化调整光标大小、颜色等 / GUI config editor |

两个 exe 均为单文件，各自可独立运行，无需安装、无需 Python 环境。
Both are standalone single-file executables — no installer, no Python required.

## 功能 / Features

- 🖱 多鼠标独立光标，互不干扰 / Independent cursors for each mouse
- 🎯 每个鼠标可独立左键 / 右键 / 中键 / 拖拽 / 滚轮 / Each mouse clicks, right-clicks, drags and scrolls independently
- 🎨 自定义光标图标（PNG） / Custom cursor icons (PNG)
- ⚙ 可视化设置面板（中/English 切换） / GUI settings panel with i18n
- 🖥 多显示器支持，包括副屏位于主屏左侧或上方的负坐标布局 / Multi-monitor, including negative-coordinate layouts
- 🔧 零外部依赖（源码运行只需 Python 标准库） / Zero external dependencies

## 本版修复 / Fixes in this release

- **副屏在左侧或上方时鼠标无法进入** — 光标坐标被错误地夹取到 `0`，导致虚拟桌面负坐标区域不可达。
  Cursor coordinates were clamped to `0`, making monitors left of / above the primary display unreachable.
- **exe 版自定义光标不生效** — 打包后光标路径解析到临时解包目录，`cursorN.png` 永远找不到。现在从 exe 所在目录读取。
  Custom cursor PNGs were resolved against the temporary extraction folder when frozen; they are now read from the exe's own folder.
- **启动失败时的鼠标失联保护** — 若 Raw Input 注册失败而钩子仍拦截物理事件，全机鼠标会失去响应。现在先验证注册成功再装钩子，任一步失败都直接中止并说明原因。
  If raw input registration failed while the hook still blocked physical events, every mouse went dead. Registration is now verified before the hook is installed, and any failure aborts with a clear message.
- **设置面板在缺少 `config.json` 时不再崩溃** — 回退到内置默认值，首次「应用」时自动生成配置文件。
  The settings panel no longer crashes when `config.json` is missing; it falls back to defaults and writes the file on first Apply.
- **日志重定向到文件时不再为空** — stdout 改为行缓冲，便于排查问题。
  Stdout is now line-buffered so redirected logs are actually written.
- **退出时可靠清理** — 覆盖层窗口改由创建它的线程销毁，多个覆盖层不会再互相打断退出流程。
  Overlay windows are now destroyed by their owning thread, so shutdown is not cut short when multiple overlays exist.

## 安装方式 / Installation

**方式一：下载 .exe（推荐）**
下载上方 `multimouse.exe`，双击运行。

**方式二：从源码运行**
```bash
git clone https://github.com/AragornDaoZhen/Multi-Mouse.git
cd Multi-Mouse
python run.py
```

## 系统要求 / Requirements

- Windows 10 / 11（Vista+ 理论上支持）
- 无需管理员权限（以管理员运行可改善部分应用兼容性）
- No admin rights required (admin mode improves compatibility with some apps)

## 已知限制 / Known Limitations

1. 部分 UWP/管理员窗口点击可能无响应（Windows UIPI 限制） / Some UWP/elevated windows may not respond (UIPI restriction)
2. 无鼠标加速，光标为 1:1 像素映射 / No mouse acceleration — 1:1 pixel mapping
3. 滚轮事件统一发送给前台窗口，暂不支持各鼠标独立滚轮 / Wheel events go to the foreground window; per-mouse wheel targeting is not supported yet
4. 高 DPI 缩放下覆盖层光标可能有微小偏差 / Minor overlay offset on high-DPI displays
5. 杀毒软件可能对全局钩子报警，代码完全开源可审查，为误报 / Antivirus may flag the global hook — the code is open and auditable, this is a false positive

---

**[完整说明 / Full README](https://github.com/AragornDaoZhen/Multi-Mouse)** · MIT License
