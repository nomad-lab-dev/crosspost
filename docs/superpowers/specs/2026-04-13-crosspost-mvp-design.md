# CrossPost MVP — Design Spec

**Date:** 2026-04-13
**Status:** Approved
**Author:** Nico + Claude

---

## 1. Problem

A TikTok creator with 18k followers and ~200 videos wants to grow on YouTube by republishing her existing TikTok catalog. No existing SaaS tool supports bulk historical import from TikTok — they only watch for new posts. The manual process (download, re-upload, repeat) is tedious and unsustainable.

## 2. Product Vision

**CrossPost** automates content portability between social media platforms. Connect a source account, connect one or more destination accounts, set a publishing frequency, and let it run. The interface exists for setup and monitoring — not for content curation.

**Target:** Solo creators who already produce content on one platform and want to expand to others without the manual overhead.

**Business model:** Free MVP for internal use, then SaaS at ~10 EUR/month.

## 3. User Flow

1. Sign up / Login
2. Connect a source platform account (OAuth)
3. Connect one or more destination platform accounts (OAuth)
4. Create a pipeline:
   - Source account → Destination account(s)
   - Frequency: N posts per day or per week
   - Order: chronological (oldest first)
   - Optional: starting point via a post URL
5. Activate the pipeline
6. Dashboard shows: pipeline status, recent publications, upcoming, errors

## 4. Platforms

### MVP (Phase 1)
- **Source:** TikTok
- **Destination:** YouTube (Shorts)

### Phase 2
- Instagram Reels, X (Twitter), LinkedIn, Pinterest

### Phase 3
- Chinese platforms: Douyin, Xiaohongshu/RED, Bilibili, Weibo

### Adapter Pattern
Each platform implements a standard interface. Adding a new platform = adding a new adapter file.

## 5. Architecture

### Stack
- **Framework:** Next.js 16 (App Router)
- **UI:** Tailwind CSS v4 + shadcn/ui
- **Database:** SQLite via Drizzle ORM
- **Queue:** BullMQ + Redis
- **Auth:** NextAuth.js (user auth + OAuth token storage for platforms)
- **Hosting:** Hetzner VPS (existing infrastructure)

### System Diagram

```
┌─────────────────────────────────────────────┐
│  Next.js App                                │
│                                             │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐ │
│  │ UI Pages │  │ API Routes│  │ Worker    │ │
│  │ - Setup  │  │ - Auth    │  │ (BullMQ)  │ │
│  │ - Dash   │  │ - Pipeline│  │ - Fetch   │ │
│  │ - Status │  │ - Platform│  │ - Publish │ │
│  └──────────┘  └──────────┘  └───────────┘ │
│                                             │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐ │
│  │ SQLite   │  │ Redis    │  │ Adapters  │ │
│  │ (Drizzle)│  │ (Queue)  │  │ - TikTok  │ │
│  │          │  │          │  │ - YouTube │ │
│  └──────────┘  └──────────┘  └───────────┘ │
└─────────────────────────────────────────────┘
```

## 6. Data Model

### users
| Column | Type | Notes |
|--------|------|-------|
| id | text (cuid) | PK |
| email | text | unique |
| name | text | |
| plan | text | "free" / "pro" |
| createdAt | integer | unix timestamp |

### platform_accounts
| Column | Type | Notes |
|--------|------|-------|
| id | text (cuid) | PK |
| userId | text | FK → users |
| platform | text | "tiktok", "youtube", "instagram", "x", "linkedin", "pinterest" |
| role | text | "source" / "destination" |
| platformUserId | text | platform-specific user ID |
| handle | text | @username |
| displayName | text | |
| accessToken | text | encrypted |
| refreshToken | text | encrypted |
| tokenExpiresAt | integer | unix timestamp |
| metadata | text | JSON, platform-specific data |
| createdAt | integer | |

