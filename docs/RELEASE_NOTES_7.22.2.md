# OneHub Desktop 7.22.2 发布说明

日期：2026-12-28  
buildId：`onehub-desktop-7.22.2-shell-guard`  
安装包：`ONEHUB-Setup-7.22.2.exe`（95,440,690 bytes，未签名）  
SHA256：`0723937F812CE2733F5855AECD6F7278D0136FAFF325F5029EEB96A8B93EC114`

## 本版重点：Windows PowerShell 命令预检 + CLIXML 报错解码

基线为 7.22.1。本版修复 Windows 上模型输出 Linux/macOS 风格命令时，PowerShell 报错被序列化为 CLIXML 原文并原样显示成助手回复的问题；不改数据格式、不改持久化字段、不改画布与文档逻辑。

### 问题根因

- 模型输出 `ls -la ~/Library/Application Support/OneHub 2>/dev/null` 这类 macOS/Linux 命令。
- PowerShell 把 `/dev/null` 当成当前盘下路径（如 `D:\dev\null`），目录不存在时重定向报 `DirectoryNotFoundException`；`ls -la` 也不是合法的 PowerShell 参数。
- `powershell.exe` 的 stderr 被 Node `execFile` 管道捕获时序列化为 CLIXML（`#< CLIXML\r\n<Objs …><S S="Error">…</S>`，换行为 `_x000D__x000A_`）。
- 修复前 `invokeLegacyTool` 把 `stdout + stderr` 原样拼入 `result.output`，普通聊天直接执行 `shell_run` 后把输出当成助手回复，导致整段 XML 展示给用户。

### 1. PowerShell 命令预检（`src/js/shell-guard.js` + `main.js`）

- 新增 UMD 模块 `src/js/shell-guard.js`（Main 与 Renderer 共用，`OH.ShellGuard`）：
  - `preparePowerShellCommand(raw)`：解包 `powershell -NoProfile -Command "..."`；把 `/dev/null` 重定向（`2>/dev/null`、`>/dev/null`、`&>/dev/null`、`*>/dev/null` 等）改写为 PowerShell `$null`；检测到 `ls -la`、`~/Library/Application Support`、`~/.config`、`&&`/`||`、`grep`、`rm -rf`、`cp -r`、`mkdir -p`、`cat -n`、`touch`、`find`、`head`、`tail` 等 Linux/macOS 语法时返回 `ok:false` 与中文纠正提示，不执行。
  - `decodeClixml()` / `cleanShellText()`：解析 `<S S="Error">` / `<S S="Warning">` 记录，解码 XML 实体与 `_xHHHH_` 转义，丢弃 progress 记录；普通文本原样返回。
- `main.js`：`invokeLegacyTool` 的 `shell_run` 与 `local:op` 命令分支接入预检与 CLIXML 解码；stdout/stderr 先分别清洗再合并；超时/无输出给明确提示；预检拒绝走 `localAudit` 记录原因。

### 2. 聊天展示兜底（`src/js/chat.js` + `src/index.html`）

- `index.html` 在 `chat.js` 之前加载 `js/shell-guard.js`。
- `chat.js` 新增 `stripRawClixml()`：任何 `#< CLIXML` + `<Objs …>` 原文先解码为可读文本；解码为空则替换成“诊断数据已隐藏”提示，不再当回复展示或写入历史。
- `shell_run` 的 `toolOutcomeFromInvoke` / `formatToolOutcome` 统一清洗输出；非零退出码显示“命令执行失败（退出码 N）：…”。
- `executeDirectTool`、Agent 成功结果、`friendlyAgentError`、最终落库前的 `_clean` 全部接入 `stripRawClixml`。
- 把此前定义却未使用的 `OS_BLOCK` 真正注入 `buildMessages` 的本地权限块，写明 Windows PowerShell 5.1 环境与替代写法（`2>$null`、`Get-ChildItem -Force`、`$env:APPDATA`、`;`）。

### 3. 提示词与工具描述

- `src/main/agent-host/runtime.js`：新增 `ENV_RULES`，原生 Agent 与规划器 system prompt 均写明 Windows（win32）/ Windows PowerShell 5.1 及禁用写法。
- `src/js/agent.js`：旧 Agent 提示补充同样的环境约束。
- `src/js/toolRegistry.js` / `src/main/safe-legacy-tools.js`：`shell_run` 描述改为“运行 Windows PowerShell 5.1 命令（command 必须是 PowerShell 语法…）”。

