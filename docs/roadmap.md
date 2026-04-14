# CrossPost — Roadmap & Backlog

**Last updated:** 2026-04-14
**Product Owner:** Nico
**Status:** MVP in progress

---

## Execution Roadmap

```
Sprint 1        Sprint 2          Sprint 3           Sprint 4             Sprint 5          Sprint 6
"Skeleton"  --> "Auth & Shell" --> "Connect"     --> "Adapters"       --> "Automation"  --> "Ship It"
T-001,002       T-003,006         T-008,010          T-009,011            T-014,015         T-019
T-004,005       T-007             T-018              T-012,013,017        T-016,021         T-020,022
```

---

## Epics

### E1 — Project Infrastructure
> Scaffold, database, queue, environment config — the technical foundation everything else builds on.

| Task | Title | Sprint |
|------|-------|--------|
| T-001 | Scaffold Next.js project | Sprint 1 |
| T-002 | Setup SQLite + Drizzle | Sprint 1 |
| T-005 | Setup Redis + BullMQ | Sprint 1 |
| T-018 | Environment + secrets management | Sprint 3 |

### E2 — Auth & User Management
> User signup/login and the app shell (sidebar, layout, navigation).

| Task | Title | Sprint |
|------|-------|--------|
| T-003 | Setup NextAuth.js credentials | Sprint 2 |
| T-006 | Base UI layout + navigation | Sprint 2 |

### E3 — Platform Connections
> Adapter interfaces, accounts CRUD, and OAuth flows for TikTok + YouTube.

| Task | Title | Sprint |
|------|-------|--------|
| T-004 | Define adapter interfaces + types | Sprint 1 |
| T-007 | Platform accounts CRUD + UI | Sprint 2 |
| T-008 | TikTok OAuth flow | Sprint 3 |
| T-010 | YouTube OAuth flow | Sprint 3 |

### E4 — Content Adapters
> The actual platform integrations — reading TikTok catalog, uploading to YouTube.

| Task | Title | Sprint |
|------|-------|--------|
| T-009 | TikTok source adapter | Sprint 4 |
| T-011 | YouTube destination adapter | Sprint 4 |

### E5 — Pipeline Engine
> Pipeline CRUD, scheduling, the publish worker — the heart of the product.

| Task | Title | Sprint |
|------|-------|--------|
| T-012 | Pipeline creation UI + API | Sprint 4 |
| T-013 | Pipeline detail page + controls | Sprint 4 |
| T-014 | Pipeline scheduler worker | Sprint 5 |
| T-015 | Publish worker (cross-post) | Sprint 5 |
| T-017 | Pipelines list page | Sprint 4 |

### E6 — Monitoring & Dashboard
> Dashboard overview and error handling — visibility on what's happening.

| Task | Title | Sprint |
|------|-------|--------|
| T-016 | Dashboard page | Sprint 5 |
| T-021 | Error handling + alerting | Sprint 5 |

### E7 — Launch & Validation
> Deploy to production, first real pipeline, bugfixes.

| Task | Title | Sprint |
|------|-------|--------|
| T-019 | Deploy to Hetzner | Sprint 6 |
| T-020 | E2E test — first real pipeline | Sprint 6 |
| T-022 | Polish + bugfixes | Sprint 6 |

---

## Sprints

### Sprint 1 — "Skeleton"
> **Goal:** Running app with DB, queue infra, and typed adapter contracts. Zero features, but the entire technical foundation is ready.
>
> **Parallelism:** T-001 first, then T-002 + T-004 + T-005 in parallel.

| Task | Epic | Title | Depends On |
|------|------|-------|------------|
| T-001 | E1 | Scaffold Next.js project | — |
| T-002 | E1 | Setup SQLite + Drizzle | T-001 |
| T-004 | E3 | Define adapter interfaces + types | T-001 |
| T-005 | E1 | Setup Redis + BullMQ | T-001 |

**Sprint done when:** `npm run dev` runs, DB migrated with 4 tables, Redis connected, adapter types compile.

---

### Sprint 2 — "Auth & Shell"
> **Goal:** A user can sign up, log in, see the app shell with navigation, and view the (empty) accounts page.
>
> **Parallelism:** Sequential — T-003 → T-006 → T-007.

| Task | Epic | Title | Depends On |
|------|------|-------|------------|
| T-003 | E2 | Setup NextAuth.js credentials | T-002 |
| T-006 | E2 | Base UI layout + navigation | T-001, T-003 |
| T-007 | E3 | Platform accounts CRUD + UI | T-002, T-003, T-006 |

**Sprint done when:** User can signup, login, see sidebar, navigate to /accounts (empty state).

---

### Sprint 3 — "Connect Platforms"
> **Goal:** User can connect TikTok + YouTube accounts via OAuth. Tokens stored and refreshable. Env config clean.
>
> **Parallelism:** T-008 + T-010 in parallel. T-018 after both.

| Task | Epic | Title | Depends On |
|------|------|-------|------------|
| T-008 | E3 | TikTok OAuth flow | T-007 |
| T-010 | E3 | YouTube OAuth flow | T-007 |
| T-018 | E1 | Environment + secrets management | T-008, T-010 |

