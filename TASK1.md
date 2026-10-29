worker: qoderclicn

# Task 1: root README 对 + browser README 对 + RELEASING.md

## Objective
撰写 aardwin-sdk 仓库门面文档批次 1：root README.md + README.zh-CN.md（hero 落地页）、browser-sdk/README.md（EN 重写，短层）+ README.zh-CN.md、RELEASING.md（维护者发布指南）。

## Scope
仅上述 5 个文件。不改任何代码 / package.json / 示例。

## Files To Modify
- `README.md`（root，全重写）
- `README.zh-CN.md`（root，新建）
- `browser-sdk/README.md`（全重写）
- `browser-sdk/README.zh-CN.md`（新建）
- `RELEASING.md`（root，新建）

## Files Not To Modify
- `browser-sdk/SDK.md`、`server-sdk/**`、`examples/**`、`preview/**`、一切 `package.json` / 源码（另一 worker 批次或主 Agent 负责）

## Constraints（逐条硬约束）
1. 主仓 aardpro/aardwin 是 **PRIVATE** —— 任何文件不得链接进它。现 browser-sdk/README.md 若有此类引用一律删除。
2. **root README 链接用相对路径**（如 `preview/nextjs-snapshot.webp`、`browser-sdk/README.md`）；**包 README（browser-sdk/ 下）一切跨文件链接用绝对 URL**：
   - 文件：`https://github.com/aardpro/aardwin-sdk/blob/main/<path>`
   - 媒体：`https://raw.githubusercontent.com/aardpro/aardwin-sdk/main/<path>`
   - 视频一律绝对：`https://aard.win/sdk-demo.mp4`
3. npmjs.com 只渲染包内 README.md（英文）——语言切换链指向 GitHub 上的 zh-CN 文件（绝对 URL）。
4. 六文件统一骨架：badges → 语言切换 → one-liner → 媒体 → quickstart → 参考表 → 链接节。zh-CN 与 EN 同节序同信息量（忠实镜像，非逐字直译腔）。
5. 禁止：emoji 墙（全文 emoji ≤3 个）、超过 3 个 badges、AI 腔词汇（delve / robust / comprehensive / seamless / leverage）。
6. 不写"发布（npm）"等维护者内容进 consumer README —— 只进 RELEASING.md。

## 内容规格

### root README.md（EN 主）节序
1. `# aardwin SDKs` + badges：`npm @aardwin/auth-browser` 版本徽章（`https://img.shields.io/npm/v/@aardwin/auth-browser`）、`npm @aardwin/auth-server` 版本徽章、MIT license 徽章
2. 语言切换行：`**English** | [中文](./README.zh-CN.md)`
3. one-liner（SEO 关键词自然嵌入 OAuth / WeChat / Google / GitHub / login / Web Component）：
   > One OAuth login for WeChat, Google, Outlook, GitHub, Discord and email OTP. Drop the `<aardwin-auth>` Web Component into any framework, verify the callback server-side, and every aardwin user can sign in to your app — one account across every product that embeds it. Console: **https://aard.win**
4. hero：`[![SDK demo](preview/nextjs-snapshot.webp)](https://aard.win/sdk-demo.mp4)` + 一句 "▶ 21s demo — same login card in a Next.js app and a Vue app, then the OAuth callback round-trip."
5. 快照对（HTML table 两列，各带 alt 文本）：
   `[Next.js app](preview/nextjs-snapshot.webp)` | `[Vue app](preview/vuejs-snapshot.webp)`，标题行 "Same component, two frameworks"
6. Quickstart（minimal-path，3 步，标题注明 full guide in SDK.md）：
   1. Register a site in the [aard.win console](https://aard.win) → get `site-id` + `client-secret`
   2. Frontend: `npm i @aardwin/auth-browser`, put `<aardwin-auth site-id="..."></aardwin-auth>` — user picks a provider, aard.win redirects back with a one-time `code`
   3. Callback route: verify `state`, then `exchangeCode()` with `@aardwin/auth-server` → user identity → mint your own session. Full checklist: [browser-sdk/SDK.md](browser-sdk/SDK.md)
7. Packages 表：两行（auth-browser / auth-server：what it is / install 命令 / 链接到各自 README）
8. Examples：`examples/nextjs-app`、`examples/vue-app` 一行说明 + 相对链接
9. 链接节：aard.win、两包 README + SDK.md、LICENSE(MIT)、zh-CN

### root README.zh-CN.md
同节序中文忠实镜像；one-liner 中文版：
> 微信、Google、Outlook、GitHub、Discord + 邮箱验证码，一套 OAuth 登录。任意框架放一个 `<aardwin-auth>` Web Component，服务端校验回调，所有 aardwin 用户即可登录你的应用 —— 一个账号，通用于每个接入它的产品。控制台：**https://aard.win**
语言切换行指向 `./README.md`（标 **中文** | [English](./README.md)）。

### browser-sdk/README.md（EN，短层 ≤150 行）
1. `# @aardwin/auth-browser` + npm 版本徽章 + MIT
2. 语言切换（zh-CN 用绝对 URL `https://github.com/aardpro/aardwin-sdk/blob/main/browser-sdk/README.zh-CN.md`）
3. 一句话：embeddable `<aardwin-auth>` Web Component（Shadow DOM、零依赖、框架无关）+ `<aardwin-account>` 身份管理组件
4. Install + 最小用法代码块（script 标签 CDN + npm import 两种）
5. Props 参考表（site-id / provider 顺序 / 回调路径等——**以现有 README.md 与 SDK.md 中的真实 props 为准，不得发明**；读 `browser-sdk/SDK.md` 与 `src/` 提取）
6. Security model 三行（state cookie 由组件设置、secret 永不进前端、one-time code）
7. 媒体：快照绝对 URL（raw.githubusercontent）小节 "What it looks like"
8. Deep guide 链接（绝对 URL → SDK.md）+ server SDK 链接（绝对 URL → server-sdk/README.md，**修掉现有相对链接 404**）
9. License MIT

### browser-sdk/README.zh-CN.md
同节序中文镜像（现有中文 README 的可用内容可吸收，但删除维护者发布段与 `@aardpro` 等过期信息）。

### RELEASING.md（EN 为主，可附中文段）
维护者指南：@aardwin scope、**tag-based trusted publishing**（`auth-browser-vX.Y.Z` / `auth-server-vX.Y.Z` tag push 触发，非手动 npm publish——现有 README 的手动发布指引已过期作废）、版本号只认 git tag、发版前跑 `bun run build && bun test`（prepublishOnly 会全量跑）、CHANGELOG 记录规则（docs-only 也记）、交叉链接 `browser-sdk/LOCALDEV.md`（本地开发）。

## Acceptance Criteria
- [ ] 5 文件齐全，六文件骨架节序一致
- [ ] root 用相对链接、browser README 全绝对链接、无任何指向 aardpro/aardwin 主仓的链接
- [ ] consumer README 无维护者发布内容；RELEASING.md 含 trusted publishing 正确流程
- [ ] props 表内容与 SDK.md/src 一致（无发明）
- [ ] badges ≤3/文件、无 AI 腔、无 emoji 墙

## Test Commands
- `grep -rn "aardpro/aardwin" README.md README.zh-CN.md RELEASING.md browser-sdk/README*.md`（不得出现 `github.com/aardpro/aardwin/` 链接；`aardwin-sdk` 仓自身链接 OK）
- `grep -c "^#" README.md` 与 `README.zh-CN.md` 标题数一致

## Done Definition
改完文件即止：不 stage、不 commit、不跑 git。主 Agent 显式 stage 并判定。
