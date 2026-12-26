# OneHub Desktop 7.22.1 发布说明

日期：2026-12-26  
buildId：`onehub-desktop-7.22.1-morandi-canvas`  
安装包：`ONEHUB-Setup-7.22.1.exe`（95,417,241 bytes，未签名）  
SHA256：`70FE576E7D8FE3E5D5CEC7DBE9C9B7746731A04E60BB3E22FA57F4B9E9FD9267`

## 本版重点：画布便签与连线样式

基线为 7.22.0（界面改版）。本版只重做画布便签、连线外观与窄卡片悬浮工具条，不改数据格式、不改持久化字段、不改其它界面与业务逻辑。

### 画布便签

- 16px 圆角、低饱和布兰迪（莫兰迪）粉彩纸底 + 同色系淡描边 + 极轻投影；去掉旧左侧色脊。
- 首行拆为 16px 加粗标题行，右上角为来源标签胶囊（`.note-tag`）：显式 `tag/label/role` 优先，AI 产物/结果卡显示 `AI`，其余取所属部门简称（如「通用」）；140px 窄卡片放不下时自动隐藏标签。
- 正文为宽松行距的灰墨色文字；`noteTextHtml()` 新结构 + `measureTextCardHeight()` 实测高度；`canvas-layout.js` 布局估算常量同步（24px 内容缩进 / 28px 上下内边距），既有卡片不重新折行、不重叠、不越出分组框。
- 默认白纸、AI 产物卡（灰紫）、结果卡（暖白）、图片卡底与分组标题胶囊同步降饱和。

![便签改版前后对比](7221-notes-before-after.png)

### 连线

- 全部连线改为三次贝塞尔光滑曲线（当前画布 28/28 条曲线、0 条直角折线）：按弦长推导控制距离候选逐个试算，选择不穿过卡片实体且与其他卡片保持 12px 余量的曲线；回环边自动成 U/C 形弧，近邻小卡片间为贴合缝隙的小 S 弧；极端布局回退旧避障走线。
- 默认线色 `#9A8FC4` 低饱和灰紫、1.8px 圆头线帽；悬浮略加粗、选中加粗并带柔和紫晕；`e.color` 自定义色仍生效。
- 箭头改为小号圆角三角（`markerUnits=userSpaceOnUse`），方向语义与 `arrow:'none'` 保留；连线标签改为纸色小胶囊（宽度按文字实测自适应）。
- 选中、双击改标签、Delete 删除、自定义颜色、虚线、无箭头、分组/引用等既有交互保留。

![连线改版前后对比](7221-edges-before-after.png)

![7.22.1 画布细节](7221-canvas-detail.jpg)

### 修复

- 140px 窄卡片悬浮工具条被 112px 星级条挤到只剩 28px：`.note-head` 改右侧锚定 + `min-width:108px` + `max-width:calc(100% + 48px)`，工具条可向卡片左侧外延最多 48px，标题与按钮完整显示。

### 其它保留

- 7.22.0 的纸面 + 鸢尾紫界面、顶栏项目下拉、45/55 双栏、画布双坞、欢迎索引卡、两行 composer、三列状态栏与全部功能板块保留。
- 数据格式与持久化字段未改；`notes-data.json` / `domain-store.json` / `memory.db` / `images` 不需要迁移。

## 验证

- 自动化：`npm test` **572 / 572 PASS**（含 `monochrome-theme`、`redesign-theme`、`ux-command-center` 版本 7.22.1 对齐、`canvas-layout`、`project-move-copy`、`project-float` 等）。
- 离屏 Electron 预览（真实 `src/` + mock bridge，只读真实画布数据 `general:all`：25 卡片 / 5 分组 / 28 连线）：
  - 卡片 25/25 渲染标题行 + 正文（17 张带标签胶囊）；分组内 thinker 148 / speaker 128 / 词表 148 / 用户输入信息 120 / 词表 128 全部在分组框内，无重叠；
  - 连线 28/28 三次贝塞尔（0 条直角），6 个标签胶囊；选中、双击改标签、Esc、Delete、自定义色 `#B08968` + 虚线 + 无箭头边均通过；
  - 无渲染控制台错误（仅 Electron 安全提示/网络通知器环境日志）。
- 桌面实机：7.22.1 启动 5 进程；`app.log` 无 `Refused to execute` / 未捕获 `capture` / `E-EXEC`；截屏确认「工程师」画布「分组 7」为曲线连线 + 新便签样式；真实数据沿用 `%APPDATA%\onehub-workbench`，未删除/迁移。
- 发布前复核（7.22.1 隔离副本 + CDP）：`general:all` 11 便签全部含标题行/来源标签、12 条连线全部为 `C` 三次曲线、卡片圆角 16px；`OneHub Desktop.exe` 文件版本 7.22.1 / 产品版本 7.22.1.0；`build-info.json` 7.22.1。
- 打包：electron-builder 24.13.3 `npm run dist`；首次 rcedit 因 360 短时占用失败，等待后重试成功；`app.asar` 含 `src/capture.js`、7.22.1 的 `notes.js` / `redesign.css` / `canvas-layout.js` 标记。

## 未完成 / 边界

- 安装包静默/覆盖安装验收未完成（延续 360 拦截）；本轮未覆盖用户正在使用的 7.22.0 目录，7.22.1 以独立目录 `D:\OneHub-V7.22.1` 部署。
- QA Playwright 沙箱未执行（本机无 Playwright/Chromium）；脚本版本串已同步 7.22.1。
- 真实模型 / Word / PPT / 投标 / 视觉 / OCR / 截图 / 同步 / 登录等业务链路未重跑（本轮仅改便签外观与连线几何）。
- 连线极端布局回退路径仍为旧避障折线（本画布 28 条边未触发）；首行即全文的便签整段以 16px 加粗标题显示；140px 窄卡片一行放不下「标题 + 标签」时标签自动隐藏。
- 未签名；SmartScreen 提示时选择“更多信息 → 仍要运行”。专有软件，详见仓库 `LICENSE`。

## 链接

- Release 资产：`ONEHUB-Setup-7.22.1.exe`、`ONEHUB-Install-Upgrade-Notes-7.22.1.txt`（中文安装与升级说明）、`SHA256.txt`
- 官网产品页：https://hzcy-api.com/product.html
- 官网下载：https://hzcy-api.com/downloads/ONEHUB-Setup-7.22.1.exe
- 更新清单：https://hzcy-api.com/onehub-desktop/latest.json
- 源码仓库（私有，tag `v7.22.1`）：https://github.com/kkk852000/OneHub-Desktop
- 上一版本：v7.22.0（7.22.0 界面改版说明见 `RELEASE_NOTES_7.22.0.md`）