**Sprint done when:** Both TikTok and YouTube accounts connected and visible in /accounts. .env.example documented.

**Requires manual setup before sprint starts:**
- Register TikTok app at developers.tiktok.com
- Create Google Cloud project + enable YouTube Data API v3
- Get client IDs/secrets for both

---

### Sprint 4 — "Adapters & Pipeline"
> **Goal:** Real platform adapters work + user can create and view pipelines. Not yet automated — no worker.
>
> **Parallelism:** T-009 + T-011 in parallel. Then T-012 → T-013 + T-017 in parallel.

| Task | Epic | Title | Depends On |
|------|------|-------|------------|
| T-009 | E4 | TikTok source adapter | T-004, T-008 |
| T-011 | E4 | YouTube destination adapter | T-004, T-010 |
| T-012 | E5 | Pipeline creation UI + API | T-007, T-008, T-010 |
| T-013 | E5 | Pipeline detail page + controls | T-012 |
| T-017 | E5 | Pipelines list page | T-012, T-013 |

**Sprint done when:** Can manually trigger: fetch TikTok catalog, download 1 video, upload to YouTube. Pipeline CRUD fully working in UI.

---

### Sprint 5 — "Automation"
> **Goal:** Pipelines run autonomously. Activate a pipeline and videos publish on schedule. Dashboard shows everything. Errors handled gracefully.
>
> **This is the "it works" sprint.**
>
> **Parallelism:** T-014 → T-015 sequential. Then T-016 + T-021 in parallel.

| Task | Epic | Title | Depends On |
|------|------|-------|------------|
| T-014 | E5 | Pipeline scheduler worker | T-005, T-012 |
| T-015 | E5 | Publish worker (cross-post) | T-009, T-011, T-014 |
| T-016 | E6 | Dashboard page | T-013, T-015 |
| T-021 | E6 | Error handling + alerting | T-015, T-016 |

**Sprint done when:** Activate a pipeline → videos publish automatically at configured frequency → dashboard shows progress → errors pause the pipeline.

---

### Sprint 6 — "Ship It"
> **Goal:** Live on Hetzner, first real TikTok→YouTube pipeline tested with real content, bugs fixed, stable 48h.
>
> **Parallelism:** Sequential — T-019 → T-020 → T-022.

| Task | Epic | Title | Depends On |
|------|------|-------|------------|
| T-019 | E7 | Deploy to Hetzner | T-018 |
| T-020 | E7 | E2E test — first real pipeline | T-019 |
| T-022 | E7 | Polish + bugfixes | T-020 |

**Sprint done when:** Wife's TikTok content is publishing to YouTube on autopilot. App stable for 48h.

---

## Progress Tracker

| Sprint | Status | Tasks Done | Tasks Total |
|--------|--------|------------|-------------|
| Sprint 1 — Skeleton | Not Started | 0 | 4 |
| Sprint 2 — Auth & Shell | Not Started | 0 | 3 |
| Sprint 3 — Connect Platforms | Not Started | 0 | 3 |
| Sprint 4 — Adapters & Pipeline | Not Started | 0 | 5 |
| Sprint 5 — Automation | Not Started | 0 | 4 |
| Sprint 6 — Ship It | Not Started | 0 | 3 |
| **Total** | | **0** | **22** |

---

## Detailed Task Descriptions

### Phase 0 — Foundation

> Goal: A running Next.js app with auth, database, and the adapter interfaces defined. No platform integrations yet, but the skeleton is ready to plug them in.

---

### T-001: Scaffold Next.js project

**User Story:** As a developer, I need a clean Next.js 16 project with Tailwind v4 and shadcn/ui so I can start building the UI and API.

**Description:** Initialize the Next.js project with App Router, TypeScript, Tailwind CSS v4, and shadcn/ui. Configure `next.config.ts` for `better-sqlite3` external package. Add base layout with sidebar navigation placeholder.

**Context:** Standard setup. Use `npx create-next-app@latest` then add shadcn. Port 3333 preferred (3000 often busy on this machine).

**Dependencies:** None (first task)

**Acceptance Criteria:**
- [ ] `npm run dev` starts on port 3333 without errors
- [ ] Tailwind styles render correctly
- [ ] shadcn/ui installed with at least `button`, `card`, `input` components
- [ ] TypeScript strict mode enabled
- [ ] App Router structure in `src/app/`

**Reject Criteria:**
- Pages Router instead of App Router
- Tailwind v3 instead of v4
- Missing TypeScript configuration

**Proof:** Screenshot of running dev server + `package.json` dependencies list

---

### T-002: Setup SQLite database with Drizzle ORM

**User Story:** As a developer, I need a persistent database to store users, platform accounts, pipelines, and publish logs.

**Description:** Install Drizzle ORM + better-sqlite3. Create the schema file with all 4 tables from the design spec (users, platform_accounts, pipelines, publish_log). Generate and run the initial migration. Configure WAL mode and foreign keys.

