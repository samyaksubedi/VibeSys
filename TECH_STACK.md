# VibeSys — Tech Stack (finalized 2026-12-01)

Decision: **TypeScript end-to-end, one pnpm + Turborepo monorepo, one deployable Next.js app for v1.**

## Why TypeScript (not FastAPI)

- **One schema source of truth.** The strict Zod schemas for MCP tool input (`submit_architecture`, `submit_concept`, …) are reused by the API, the DB layer, the web UI and the plugin's hook script. No Pydantic → OpenAPI → TS codegen step.
- **MCP:** the official `@modelcontextprotocol/sdk` (TypeScript) is the reference implementation, including Streamable HTTP transport and OAuth.
- **Auth:** Better Auth can act as the **OAuth authorization server** that MCP clients (Claude Code, Cursor, Codex) log in through, with dynamic client registration. Same user accounts as the web app.
- **One deploy for v1:** UI, REST API and the `/mcp` endpoint all live in the Next.js app. Split the API/MCP out later only if load requires it.

## The stack

| Layer | Choice | Notes |
|---|---|---|
| Language | TypeScript (strict) | Node ≥ 22 |
| Monorepo | pnpm workspaces + Turborepo | |
| Web app + API | Next.js 16 (App Router) | Route handlers for REST API |
| MCP server | `@modelcontextprotocol/sdk`, Streamable HTTP at `/api/mcp` | Stateless; tool schemas from `packages/schemas` |
| Auth | Better Auth | Email + GitHub/Google login; OAuth provider for MCP clients |
| Validation | Zod 4 | Strict schemas; reject unknown keys; fixed curriculum IDs |
| DB | PostgreSQL on Neon | Branching for preview deploys |
| ORM / migrations | Drizzle ORM + drizzle-kit | Schema in `packages/db` (data model = PROJECT_CONTEXT §8) |
| UI | Tailwind CSS + shadcn/ui | |
| Diagrams | React Flow (`@xyflow/react`) + ELK.js auto-layout | We render diagrams; agent only sends components + edges |
| Curriculum content | MDX/JSON in `packages/curriculum` | Versioned in git; seeded into `concepts` table |
| Agent integration | Claude Code plugin (`plugin/`) | `/vibesys add`, `/vibesys sync`, opt-in Stop/post-commit hook with no-LLM diff gate (Node script) |
| Mobile | PWA first | React Native / Expo only if PWA retention is weak |
| Testing | Vitest (unit/schema), Playwright (e2e) | |
| Hosting | Vercel (app) + Neon (DB) | |
| Payments | **Deferred to v2** | Lemon Squeezy or Paddle — must verify Nepal seller support |

## Repo layout

```
vibesys/
├─ apps/
│  └─ web/                Next.js: UI, REST API, /api/mcp endpoint, Better Auth
├─ packages/
│  ├─ schemas/            Zod schemas for MCP tools + API (single source of truth)
│  ├─ db/                 Drizzle schema, migrations, seed
│  └─ curriculum/         Concept lessons (L0–L3), primers, quiz templates
├─ plugin/                Claude Code plugin: commands + hook diff-gate script
├─ PROJECT_CONTEXT.md     Product context (what & why)
└─ TECH_STACK.md          This file (how)
```

## MCP-first vs plugin-first

**Both, MCP is the core.** The remote MCP server is the only write path into VibeSys (works with any agent). The Claude Code plugin is a thin layer on top: slash commands that prompt the agent to call the MCP tools, plus the opt-in hook.

## Still open (not stack decisions)

- `.vibesys.json` committed vs gitignored (leaning: safe to commit, no secrets)
- Payment provider supporting Nepal
- Product name / domain / trademark check
- Free vs Pro split
