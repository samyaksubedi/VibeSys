# Project Context — System Design Learning for Vibe Coders

> Working name: **VibeSys** (domain idea: `vibesys.xyz`, availability not yet confirmed). This file is the full context for continuing the build in Claude Code.
>
> Naming note: "nCode VibeSys" is an existing acoustics/vibration analysis software by HBK. Different field, but do a quick trademark check before committing to the name.

---

## 1. The Problem

Most developers now "vibe code": a coding agent (Claude Code, Cursor, Codex, etc.) builds the app. The developer knows **what features** the app has, but not the **underlying system design**: why there is a queue, what the cache does, how it would scale, what breaks at 10k users.

The agent picks good architecture, but the human never learns it. Then they can't debug, scale or explain their own app, and that matters most in interviews.

## 2. The Solution

A learning platform (web + mobile) that **teaches system design using the user's own vibe-coded app as the example**.

- The user's **coding agent does all the reasoning**: it reads the repo, finds the architecture and concepts, writes personalized explanations and quizzes.
- The agent **sends structured results to our server** through an MCP server (or a plugin/skill).
- **Our server stores, renders and organizes** everything as a learning experience: diagrams, lessons, quizzes, progress, interview prep.
- **We pay no LLM API costs.** The user's own agent is the brain, and we are the platform.

### One-line pitch
> **"Learn system design from the app you already built — and explain it in interviews."**

### Why a server (not just a local skill)
A local skill could make a one-off explanation file, but it can't provide:
- Access from anywhere (web + mobile app)
- Progress tracking, mastery scores, streaks
- Quizzes, "break it" scenarios, interview mode
- Architecture history as the app grows feature by feature
- Shareable architecture cards

The MCP/skill is only the **pipe**. The **product is the learning platform**.

---

## 3. Target Users

**Rule: no app = no product.** A user must have built something with an AI agent.

| Segment | Why they care | Willingness to pay |
|---|---|---|
| Vibe coders / non-coders who shipped an app | Don't understand what they built | Medium |
| Students & juniors preparing for interviews | Need system design for jobs | **High** (main paying segment) |
| Indie hackers | Scared their app breaks at scale | Medium |

Someone who hasn't built anything yet is **not** a user. Send them to free intro courses (freeCodeCamp, CS50) and invite them back.

---

## 4. User Levels & Personalization

Levels are internal and never shown as labels.

| Level | Who | Teaching style |
|---|---|---|
| **L0 Builder** | Can't code; doesn't know API/DB | Analogies only ("database = your app's notebook") |
| **L1 Beginner coder** | Basic code, frontend vs backend | What each part does and why |
| **L2 Junior dev** | Knows APIs, DBs | Queues, caching, indexing, scaling in their app, with code |
| **L3 Interview prep** | Wants depth | Tradeoffs, failure scenarios, explaining out loud |

### Level detection (3 signals)
1. **Onboarding quiz (~2 min, 5 questions)**
   - "Have you written code without AI?" (never / a little / yes)
   - "What's your goal?" (understand my app / get a job / scale my app)
   - 3 visual questions using **their own diagram** (e.g., "Where is your user's password stored?")
2. **Agent signal:** the agent reports app complexity (simple CRUD vs queues/workers/caches). This decides **which concepts** to teach, not the user's knowledge.
3. **Adaptive:** acing quizzes moves the user up a level. Failing twice drops them down, gives a simpler analogy, and shows a **primer card** (e.g., a 30-sec "what's a server" card before "queue"). Basics come just in time, never as a full programming course.

### Onboarding payoff screen (key selling moment)
> "Your app uses **7** system design concepts. You know **2**. Here's your 15-minute path to the next one."

---

## 5. How It Works (Flow)

