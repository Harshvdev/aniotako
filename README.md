# Aniotako

**A personal, ad-free anime watchlist tracker and airing scheduler.**

Aniotako is a web application built with **Next.js 16 (App Router)**, **React 19**, **Tailwind CSS v4**, **Supabase**, and **Prisma**. It lets anime fans curate a private watchlist, track episode progress, import/export MyAnimeList data, browse a weekly airing calendar with live countdowns, and receive just-in-time Web Push and in-app notifications when new episodes air.

---

## Features

- **Watchlist Management (`/watchlist`)**
  - Switch between **Grid View** and **List View** with status badges, 0–10 star ratings, and optimistic `+` / `-` episode steppers (with an auto-completion prompt on the final episode).
  - Client-side filtering by type (`TV`, `Movie`, `OVA`, `ONA`, `Special`, `Music`), watch status, airing status, score, season, year, date range, genres, and tags, plus dynamic sorting.
- **Catalog Search & Anime Details (`/search`, `/anime/[id]`)**
  - Direct **AniList GraphQL** search and autocomplete with keyboard navigation and infinite-scroll pagination.
  - Rich detail pages featuring **Raw / Sub / Dub** airing schedules, per-second countdowns, genres/tags, synopsis, tracking controls, and tabs for related shows, recommendations, episodes (via **Jikan**), characters, and trailers.
- **MyAnimeList XML Import, Export & Metadata Enrichment (`/import`, `/settings`)**
  - Client-side MAL XML parsing (never uploads raw XML files), automatic correction for MAL's `completed = 0 episodes` export bug, and round-trip export to **JSON**, **CSV**, or **MAL XML**.
  - Background hybrid metadata enrichment (`GlobalEnrichmentTracker` + `/api/enrich`) that batches queries to AniList (50 at a time) and falls back to rate-limited Jikan requests.
- **Weekly Airing Calendar (`/calendar`)**
  - Monday–Sunday weekly view with release dots, date picker, status-colored entries, and database-cached schedule resolution with AniList fallback chunks.
- **Just-In-Time (JIT) Airing Notifications (`/notifications`, `/sw.js`)**
  - Periodic timetable scanning (`/api/cron/scanner`) via **Upstash QStash** and **AnimeSchedule.net**, matching watched shows by AniList ID or normalized titles.
  - JIT verification in `/api/notify` checks for delays or cancellations right before delivery, reschedules delayed episodes in QStash, logs deduplicated events, inserts in-app notifications (live via Supabase Realtime), and dispatches timezone-localized Web Push alerts (`raw`, `sub`, or `dub` with fallback chains).
- **Preferences, Profile & Privacy (`/profile`, `/settings`)**
  - Global **English / Romaji** title language toggle, IANA timezone override with live clock preview, notification format (`raw` / `sub` / `dub`), strict watching-only alerts, countdown toggle, and age-gated 18+ search visibility.
  - Protected by Supabase Auth and PostgreSQL Row Level Security (RLS), with self-service account deletion (`/api/account/delete`) and no ads or third-party analytics.

---

## Tech Stack

