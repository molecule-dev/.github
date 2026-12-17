<div align="center">

# Molecule.dev

2,100+ open-source, swappable building blocks for web, mobile, desktop, and backend apps, plus the CLI, MCP server, and AI IDE to wire and ship them.

[molecule.dev](https://www.molecule.dev) · [Packages](https://www.molecule.dev/packages) · [CLI & MCP](https://github.com/molecule-dev/mlcl) · [Pricing](https://www.molecule.dev/pricing) · [Status](https://status.molecule.dev)

</div>

## What Molecule gives you

**Drops into existing apps**

- Add auth, payments, databases, email, AI, search, storage, realtime, analytics, error tracking, uptime monitoring, and i18n into apps you already have.
- Leaves your existing router, entry point, and tests alone.

**Zero lock-in**

- Every capability sits behind a typed interface, wired through a swappable provider package called a bond.
- Switching databases, email services, or payment providers changes one import instead of rewriting app code.

**Multi-stack**

- 12 backend stacks (TypeScript Express/Hono/Fastify/NestJS, Python FastAPI, Go, Rust Axum, Ruby on Rails, Java Spring Boot, Elixir Phoenix, PHP Laravel, C# ASP.NET Core) and Tauri v2 desktop.
- 13 web, SSR, and native frontends (React, Vue, Svelte, Solid, Angular, React Native, Next.js, Astro, SvelteKit, Nuxt, SwiftUI, Flutter, Kotlin Compose).

**Built for coding agents and the browser**

- Run `npx mlcl setup` to connect Claude Code, Codex, Cursor, Copilot, Gemini CLI, OpenCode, Windsurf, or Zed via the `molecule` MCP server.
- Or build, preview, test, and deploy full-stack apps in the browser at [molecule.dev](https://www.molecule.dev).

## Quick start

Connect your coding agents once:

```bash
npx mlcl setup
```

Or use the CLI directly in any project:

```bash
npx mlcl search "send emails"
npx mlcl docs @molecule/api-emails-mailgun
npx mlcl add @molecule/api-emails-mailgun --inject
npx mlcl swap @molecule/api-emails-ses
```

For web builders, connect to the hosted MCP endpoint at `https://mcp.molecule.dev/mcp`.

## How swapping works

Your code calls the core interface, never a vendor SDK. A bond wires the provider at startup:

```typescript
import { setPool, setStore } from '@molecule/api-database'
import { pool, store } from '@molecule/api-database-postgresql'

setPool(pool)
setStore(store)
```

Change the second import to `-mysql` or `-sqlite` and your application code stays the same.

## Open source and pricing

- The `@molecule/*` packages, `mlcl` CLI, and MCP server are Apache-2.0 open source and free to use and self-host forever.
- Export any molecule.dev project anytime with its source code, PostgreSQL database dump, and environment variables (with placeholders for hosted services).
- On [molecule.dev](https://www.molecule.dev), start on the Free tier (no card required, includes sandbox time and 1 live app), or upgrade to Pro or Team with optional prepaid usage and a monthly spend cap. See [Pricing](https://www.molecule.dev/pricing) and [Licensing](https://www.molecule.dev/licensing).

## Repositories

| Repo | What's in it |
| --- | --- |
| [**molecule**](https://github.com/molecule-dev/molecule) | 2,100+ `@molecule/*` packages across 12 backends, 13 frontends, and desktop. |
| [**mlcl**](https://github.com/molecule-dev/mlcl) | The `mlcl` CLI and `molecule-mcp` server for terminals and coding agents. |

<div align="center">

Molecule Dev, Inc. · Apache-2.0

</div>
