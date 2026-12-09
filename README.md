# OneHub Desktop · ONEHUB 个人工作台

> Version / 版本：**7.21.26**  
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
2. 下载 `ONEHUB-Setup-7.21.26.exe`。
3. 双击安装，按提示完成；默认安装到当前用户，无需管理员权限。
4. 首次启动可登录 OneHub 账号，也可以跳过登录、仅本地使用。

Release 资产只提供安装包与 SHA256 校验文件，不附加源代码压缩包。

### 安装包选择

- **标准版** `ONEHUB-Setup-7.21.26.exe`：升级安装保留本机数据，适合已有用户。
- **全新状态版** `ONEHUB-Setup-7.21.26-clean.exe`：首次启动会把已有的 `%APPDATA%\onehub-workbench` 改名备份，然后以空状态启动；适合新用户、演示或交付测试，不建议日常升级使用。

两个安装包的 SHA256 见 Release 资产中的 `SHA256.txt` 与 `SHA256-clean.txt`。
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
2. Download `ONEHUB-Setup-7.21.26.exe`.
3. Run the installer and follow the prompts. It installs per-user by default; no administrator rights required.
4. On first launch, sign in to OneHub or skip sign-in and use the app locally.

Release assets contain the installer and a SHA256 checksum only; no source archive is attached.

### Installer Options

- **Standard** `ONEHUB-Setup-7.21.26.exe`: upgrades preserve local data; intended for existing users.
- **Clean** `ONEHUB-Setup-7.21.26-clean.exe`: on first launch it renames the existing `%APPDATA%\onehub-workbench` to a timestamped backup and starts empty. Intended for new users, demos, or clean test delivery, not routine upgrades.

Checksums for both installers are in the Release assets (`SHA256.txt` and `SHA256-clean.txt`).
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
