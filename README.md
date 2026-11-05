# CCDesk — Claude Code 桌面管理器（v1.14）

CCDesk 是一款 Windows 桌面程序，让你用图形界面使用 [Claude Code](https://docs.anthropic.com/claude-code)。

它的使用体验类似 Claude 桌面版的 Code 标签页：你在窗口里和 Claude 聊天，
Claude 通过本机的 `claude` CLI 在你指定的项目目录里读代码、改文件、执行命令。
所有会话数据都直接读写本机的 `~/.claude`，与命令行里的 `claude`、Claude 桌面版互通——
在任一处开始的会话，都可以在另一处继续。

## 为什么用 CCDesk

- **所有会话一目了然**：按项目目录列出全部历史会话，点开即可查看完整记录并接着聊。
- **多会话并行**：多个会话可以同时运行，侧边栏实时显示谁在工作、谁已完成、谁在等你。
- **过程看得清**：思考过程、工具调用、文件改动（diff 与 +N −M 行数）都以卡片展示，
  也可以切换为简洁模式，只看做了什么和当前进度。
- **授权更顺手**：Claude 需要权限时，对话里直接出现「允许 / 允许并不再询问 / 拒绝」卡片；
  不在看的会话需要处理时，屏幕右下角会弹出提醒。
- **开箱即用**：解压即可运行，不需要安装 Python，也不需要额外配置。

## 主要功能

### 会话管理
- 左侧按项目目录分组列出所有历史会话，支持搜索、右键菜单；每个目录默认显示最近 5 个，可「显示更多」
- 新建会话时选择目录、权限模式、模型和思考强度
- 「此电脑上」分组：用于没有固定项目目录的临时会话，自动在 `~/.ccdesk/local/<uuid>` 创建独立目录
- 归档会话（可在设置中恢复）；目录右键可「全部归档」或「移除项目」
- 会话分支：从任意一条消息或回复处分出新会话，原会话保持不变
- 侧边栏状态：转圈表示正在工作，绿色标识表示本轮已完成

### 对话
- 流式显示回复（Markdown 渲染，含表格）、思考过程和工具调用参数，边生成边显示
- 工具卡片：Edit diff、TodoWrite 清单、执行结果 / 错误、截图图片
- 过程显示可选「简洁」（默认）/「详细」，在会话中按 `Ctrl+O` 切换
- Claude 工作时也可以继续发消息，由 CLI 决定插入本轮还是排队
- 运行中可随时停止，或实时切换权限模式和模型
- Claude 提问（AskUserQuestion）和计划确认以专用卡片交互
- 请求出错重试时显示错误原因和重试进度

### 输入框
- `@` 引用项目中的文件，`/` 补全斜杠命令与技能
- 粘贴或拖入图片、文件，也可以通过附件按钮添加任意文件
- 旁边的圆环显示上下文占用比例，点开可查看已用 / 剩余、各类别明细和平均输出速度，并可一键压缩

### 两种显示模式
- **界面模式**：自绘的聊天界面，即上面介绍的各项功能。
- **CLI 模式**：在窗口内嵌入终端，直接运行交互式 `claude`，与命令行中的体验完全一致。

### 其他
- 主题：浅色 / 深色 / 跟随系统
- 消息提醒：没在看的会话需要授权、提问、确认计划，出错，本轮结束或后台任务结束时，
  屏幕右下角弹出提醒（含回复摘要或出错原因），点击即打开对应会话
- 内置截图工具：为 Claude 提供截图 MCP，支持多显示器，Claude 可以看到你的屏幕来排查界面问题
- 设置：
  - 常规：外观、显示方式、消息提醒
  - 会话：新会话的默认权限模式 / 模型 / 强度，会话列表显示范围
  - Claude CLI：`claude` 程序位置、请求重试、提供给 Claude 的工具
  - 全局规则：直接编辑 `~/.claude/CLAUDE.md`
  - MCP 服务器、技能与命令：查看已配置的内容

## 安装与使用

拿到 `CCDesk-<版本>-win64.zip` 后解压到任意位置，双击 `CCDesk\CCDesk.exe` 即可。

- 系统要求：64 位 Windows 10 / 11。
- **不需要安装 Python**，程序自带运行环境，与本机是否装了 Python / Anaconda 无关。
- 需要本机已安装 `claude` CLI：PATH 中的 `claude`、`~/.local/bin`、npm 全局安装，
  或 Claude 桌面版自带的 CLI 都会被自动找到；也可以在「设置 → Claude CLI」里手动指定路径。
- CLI 需要登录一次：未登录时侧边栏顶部会出现提示条，点「登录」会打开控制台执行
  `claude auth login`，在浏览器里完成授权后点「重新检查」。
  （Claude 桌面版自带的 CLI 在桌面版之外运行时也是未登录状态，同样需要登录一次。）
- 设置保存在当前用户的注册表里，会话数据就是本机的 `~/.claude`，程序目录本身不写入任何文件。
- **升级**：先删除旧的 `CCDesk` 文件夹再解压新版本，不要覆盖解压——不同版本可能使用不同来源的
  PySide6，旧文件残留会导致启动时报 `DLL load failed`。

## 工作原理

CCDesk 基于 PySide6（Qt）开发。界面模式下，每个打开的会话对应一个常驻的 CLI 子进程：

```
claude -p --input-format stream-json --output-format stream-json --verbose
       --include-partial-messages --permission-prompt-tool stdio
       [--resume <id>] [--model ..] [--permission-mode ..] [--effort ..]
```

- **stdin** 写入用户消息、`control_request`（中断、切换权限模式 / 模型）、`control_response`（回答权限请求）
- **stdout** 读取 `system/init`、流式 `stream_event`、`assistant`、`user(tool_result)`、`result`，以及 `control_request: can_use_tool`

CLI 模式则通过 ConPTY 运行交互式 `claude`，由程序自绘终端画面。

## 开发者

### 开发运行

双击 `run.bat` 即可。它会自动选择本机可用的环境（与打包共用同一套选择逻辑）：

1. 设置了 `CCDESK_VENV` 时，直接使用该 venv（不存在或损坏时自动创建 / 重建）；
2. 已有且依赖完整的 venv：项目 `.venv`、`D:\CCDesk\venv`、`%LOCALAPPDATA%\CCDesk\venv`；
3. 没有可用的 venv 时，如果全局 Python 已装好 PySide6 / pyte，就直接使用全局环境；
4. 否则修复已有的 `D:\CCDesk\venv` / `%LOCALAPPDATA%\CCDesk\venv`，或用本机的 Python 3.10+
   在 `%LOCALAPPDATA%\CCDesk\venv` 新建环境并安装依赖。

- 项目 `.venv` 属于开发者自己，只在依赖完整时复用，不会被修复、往里装包或删除。
- 在 Anaconda / Miniconda 机器上，如果全局环境已带有可用的 PySide6，会自动创建带
  `--system-site-packages` 的 venv 并复用该 PySide6，只在 venv 里安装 pyte，
  避免 Anaconda 的 VC 运行库与 pip 版 PySide6 冲突（打包使用同一逻辑）。
- 强制使用 venv：设置 `CCDESK_FORCE_VENV=1`。
- 指定 Python：Python 不在 PATH 时，设置 `CCDESK_PYTHON` 为它的 `python.exe` 完整路径。
- 离线安装依赖：先在能联网的机器上运行 `download_deps.bat`（默认官方源，可传参数换源），
  依赖会下载到 `wheels\`，之后 `run.bat` 优先从 `wheels\` 安装。
- 项目目录可以放在多台机器共用的共享路径上：自动创建的环境位于各台机器自己的
  `%LOCALAPPDATA%`（旧版已有的 `D:\CCDesk\venv` 会继续复用），`run.bat` 也关闭了
  `__pycache__`，运行时不往共享目录写文件。

### 打包

在项目目录的命令行里运行（也可以直接双击）：

```bat
build.bat
```

按当前版本（`ccdesk\__init__.py` 中的 `__version__`）打包出 `dist\CCDesk-<版本>-win64.zip`；
`build.bat --help` 查看用法。

- 打包不会修改版本号。需要改版本号时先运行 `python tools\release.py set 0.4.0`
  （同时更新 `ccdesk\__init__.py` 和 README 标题），版本号必须是 `主版本.次版本.修订号` 格式，否则直接报错、不做任何修改。
  版本号规则见 `.rules/versioning.md`。
- 打包后会自动启动一次 exe 检查能否正常运行，exe 的「属性 → 详细信息」里也会显示版本号。
- 同一版本重复打包会覆盖原来的 zip。
- 构建机需要 Python 3.10+（python.org 官方版、Anaconda 等都可以，不要求 `py` 启动器）。
  依赖从官方源 `https://pypi.org/simple` 安装。
- 环境选择是自动的，规则与 `run.bat` 相同，只是额外要求环境里有 PyInstaller，缺少时会自动安装。
- 构建过程在 `%TEMP%\ccdesk-build` 中进行，项目放在网络共享盘上也不影响速度。
- 修改图标：编辑 `tools\make_icon.py` 后运行一次，生成 `ccdesk\assets\icon.png / icon.ico`。

### 代码结构

```
ccdesk/
  app.py            主窗口、侧边栏、会话管理
  chat.py           聊天视图：事件渲染、输入框、工具栏
  cli.py            ClaudeProcess：QProcess + stream-json / 控制协议
  console.py        CLI 模式的自绘终端
  conpty.py         Windows ConPTY 封装
  widgets.py        消息气泡、工具卡片、权限卡片
  dialogs.py        新建会话、设置
  pickers.py        输入框底部的模式 / 模型 / 强度选择器与上下文指示
  notify.py         右下角消息提醒
  mcp_screenshot.py 提供给 claude 的截图 MCP 服务
  core.py           读取 ~/.claude 数据（会话、配置、MCP、技能）
  theme.py          主题（浅色 / 深色 / 跟随系统）
  style.py          样式表
  icons.py          图标
  assets/           图标资源
launcher.py         打包入口
build.bat           打包脚本
run.bat             开发运行
tools/              环境检测、图标生成、版本辅助脚本
  env.bat             选择/创建本机运行环境
  find_python.bat     查找 Python 3.10+
```