| Layer | Technology | Notes |
| :--- | :--- | :--- |
| **Framework** | [Next.js](https://nextjs.org) `16.2.1` | App Router, Route Handlers, `src/proxy.ts` auth/header middleware |
| **UI** | [React](https://react.dev) `19.2.4` | React Compiler enabled (`reactCompiler: true` in `next.config.ts`) |
| **Styling** | [Tailwind CSS](https://tailwindcss.com) `4.3.2` | `@tailwindcss/postcss` + custom dark design system in `src/app/globals.css` |
| **Database & Auth** | [Supabase](https://supabase.com) | Managed PostgreSQL, RLS, Auth (`@supabase/ssr`), Realtime |
| **ORM** | [Prisma](https://www.prisma.io) `7.8.0` | `@prisma/adapter-pg` + `pg` connection pool (`prisma/schema.prisma`) |
| **Queue & Cron** | [Upstash QStash](https://upstash.com/docs/qstash) `2.11.1` | Cron triggers, delayed per-episode scheduling, request signature verification |
| **Push Alerts** | [`web-push`](https://github.com/web-push-libs/web-push) `3.6.7` | VAPID-signed browser Web Push delivered via `public/sw.js` |
| **External APIs** | AniList GraphQL, Jikan v4, AnimeSchedule.net v3 | Search/metadata, episode fallback, and weekly airing timetables |

---

## Getting Started

### Prerequisites

- **Node.js** (20+) or **[Bun](https://bun.sh)** (the repo includes `bun.lock`)
- A **Supabase** project (PostgreSQL database + Auth enabled)
- An **Upstash QStash** account (for scheduled scans and JIT notification delivery)
- An **[AnimeSchedule.net](https://animeschedule.net)** API token (for weekly timetables)
- Generated **VAPID keys** for Web Push (e.g., via `npx web-push generate-vapid-keys`)

### 1. Install dependencies

```bash
bun install
# or
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env.local` (loaded first by Next.js and `prisma.config.ts`) and fill in your credentials:

```bash
cp .env.example .env.local
```

| Variable | Required | Scope | Description |
| :--- | :---: | :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Public | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | Public | Supabase anon/publishable key (RLS-scoped) |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Server | Supabase service-role key (used server-side only) |
| `SUPABASE_URL` | Optional | Server | Alias used in `cron/scanner` (falls back to `NEXT_PUBLIC_SUPABASE_URL`) |
| `DATABASE_URL` | Yes | Server | Postgres transaction-mode pooler URL (`?pgbouncer=true`) for Prisma runtime |
| `DIRECT_URL` | Yes | Server | Postgres session-mode URL used by `prisma.config.ts` for migrations |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | Yes | Public | VAPID public key for browser push subscriptions |
| `VAPID_PRIVATE_KEY` | Yes | Server | VAPID private key used by `web-push` in `/api/notify` |
| `VAPID_SUBJECT` | Yes | Server | Contact URI for VAPID (e.g. `mailto:you@example.com`) |
| `CRON_SECRET` | Yes | Server | Secret guarding `/api/cron/scanner` and `/api/fix-completed` |
| `ANIMESCHEDULE_TOKEN` | Yes | Server | Bearer token for AnimeSchedule.net v3 timetables |
| `QSTASH_TOKEN` | Yes | Server | Upstash QStash client token |
| `QSTASH_CURRENT_SIGNING_KEY` | Yes | Server | QStash webhook signature verification key |
| `QSTASH_NEXT_SIGNING_KEY` | Yes | Server | Next QStash signing key for key rotation |
| `QSTASH_URL` | Optional | Server | Optional custom QStash base URL |
| `NEXT_PUBLIC_SITE_URL` | Optional | Public | Canonical site URL (falls back to request headers / `https://aniotako.com` metadata base) |

### 3. Generate Prisma Client & apply migrations

```bash
bunx prisma generate
bunx prisma migrate deploy
```

### 4. Run the development server

```bash
bun run dev
# or
npm run dev
```

> `dev` runs `NODE_OPTIONS=--dns-result-order=ipv4first next dev` to avoid IPv6 resolution issues with PostgreSQL/Supabase connections.

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

| Command | Action |
| :--- | :--- |
| `bun run dev` | Start Next.js development server with IPv4-first DNS ordering |
| `bun run build` | Run `prisma generate` and build the production Next.js bundle |
| `bun run start` | Start the production Next.js server |
| `bun run lint` | Run ESLint (`eslint-config-next/core-web-vitals` + TypeScript rules) |

---

## Project Structure

```text
aniotako/
├── prisma/
│   ├── schema.prisma             # Introspected Supabase public + auth schemas
│   └── migrations/               # SQL migrations (e.g. disk I/O & index optimizations)
├── public/
│   ├── sw.js                     # Service worker for Web Push & notification clicks
│   └── ...                       # Icons, logo SVGs, and background artwork
├── src/
│   ├── proxy.ts                  # Request middleware (auth timeout, header forwarding, redirects)
│   ├── app/
│   │   ├── (app)/                # Main app shell: home, watchlist, search, anime/[id],
│   │   │                         # calendar, import, notifications, profile, settings, legal
│   │   ├── api/                  # Route Handlers (watchlist, import/export, enrich, calendar,
│   │   │                         # notifications, subscribe, preferences, profile, cron, notify)
│   │   ├── auth/callback/        # Supabase Auth PKCE / email callback
│   │   ├── login|signup|forgot-password|reset-password/
│   │   ├── robots.ts             # Crawler & AI-bot rules
│   │   └── sitemap.ts            # Static + dynamic anime detail sitemap
│   ├── components/               # Reusable UI, search, watchlist, notification, and modal components
│   ├── hooks/                    # Search & autocomplete hooks with TTL caching
│   └── lib/                      # Prisma singleton, AniList semaphore/cache, timezone utils, contexts
├── ARCHITECTURE.md               # Deep technical architecture & pipeline specification
├── project.md                    # High-level feature & schema overview
├── next.config.ts                # Next.js config (React Compiler enabled)
└── prisma.config.ts              # Prisma 7 datasource & migration configuration
```

---

## Background Scheduling & Push Setup

To enable automated airing alerts in production:

1. Configure an **Upstash QStash Schedule** hitting `GET <your-site-url>/api/cron/scanner` with header `Authorization: Bearer <CRON_SECRET>`.
2. Ensure `/api/notify` is publicly reachable over HTTPS so QStash can deliver signed `POST` callbacks (`QSTASH_CURRENT_SIGNING_KEY` / `QSTASH_NEXT_SIGNING_KEY`).
3. Ensure `public/sw.js` is served at `/sw.js` and valid VAPID environment variables are configured so browsers can register push subscriptions via `/api/subscribe`.

---

## Documentation

- [ARCHITECTURE.md](./ARCHITECTURE.md) — Complete technical deep-dive covering database RLS policies, the QStash/JIT notification pipeline, AniList semaphore & circuit breaker, caching, and operational notes.
- [project.md](./project.md) — Feature-focused overview of the application.
