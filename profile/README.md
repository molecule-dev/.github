<div align="center">

# Molecule.dev

**Composable, swappable packages for any JavaScript or TypeScript project, and the tools for you and your AI agents to use them.**

[molecule.dev](https://www.molecule.dev) · [Packages](https://github.com/molecule-dev/molecule) · [CLI](https://github.com/molecule-dev/mlcl) · [How it works](https://how-molecule-works.apps.mlcl.dev) · [Status](https://status.molecule.dev)

</div>

---

## What it is

- **1,900+ composable `@molecule/*` packages** on npm, Apache-2.0. Auth, payments, databases, email, AI, search, realtime, uploads, analytics, i18n and more, for Express APIs and React, Vue, Svelte, Solid, Angular and React Native apps. They work in projects Molecule did not create.
- **Every capability sits behind an interface.** A **bond** (a provider package) connects it to a vendor, so moving to another vendor does not change the code that uses it.
- **A CLI and an MCP server** ([mlcl](https://github.com/molecule-dev/mlcl)) so you and your coding agent (Claude Code, Codex, Cursor and others) can find a package by capability, read its docs, add and wire it, swap its provider, copy a working example and check the project.
- **[molecule.dev](https://www.molecule.dev)**, where Synthase, an AI agent that works with these packages, builds, runs, tests and deploys apps for you.

To start a new app, pick the packages yourself or begin from one of 150+ templates (`npx mlcl create`).

## Add a capability to a project you already have

```bash
npx mlcl search "send emails"                        # find a package by capability
npx mlcl docs @molecule/api-emails-mailgun           # read its docs
npx mlcl add @molecule/api-emails-mailgun --inject   # install it and wire it
npx mlcl swap @molecule/api-emails-ses               # move to another vendor later
```

Run `npx mlcl setup` once to give every coding agent on your machine the packages, their docs and the Molecule skills.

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

Every package has a README generated from its source, so an AI agent can wire it correctly in one pass, even on smaller models.

## Tested before it reaches you

Every package is type-checked, linted and tested. `npx mlcl check` runs a project's own type check, lint, build and tests and reports the first errors. A new app starts with unit, integration and E2E tests and an `AGENTS.md` that teaches any coding agent the project's conventions.

## No lock-in

The packages install like any other dependency. A molecule.dev project exports its code, a database dump and your `.env` files at any time, to run anywhere. Deploy with us and pay for the metered AI and infrastructure you use, or self-host everything.

## Repositories

| Repo | What's in it |
| --- | --- |
| [**molecule**](https://github.com/molecule-dev/molecule) | The `@molecule/*` package library. Start here. |
| [**mlcl**](https://github.com/molecule-dev/mlcl) | The `mlcl` CLI and the `molecule-mcp` server, for you and your coding agent. |
| [**how-molecule-works**](https://github.com/molecule-dev/how-molecule-works) | The interactive walkthrough, built and deployed with Molecule itself. |

## Get started

Find a package for what you need with `npx mlcl search <capability>`, set up your coding agents with `npx mlcl setup`, or describe an app at **[molecule.dev](https://www.molecule.dev)**.

<div align="center">

---

Molecule Dev, Inc. · Apache-2.0

</div>
