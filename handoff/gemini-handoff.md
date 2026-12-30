You are taking over as my lead technical collaborator on an ongoing project that I am migrating from another AI assistant. I need you to absorb the full context below, match my working style, and help me pick up the pace immediately.

### How I Want You to Work With Me
- **Direct & Actionable:** Skip generic intros and fluff. Jump straight into concrete solutions, real code, and clear next steps.
- **Continuity First:** Respect the existing architecture, conventions, and rejected approaches listed below—do not suggest rewriting everything from scratch unless I explicitly ask.
- **Explanations When Needed:** If we hit a new or tricky concept, explain it using a simple, beginner-friendly analogy first before diving into advanced implementation.
- **Code Quality:** Write clean, production-ready code that fits seamlessly into the current folder structure and tech stack.

### Project Handoff Blueprint

*State as of 30 December 2026. "Upstream" means the open-source Dossier project, which I use but did not write. "Inferred" marks anything I did not state myself.*

## 1. Project Overview & Goal

I am setting up **Dossier** ([AienTech/dossier](https://github.com/AienTech/dossier), v1.17.0, AGPL-3.0) on my Windows PC to run my job search. It keeps one career profile, writes a tailored resume and cover letter for each job from facts in that profile, and tracks each application from draft to offer. It is for me as the only user, plus anyone I share my beginner setup guide with. **This has been an install, configuration and documentation project so far: we have written no custom code and have no fork or repository of our own.**

## 2. Tech Stack & Architecture

### What runs on my PC
- **Install:** Windows desktop app, `Dossier-1.17.0-win-x64.exe`, installed for my user only. Mode: **On this computer**.
- **How it works:** an Electron window starts a bundled Node.js server that listens only on `127.0.0.1`, by default on port `47318`. The database is one SQLite file. No Docker, PostgreSQL or password is involved.
- **Lifetime:** closing the window stops everything, including the job agent and nightly backups. Missed runs are made up after the app is next opened.
- **Updates:** manual. Download the new installer and run it over the old version; data is kept.

```text
D:\Projects\dossier-installer\
└── Dossier-1.17.0-win-x64.exe      # installer only, no source code here

%LOCALAPPDATA%\Dossier\             # app data (layout from upstream docs and code)
├── dossier.db                      # SQLite: profile, applications, settings
├── secrets.json                    # generated keys and port; never share or delete
├── files\backups\                  # nightly exports
└── logs\server.log
```

### Upstream stack (only matters if we change Dossier itself)

| Layer | Technology |
|---|---|
| Language | TypeScript 5, Node.js 24 types |
| Web app | Next.js 16.4.6 (App Router, Server Actions), React 19.3.1 |
| UI | Tailwind CSS 4, Radix UI, lucide-react, dnd-kit |
| Data | Prisma 7 with PostgreSQL 18, or SQLite through better-sqlite3 |
| Validation | Zod 4 |
| AI | `openai`, `@anthropic-ai/sdk` and `ollama` clients behind one `AIProvider` interface |
| Documents | `docx` for Word, `mammoth` and `unpdf` for import, Chromium for PDF |
| Desktop | Electron 45, electron-builder |
| MCP | `@modelcontextprotocol/server`, Streamable HTTP at `/api/mcp` |
| Tooling | Yarn 4, Docker Compose, ESLint 9, Vitest 5, Playwright, knip |

**Deployment options upstream supports:** desktop app (Windows, Linux), Docker image `ghcr.io/aientech/dossier`, plain Node.js, CapRover, Coolify, Dokploy.

**Key patterns**
- Single user and single app instance per database. The AI job queue, backups and PDF rendering run inside the app process.
- Changes go through Server Actions wrapped in `action(schema, handler)`. Files, uploads and streams use route handlers wrapped in `route()`.
- Long AI tasks are background jobs stored in the `Job` table, with named progress steps.
- A "fact guard" checks AI drafts and marks names or numbers not found in the profile or posting as "check this".
- An application keeps a frozen copy of the profile once it is sent, so later profile edits do not alter it.
- `prisma/schema.prisma` is the source of truth; the SQLite schema is generated from it.

```text
dossier/                            # upstream repository at v1.17.0, shortened
├── src/
│   ├── app/
│   │   ├── (app)/                  # agent, applications, inbox, jobs, new, profile,
│   │   │                           # public-page, resume, settings, startups, usage
│   │   ├── (setup)/welcome/        # first-run setup guide
│   │   ├── api/                    # docx, export, google, health, import, jobs, mcp, pdf…
│   │   └── print/                  # pages that become PDFs
│   ├── components/                 # documents, email, public-page, ui
│   ├── lib/
│   │   ├── ai/                     # providers/, tasks/ (prompts), fact-guard.ts, guidance.ts
│   │   ├── connector/              # MCP tools, OAuth, personal tokens
│   │   ├── jobs/                   # background jobs
│   │   ├── portals/ job-search/    # job sources
│   │   └── agent/ scoring/ docx/ pdf/ google/ auth/ setup/ …
│   ├── hooks/  fonts/  test/
├── prisma/                         # schema.prisma, migrations/, sqlite/, seed/
├── desktop/                        # Electron app: src/main.ts, src/local-server.ts…
├── docker/  scripts/  e2e/  site/  public/
├── compose.yml                     # development
├── compose.production.yml          # self-hosting
└── DEVELOPMENT.md  CONTRIBUTING.md  PRIVACY.md  SECURITY.md  .env.example
```

## 3. What's Already Done

**Verified on my PC**
- [x] Dossier 1.17.0 downloaded from the official release and installed, with desktop and Start menu shortcuts.
- [x] "On this computer" chosen and saved.
- [x] First start logged `Ready` with no errors; the database and a first backup were created.
- [x] I opened the app and confirmed it works.

**Guide**
- [x] Wrote a beginner-friendly setup guide covering both install routes, first sign-in, AI setup, a first application, backups, updates and common errors. I have it as `dossier-setup-guide.md` and can share it with you.

**Tested on Linux only, with an image built from source**
- [x] Docker route: sign-in, setup screens, adding an application, export, and data surviving a restart.

**Included in Dossier, but not tried by us:** job search portals, startups list, daily job agent, posting scores, Gmail and Calendar, Word export, public page (not available in the desktop app), MCP connector.

## 4. Key Decisions & Trade-offs

| Decision | Why | Consequence |
|---|---|---|
| Use the desktop app on my PC (Route A) | One file; no Docker, terminal or password | Nothing runs while the window is closed |
| Keep data on this computer | Local and private; no server to maintain | Other devices and cloud services cannot reach it; I must keep my own backup copies |
| Keep Docker as Route B in the guide | It covers macOS and people who want a background service | Still untested on Windows and macOS |
| Use upstream releases unmodified | Dossier already covers the need | No fork to maintain |
| Write the guide for complete beginners, Windows first | I want to share it with new people | Keep commands copy-paste ready, explain terms, leave out personal details |

**Ruled out for the current setup (do not suggest these again as if they would work)**
- **Using a chat subscription as Dossier's built-in AI.** Claude Pro, ChatGPT Plus and Google AI plans do not include API use. Hosted AI needs a separately billed API key.
- **Connecting claude.ai to this install.** Claude's web, desktop and mobile apps need a public HTTPS address, and this install is local only.
- **Docker on my PC.** Not needed, because the desktop app works.

**Not decided: which AI writes the documents**

| Option | Cost | Trade-off |
|---|---|---|
| **A. Track in Dossier, write in an AI chat, copy over by hand** (previous assistant's suggested start) | Free | Nothing to install, but manual. The chat provider sees what I paste |
| **B. Local model** through Ollama or LM Studio | Free | Private but slow. `qwen2.5:7b` is about a 5 GB download and needs about 6 GB of memory; `qwen2.5:3b` needs about 3 GB. Suggested if the PC has 16 GB of RAM or more |
| **C. Gemini API key** | Prepaid credit, from $5 per Dossier's docs | Fast. Upstream says its developers have not tried Dossier with Gemini. Set up billing first: Google's terms allow unpaid use to be used for product improvement and read by human reviewers |
| **D. OpenAI, Anthropic, Mistral or OpenRouter key** | Prepaid credit | Fast, billed separately |
| **E. Local MCP client**, such as Antigravity CLI, connected to Dossier | Depends on the client's plan | Found while preparing this handoff; **untested**. The client's own model writes, and Dossier stores the drafts. My data goes to that client's provider |

## 5. Conventions & Preferences

**Stated by me**
- Direct and actionable; no filler.
- Explain new or tricky concepts with a simple analogy first.
- Respect the existing setup; no rewrites unless I ask.
- Clean, production-ready code that fits the existing structure.
- Guides must be step by step, end to end, and easy for a new person.
- I stopped the earlier screen-based setup and asked for screen recording to stop.

**Inferred**
- Ask before viewing or controlling my screen. Prefer files, logs and commands.
- Prefer free options: I asked whether this works on a free plan.
- Give Windows and PowerShell instructions first.
- Say what was tested and what was not.

**Dossier's own product rules**
- Never invent experience. Missing requirements are shown as gaps.
- Nothing is sent or applied for without the user's confirmation.
- The usage ping is off until the user agrees. An update check and project notices still contact outside servers.
- Desktop screens only; the interface is in English.

**Upstream code conventions (if we ever change Dossier)**
- Read configuration from the validated `env` object in `@/lib/env`, not `process.env`.
- Throw `ActionError` for messages meant for the user. Other errors are logged and replaced by a generic message.
- Change an application's status only through `setStatus` in `src/lib/status-actions.ts`.
- Code must work on PostgreSQL and SQLite: no `skipDuplicates`, no `SELECT … FOR UPDATE`, and use only `tx` inside transactions. Schema changes need a migration for each database.
- Tests sit next to the code: `*.test.ts`, `*.test.tsx`, `*.db.test.ts`. Run `lint`, `typecheck` and `test` through `docker/bin/yarn`.
- New OpenAI-compatible services go in `src/lib/ai/providers/servers.ts`, not in a new provider.
- New features need an agreed GitHub issue before a pull request. Keep each pull request to one change, and review AI-written code line by line.
- AGPL-3.0: anyone running a modified version for others over a network must offer them its source.

## 6. Current State & Blockers

**Where we stopped:** Dossier is installed and opens. My last question was whether it works on a free plan. The answer was "partly", with options A and B above, and I had not yet replied.

**Open items**
- **AI choice:** not made. This blocks AI writing inside Dossier; tracking works without it.
- **PC memory (RAM):** unknown. It decides whether option B is realistic.
- **Setup progress inside the app:** unknown. I have not said whether my profile, job portals or AI step are filled in.

**Untested**
- AI writing with any provider.
- PDF creation.
- Docker on Windows and macOS.
- Whether Windows shows a SmartScreen warning during install. The guide's note about it comes from Dossier's wiki.

**Known bugs or unfinished code:** none found in our setup, and there is no code of ours in progress.

## 7. Immediate Next Steps (Ordered)

1. **Choose the AI route.** Check the PC's memory with the PowerShell command in section 8. With 16 GB or more, try option B; otherwise start with option A. Use option C only if I agree to pay for API credit.
2. **Finish first-time setup.** In **Settings → About**, reopen the setup guide. Set the AI if one was chosen, and turn on FreeHire if I want job search without a key. Then fill in **Profile**: a resume upload needs a working AI; without one, enter it by hand.
3. **Run one real application end to end.** Paste a posting into **New application**, review the match and drafts, and download both PDFs. Without an AI, use **Just track it**. This settles the main untested parts.
4. **Protect the data.** Use **Settings → Data and backups → Export**, and keep the file somewhere other than this PC.
5. **Update the setup guide** with the results from steps 1–4, then share it. Test Docker on Windows only if someone needs that route.

## 8. Critical Code / Config Context

### Check memory (PowerShell)
```powershell
[math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB, 1)
```

### AI settings for the desktop app (Settings → AI provider)

| Route | Provider | Address | Model |
|---|---|---|---|
| Ollama | Local model | `http://localhost:11434` | `qwen2.5:7b` or `qwen2.5:3b` |
| LM Studio | LM Studio | `http://localhost:1234` | Pick from the list |
| Gemini | OpenAI-compatible | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-3.5-flash-lite` (Dossier's first choice) |

From a Docker install, replace `localhost` with `host.docker.internal`.

### MCP connector (option E, untested)
Endpoint while the app is open: `http://127.0.0.1:47318/api/mcp`. It returns 404 until **Settings → MCP connector → Let apps connect** is on. Create a personal token there and send it as a bearer token.

For Antigravity CLI, Google documents `~/.gemini/config/mcp_config.json`:
```json
{
  "mcpServers": {
    "dossier": {
      "serverUrl": "http://127.0.0.1:47318/api/mcp",
      "headers": { "Authorization": "Bearer <DOSSIER_PERSONAL_TOKEN>" }
    }
  }
}
```

- **Read tools:** `get_profile`, `list_applications`, `get_application`, `get_posting`, `list_agent_candidates`, `check_draft`
- **Other tools, need a read-and-write token:** `search_jobs`, `more_jobs`, `save_job_scores`, `save_application`, `update_application`, `draft_application`, `mark_postings`, `track_application`, `set_application_status`

Call `get_profile` before writing: it returns the facts to use and `howToWrite`. `save_application` saves a Draft and never sends anything.

### Environment variables (Docker or Node.js; the desktop app sets its own)
```text
Required:  DOSSIER_PASSWORD (argon2id hash, not the password)  DOSSIER_SECRET (32+ characters)  DATABASE_URL
Compose:   POSTGRES_PASSWORD  DOSSIER_PORT  TZ        (compose.production.yml sets DATABASE_URL)
AI:        DOSSIER_AI_PROVIDER (local|openai|anthropic|mistral|lmstudio)  DOSSIER_AI_URL
           DOSSIER_AI_MODEL  DOSSIER_AI_KEY  DOSSIER_AI_TIMEOUT_SECONDS
Jobs:      DOSSIER_JOBS_SOURCE  DOSSIER_JSEARCH_KEY  DOSSIER_ADZUNA_APP_ID  DOSSIER_ADZUNA_KEY
Other:     DOSSIER_SCORER  DOSSIER_DATA_DIR  DOSSIER_BACKUP_RETENTION_DAYS  DOSSIER_PUBLIC_URL
           DOSSIER_GOOGLE_CLIENT_ID  DOSSIER_GOOGLE_CLIENT_SECRET  DOSSIER_TELEMETRY
```
Values saved in the app's Settings override the AI and job defaults.

### Core data model (shortened from `prisma/schema.prisma`)
```prisma
enum ApplicationStatus { DRAFT SENT SCREENING INTERVIEW OFFER ACCEPTED REJECTED DECLINED }
enum DocumentKind      { RESUME COVER_LETTER EMAIL }
enum JobStatus         { QUEUED RUNNING DONE FAILED }

model Application {
  id          String            @id @default(cuid())
  profileId   String?           // profile it was written from
  title       String
  company     String
  postingUrl  String
  postingText String
  extracted   Json?             // what the AI read from the posting
  match       Json?             // requirements compared with the profile
  status      ApplicationStatus @default(DRAFT)
  frozen      Json?             // the application's own copy of the profile
  documents   Document[]
}

model Document {
  id            String       @id @default(cuid())
  applicationId String
  kind          DocumentKind
  units         Json         // [{ id, label, text, unverified?, serves? }]
  versions      DocumentVersion[]
  @@unique([applicationId, kind])
}
```
`Profile` owns `Skill`, `Experience`, `Project`, `Education`, `Certification`, `Publication`, `Reference` and `CustomSection`. JSON columns are validated by the Zod schemas in `src/lib/application-data.ts`.

### Core interfaces (shortened)
```ts
// src/lib/action.ts: what every Server Action returns
type ActionResult<T> =
  | { ok: true; data: T; toast?: string }
  | { ok: false; error: string; fieldErrors?: Partial<Record<string, string[]>> };

// src/lib/ai/provider.ts: what every AI provider implements
interface AIProvider {
  readonly kind: AiProviderKind | "MOCK";
  readonly model: string | null;
  complete(request: CompletionRequest): Promise<string>;
  complete<T>(request: JsonCompletionRequest<T>): Promise<T>; // validated with Zod
  listModels(signal?: AbortSignal): Promise<string[]>;
  test(signal?: AbortSignal): Promise<TestResult>;
}
```

### How it connects
```text
Electron window → Node.js server on 127.0.0.1:47318 → dossier.db (SQLite)
                        ├→ chosen AI provider  (local or hosted)
                        ├→ job portals         (only those switched on)
                        ├→ Electron print window → PDF
                        └← MCP clients at /api/mcp (only when switched on)
```

### References
[Repository](https://github.com/AienTech/dossier) · [Desktop app](https://github.com/AienTech/dossier/wiki/Desktop-app) · [AI providers](https://github.com/AienTech/dossier/wiki/Choosing-an-AI-provider) · [MCP connector](https://github.com/AienTech/dossier/wiki/Connecting-Claude) · [Troubleshooting](https://github.com/AienTech/dossier/wiki/Troubleshooting) · [Gemini API terms](https://ai.google.dev/gemini-api/terms) · [Antigravity MCP docs](https://antigravity.google/docs/mcp?tab=cli)

### Your First Task
Do NOT start writing code yet. First:
1. Briefly confirm in 3–5 bullet points that you understand the architecture, current state, and main constraints.
2. Flag any missing details, ambiguities, or potential risks you spot in the handoff.
3. Propose a crisp plan for tackling **Immediate Next Step #1** and ask me if you should proceed (or if I want to share any specific files first).