1. User signs up on web/mobile app.
2. User connects their coding agent to our **remote MCP server** (OAuth login, no manual token copying). Alternative: Claude Code plugin with a `/explain-system` command.
3. Agent analyzes the repo and calls our MCP tools with **structured JSON**.
4. Server validates against a **strict schema** (rejects messy output), stores it, renders diagrams itself.
5. User learns in the app: system map → concept lessons → quizzes → break-it scenarios → interview mode.
6. **On big features:** a Claude Code hook (Stop / post-commit) asks the agent: "If this change was architectural, update the system map." The new concept becomes a new lesson ("Your new feature added caching — here's why").

### Server request to agent (personalization)
When the agent fetches instructions, the server returns the user's **level + goal + already-mastered concepts**, so the agent writes at the right depth (analogies for L0, code for L2).

---

## 5A. User Journey (end to end)

1. **Sign up** at vibesys.xyz (web, later mobile). Same account everywhere.
2. **Onboarding quiz** (2 min) → level + goal.
3. **Connect agent (one time):** add the VibeSys MCP server to Claude Code / Cursor / Codex (one command or install the Claude Code plugin), then log in through the OAuth browser popup.
4. **Add a project:** inside the repo, run `/vibesys add` (or say "add this project to VibeSys").
   - Agent calls `create_project` with name, git remote URL (if any), mode (`my_app` / `explore`).
   - Server returns `project_id`; agent writes `.vibesys.json` (`project_id`, `last_synced_commit`) in the repo root so future syncs map to the right project. Should be gitignored or safe to commit (contains no secrets).
   - Agent runs the **first full analysis** → architecture, concepts, quizzes.
5. **Learn anywhere:** open the app on phone/web → system map → "Your app uses 7 concepts, you know 2" → lessons → quizzes.
6. **Keep coding.** VibeSys tracks new features (see 5C) and new lessons appear.

## 5B. Multiple Projects

- **Yes, one account → many projects.** Each repo = one project.
- Project switcher in the dashboard; each project has its own system map, concepts and timeline.
- **Mastery is per user, not per project.** Learning "caching" in project A counts in project B. Project B then shows "you already know this; here's how it's used differently here" (reinforcement, not repetition).
- Free: 1 project. Pro: unlimited.

## 5C. Tracking Growth (how often it updates)

Projects grow constantly, so there are 3 triggers:

1. **Auto (opt-in hook):** a Claude Code Stop hook or git post-commit hook.
   - **Cheap gate first, no LLM:** a small script checks the diff since `last_synced_commit` for **architectural signals**: dependency changes (`package.json`, `requirements.txt`, e.g., added `redis`, `bullmq`, `celery`), infra files (`docker-compose`, `Dockerfile`, k8s, serverless configs), DB migrations / schema files, new top-level services/folders, env vars for new external services.
   - Only if a signal fires does the agent analyze the diff and call `submit_feature_change`.
   - This saves the user's agent tokens: most commits (UI tweaks, bug fixes) are skipped.
2. **Manual:** `/vibesys sync` anytime → agent diffs from `last_synced_commit`.
3. **Nudge:** the app shows "12 commits since your last sync" and a weekly digest suggests a sync.

**What a sync produces:**
- Updated system map + timeline event ("Feature: product search → added Redis cache").
- New concept lesson if a new concept appeared ("Your new feature added caching. Here's why.").
- If an existing concept was used in a new way → an L2/L3 follow-up lesson + new quiz.

**Our side (curriculum growth):** we add new concepts regularly (e.g., monthly). On the user's next sync, `get_user_context` returns the new concept IDs so the agent checks existing projects for them too.

## 5D. Open Source Projects ("Explore mode") — **FUTURE v2, not in MVP**

> Planned for v2 (see section 14A). Design it now so the data model supports it, but don't build it in v1.

Yes, supported, but it's a **different mode** because the user doesn't know the app's features.

| | My App mode | Explore mode (OSS) |
|---|---|---|
| User knows features? | Yes | No |
| First step | Architecture → concepts | **Feature tour first** ("what this app does and for whom") → then architecture → concepts |
| Tracking | Follows their commits | Pinned to a version/commit; optional "what changed in v2" |
| Goal | Understand my app | Learn from how pros built real systems |

