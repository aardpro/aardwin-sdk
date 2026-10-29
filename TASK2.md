worker: opencode

# Task 2: SDK.md 对（深层指南）+ server README 修复与 zh-CN

## Objective
aardwin-sdk 仓库门面文档批次 2：browser-sdk/SDK.md 重写为 EN 主深层集成指南 + SDK.zh-CN.md 镜像；server-sdk/README.md 删私有仓死链 + README.zh-CN.md 新建翻译。

## Scope
仅上述 4 个文件。不改代码 / package.json / 示例。

## Files To Modify
- `browser-sdk/SDK.md`（全重写，EN 主）
- `browser-sdk/SDK.zh-CN.md`（新建，中文镜像）
- `server-sdk/README.md`（小改：仅删/替换 §8 里 `../../docs/technical-architecture.md` 引用段，其余结构保留）
- `server-sdk/README.zh-CN.md`（新建，全文翻译镜像）

## Files Not To Modify
- root README*、browser-sdk/README*、RELEASING.md（另一批次，勿动）
- 一切 `package.json` / `src/` / `examples/` / `preview/`

## Constraints（逐条硬约束）
1. 主仓 aardpro/aardwin 是 **PRIVATE** —— 不得链接进它。server-sdk/README.md 现有 `[technical-architecture.md §3.4](../../docs/technical-architecture.md)` 链接目标在私有仓，**删除该链接**，改为一句内联说明（"the browser SDK docs cover origin-override params for local dev" + 指向 browser-sdk/SDK.md 绝对链接）。
2. **包内文件（SDK.md / server README）一切跨文件链接用绝对 URL**：
   - 文件：`https://github.com/aardpro/aardwin-sdk/blob/main/<path>`
   - zh 切换行也用绝对 URL（npm 上相对链接失效）
3. SDK.md 与 SDK.zh-CN.md 同节序同信息量（忠实镜像）；SDK.zh-CN.md 文件名用此式（与 README.zh-CN.md 一致）。
4. 技术事实**以现有文件与源码为准，不得发明**：
   - `browser-sdk/SDK.md` 现有 260 行内容（quickstart、props、state cookie 名 `aard_win_auth_state`、回调流、provider 列表、本地开发 origin 覆盖）为事实底本
   - `server-sdk/README.md` 334 行（error 矩阵、contract 表、handoff、timeout 语义）为翻译底本，逐表保留
5. 禁止 AI 腔（delve/robust/comprehensive/seamless）；emoji ≤3；代码块保持可运行。

## 内容规格

### browser-sdk/SDK.md（EN 主深层指南，目标 250-350 行）
节序（zh 镜像同序）：
1. `# aardwin browser SDK — full integration guide` + 语言切换（EN | 中文绝对 URL）+ 定位说明（README 是短层，本文件是完整接入）
2. **How the flow works**：ASCII 时序图 —— `<aardwin-auth>` → bff authorize → provider → callback(?code&state) → your route verify state → `POST /api/oauth/token` → session
3. **Quickstart**：console 注册站点（https://aard.win）→ install → 标签放置 → 回调路由（框架无关 Web Fetch API 版本，保留现有参考片段风格）
4. **State verification is your responsibility**：现 README/SDK.md 中 state cookie 段落完整迁移（cookie 名、timingSafeEqual、一次性消费、失败 400）
5. **`<aardwin-auth>` props 参考表**：以现有 SDK.md + `src/` 实际为准
6. **`<aardwin-account>` 组件**：handoff code 用法（server SDK mint → 标签渲染）
7. **Provider routing table**：WeChat→node A / Google/GitHub/Outlook/Discord→node B（组件自动路由，开发者无需关心——以现有文档表述为准）
8. **Local dev & origin overrides**：现 SDK.md 的本地开发节 + origin 覆盖参数对照表（**内联**，替代原指向私有仓的链接）
9. **Troubleshooting**：iframe 跳转限制（顶层跳转）、state mismatch、code 已消费（40001 → 重新发起登录，勿重试）
10. 链接节：两包 README（绝对）、RELEASING/LOCALDEV、aard.win

### server-sdk/README.md 小改
- 仅动 §8 Contract reference 末段：删 `[technical-architecture.md §3.4](../../docs/technical-architecture.md)` 链接，替换为指向 `https://github.com/aardpro/aardwin-sdk/blob/main/browser-sdk/SDK.md` 的一句（origin overrides 在 browser SDK guide）。
- 顶部加语言切换行：`**English** | [中文](https://github.com/aardpro/aardwin-sdk/blob/main/server-sdk/README.zh-CN.md)`
- 其余 333 行不动（结构/表格/代码块原样）。

### server-sdk/README.zh-CN.md
README.md（改后版）的完整中文镜像：同 10 节、error 矩阵表/contract 表逐表翻译、代码块注释可中文化、术语规范（one-time code=一次性码、handoff=账号接管码、site=站点、provider 保持英文）。

## Acceptance Criteria
- [ ] SDK.md EN 主 + SDK.zh-CN.md 同节序；时序图 ASCII 存在
- [ ] server README 唯一改动 = §8 链接段替换 + 语言切换行（diff 最小）
- [ ] 全部 4 文件无 `github.com/aardpro/aardwin/`（主仓）链接、无相对跨包链接
- [ ] 术语规范一致（one-time code=一次性码 等，两 zh 文件统一）
- [ ] 代码块与现有一致（未改动语义）

## Test Commands
- `grep -rn "aardpro/aardwin/" browser-sdk/SDK*.md server-sdk/README*.md`（应无主仓链接）
- `grep -c "^#" browser-sdk/SDK.md` 与 `SDK.zh-CN.md` 一致；同法 server README 对
- `git diff --stat`（server-sdk/README.md 改动应 ≤5 行）

## Done Definition
改完文件即止：不 stage、不 commit。主 Agent 显式 stage 并判定。