**Context:** Database file at `./data/crosspost.db`. Schema must match the design spec section 6. Use cuid2 for IDs. Store tokens as text (encryption comes later). All timestamps as unix integers.

**Dependencies:** T-001

**Acceptance Criteria:**
- [ ] Schema file at `src/db/schema.ts` with all 4 tables
- [ ] `src/db/index.ts` exports a configured Drizzle client
- [ ] Migration generated in `drizzle/` directory
- [ ] Database created at `data/crosspost.db` with WAL mode
- [ ] Foreign keys enforced
- [ ] `drizzle.config.ts` present and working

**Reject Criteria:**
- Missing any of the 4 tables
- Schema doesn't match the spec (wrong column names/types)
- No migration files generated

**Proof:** Run `npx drizzle-kit push` successfully + show schema file

---

### T-003: Setup NextAuth.js with credentials provider

**User Story:** As a user, I want to sign up and log in with email/password so I can access my dashboard.

**Description:** Install NextAuth.js v5 (Auth.js). Configure credentials provider with email/password. Store users in SQLite via the Drizzle adapter. Add sign-up API route. Create login/signup pages. Protect all routes except landing page.

**Context:** MVP auth — no magic link, no social login for user accounts (social OAuth is only for platform connections). Hash passwords with bcrypt. Session stored in JWT (simpler than DB sessions for MVP).

**Dependencies:** T-002

**Acceptance Criteria:**
- [ ] `/auth/login` page with email + password form
- [ ] `/auth/signup` page that creates a user in the DB
- [ ] Successful login redirects to `/dashboard`
- [ ] All `/dashboard/*`, `/pipelines/*`, `/accounts/*` routes are protected
- [ ] Unauthenticated users redirected to `/auth/login`
- [ ] Password hashed in DB (not plaintext)
- [ ] Session persists across page refreshes

**Reject Criteria:**
- Plaintext passwords in database
- No route protection (anyone can access dashboard)
- Auth flow requires third-party service (should work offline)

**Proof:** Screenshot of login page + DB query showing hashed password + redirect behavior

---

### T-004: Define adapter interfaces and types

**User Story:** As a developer, I need typed interfaces for source and destination adapters so I can implement platform connectors with a consistent contract.

**Description:** Create TypeScript interfaces for `SourceAdapter`, `DestinationAdapter`, `SourcePost`, `MediaFile`, `PostMetadata`, `PublishResult` as defined in the design spec section 7. Create a registry pattern so adapters are looked up by platform name.

**Context:** This is pure types + structure — no implementation of any actual platform yet. The adapter registry will map platform names ("tiktok", "youtube") to their adapter instances. Create placeholder stubs that throw "not implemented".

**Dependencies:** T-001

**Acceptance Criteria:**
- [ ] `src/lib/adapters/types.ts` with all interfaces from spec
- [ ] `src/lib/adapters/registry.ts` with `getSourceAdapter(platform)` and `getDestinationAdapter(platform)`
- [ ] Stub adapters for TikTok (source) and YouTube (destination) that throw NotImplementedError
- [ ] TypeScript compiles with no errors

**Reject Criteria:**
- Interfaces don't match the design spec
- No registry/lookup mechanism
- Actual API calls in this task (stubs only)

**Proof:** TypeScript compilation output + show interface file

---

### T-005: Setup Redis + BullMQ queue infrastructure

**User Story:** As a developer, I need a job queue to schedule and process publish jobs reliably with retry logic.

**Description:** Install BullMQ + ioredis. Create queue configuration with two queues: `pipeline-scheduler` (recurring, checks every minute) and `publish` (individual publish jobs). Setup worker boilerplate. Configure retry (3 attempts, exponential backoff). Add a health check endpoint for the queue.

**Context:** Redis must be running. For local dev, use Docker: `docker run -d --name crosspost-redis -p 6379:6379 redis:alpine`. On Hetzner, Redis is likely already available or easily installed. The worker will be started alongside Next.js via `instrumentation.ts` or a separate process.

**Dependencies:** T-001

**Acceptance Criteria:**
- [ ] `src/lib/queue/config.ts` with Redis connection and queue definitions
- [ ] `src/lib/queue/publisher.ts` — function to enqueue a publish job
- [ ] `src/lib/queue/worker.ts` — worker skeleton that logs received jobs
- [ ] `src/lib/queue/scheduler.ts` — recurring job that runs every minute
- [ ] Retry config: 3 attempts, exponential backoff (1min, 5min, 15min)
- [ ] `/api/health` endpoint returns queue connection status
- [ ] Docker compose or script to start Redis locally

**Reject Criteria:**
- No retry configuration
- Worker processes jobs but doesn't log/track results
- Redis connection hardcoded (should use env var)

**Proof:** Start worker, enqueue a test job, show it being processed in logs + retry on failure

---

### T-006: Create base UI layout and navigation

**User Story:** As a user, I want a clean navigation sidebar so I can move between dashboard, pipelines, and accounts pages.

