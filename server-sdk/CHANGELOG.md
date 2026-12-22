# Changelog

## 0.4.1 - 2026-12-22

### Changed
- Docs: README（英文/中文）控制台入口与 demo 链接的裸域 `aard.win` 全量替换为
  `auth.aard.win`——根域已让渡给另一产品，本产品入口一律 `auth.aard.win`；
  同时补 user_id per-site 语义（legacy 认领说明）、provider-token/resolve 端点行
  与 Google BYO 凭据模式。仅文档变更，运行时代码与 0.4.0 完全一致。

## 0.4.0 - 2026-08-18

### Changed
- Docs: 完整集成指南从 `browser-sdk/SDK.md` 移至 `server-sdk/README.md`
- Docs: 删除 `api-origin` / `apiOrigin` 相关描述
- Docs: 所有仓库内链接改为相对路径

## 0.3.0 - 2026-07-29

### Added
- `AuthUser.email?: string | null` — optional end-user email, mirrored from the
  `POST /api/oauth/token` envelope. `exchangeCode()` already passed it through at
  runtime; the type now declares it. Optional field, so non-breaking.

## 0.1.0 - 2026-07-08

### BREAKING
- `createAardwinClient` / `exchangeCode` 的 `origin` 字段改为 `apiOrigin`。
- 常量 `BACKEND_ORIGIN` 改为 `API_ORIGIN`。
- `http-client` 内部 `origin` 不变（仅公开 API 层改名）。
- **命名归一（BREAKING）**：npm 包名 `@aardpro/aardwin-server` → `@aardwin/auth-server`。公开导出（`createAardwinClient` / `exchangeCode` / `AardwinError`）签名不变。
- 错误消息前缀 `aard-win-auth …` → `aardwin-auth …`（命名归一连带；按 `error.message` 字符串匹配的消费者需更新）。
### Changed
- README state-verify 示例改用 `crypto.timingSafeEqual`（替代手写常量时间比较，避免长度泄漏）。
### Added
- 文档：state-verify 调试指引与 cookie 删除示例。
## 0.3.5 - 2026-08-17n- Docs: zh-CN README, drop broken private-repo link