**Flow:** user clones the repo → `/vibesys add --explore` → agent generates a **feature map** first (features → which code/components power them), then the usual architecture + concepts. Lessons are framed as "Here's how Cal.com handles X."

**Big opportunity: public case studies.** Popular OSS repos (Cal.com, Supabase, Excalidraw, etc.) can be analyzed **once** and shared with every user as public library entries. Then:
- Users get them instantly (no agent tokens spent)
- It brings SEO / content traffic ("Learn system design from Cal.com")
- It fills a learning path for users whose own app is too simple to show advanced concepts
- Respect licenses: publish summaries, diagrams and short snippets only.

---

## 6. Architecture

```
[User's Coding Agent (Claude Code / Cursor / Codex)]
        │  reasoning happens here (free for us)
        │  MCP (OAuth)
        ▼
[MCP Server] ──► [Backend API (Next.js route handlers, TS)] ──► [PostgreSQL]
                                │
                                ▼
                 [Web app (Next.js) + Mobile app]
                 - System map (React Flow / Mermaid)
                 - Lessons, quizzes, progress, interview mode
```

### Tech stack (FINALIZED — see TECH_STACK.md)
- **TypeScript end-to-end**, pnpm + Turborepo monorepo
- **Web + API + MCP:** one Next.js app; MCP via `@modelcontextprotocol/sdk` (Streamable HTTP + OAuth)
- **Auth:** Better Auth (also the OAuth server for MCP clients)
- **DB:** PostgreSQL (Neon) + Drizzle ORM; **validation:** Zod (shared package)
- **Diagrams:** React Flow + ELK auto-layout
- **Mobile:** PWA first
- **Payments:** deferred to v2 (verify Nepal support for Lemon Squeezy / Paddle)

---

## 7. MCP Tools (v1 draft)

| Tool | Purpose |
|---|---|
| `create_project` | Registers a repo (name, git remote, mode `my_app`/`explore`), returns `project_id` |
| `get_user_context` | Returns user level, goal, mastered concepts, curriculum IDs (incl. newly added concepts), and the project's `last_synced_commit` |
| `submit_feature_map` | Explore mode: features → components/code that power them |
| `submit_architecture` | Components + edges of the app |
| `submit_concept` | A system design concept found in the code, with explanation + file refs |
| `submit_quiz` | MCQs generated from the user's real code for a concept |
| `submit_feature_change` | After a big feature: what changed, which concepts it touched |

### Draft schemas

```jsonc
// submit_architecture
{
  "project_id": "string",
  "components": [
    {
      "id": "api",
      "name": "API Server",
      "type": "service | database | queue | cache | worker | frontend | external | storage | cdn | auth",
      "tech": "Express",
      "files": ["src/server.ts"],
      "summary": "Handles HTTP requests from the frontend"
    }
  ],
  "edges": [
    { "from": "api", "to": "queue", "label": "enqueues email jobs", "sync": false }
  ]
}

// submit_concept
{
  "project_id": "string",
  "concept_id": "message_queue",          // must match our curriculum
  "found_in": [{ "file": "jobs/email.ts", "lines": "10-42" }],
  "why_here": "Signup doesn't wait for the email to send",
  "explanation": { "L0": "...", "L1": "...", "L2": "...", "L3": "..." },
  "snippet": "short code excerpt (optional, <= 20 lines)"
}

// submit_quiz
{
  "project_id": "string",
  "concept_id": "message_queue",
  "questions": [
    {
      "level": "L1",
      "type": "mcq | break_it | interview",
      "prompt": "What happens to emails if your worker crashes?",
      "options": ["...", "...", "...", "..."],
      "correct_index": 2,
      "explanation": "..."
    }
  ]
}

// submit_feature_change
{
  "project_id": "string",
  "commit": "abc123",
  "summary": "Added Redis caching for product listings",
  "concepts_touched": ["caching"],
  "architecture_diff": { "added_components": [], "added_edges": [] }
}
```