**Description:** Create the app shell with a sidebar containing: Dashboard, Pipelines, Accounts, and a user menu with logout. All pages show a placeholder "Coming soon" content. Responsive: sidebar collapses on mobile.

**Context:** Use shadcn/ui sidebar component if available, otherwise build a simple one. Dark mode not required for MVP. Keep it minimal — the UI is for setup and monitoring, not content curation.

**Dependencies:** T-001, T-003

**Acceptance Criteria:**
- [ ] Sidebar with navigation links: Dashboard, Pipelines, Accounts
- [ ] User name/email shown in sidebar footer with logout button
- [ ] Active page highlighted in sidebar
- [ ] Placeholder pages at `/dashboard`, `/pipelines`, `/accounts`
- [ ] Responsive: sidebar collapses on mobile with hamburger menu
- [ ] Logout actually logs out and redirects to login

**Reject Criteria:**
- No mobile responsiveness
- Broken navigation links
- Logout doesn't clear session

**Proof:** Screenshot of desktop layout + mobile layout + navigation between pages

---

### T-007: Platform accounts CRUD + UI

**User Story:** As a user, I want to see my connected platform accounts and manage them from a dedicated page.

**Description:** Build the `/accounts` page that lists all connected platform accounts for the current user. Show platform icon, handle, role (source/destination), connection status. Add "Connect Account" button (placeholder for now — actual OAuth comes in Phase 1). Add disconnect functionality.

**Context:** No actual OAuth yet. This task builds the UI and API routes (`/api/accounts` GET/POST/DELETE). The "Connect" button will be wired to OAuth in T-008/T-010. For now, display an empty state with a message.

**Dependencies:** T-002, T-003, T-006

**Acceptance Criteria:**
- [ ] `/accounts` page shows list of connected accounts (or empty state)
- [ ] Each account shows: platform icon/name, @handle, role badge, connected date
- [ ] "Connect Account" button present (can be non-functional placeholder)
- [ ] Disconnect button removes account from DB and UI
- [ ] API routes: `GET /api/accounts`, `DELETE /api/accounts/[id]`
- [ ] Only shows accounts for the logged-in user

**Reject Criteria:**
- Shows accounts from other users
- No empty state (blank page when no accounts)
- Delete doesn't actually remove from database

**Proof:** Screenshot of accounts page (empty state + with mock data) + API response

---

## Phase 1 — Core Pipeline

> Goal: TikTok connected as source, YouTube connected as destination, pipelines can be created and the worker actually publishes videos on schedule.

---

### T-008: TikTok OAuth flow

**User Story:** As a user, I want to connect my TikTok account so the system can read my video catalog.

**Description:** Implement the TikTok OAuth 2.0 flow. Register app at developers.tiktok.com. Create `/api/auth/tiktok/connect` (redirect to TikTok) and `/api/auth/tiktok/callback` (exchange code for tokens). Store access_token, refresh_token, and user info in platform_accounts table.

**Context:** TikTok Display API v2 OAuth. Scopes: `user.info.basic`, `video.list`. The callback URL must be registered in TikTok's developer portal. Token lifetime is 24h, refresh token provided. Store the TikTok `open_id` as `platformUserId`.

**Pre-requisites (manual, before this task):**
- Register app at developers.tiktok.com
- Configure redirect URI
- Get client_key and client_secret
- Add to `.env.local`

**Dependencies:** T-007

**Acceptance Criteria:**
- [ ] "Connect TikTok" button on `/accounts` page initiates OAuth
- [ ] User redirected to TikTok, grants permission, redirected back
- [ ] Callback stores tokens + user info in platform_accounts
- [ ] Account appears in `/accounts` list with TikTok icon + handle
- [ ] Token refresh function implemented for expired tokens
- [ ] Error handling: user denies permission → graceful redirect with message

**Reject Criteria:**
- Tokens stored in plaintext in client-side code
- No error handling on callback
- Missing refresh token logic

**Proof:** Screen recording of full OAuth flow: click Connect → TikTok auth → redirect back → account visible

---

### T-009: TikTok source adapter implementation

**User Story:** As the system, I need to fetch the video catalog from a connected TikTok account and download individual videos.

**Description:** Implement `TikTokSourceAdapter` with `fetchCatalog()` using TikTok Display API v2 (`/v2/video/list/`) and `downloadMedia()` using yt-dlp. Catalog returns paginated list sorted chronologically (oldest first). Download happens just-in-time.

**Context:** 
- Display API returns metadata but NOT video files → use for catalog listing
- yt-dlp downloads the actual video file → use for media download
- yt-dlp needs `curl_cffi` installed on the server + cookies may be needed
- Fallback: if Display API is not approved yet, use `yt-dlp --dump-json` for metadata too
- Videos come with TikTok watermark (acceptable for MVP)

**Dependencies:** T-004, T-008

