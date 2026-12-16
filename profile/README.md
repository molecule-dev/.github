<div align="center">

# Molecule.dev

**Open-source, swappable building blocks for full-stack web, mobile, desktop, and backend apps — plus the CLI, MCP server, and AI IDE to wire and ship them.**

[molecule.dev](https://www.molecule.dev) · [Packages](https://www.molecule.dev/packages) · [CLI & MCP](https://github.com/molecule-dev/mlcl) · [How it works](https://how-molecule-works.apps.mlcl.dev) · [Pricing](https://www.molecule.dev/pricing) · [Status](https://status.molecule.dev)

</div>

---

## What it is

- **1,900+ composable `@molecule/*` packages** (Apache-2.0): auth, payments, databases, email, AI, search, realtime, uploads, analytics, error tracking, uptime monitoring, i18n, and more — working in new or existing apps across **12 backend stacks** (TypeScript Express/Hono/Fastify/NestJS, Python FastAPI, Go, Rust Axum, Ruby on Rails, Java Spring Boot, Elixir Phoenix, PHP Laravel, C# ASP.NET Core), **Tauri v2 desktop**, and **13 web, SSR, and native frontends** (React, Vue, Svelte, Solid, Angular, React Native, Next.js, Astro, SvelteKit, Nuxt, SwiftUI, Flutter, Kotlin Compose).
- **Every capability sits behind an interface.** A **bond** (a provider package) connects it to a vendor, so switching providers changes one wiring import instead of rewriting app code.
- **A CLI and MCP server** ([mlcl](https://github.com/molecule-dev/mlcl)) so you and your coding agent (Claude Code, Codex, Cursor, Gemini CLI, Copilot, OpenCode, Windsurf, Zed, and more) can search packages by capability, read source-generated docs, add and wire them, swap providers, copy working examples, and run project checks.
- **[molecule.dev](https://www.molecule.dev)**, where Synthase builds, previews, tests, and deploys full-stack apps from the same open-source packages.

Start a new app from the packages you choose or from 150+ flagship templates (`npx mlcl create`).

## Add a capability to a project you already have

```bash
npx mlcl search "send emails"                        # find a package by capability
npx mlcl docs @molecule/api-emails-mailgun           # read its docs
npx mlcl add @molecule/api-emails-mailgun --inject   # install it and wire it
npx mlcl swap @molecule/api-emails-ses               # move to another vendor later
```

Run `npx mlcl setup` once to configure the coding agents on your machine with the molecule MCP server, skills, and conventions (or connect web builders to the hosted MCP endpoint at `https://mcp.molecule.dev/mcp`).

## Why it's different

Your code calls an interface, never a vendor SDK. A bond wires the provider at startup, so swapping Postgres for MySQL, or one payments provider for another, changes one import.

```typescript
import { setPool, setStore } from '@molecule/api-database'
import { pool, store } from '@molecule/api-database-postgresql'

setPool(pool)
setStore(store)

// Swap to MySQL or SQLite by changing the second import.
// Application code keeps calling @molecule/api-database.
```

Every package ships a README generated from its source, so an AI agent can wire it cleanly on the first pass — even on smaller models.

## Tested before and after you ship

Every package is type-checked, linted, and tested. `npx mlcl check` runs a project's own typecheck, lint, build, and tests and reports the first actionable errors. New apps start with unit and Playwright E2E tests and an `AGENTS.md` that teaches any coding agent the project's conventions. On molecule.dev, built-in checks and autoruns catch regressions after edits and deploys.

## No lock-in

The `@molecule/*` packages, `mlcl` CLI, and MCP server are Apache-2.0 open source and free to use and self-host forever. Any molecule.dev project can push to your own git repo or export a bundle with its source code, PostgreSQL database dump, and environment variables (with placeholders for hosted services) to self-host anywhere. On molecule.dev, start on the Free tier (no card required, includes sandbox time and 1 live app) or upgrade to Pro or Team subscriptions — with optional prepaid usage and a monthly spend cap. See [Pricing](https://www.molecule.dev/pricing) and [Licensing](https://www.molecule.dev/licensing).

## Repositories

| Repo | What's in it |
| --- | --- |
| [**molecule**](https://github.com/molecule-dev/molecule) | The 1,900+ `@molecule/*` packages across 12 backends, 13 frontends, and desktop. Start here. |
| [**mlcl**](https://github.com/molecule-dev/mlcl) | The `mlcl` CLI and `molecule-mcp` server, for you and any coding agent. |
| [**how-molecule-works**](https://github.com/molecule-dev/how-molecule-works) | The interactive walkthrough, built and deployed on Molecule.dev. |

## Get started

Find a package with `npx mlcl search <capability>`, set up your coding agents with `npx mlcl setup`, or describe an app at **[molecule.dev](https://www.molecule.dev)**.

<div align="center">

---

Molecule Dev, Inc. · Apache-2.0

</div>