### pipelines
| Column | Type | Notes |
|--------|------|-------|
| id | text (cuid) | PK |
| userId | text | FK → users |
| sourceAccountId | text | FK → platform_accounts |
| destinationAccountIds | text | JSON array of platform_account IDs |
| frequency | integer | posts per period |
| frequencyUnit | text | "day" / "week" |
| order | text | "chronological" (oldest first) |
| startingPostUrl | text | optional, URL to start from |
| cursor | text | platform-specific cursor / last published post ID |
| status | text | "active" / "paused" / "completed" / "error" |
| createdAt | integer | |
| updatedAt | integer | |

### publish_log
| Column | Type | Notes |
|--------|------|-------|
| id | text (cuid) | PK |
| pipelineId | text | FK → pipelines |
| sourcePostId | text | ID of the source post on origin platform |
| sourcePostUrl | text | original URL |
| destinationPlatform | text | "youtube", "instagram", etc. |
| destinationAccountId | text | FK → platform_accounts |
| destinationPostId | text | ID on destination platform (after publish) |
| destinationPostUrl | text | URL on destination platform |
| status | text | "success" / "error" / "pending" |
| errorMessage | text | null on success |
| publishedAt | integer | |

## 7. Adapter Interface

```typescript
// Source adapter — reads content from a platform
interface SourceAdapter {
  // Fetch paginated list of posts (oldest first for chronological)
  fetchCatalog(
    account: PlatformAccount,
    options: { cursor?: string; limit?: number }
  ): Promise<{ posts: SourcePost[]; nextCursor: string | null }>;

  // Download the media file(s) for a post
  downloadMedia(post: SourcePost): Promise<MediaFile[]>;
}

// Destination adapter — publishes content to a platform
interface DestinationAdapter {
  // Upload media + metadata to the platform
  publish(
    account: PlatformAccount,
    media: MediaFile[],
    metadata: PostMetadata
  ): Promise<PublishResult>;
}

interface SourcePost {
  id: string;
  url: string;
  description: string;
  hashtags: string[];
  createdAt: Date;
  mediaType: "video" | "image" | "carousel";
  duration?: number; // seconds
  thumbnailUrl?: string;
}

interface MediaFile {
  buffer: Buffer;
  mimeType: string;
  filename: string;
}

interface PostMetadata {
  description: string;  // copied as-is from source
  hashtags: string[];
}

interface PublishResult {
  success: boolean;
  platformPostId?: string;
  platformPostUrl?: string;
  error?: string;
}
```

## 8. TikTok Source Adapter (MVP)

### Catalog fetching
- Use **TikTok Display API v2** (`POST /v2/video/list/`) for metadata
- OAuth scope: `user.info.basic`, `video.list`
- Returns paginated list with descriptions, hashtags, dates
- Fallback: **yt-dlp** with `--dump-json` for metadata if API access is slow to get approved

### Video download
- Primary: **yt-dlp** with `curl_cffi` for TLS fingerprinting + cookies
- Command: `yt-dlp --cookies-from-browser chrome -o "%(id)s.%(ext)s" <video_url>`
- Downloads happen just-in-time (before publish), not in bulk
- Videos will have TikTok watermark (acceptable for MVP)

### TikTok API registration
- Register app at developers.tiktok.com
- OAuth 2.0 flow, tokens stored in platform_accounts

## 9. YouTube Destination Adapter (MVP)

### Upload
- **YouTube Data API v3** via `googleapis` npm package
- Resumable upload via `youtube.videos.insert`
- OAuth scope: `youtube.upload`

### Shorts handling
- Videos under 60s + vertical (9:16) → automatically classified as Shorts
- No special API flag needed

### Metadata
- Title: first ~100 chars of source description
- Description: full source description (copied as-is)
- Privacy: set to `private` with `publishAt` for scheduled release, or `public` for immediate

### Quotas
- 1,600 units per upload, 10,000 units/day default = 6 uploads/day
- Request quota increase for production use
- Worker respects quota: tracks daily usage, pauses if approaching limit