### 4. 版本与构建

- `package.json` / `package-lock.json` / `build/build-info.json`：7.22.2；`buildId = onehub-desktop-7.22.2-shell-guard`，`builtAt = 2026-12-28T06:39:23Z`。
- `README.md`、`CHANGELOG.md`、`qa-sandbox/run-ui-sandbox.py`、`ux-command-center.test.js` 同步 7.22.2。

## 验证

- 自动化：`npm test` **582 / 582 PASS**（基线 572 + 新增 `src/js/__tests__/shell-guard.test.js` 10 项；含 `ux-command-center` 7.22.2 对齐与全部既有套件）。
- 真实 PowerShell 复现验证：用 Node `execFile` 触发 PowerShell 报错 stderr，确认原始输出为 `#< CLIXML`；经 `cleanShellText` 后只剩可读中文报错，`CLIXML|<Objs|_x000D_` 检测为 false。
- 打包后隔离实例实机验证（`D:\OneHub-V7.22.2\OneHub Desktop.exe`，`--notes-test-userdata` 临时目录 + CDP 9255，不触碰真实用户数据）：
  - 关于页 `版本 7.22.2`、build `onehub-desktop-7.22.2-shell-guard`、builtAt `2026-12-28T06:39:23Z`、状态 `已安装版`；
  - 渲染层 `OH.ShellGuard` 已加载；`ls -la ~/Library/Application Support/OneHub 2>/dev/null` 在预检阶段被拦截（返回 Windows PowerShell 提示，不含 CLIXML）；
  - `Get-ChildItem C:\no-such-dir-zzz` 的 stderr 已解码为可读中文路径错误（无 `CLIXML|<Objs|_x000D_|_x000A_`）；
  - `Write-Output smoke-ok 2>/dev/null` 自动改写 `2>$null` 后执行成功（退出码 0，输出 `smoke-ok`）；
  - 隔离 `app.log` 无 `Refused to execute inline script` / `Uncaught` / `未捕获` 错误。
- 打包：electron-builder 24.13.3 `npm run dist`；`ONEHUB-Setup-7.22.2.exe` 95,440,690 字节，SHA256 `0723937F812CE2733F5855AECD6F7278D0136FAFF325F5029EEB96A8B93EC114`；exe 版本资源 7.22.2 / 7.22.2.0；`app.asar`（1,031 条目，72,977,820 字节）含 `src/capture.js`、`src/js/shell-guard.js`，`package.json` 7.22.2；`latest.yml` 7.22.2；部署目录 `D:\OneHub-V7.22.2` 与 `dist\win-unpacked` 哈希一致。

## 未完成 / 边界

- 安装包静默/覆盖安装验收未完成（沿用 360 环境说明）；未覆盖用户目录 `D:\OneHub-V7.22.1`，7.22.2 以独立目录 `D:\OneHub-V7.22.2` 部署。
- QA Playwright 沙箱未执行（本机无 Playwright）；脚本版本串已同步 7.22.2。
- 真实模型 / Word / PPT / 投标 / 视觉 / OCR / 截图 / 同步 / 登录等业务链路未重跑（本轮只涉及 shell 执行与提示词）。
- `shell-guard` 的 Unix 语法拦截是启发式规则（针对常见 Linux/macOS 写法）；如用户确需在 PowerShell 中调用 WSL/Git Bash 里的同名工具并带 Unix 参数，会被引导改用 PowerShell 写法。
- 未签名；SmartScreen 提示时选择“更多信息 → 仍要运行”。专有软件，详见仓库 `LICENSE`。

## 链接

- Release 资产：`ONEHUB-Setup-7.22.2.exe`、`ONEHUB-Install-Upgrade-Notes-7.22.2.txt`（中文安装与升级说明）、`SHA256.txt`
- 官网产品页：https://hzcy-api.com/product.html
- 官网下载：https://hzcy-api.com/downloads/ONEHUB-Setup-7.22.2.exe
- 更新清单：https://hzcy-api.com/onehub-desktop/latest.json
- 源码仓库（私有，tag `v7.22.2`）：https://github.com/kkk852000/OneHub-Desktop
- 上一版本：v7.22.1（画布样式说明见 `RELEASE_NOTES_7.22.1.md`）