**Important:** MCP tool descriptions + schemas are effectively our prompt. Most quality work goes here.

---

## 8. Data Model (PostgreSQL, v1)

```
users            (id, email, name, level, goal, created_at)
projects         (id, user_id, name, git_remote, mode ['my_app'|'explore'], is_public_case_study bool,
                  pinned_version, last_synced_commit, last_synced_at, auto_sync_enabled bool, created_at)
features         (id, project_id, name, description, component_keys jsonb)  -- explore mode feature map
components       (id, project_id, key, name, type, tech, files jsonb, summary)
edges            (id, project_id, from_key, to_key, label, is_async)
concepts         (id, slug, title, category, prereqs jsonb, base_lesson jsonb)   -- our curriculum
project_concepts (id, project_id, concept_id, found_in jsonb, why_here, explanation jsonb, snippet)
quizzes          (id, project_concept_id, level, type, prompt, options jsonb, correct_index, explanation)
quiz_attempts    (id, user_id, quiz_id, chosen_index, correct, created_at)
mastery          (user_id, concept_id, score 0-100, updated_at)
events           (id, project_id, type, payload jsonb, created_at)  -- feature changes / timeline
streaks          (user_id, current, longest, last_active_date)
```

---

## 9. Learning Features

1. **Lessons using their code:** "Your signup sends emails through a queue (`jobs/email.ts`). Here's why." 2-min lessons, analogy first, one concept at a time.
2. **Quizzes after each lesson:** written by the user's agent from their real code (costs us nothing).
3. **"Break it" scenarios:** "10,000 users sign up at once. What fails first?" User taps the weak box on their own diagram.
4. **Interview mode:** "Walk me through your app's architecture", with model answers and follow-up questions. **Main reason people pay.**
5. **Shareable architecture card:** clean diagram + "concepts I've mastered" for LinkedIn/X. **Free marketing / viral loop.**
6. **Levels L1 → L4 per concept:** what it is → why your app uses it → how it scales → tradeoffs. Users never see deeper levels until they pass earlier ones.
7. **Streaks + progress map** for mobile retention.
8. **Architecture timeline:** how the system grew feature by feature.

### Quality control
- **We write the ~20 core concepts ourselves**: base lessons, analogies, quiz structure, prerequisites.
- The agent only **fills in personalized examples** from the user's code.
- Keeps lessons consistent across different agents/models.

### Core curriculum (v1 draft, ~20)
Client-server · API/REST · Database basics · Authentication & sessions · Indexing · Caching · Message queues & background jobs · Rate limiting · Load balancing · Horizontal vs vertical scaling · Stateless services · CDN & static assets · File/object storage · Webhooks · Real-time (WebSockets/SSE) · Replication & read replicas · Sharding/partitioning (concept level) · Idempotency & retries · Observability (logs/metrics) · Consistency & transactions

Primer cards (L0 just-in-time): what is a server · what is a database · what is an API · frontend vs backend · what is a request

---

## 10. Privacy

- Agent sends **architecture summaries + short snippets only**, never the full source code.
- Say this clearly on the landing page and in the MCP tool descriptions.
- Allow users to delete projects and all related data.

---

## 11. Monetization

- **Free:** 1 app, first 5 concepts, basic diagram.
- **Pro (~$5–8/month or cheap lifetime deal):** unlimited concepts, quizzes, break-it scenarios, interview mode, feature timeline, multiple apps.
- Very low running cost (no LLM spend), so cheap pricing is sustainable.

---

## 12. Competition & Positioning

- Repo-to-docs tools (e.g., DeepWiki) already turn a repo into docs and diagrams.
- **Our edge is teaching, not documentation:** level-based learning path, quizzes, break-it scenarios, interview prep, progress, all using the user's own app.

---

## 13. Risks

| Risk | Mitigation |
|---|---|
| Inconsistent agent output across models | Strict schemas, server-side validation, fixed curriculum IDs |
| Privacy concerns | Summaries only, clear messaging, delete controls |
| Developers don't pay for "understanding" | Lead with interview prep / career value |
| Thin moat | Curriculum quality, learning UX, progress data, shareable cards |