### Google Cloud setup
- Create project, enable YouTube Data API v3
- OAuth consent screen → Production (for non-expiring refresh tokens)
- Store client_id, client_secret, refresh_token per user

## 10. Worker / Queue System

### BullMQ Jobs
- **Pipeline Scheduler** — Runs every minute. For each active pipeline, checks if it's time to publish (based on frequency). If yes, creates a `publish` job.
- **Publish Job** — The actual work:
  1. Fetch next post from source catalog (using pipeline cursor)
  2. Download media via source adapter
  3. Upload to each destination via destination adapter
  4. Log results to publish_log
  5. Advance pipeline cursor
  6. Handle errors (retry up to 3 times with backoff)

### Rate Limiting
- Per-platform rate limits enforced in the queue (e.g., max 6 YouTube uploads/day)
- Jobs that would exceed quota are delayed to next quota window

### Job scheduling logic
```
frequency: 3/day → one job every 8 hours
frequency: 1/week → one job every 7 days
frequency: 5/day → one job every ~4.8 hours
```

Jobs are spread evenly across the period for natural-looking posting.

## 11. Auth

### User auth (NextAuth.js)
- Email/password for MVP (or magic link)
- Session stored in SQLite

### Platform OAuth
- Each platform connection = separate OAuth flow
- Tokens stored encrypted in platform_accounts table
- Token refresh handled automatically before each API call

## 12. UI Pages

### `/` — Landing / Login
Simple landing page with login/signup.

### `/dashboard` — Overview
- Active pipelines with status indicators
- Recent publications (last 10)
- Upcoming scheduled publications
- Error alerts

### `/pipelines/new` — Create Pipeline
- Step 1: Select source account (or connect new one)
- Step 2: Select destination account(s) (or connect new ones)
- Step 3: Set frequency + optional starting point URL
- Step 4: Review & activate

### `/pipelines/[id]` — Pipeline Detail
- Status (active/paused/completed)
- Publish history for this pipeline
- Progress: X of Y posts published
- Pause/resume/delete controls

### `/accounts` — Connected Accounts
- List of all connected platform accounts
- Connect new / disconnect existing

## 13. MVP Scope

### In
- User auth (email/password)
- TikTok OAuth + catalog reading
- YouTube OAuth + video upload
- Pipeline creation (1 source → 1+ destination)
- Chronological order with optional starting point
- Automated publishing at configured frequency
- Dashboard with status/history
- Error handling + retry
- Deploy on Hetzner

### Out (post-MVP)
- Additional platforms (Instagram, X, LinkedIn, Pinterest, Chinese)
- Billing / Stripe integration
- Content preview before publish
- Template system for descriptions
- Analytics (view counts, engagement tracking)
- Video transformation (aspect ratio, watermark removal)
- Multi-language UI
- API for third-party integrations

## 14. Tech Dependencies

```json
{
  "next": "^16",
  "react": "^19",
  "tailwindcss": "^4",
  "drizzle-orm": "^0.45",
  "better-sqlite3": "^12",
  "bullmq": "^5",
  "ioredis": "^5",
  "next-auth": "^5",
  "googleapis": "^144",
  "@shadcn/ui": "latest",
  "date-fns": "^4",
  "cuid2": "^2"
}
```

Dev tools: `yt-dlp` + `curl_cffi` installed on server for TikTok downloads.

## 15. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| TikTok blocks yt-dlp downloads | No video files | Fallback to Data Portability API; rotate IPs; use cookies |
| YouTube quota too low (6/day) | Slow publishing | Request quota increase; inform users of limits |
| TikTok OAuth approval takes weeks | Can't read catalog | Use yt-dlp --dump-json as fallback for metadata |
| OAuth token expiry | Publish failures | Auto-refresh before each call; alert user if refresh fails |
| TikTok watermark on videos | Lower YouTube reach | Acceptable for MVP; explore watermark-free sources later |
