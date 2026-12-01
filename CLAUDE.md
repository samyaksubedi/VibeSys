# CLAUDE.md

VibeSys: a platform that teaches system design using the user's own vibe-coded app. The user's coding agent analyzes their repo and sends structured JSON to our remote MCP server; we store, render and teach it. We never call LLM APIs ourselves.

- Product context (what & why): @PROJECT_CONTEXT.md
- Tech stack & repo layout (how): @TECH_STACK.md

## Conventions

- TypeScript strict everywhere; pnpm + Turborepo monorepo.
- All agent/API input is validated with Zod schemas from `packages/schemas`. Never duplicate a schema elsewhere — import it.
- MCP tool descriptions and schemas are effectively our prompt: write them carefully.
- Agents send summaries and short snippets (≤ 20 lines) only, never full source.
- Curriculum concept IDs are fixed; reject unknown `concept_id`s.
