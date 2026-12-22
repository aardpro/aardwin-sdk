# Changelog

## 0.5.4 - 2026-12-22

### Fixed
- Docs: README（英文/中文）控制台入口与 demo 链接的裸域 `aard.win` 全量替换为
  `auth.aard.win`——根域已让渡给另一产品，本产品入口一律 `auth.aard.win`。
  仅文档变更，运行时代码与 0.5.3 完全一致（0.5.3 发布比 docs 修复早 8 分钟，
  npm 页面因此仍展示旧链接）。

## 0.5.3 - 2026-12-21

### Fixed
- `<aardwin-account>` 并发 render 竞争不再丢失绑定 confirm 反馈（Fix 4）：元素 upgrade 时
  每个 observed attribute 各触发一次 `attributeChangedCallback` → 同一同步任务里 N+1 个
  并发 `render()`，此前各 fetch 各 paintAll（Network 面板 identities ×N），且 pending 分支
  只有最先到达者读到 `?pending`（H9 先清 URL），其反馈又被 seq 守卫丢弃 → confirm 409/404
  被拒时页面无任何横幅。三层修复：
  1. `attributeChangedCallback` microtask 去抖 + `render()` single-flight（按 observed
     attributes 取值签名去重）：同签名并发调用合并为一个在飞渲染（复用同一 Promise），
     签名不同 = 真实属性变更立即新起渲染由 seq 守卫取代；用户操作后的强制重载（解绑成功）
     走 `force` 旁路保证真实重取。常规加载 Network 面板 identities/providers 各仅 1 次。
  2. 保底：confirm 反馈写入实例字段 `#lastFeedback`，`paintAll` 一律读它渲染横幅，不依赖
     「本次 render 是否经历过 confirm」；触发 confirm 的 render 被真实属性变更取代时，
     若取代者已挂出终态 DOM 则就地补横幅（`showBanner`），否则由其 paintAll 恢复横幅。
     反馈在下一次用户主动操作（点绑定/解绑）时清除。
  3. single-flight 顺带消除并发 render 的重复 fetch（含一次性 code 的建会话竞争面，
     `ensureSession` 按 code 去重保持不变）。

## 0.5.2 - 2026-12-17

### Fixed
- `<aardwin-account>` 已绑 identity 的 `linkedAt` 不再透传原始 ISO 串
  （此前渲染 "Linked 2026-11-02T02:16:06.309Z" / "绑定于 …"）：新增
  `formatLinkedAt`，按宿主浏览器 locale 格式化为「日期 + HH:mm」
  （zh「2026/11/02 02:16」、en「11/02/2026, 02:16」）；解析失败原样返回，
  `identityRow` 的 `escapeHtml` 兜底不变，无新增注入面。

## 0.5.1 - 2026-09-26

### Fixed
- `<aardwin-account>` 绑定 confirm 失败不再吞错：`AccountHttpError` 捕获 api 错误信封
  （`code`/`message`）；confirm 失败按 HTTP status 细分回显——409 → `linkConflict`
  （身份已被其他账号占用）、404 → `linkExpired`（60s 一次性窗口过期/已消费）、
  403 → `linkUnauthorized`（会话与 pending 目标不一致）、其余 → `linkFailed`。
  banner 与 `aardwin:account-error` 事件使用同一细分文案，事件 `detail` 新增
  `status`/`code` 字段——宿主页可据此回显真实原因，不再只能提示「重试」。
- createSession/authedRequest 非 2xx 统一读一次错误信封（非 JSON body 降级纯 status）。

# Changelog

## 0.5.0 - 2026-09-26

### Added
- `<aardwin-account>` 新增可选 `providers` 属性（第二层过滤）：逗号分隔白名单，与站点已启用
  providers（`site-id` → `GET /api/providers`，第一层）取交集后决定渲染哪些绑定按钮。
  值须与 canonical 名（`wechat`/`google`/`github`/`outlook`/`discord`）逐字一致（不 trim、
  大小写敏感）；缺省/空串 = 不过滤；仅影响绑定按钮区，已绑 identity 列表不受影响；
  属性变更触发重渲染（已加入 `observedAttributes`）。
- `<aardwin-auth>` 新增同语义 `providers` 属性：白名单与站点已启用 providers 取交集后决定
  渲染哪些登录按钮。差异点：auth 的 `email` 也是登录按钮、同受白名单控制（值域比 account
  多一个 `email`）；交集为空 → 渲染 zeroChannels 错误并 `console.warn` 列出站点 providers
  与白名单两侧值（便于发现大小写/空格 typo）。解析函数迁至 `provider-shared` 两元素共用。
- `react.d.ts` 补全：`<aardwin-account>` JSX 类型声明（此前仅 `<aardwin-auth>`，React 用户
  无法类型安全使用 account 元素）；`<aardwin-auth>` 声明补 `providers` 属性。
- 文档（README 双语）：显式写明退化值行为——`providers=","` / 纯空白值逐字比对必然落空
  （account：绑定区不渲染；auth：zeroChannels 错误），严格匹配是刻意契约。

## 0.4.0 - 2026-08-18

### Changed
- Docs: 删除 `api-origin` 相关描述；图片改为 png 格式；demo 视频使用线上链接
- Docs: 预览图片统一使用表格布局

## 0.1.0 - 2026-07-08

### BREAKING
- 移除 `<aardwin-auth>` 的 `email-endpoint` attribute。email 按钮与 OAuth 统一走 api 返回的 `authorizeEndpoint`。
  本地测 email-auth 复用 OAuth 的 ngrok 机制（本地 bff ngrok + 本地 api 的 `email.bff_origin` 指 ngrok）。
- **命名归一（BREAKING）**：npm 包名 `@aardpro/aardwin` → `@aardwin/auth-browser`；WC 自定义元素标签 `<aard-win-auth>` → `<aardwin-auth>`；类名 `AardWinAuthElement` → `AardwinAuthElement`。所有嵌入方需更新 HTML 标签名与 npm 包名（`npm deprecate @aardpro/aardwin` 指向新包）。
### Added
- i18n 英文优先：默认英文 UI，按 `navigator.language` 自动检测中文（`i18n="zh"` 显式覆盖）。
- provider 标签进 i18n 字典（`LABELS`），英文 UI 中 wechat 显示 "WeChat"、email 显示 "Email" 等。
- 错误事件：`aardwin:error`（render/start 失败，detail `{phase, message, provider?}`）；`aardwin:ready`，`composed:true` 穿透 Shadow DOM 到父页面。
- TS JSX 声明：`import '@aardwin/auth-browser/react.d.ts'` 令 `<aardwin-auth>` 在 React 18 + React 19 / Next.js 15 项目无类型错误。
- Next.js App Router 示例（见 `examples/nextjs-app-router/`）。
### Changed
- state cookie 寿命 600s → 1800s（微信扫码 / email 输码不再中途超时）。
- email 登录与 OAuth 共享 state-verify 回调，state 全程透传（SDK → bff → callbackUrl），开发者标准 state 校验对 email 也通用。
