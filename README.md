# Screenshot —— Leno QQ 风格截图工具

一个用 Leno 写的常驻截图小工具：`Ctrl+Shift+S` 呼出全屏选区，选完弹出图标工具栏，可以直接标注、复制或保存。启动说明框和退出确认框走 `.ui` 布局，全屏选区和标注画布仍是自绘（`SDL3`）。

- 工程入口：`screenshot_hotkey.leno`（见 `Screenshot.lenoide`）
- 版本：`0.1.0`
- 许可：Apache-2.0

## 功能

- 全屏拖拽选区，四角手柄可再调整大小
- 标注工具：箭头、画笔、文字、矩形、椭圆、直线、马赛克、荧光笔
- 6 种颜色（红/绿/蓝/黄/白/黑）、4 档字号（14/18/24/32）
- 撤销 / 重做（最多 40 步）
- 复制到剪贴板、保存到桌面（`~/Desktop/screenshot_YYYYMMDD_HHMMSS.png`）
- 鼠标悬停工具栏图标时显示气泡提示
- 放大镜辅助定位
- Windows 后台常驻 + 全局热键；非 Windows 可直接命令行触发一次截图

## 运行

### 用 LenoIDE

直接用 LenoIDE 打开 `Screenshot.lenoide`（或打开本目录），点标题栏 ▶ 运行。入口由 `.lenoide` 的 `entry` 指定，即 `screenshot_hotkey.leno`。

### 命令行

需要一个 LenoLang 解释器（`build/leno.exe`，本项目不包含）：

```bat
set LENO=D:\CLeno\Leno\build\leno.exe

:: 检查
"%LENO%" --check screenshot_hotkey.leno

:: 运行
"%LENO%" screenshot_hotkey.leno
```

## 快捷键

| 场景 | 按键 | 作用 |
| --- | --- | --- |
| Windows 全局 | `Ctrl+Shift+S` | 呼出截图 |
| Windows 全局 | `Ctrl+Shift+Q` | 退出（先弹确认框） |
| 截图窗口内 | `Ctrl+Z` / `Ctrl+Y` | 撤销 / 重做 |
| 截图窗口内 | `Ctrl+C` | 复制到剪贴板 |
| 截图窗口内 | `Ctrl+S` | 保存到桌面 |
| 文字编辑中 | `Enter` | 换行 |
| 文字编辑中 | `Esc` | 取消当前编辑 |

右键可重置选区或退出；文字标注支持拖动和双击编辑。

> 非 Windows 没有全局热键（Win32 轮询 + 消息泵是 Windows 专属）。启动后会直接抓一次屏，并打印一条可绑定到桌面环境快捷键的命令，例如 `"/path/to/leno" "/path/to/screenshot_hotkey.leno"`。

## 打包

工程自带 `resource.toml`，单文件打包时会把 `ui/**/*.ui` 内嵌进去：

```bat
"%LENO%" -p --onefile screenshot_hotkey.leno
```

产物在 `dist/`。发布时可用 `Screenshot.exe`。

## 工程结构

```text
Screenshot.lenoide      LenoIDE 工程文件（入口 + .ui 窗口清单）
leno.toml               包信息 / 模块依赖（LenoSDL3）
resource.toml           单文件打包资源（ui/*.ui）
screenshot_hotkey.leno  入口：状态、事件、交互、剪贴板/保存、热键循环
screenshot_draw.leno    纯绘制逻辑（像素缓冲上的线段/形状/马赛克/文字）
ui/intro.ui             启动说明框
ui/exit.ui              退出确认框
```

## 平台说明

- 抓屏：Windows 用 GDI；其它平台走 SDL3 外部工具路径，像素处理代码共用
- 剪贴板：Windows 写 DIB；其它平台先写 PNG，再交给 `wl-copy`（Wayland）或 `xclip`（X11）。没装这些工具时会保留 PNG 文件并打印路径
- 全局热键：仅 Windows。Linux/macOS 请在桌面环境里绑定上面打印的命令行
