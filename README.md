# OneHub Desktop · ONEHUB 个人工作台

> Version / 版本：**7.22.2**  
> Platform / 平台：Windows 10 / 11 x64  
> Release / 发布：https://github.com/kkk852000/OneHub-Desktop-Releases/releases

![OneHub Desktop workspace](docs/workspace-zh.png)

---

## 中文

### 软件简介

OneHub Desktop 是一款面向个人与小团队的 AI 桌面工作台。左侧是可无限平移、缩放的画布，右侧是与当前角色绑定的对话区；截图、文档、合同、任务和想法都可以变成画布卡片，并与 AI 对话协同处理。

本版本采用两条清晰的模型线：

- **聊天线**：日常问答、闲聊、陪伴、身份与偏好交流；不做任务拆解、不调用工具。
- **任务线**：工作相关任务；自动规划步骤、调用受控工具、执行后复核。

工作/非工作由语义自动判断；本地文件、命令等明确操作会安全地进入任务线。斜杠命令 `/cost`、`/tools`、`/tasks`、`/memory`、`/context`、`/cancel` 保留为本地控制入口。

### 下载与安装

1. 打开 [Releases](https://github.com/kkk852000/OneHub-Desktop-Releases/releases) 页面。
2. 下载 `ONEHUB-Setup-7.22.2.exe`。
3. 双击安装，按提示完成；默认安装到当前用户，无需管理员权限。
4. 首次启动可登录 OneHub 账号，也可以跳过登录、仅本地使用。

Release 资产提供安装包、安装与升级说明与 SHA256 校验文件；不附加源代码压缩包（源码在 OneHub-Desktop 仓库与交付包）。

### 本版安装包与升级

- `ONEHUB-Setup-7.22.2.exe`：覆盖升级安装，安装器不会清空本机数据；升级前建议退出 OneHub 并备份 `%APPDATA%\onehub-workbench`。本版未提供 clean 全新状态版。
- 安装与升级步骤见 Release 资产 `ONEHUB-Install-Upgrade-Notes-7.22.2.txt`（中文）；SHA256 见 `SHA256.txt`。

### 7.22.2 Windows PowerShell 命令预检与 CLIXML 解码

- 修复 Windows 上模型输出 Linux/macOS 命令（如 `ls -la ~/Library/Application Support/OneHub 2>/dev/null`）时，PowerShell 把 `/dev/null` 当路径报错、stderr 被序列化为 CLIXML 原文并显示成助手回复的问题。
- `shell_run` 增加 PowerShell 命令预检：`/dev/null` 重定向自动改写为 `$null`；`ls -la`、`~/Library/Application Support`、`~/.config`、`&&`、`grep`、`rm -rf`、`cp -r`、`mkdir -p`、`touch` 等 Linux/macOS 语法在执行前拦截并返回可读的 PowerShell 改写提示。
- PowerShell 的 CLIXML 报错（`#< CLIXML` / `<Objs …>`）解码为可读报错并丢弃 progress 进度记录；工具结果、Agent 结果、错误提示与写入历史前统一兜底，不再展示大段 XML。
- 聊天与 Agent 系统提示、`shell_run` 工具描述明确 Windows PowerShell 5.1 环境；7.22.1 画布样式、7.22.0 界面与全部功能板块保留，数据格式与持久化字段未改。
- 详细见 [`docs/RELEASE_NOTES_7.22.2.md`](docs/RELEASE_NOTES_7.22.2.md)。

### 7.22.1 画布便签与连线改版（延续）

- 画布便签：16px 圆角、低饱和布兰迪粉彩纸卡 + 同色系淡描边 + 极轻投影，去掉旧左侧色脊；首行 16px 加粗标题 + 右上角来源标签胶囊（普通/AI/部门简称；窄卡片自动隐藏标签）；正文宽松行距。
- 连线：全部改为三次贝塞尔光滑曲线（当前画布 28/28 条曲线、0 条直角），自动避让卡片 12px；默认 `#9A8FC4`、1.8px 圆头；小号圆角箭头、纸色标签胶囊；选中/悬浮/双击改标签/删除/自定义色/虚线/无箭头保留。
- 修复 140px 窄卡片悬浮工具条；自动测高与布局估算同步。
- 7.22.0 界面与全部功能板块保留；数据格式与持久化字段未改。
- 详细见 [`docs/RELEASE_NOTES_7.22.1.md`](docs/RELEASE_NOTES_7.22.1.md)。

![7.22.1 canvas notes and curves](docs/7221-canvas-detail.jpg)

### 7.22.0 界面改版（延续）

- 全新界面：暖灰纸面 + 墨色 + 克制鸢尾紫；58px 顶栏、项目下拉、45/55 画布/对话、画布左下工具坞与右下视图坞、欢迎索引卡、两行输入卡片、三列状态栏。
- 功能板块全部保留：项目全部操作、搜索、快捷操作、任务/同步/文件/API、AI 团队与历史（覆盖式抽屉）、画布全部工具与菜单、附便签/上传/生图/导出文档/本地模式、Word/PPT 导出、工作流、命令面板与全部弹窗；旧数据格式不变。
- 修复旧版导出/停止等按钮的 hidden 显示问题；侧栏不再挤压画布；窗口缩放保持画布/对话比例。
- 详细对照见 [`docs/RELEASE_NOTES_7.22.0.md`](docs/RELEASE_NOTES_7.22.0.md)。

### 主要功能

- **截图便签**：`Alt+Q` 框选屏幕区域，立即生成画布便签。
- **无限画布**：平移、缩放、框选、多选、连线、分组、泳道、自动布局，撤销/重做与复制粘贴。
- **自动适配卡片**：文字卡片按内容自动撑高，完整显示文字；手动缩放后保留手动尺寸。
- **AI 角色团队**：通用助手、文档撰写、演示设计、投标、视觉设计、漫剧、金融分析等角色；角色上下文按人员隔离。
- **双线对话**：聊天不强行任务化；工作任务自动规划、调用工具并复核。
- **Observer 旁路与生成后评价**：两条线都进行过程监测与结果评价。
- **文档与演示**：Word 文档、PPT 演示生成与导出。
- **本地电脑模式**：授权文件夹或整台电脑后，AI 可读取文件、写入文件、执行命令；每一步可确认、可审计。
- **完全权限**：授权后支持任意盘符文件操作。
- **中英文界面**：主界面、角色、项目、历史、设置弹窗、画布菜单、聊天命令均支持中英文切换。
- **数据与隐私**：对话、便签、记忆默认保存在本机；可配置加密备份与多机同步。

### 系统要求

- Windows 10 或 Windows 11，64 位。
- 建议 8 GB 以上内存；处理大文档或长画布时建议 16 GB。
- 使用 OneHub 模型需登录账号；也可配置自带 OpenAI 兼容 API。

### 数据与隐私

- 本地数据默认位于 `%APPDATA%\onehub-workbench`。
- 不删除用户的 `notes-data.json`、`images/`、`memory.db` 与对话历史。
- 本地文件访问必须经过授权；授权可按文件夹或整台电脑设置，并可随时撤销。
- AI 可能出错，请核对重要信息，尤其是合同、财务、投标与合规内容。

### 许可

专有软件。禁止复制、修改、反编译、反汇编、二次分发或商用。  
详见仓库根目录 `LICENSE`。

---

## English

### Overview

OneHub Desktop is an AI desktop workspace for individuals and small teams. The left side is an infinite canvas for screenshots, documents, contracts, tasks, and ideas; the right side is a chat panel bound to the active role. Canvas cards and AI conversations work together in one workspace.

This release uses two distinct model paths:

- **Chat path**: everyday Q&A, casual conversation, companionship, identity and preference exchange. No task decomposition, no tool calls.
- **Task path**: work-related tasks with automatic planning, controlled tool execution, and post-execution review.

Work vs. non-work is classified semantically. Explicit local file or command operations always route to the task path as a safety override. Local slash commands `/cost`, `/tools`, `/tasks`, `/memory`, `/context`, and `/cancel` remain available as control entries.

### Download & Install

1. Open the [Releases](https://github.com/kkk852000/OneHub-Desktop-Releases/releases) page.
2. Download `ONEHUB-Setup-7.22.2.exe`.
3. Run the installer and follow the prompts. It installs per-user by default; no administrator rights required.
4. On first launch, sign in to OneHub or skip sign-in and use the app locally.

Release assets contain the installer, install/upgrade notes, and a SHA256 checksum; no source archive is attached (the source lives in the OneHub-Desktop repository and delivery package).

### Installer & Upgrade

- `ONEHUB-Setup-7.22.2.exe`: over-the-top upgrade that preserves local data; quit OneHub and back up `%APPDATA%\onehub-workbench` before upgrading. No clean-profile build is provided in this release.
- Install/upgrade steps are in the release asset `ONEHUB-Install-Upgrade-Notes-7.22.2.txt` (Chinese); the SHA256 is in `SHA256.txt`.

### 7.22.2 Windows PowerShell Command Guard & CLIXML Decoding

- Fixes Windows replies that displayed raw PowerShell CLIXML errors when the model emitted Linux/macOS style commands (e.g. `ls -la ~/Library/Application Support/OneHub 2>/dev/null`): PowerShell treated `/dev/null` as a path, failed, and serialized stderr to CLIXML, which was previously shown verbatim as the assistant reply.
- `shell_run` now preflights commands: `/dev/null` redirections are rewritten to `$null`; Unix/macOS syntax such as `ls -la`, `~/Library/Application Support`, `~/.config`, `&&`, `grep`, `rm -rf`, `cp -r`, `mkdir -p`, `touch` is blocked before execution with readable PowerShell guidance.
- PowerShell CLIXML error records (`#< CLIXML` / `<Objs …>`) are decoded into readable text while progress records are dropped; raw XML is stripped before tool results, Agent output, errors and history persistence.
- Chat/Agent system prompts and the `shell_run` tool description now state the Windows PowerShell 5.1 environment; all 7.22.1 canvas styling, 7.22.0 UI and functional panels remain, with data formats and persistence fields unchanged.
- Details: [`docs/RELEASE_NOTES_7.22.2.md`](docs/RELEASE_NOTES_7.22.2.md).

### 7.22.1 Canvas Notes & Curves (retained)

- Canvas notes: 16px radius, muted Morandi pastel paper cards with matching soft borders and a light shadow; no left color spine; 16px bold title row + source tag pill (normal / AI / department short name; hidden on narrow cards); relaxed body text.
- Edges: all cubic Bezier curves (28/28 curves, 0 right-angle polylines on the current canvas) with 12px card avoidance; `#9A8FC4`, 1.8px round caps; small rounded arrowheads and paper pill labels; selection, hover, double-click label edit, delete, custom color, dashed and no-arrow styles kept.
- Fixed the 140px narrow-card floating toolbar; auto-height and layout estimation synced.
- All 7.22.0 UI and functional panels retained; data formats and persistence fields unchanged.
- Details: [`docs/RELEASE_NOTES_7.22.1.md`](docs/RELEASE_NOTES_7.22.1.md).

![7.22.1 canvas notes and curves](docs/7221-canvas-detail.jpg)

### 7.22.0 UI Redesign (retained)

- New UI: warm paper + ink + restrained iris purple; 58px topbar, project dropdown, 45/55 canvas/chat split, bottom-left tool dock and bottom-right view dock, welcome index cards, two-row composer, three-column status bar.
- Every functional panel is preserved: project actions, search, quick actions, tasks/sync/files/API, AI team and history (as overlay drawers), all canvas tools and menus, attach-note/upload/image/export-doc/local mode, Word/PPT export, workflow board, command palette, and all modals; data formats are unchanged.
- Fixed `[hidden]` visibility for export/stop controls; side panels no longer squeeze the canvas; window resizing keeps the canvas/chat ratio.
- See [`docs/RELEASE_NOTES_7.22.0.md`](docs/RELEASE_NOTES_7.22.0.md) for the full mapping.

### Highlights

- **Capture notes**: press `Alt+Q`, select a screen region, and get a canvas note immediately.
- **Infinite canvas**: pan, zoom, marquee select, multi-select, connect, group, lanes, auto layout, undo/redo, copy/paste.
- **Content-aware cards**: text cards grow to fit their content; manual resize is preserved.
- **AI role team**: general assistant, document writer, presentation designer, bid specialist, visual designer, comic director, financial analyst, and more. Role context is isolated per person.
- **Two-path conversations**: chat stays conversational; work tasks are planned, executed with tools, and reviewed.
- **Observer and post-generation review**: both paths monitor process and evaluate results.
- **Documents & slides**: generate and export Word documents and PowerPoint decks.
- **Local computer mode**: after authorizing a folder or the entire computer, AI can read/write files and run commands with confirmations and audit logs.
- **Full access**: operate files on any drive after explicit authorization.
- **Bilingual UI**: main shell, roles, projects, history, settings modals, canvas menus, and chat commands support Chinese and English.
- **Data & privacy**: chats, notes, and memory stay local by default; encrypted backup and multi-device sync are configurable.

### Requirements

- Windows 10 or Windows 11, 64-bit.
- 8 GB RAM or more; 16 GB recommended for large documents or long canvases.
- A OneHub account for OneHub-hosted models, or a custom OpenAI-compatible API.

### Data & Privacy

- Local data is stored under `%APPDATA%\onehub-workbench` by default.
- User files such as `notes-data.json`, `images/`, `memory.db`, and chat history are never deleted by upgrades.
- Local file access requires authorization, scoped to a folder or the entire computer, and can be revoked at any time.
- AI can make mistakes. Verify important information, especially contracts, finance, bids, and compliance content.

### License

Proprietary software. Copying, modification, decompilation, reverse engineering, redistribution, and commercial use are prohibited.  
See `LICENSE` in the repository root.