**Acceptance Criteria:**
- [ ] `src/lib/adapters/tiktok-source.ts` implements `SourceAdapter`
- [ ] `fetchCatalog()` returns paginated posts with description, hashtags, date, mediaType
- [ ] `downloadMedia()` returns video Buffer via yt-dlp subprocess
- [ ] Pagination works: can fetch all ~200 videos across multiple calls
- [ ] Chronological order (oldest first)
- [ ] Starting point: if cursor provided, starts from that position
- [ ] Fallback to yt-dlp for metadata if Display API unavailable

**Reject Criteria:**
- Downloads all videos at once (should be one at a time, just-in-time)
- No pagination support
- Crashes on yt-dlp failure (should return error gracefully)

**Proof:** Console output showing catalog fetch (list of 10+ videos with metadata) + single video download

---

### T-010: YouTube OAuth flow

**User Story:** As a user, I want to connect my YouTube account so the system can upload videos to it.

**Description:** Implement Google/YouTube OAuth 2.0 flow. Create `/api/auth/youtube/connect` and `/api/auth/youtube/callback`. Use `googleapis` package. Scope: `youtube.upload`. Store tokens in platform_accounts.

**Context:**
- Google Cloud Console: create project, enable YouTube Data API v3
- OAuth consent screen must be set to "Production" for non-expiring refresh tokens
- In "Testing" mode, refresh tokens expire after 7 days
- `access_type=offline` + `prompt=consent` required to get refresh token
- Store channel name as handle, channel ID as platformUserId

**Pre-requisites (manual):**
- Create Google Cloud project
- Enable YouTube Data API v3
- Configure OAuth consent screen
- Create OAuth credentials (Web Application)
- Add redirect URI
- Add client_id + client_secret to `.env.local`

**Dependencies:** T-007

**Acceptance Criteria:**
- [ ] "Connect YouTube" button on `/accounts` initiates Google OAuth
- [ ] User grants YouTube upload permission
- [ ] Callback stores tokens + channel info in platform_accounts
- [ ] Account shows in list with YouTube icon + channel name
- [ ] Refresh token is long-lived (app in Production mode)
- [ ] Token auto-refresh function works