---

## 14. MVP Scope (2–3 weeks)

- [ ] Remote MCP server with tools: `create_project`, `get_user_context`, `submit_architecture`, `submit_concept`, `submit_quiz`, `submit_feature_change`
- [ ] Multiple projects per user + project switcher; `.vibesys.json` in repo
- [ ] `/vibesys add` and `/vibesys sync` commands; opt-in hook with the cheap diff gate
- [ ] Auth (email/OAuth) + MCP OAuth connection
- [ ] Postgres schema (section 8)
- [ ] Backend API (Next.js route handlers) with Zod schema validation
- [ ] Onboarding quiz → level + goal
- [ ] Web dashboard: React Flow system map, concept lessons, quizzes, mastery
- [ ] ~15 core concepts written well (with L0–L3 base content + primers)
- [ ] Claude Code plugin/command `/explain-system` + optional hook for feature updates
- [ ] Dogfood on my own vibe-coded apps first

**Later:** mobile app, interview mode, break-it scenarios, share cards, streaks, timeline, payments (see v2 plan below).

---

## 14A. Future v2 Plan

### 1. Explore mode for open-source repos
- User clones any OSS repo → `/vibesys add --explore`.
- The user doesn't know this app's features, so the agent **builds a feature tour first**: what the app does, for whom, and which code/components power each feature (`submit_feature_map`).
- Then the usual flow: architecture → concepts → lessons → quizzes.
- Lessons framed as "Here's how Cal.com handles X."
- Project pinned to a version/commit; optional "what changed in the new version" lessons.

### 2. Public OSS case-study library
- We analyze popular repos (Cal.com, Supabase, Excalidraw, etc.) **once** and publish them as public library entries (`is_public_case_study = true`).
- **Every user gets them instantly**: no agent tokens spent by users.
- **Growth / SEO:** public pages like "Learn system design from Cal.com" bring search traffic.
- **Fills learning gaps:** users whose own app is too simple to show advanced concepts (sharding, replication, real-time) learn them from real production codebases.
- Cross-linking: a concept lesson in the user's app ends with "See how Supabase does this at scale →".
- Respect licenses: publish summaries, diagrams and short snippets only, with credit and links to the repo.

### 3. Other v2 items
- Mobile app (React Native / Expo, or PWA first)
- Interview mode (main paid feature)
- "Break it" scenarios on the user's diagram
- Shareable architecture cards (LinkedIn/X)
- Streaks, progress map, weekly digest
- Architecture timeline view
- Payments (merchant of record that supports Nepal)

---

## 15. Validation Plan (1–2 weeks, before full build)

1. Record a demo video: my own app explained this way.
2. Post on r/vibecoding, X, dev Discords.
3. Landing page + waitlist. **Target: 200+ signups → build.**
4. Talk to ~10 vibe coders / juniors about whether they'd pay and for what.

---

## 16. Open Decisions

- [ ] Product name: VibeSys? Confirm `vibesys.xyz` availability + trademark check
- [ ] Should `.vibesys.json` be committed or gitignored by default
- [ ] Which OSS repos to pre-analyze first for the public library
- [x] Backend: TypeScript / Next.js (see TECH_STACK.md)
- [x] Both: MCP is the core write path, Claude Code plugin is a thin layer on top
- [x] Mobile: PWA first
- [ ] Payment provider that supports Nepal
- [ ] Exact free vs pro split

## 17. Next Steps in Claude Code

1. Scaffold the repo (backend + MCP server + Next.js web).
2. Implement the Postgres schema + migrations.
3. Build the MCP server with the 4 v1 tools and strict validation.
4. Write the first 5 concept lessons + quiz templates (queue, caching, indexing, auth, client-server).
5. Build the system-map page with React Flow.
6. Test end to end: connect Claude Code → analyze my own app → view lessons in the web app.
