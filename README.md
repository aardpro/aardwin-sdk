# aardwin SDKs

[![npm @aardwin/auth-browser](https://img.shields.io/npm/v/@aardwin/auth-browser)](https://www.npmjs.com/package/@aardwin/auth-browser)
[![npm @aardwin/auth-server](https://img.shields.io/npm/v/@aardwin/auth-server)](https://www.npmjs.com/package/@aardwin/auth-server)
[![MIT license](https://img.shields.io/npm/l/@aardwin/auth-browser)](./browser-sdk/LICENSE)

**English** | [中文](./README.zh-CN.md)

One OAuth login for WeChat, Google, Outlook, GitHub, Discord and email OTP. Drop the `<aardwin-auth>` Web Component into any framework, verify the callback server-side, and every aardwin user can sign in to your app — one account across every product that embeds it. Console: **https://auth.aard.win**

▶ [21s demo](https://auth.aard.win/demo) — same login card in a Next.js app and a Vue app, then the OAuth callback round-trip.

**Same component, two frameworks**

<table>
  <tr>
    <th>Next.js app</th>
    <th>Vue app</th>
  </tr>
  <tr>
    <td><img src="preview/nextjs-snapshot.png" alt="aardwin login card rendered in a Next.js app" width="360"></td>
    <td><img src="preview/vuejs-snapshot.png" alt="aardwin login card rendered in a Vue app" width="360"></td>
  </tr>
</table>

## Quickstart

Minimal path — the full guide is in [server-sdk/README.md](server-sdk/README.md).

1. Register a site in the [auth.aard.win console](https://auth.aard.win) → get `site-id` + `client-secret`.
2. Frontend: `npm i @aardwin/auth-browser`, put `<aardwin-auth site-id="..."></aardwin-auth>` on your login page — the user picks a provider, auth.aard.win redirects back with a one-time `code`.
3. Callback route: verify `state`, then call `exchangeCode()` from `@aardwin/auth-server` → user identity → mint your own session. Full checklist: [server-sdk/README.md](server-sdk/README.md).

## Packages

| Package | What it is | Install |
| --- | --- | --- |
| [`@aardwin/auth-browser`](./browser-sdk/README.md) | `<aardwin-auth>` login component + `<aardwin-account>` identity management, Shadow-DOM Web Components, zero dependencies | `npm i @aardwin/auth-browser` |
| [`@aardwin/auth-server`](./server-sdk/README.md) | Server-side code exchange (`exchangeCode`) and account handoff (`createAccountHandoff`); Node / Bun / edge | `npm i @aardwin/auth-server` |

## Examples

- [`examples/nextjs-app`](./examples/nextjs-app) — Next.js App Router app consuming both published packages.
- [`examples/vue-app`](./examples/vue-app) — Vue app embedding the same login card.

## Links

- Console & docs entry: [https://auth.aard.win](https://auth.aard.win)
- Browser SDK: [browser-sdk/README.md](./browser-sdk/README.md)
- Full integration guide: [server-sdk/README.md](./server-sdk/README.md)
- License: [MIT](./browser-sdk/LICENSE)
- 中文文档: [README.zh-CN.md](./README.zh-CN.md)