**Reject Criteria:**
- Missing `access_type=offline` (no refresh token)
- App left in Testing mode (tokens expire in 7 days)
- No channel info stored (can't identify which YouTube account)

**Proof:** Screen recording of OAuth flow + DB query showing stored tokens + channel info

---

### T-011: YouTube destination adapter implementation

**User Story:** As the system, I need to upload a video to YouTube with the source post's description.

**Description:** Implement `YouTubeDestinationAdapter` with `publish()` using YouTube Data API v3 via `googleapis` npm package. Resumable upload. Set video as Short (vertical, under 60s). Copy description as-is. Track quota usage.

**Context:**
- Upload costs 1,600 quota units (max 6/day on default 10k quota)
- Title = first 100 chars of description (YouTube requires a title)
- Description = full source description (copied as-is)
- For scheduled publishing: `privacyStatus: "private"` + `publishAt`
- For immediate: `privacyStatus: "public"`
- `selfDeclaredMadeForKids: false`

**Dependencies:** T-004, T-010

**Acceptance Criteria:**
- [ ] `src/lib/adapters/youtube-destination.ts` implements `DestinationAdapter`
- [ ] `publish()` uploads video via resumable upload
- [ ] Title extracted from description (first 100 chars, truncated at word boundary)
- [ ] Description copied as-is from source
- [ ] Video set as public (or private+publishAt for scheduled)
- [ ] Returns YouTube video ID and URL on success
- [ ] Quota tracking: logs units consumed, refuses if daily limit approached
- [ ] Error handling: auth failure, quota exceeded, upload failure

**Reject Criteria:**
- Non-resumable upload (will fail on large files)
- No quota tracking
- Missing error handling (crash on API error)

**Proof:** Console output of successful test upload + YouTube Studio showing the uploaded video

---

### T-012: Pipeline creation UI + API

**User Story:** As a user, I want to create a pipeline that connects my TikTok source to my YouTube destination with a publishing frequency.

**Description:** Build the `/pipelines/new` page with a step-by-step flow:
1. Select source account (from connected accounts with role=source)
2. Select destination account(s) (from connected accounts with role=destination)
3. Set frequency (N per day or per week)
4. Optional: paste a TikTok post URL as starting point
5. Review & create

Create API route `POST /api/pipelines` to store the pipeline.

**Context:** Keep the UI simple — it's a setup wizard, not a daily tool. The frequency selector should be intuitive: a number input + dropdown (per day / per week). The starting point URL is optional — if not provided, start from the oldest post.

**Dependencies:** T-007, T-008, T-010

**Acceptance Criteria:**
- [ ] `/pipelines/new` with 4-step wizard flow
- [ ] Source account dropdown (only accounts with role=source)
- [ ] Destination account(s) multi-select (only role=destination)
- [ ] Frequency input: number + unit (day/week)
- [ ] Optional starting point URL field
- [ ] Review step showing summary before creation
- [ ] `POST /api/pipelines` creates pipeline with status "paused"
- [ ] Redirect to pipeline detail page after creation

**Reject Criteria:**
- Can create pipeline without source or destination
- Can set frequency to 0 or negative
- No validation on starting point URL format

**Proof:** Screenshot of each wizard step + created pipeline visible in DB

---

### T-013: Pipeline detail page + controls

**User Story:** As a user, I want to see my pipeline's status, history, and control it (activate/pause/delete).

**Description:** Build `/pipelines/[id]` page showing:
- Pipeline status badge (active/paused/completed/error)
- Source → Destination(s) visual
- Frequency display
- Progress: X posts published out of Y total
- Publish history table (from publish_log)
- Action buttons: Activate, Pause, Delete
- Next scheduled publication time

Create API routes: `GET /api/pipelines/[id]`, `PATCH /api/pipelines/[id]` (status change), `DELETE /api/pipelines/[id]`.

**Dependencies:** T-012

**Acceptance Criteria:**
- [ ] Pipeline detail page shows all info from DB
- [ ] Status badge with color coding (green=active, yellow=paused, red=error, gray=completed)
- [ ] Activate button changes status to "active" and starts the scheduler
- [ ] Pause button changes status to "paused" and stops scheduling
- [ ] Delete button removes pipeline (with confirmation dialog)
- [ ] Publish history table with: date, source post, destination, status, link
- [ ] Empty state for history when no publications yet

**Reject Criteria:**
- Can activate without connected accounts (source or dest tokens expired)
- Delete without confirmation
- No visual feedback when status changes

**Proof:** Screenshot of pipeline detail (paused + active states) + status change working

---

### T-014: Pipeline scheduler worker

**User Story:** As the system, I need to automatically check active pipelines every minute and create publish jobs when it's time.

**Description:** Implement the pipeline scheduler as a BullMQ recurring job (every minute). For each active pipeline, calculate if it's time for the next publication based on frequency and last publish time. If yes, enqueue a `publish` job.

**Context:**
- Frequency 3/day → publish every 8 hours
- Frequency 1/week → publish every 7 days
- Spread evenly: if 3/day, target times are ~08:00, ~16:00, ~00:00 (not all at once)
- Check `publish_log` for last publish time to determine next slot
- If pipeline just activated, first job should be immediate (or within 1 minute)

**Dependencies:** T-005, T-012

**Acceptance Criteria:**
- [ ] Scheduler runs every 60 seconds via BullMQ repeat
- [ ] Queries all active pipelines
- [ ] Correctly calculates next publish time based on frequency
- [ ] Creates `publish` job only when it's time (not duplicates)
- [ ] Logs scheduler runs and decisions
- [ ] Handles edge cases: pipeline just activated, pipeline just paused mid-schedule
- [ ] Distributes publications evenly across the day

**Reject Criteria:**
- Creates duplicate jobs for the same time slot
- Doesn't check if a job is already queued before creating another
- Runs only once instead of recurring

**Proof:** Logs showing scheduler running, calculating next times, and creating jobs at the right intervals

---

### T-015: Publish worker (the actual cross-post)

**User Story:** As the system, when a publish job fires, I need to fetch the next video from the source, download it, and upload it to each destination.

**Description:** Implement the publish job processor. When a `publish` job is received:
1. Load the pipeline from DB
2. Fetch the next post from source catalog (using pipeline cursor)
3. Download the video via source adapter
4. For each destination: upload via destination adapter
5. Log results to publish_log (success or error per destination)
6. Advance pipeline cursor
7. If no more posts in catalog → mark pipeline as "completed"

**Context:** This is the heart of the system. Must be robust:
- Retry 3x on transient failures (network, rate limit)
- Don't retry on permanent failures (auth expired, video deleted)
- If one destination fails but others succeed, log individually
- Clean up downloaded media buffer after publishing (don't accumulate on disk)

**Dependencies:** T-009, T-011, T-014

**Acceptance Criteria:**
- [ ] Processes publish job end-to-end: fetch → download → upload → log
- [ ] Pipeline cursor advanced after successful publish
- [ ] publish_log entry created per destination with status + URLs
- [ ] Retry logic: 3 attempts for transient errors
- [ ] No retry for permanent errors (returns error immediately)
- [ ] Pipeline set to "completed" when catalog exhausted
- [ ] Pipeline set to "error" after 3 consecutive failures
- [ ] Downloaded media cleaned from memory after publish
- [ ] YouTube quota check before attempting upload

**Reject Criteria:**
- Cursor advances even on failure (would skip posts)
- No cleanup of downloaded buffers (memory leak)
- Publishes to destinations even if source download failed

**Proof:** Full end-to-end test: trigger publish job → video appears on YouTube → publish_log shows success with YouTube URL

---

### T-016: Dashboard page

**User Story:** As a user, I want to see an overview of all my pipelines, recent publications, and any errors at a glance.

**Description:** Build the `/dashboard` page with:
- Pipeline cards: each active pipeline with status, progress (X/Y), next publication time
- Recent publications: last 10 entries from publish_log across all pipelines
- Error alerts: any pipelines in error state, with last error message
- Quick stats: total published, total errors, active pipelines count

**Dependencies:** T-013, T-015

**Acceptance Criteria:**
- [ ] Dashboard shows all user's pipelines as cards
- [ ] Each card: source→dest, status badge, progress bar, next publish time
- [ ] Recent publications section with platform icons, dates, links
- [ ] Error section highlighted (red) if any pipeline in error state
- [ ] Quick stats at top: published count, error count, active pipeline count
- [ ] Empty state when no pipelines exist (CTA to create first pipeline)
- [ ] Auto-refresh or poll every 30 seconds

**Reject Criteria:**
- Shows data from other users
- No empty state
- Stale data (no refresh mechanism)

**Proof:** Screenshot of dashboard with at least 1 active pipeline + recent publications

---

### T-017: Pipelines list page

**User Story:** As a user, I want to see all my pipelines in a list view with quick actions.

**Description:** Build `/pipelines` page showing all pipelines in a table/card list. Quick actions: activate, pause, view detail. Filter by status. Link to create new pipeline.

**Dependencies:** T-012, T-013

**Acceptance Criteria:**
- [ ] `/pipelines` shows all user's pipelines
- [ ] Each row: source→dest, frequency, status, progress, last publish, actions
- [ ] Quick actions: activate/pause toggle, view detail link
- [ ] "New Pipeline" button linking to `/pipelines/new`
- [ ] Empty state with CTA
- [ ] Status filter (all/active/paused/completed/error)

**Reject Criteria:**
- No way to create new pipeline from this page
- Missing status information

**Proof:** Screenshot of pipelines list with multiple pipelines in different states

---

## Phase 2 — First Live Run

> Goal: Deploy to Hetzner, run the first real TikTok→YouTube pipeline end-to-end, verify it works in production.

---

### T-018: Environment configuration + secrets management

**User Story:** As a developer, I need a clean environment configuration for local dev and production deployment.

**Description:** Create `.env.example` with all required variables. Document each variable. Setup production env on Hetzner. Ensure tokens are not logged anywhere.

**Context:**
- TikTok: `TIKTOK_CLIENT_KEY`, `TIKTOK_CLIENT_SECRET`
- YouTube: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`
- Auth: `NEXTAUTH_SECRET`, `NEXTAUTH_URL`
- Redis: `REDIS_URL`
- App: `DATABASE_PATH`, `YT_DLP_PATH`

**Dependencies:** T-008, T-010

**Acceptance Criteria:**
- [ ] `.env.example` with all variables documented
- [ ] No secrets in code or git history
- [ ] Production `.env` on Hetzner configured
- [ ] Tokens masked in all log output
- [ ] `.gitignore` covers `.env.local`, `data/`, `uploads/`

**Reject Criteria:**
- Any secret committed to git
- Missing documentation for env variables
- Tokens visible in console logs

**Proof:** `.env.example` file + `git log` showing no secrets

---

### T-019: Deploy to Hetzner

**User Story:** As an operator, I need CrossPost running on the Hetzner VPS accessible via a domain.

**Description:** Deploy the Next.js app to Hetzner. Setup: Node.js process (PM2 or systemd), Redis, nginx reverse proxy, SSL via Let's Encrypt. Domain: `crosspost.nomad-lab.io` or similar.

**Context:** Hetzner server at 95.217.135.15 already runs NomadLab Mission Control. Add CrossPost alongside. Ensure yt-dlp + curl_cffi are installed on the server.

**Dependencies:** T-018

**Acceptance Criteria:**
- [ ] App running on Hetzner via systemd or PM2
- [ ] Redis running on Hetzner
- [ ] Nginx reverse proxy with SSL
- [ ] Domain resolves and shows login page
- [ ] yt-dlp + curl_cffi installed and working on server
- [ ] Database persisted in `/opt/crosspost/data/`
- [ ] Logs accessible via journalctl or PM2 logs

**Reject Criteria:**
- App crashes on startup
- No SSL (HTTP only)
- yt-dlp not available on server

**Proof:** Browser screenshot of login page at production URL + `systemctl status` output

---

### T-020: End-to-end test — first real pipeline

**User Story:** As a user (Nico's wife), I want to connect my TikTok, connect a YouTube account, create a pipeline at 1/day, and see the first video actually appear on YouTube.

**Description:** Manual end-to-end test with real accounts:
1. Sign up on production
2. Connect TikTok account
3. Connect YouTube account
4. Create pipeline: TikTok → YouTube, 1/day, start from oldest
5. Activate pipeline
6. Wait for first publish
7. Verify video appears on YouTube as a Short
8. Check dashboard shows success

**Context:** This is the "does it actually work" test. Use the real TikTok account (18k followers). Use a test YouTube channel first (not the main one) to avoid polluting it during testing.

**Dependencies:** T-019

**Acceptance Criteria:**
- [ ] Full signup→connect→create→activate flow works without errors
- [ ] First video downloaded from TikTok successfully
- [ ] Video uploaded to YouTube as a Short
- [ ] Description copied correctly from TikTok
- [ ] publish_log shows success with YouTube URL
- [ ] Dashboard reflects the successful publication
- [ ] Pipeline cursor advanced to next video
- [ ] Second scheduled publish fires on time (next day for 1/day)

**Reject Criteria:**
- Any step requires manual intervention or SSH debugging
- Video quality degraded significantly
- Description lost or garbled
- Pipeline stuck after first publish

**Proof:** YouTube Studio screenshot showing the uploaded video + CrossPost dashboard showing success + publish_log entry

---

### T-021: Error handling + alerting

**User Story:** As a user, I want to know when something goes wrong with my pipeline without having to check the dashboard constantly.

**Description:** Add error visibility:
- Pipeline auto-pauses after 3 consecutive failures
- Error message displayed on dashboard and pipeline detail
- Toast notification when visiting dashboard if there are errors
- Future: email/Telegram alert (out of MVP scope, but prep the hook)

**Dependencies:** T-015, T-016

**Acceptance Criteria:**
- [ ] Pipeline pauses after 3 consecutive publish failures
- [ ] Error message stored in publish_log.errorMessage
- [ ] Dashboard shows error alert banner if any pipeline in error state
- [ ] Pipeline detail shows last error message
- [ ] User can retry (reactivate) a paused-by-error pipeline
- [ ] Error types distinguished: auth expired, quota exceeded, download failed, upload failed

**Reject Criteria:**
- Pipeline continues running after repeated failures (wastes quota)
- Error messages are generic "something went wrong" (no actionable info)
- Can't recover from error state

**Proof:** Simulate 3 failures → pipeline pauses → error shown on dashboard → reactivate → succeeds

---

### T-022: Polish + bugfixes from live testing

**User Story:** As a user, I want the app to feel solid and handle edge cases discovered during real usage.

**Description:** Buffer task for fixes discovered during T-020. Likely candidates:
- OAuth token refresh not triggering properly
- yt-dlp edge cases (video unavailable, private, etc.)
- UI glitches on mobile
- Timezone issues in scheduling
- Quota counter reset at midnight PT

**Dependencies:** T-020

**Acceptance Criteria:**
- [ ] All bugs found in T-020 resolved
- [ ] App stable for 48h continuous operation
- [ ] No unhandled promise rejections in logs
- [ ] Mobile UI usable (wife may use phone)

**Reject Criteria:**
- Known bugs left unfixed
- App crashes within 48h of continuous operation

**Proof:** 48h clean log output + confirmation from test user (wife)

---

## Backlog Summary

| ID | Epic | Sprint | Title | Depends On | Status |
|----|------|--------|-------|------------|--------|
| T-001 | E1 Infrastructure | S1 Skeleton | Scaffold Next.js project | — | Backlog |
| T-002 | E1 Infrastructure | S1 Skeleton | Setup SQLite + Drizzle | T-001 | Backlog |
| T-004 | E3 Connections | S1 Skeleton | Define adapter interfaces | T-001 | Backlog |
| T-005 | E1 Infrastructure | S1 Skeleton | Setup Redis + BullMQ | T-001 | Backlog |
| T-003 | E2 Auth | S2 Auth & Shell | Setup NextAuth.js | T-002 | Backlog |
| T-006 | E2 Auth | S2 Auth & Shell | Base UI layout + navigation | T-001, T-003 | Backlog |
| T-007 | E3 Connections | S2 Auth & Shell | Platform accounts CRUD + UI | T-002, T-003, T-006 | Backlog |
| T-008 | E3 Connections | S3 Connect | TikTok OAuth flow | T-007 | Backlog |
| T-010 | E3 Connections | S3 Connect | YouTube OAuth flow | T-007 | Backlog |
| T-018 | E1 Infrastructure | S3 Connect | Environment + secrets | T-008, T-010 | Backlog |
| T-009 | E4 Adapters | S4 Adapters | TikTok source adapter | T-004, T-008 | Backlog |
| T-011 | E4 Adapters | S4 Adapters | YouTube destination adapter | T-004, T-010 | Backlog |
| T-012 | E5 Pipeline | S4 Adapters | Pipeline creation UI + API | T-007, T-008, T-010 | Backlog |
| T-013 | E5 Pipeline | S4 Adapters | Pipeline detail page | T-012 | Backlog |
| T-017 | E5 Pipeline | S4 Adapters | Pipelines list page | T-012, T-013 | Backlog |
| T-014 | E5 Pipeline | S5 Automation | Pipeline scheduler worker | T-005, T-012 | Backlog |
| T-015 | E5 Pipeline | S5 Automation | Publish worker | T-009, T-011, T-014 | Backlog |
| T-016 | E6 Monitoring | S5 Automation | Dashboard page | T-013, T-015 | Backlog |
| T-021 | E6 Monitoring | S5 Automation | Error handling + alerting | T-015, T-016 | Backlog |
| T-019 | E7 Launch | S6 Ship It | Deploy to Hetzner | T-018 | Backlog |
| T-020 | E7 Launch | S6 Ship It | E2E test — first real pipeline | T-019 | Backlog |
| T-022 | E7 Launch | S6 Ship It | Polish + bugfixes | T-020 | Backlog |
