<div align="center">

# 🎬 MovieX

*(formerly MovieVerify)*

**A Netflix / Prime Video-inspired movie & TV discovery platform with user accounts, push, email and Telegram notifications, a secure admin console, an auto-healing watchdog and PWA support.**

[![Live Demo](https://img.shields.io/badge/Live-moviex.sbs-E50914?style=for-the-badge)](https://moviex.sbs)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FCM-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Pages-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Tests](https://img.shields.io/badge/tests-299%20passing-2EA44F?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-Installable-5A0FC8?style=flat-square)

</div>

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Screenshots](#screenshots)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Database](#database)
- [API Reference](#api-reference)
- [Telegram Bot](#telegram-bot)
- [Notification System](#notification-system)
- [Agent Zyan Watchdog](#agent-zyan-watchdog)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Deployment](#deployment)
- [Security Notes](#security-notes)
- [Roadmap](#roadmap)
- [Disclaimer](#disclaimer)
- [Acknowledgements](#acknowledgements)
- [Author](#author)

---

## About

MovieX is a full-stack movie and TV discovery platform. Metadata (posters, ratings, cast, trailers) comes from **TMDB**. **Supabase** provides authentication, the Postgres database and row-level security. The app is served from **Cloudflare Pages**, whose edge functions route API traffic to **Vercel serverless functions** (notifications, site lock, share previews) and to a **Node.js service on Render** (Telegram bot, payments, TMDB proxy, email digests and the watchdog agent).

What began as a UI exercise has grown into a complete product: Google sign-in, per-user subscriptions, scheduled push, email and Telegram campaigns, an admin console, a self-healing delivery pipeline, SEO tooling and an installable PWA, backed by an automated test suite.

---

## Features

### For visitors

- **Prime Video-style hero**: full-screen auto-playing trailer (YouTube player API) that prefers Hindi trailers for Indian titles, skips songs, pauses on scroll or when the tab is hidden, and has a mute toggle
- **Netflix-style rows** with auto-scrolling marquees (capped for mobile performance), skeleton loading and a progressive **See All** page with Load More
- **Today's and Tomorrow's releases** views, plus a row of currently airing Pakistani and Turkish dramas
- **Extra categories**: Anime, K-Drama, South series, Punjabi, Animated, Turkish/Pakistani and Documentary
- **Smart search**: debounced TMDB typeahead plus filters for genre, language, rating and sort order
- **Genre pages** and **actor and actress directories** with full filmographies
- **Title details modal**: cast, runtime, recommendations, links per quality, TV seasons and episodes, star-rating badges
- **In-app trailer player** with fallback sources
- **Upcoming releases** with countdowns and a notify button
- **Personalisation**: *My List* (with cloud sync for signed-in users), *Continue Browsing* and download history
- **Accounts**: Google OAuth and email/password sign-in
- **Subscriptions ("Notify me")**: follow movies, TV series, individual seasons, actors and genres
- **Notification centre**: in-app inbox with unread badge, date filtering, mark-as-read, **Clear all** and automatic 30-day retention
- **Browser push (FCM)**: per-category toggles, timezone-aware quiet hours, daily cap and a notification chime with a Web Audio fallback
- **Email digests** of today's releases, on by default and switchable per user
- **Reviews and ratings** with content moderation, and **report a problem** on any title
- **Sharing** with dynamic Open Graph previews, deep links (`/?type=movie&id=…`) and WhatsApp poster prewarming
- **Onboarding guide** (4 steps) that explains release alerts
- **Support section**: ₹5 / ₹10 / ₹50 / custom donations through Razorpay (lazy-loaded)
- **Privacy Policy and Terms** modal, site lock gate and an installable **PWA**

### For the admin

- **Secure admin console** at `/admin`: Supabase Auth plus an `admin_users` allow-list, with brute-force lockout
- **Catalog manager**: TMDB lookup, per-quality links, custom descriptions and season/episode editing, with loading and success animations
- **Automatic release alerts**: saving a title or season publishes a notification without blocking the save
- **Campaign manager**: compose, preview, schedule and cancel push campaigns, track delivery and engagement, toggle categories and run the automated release radar
- **Smart release scheduler**: spreads announcements across eight daytime slots (8:30 AM to 9:15 PM IST), up to eight a day
- **Email broadcast manager**: send or review daily digests, plus a "Top 10 tasks" email that deep-links straight into the catalog form for each title
- **Agent Zyan dashboard**: watchdog status, scans and actions
- **Reports inbox**, **analytics dashboard** and **site lock control**
- **Telegram bot** administration (see [Telegram Bot](#telegram-bot))

### Engineering highlights

- **Self-healing delivery**: a heartbeat on the backend triggers dispatch every two minutes, with GitHub Actions and a Vercel cron as fallbacks
- **Concurrency-safe pushes**: leased reservations with `FOR UPDATE SKIP LOCKED`, retries and expired-lease sweeps prevent duplicates
- **Row Level Security** with `FORCE ROW LEVEL SECURITY`, column-scoped grants, `security_invoker` views and an append-only audit log
- **Server-side site lock**: PBKDF2-hashed passcode, rate-limited verification
- **Salted HMAC admin tokens** and a strict CORS allow-list on the backend
- **Edge routing**: Cloudflare Pages Functions proxy `/api` traffic to the right backend and cache images and the home feed
- **Server-verified payments** using HMAC-SHA256 signature checks
- **Performance work**: direct TMDB image sizes (`w185` to `w1280`) chosen per device, mobile hero preloads, lazy-loaded modals, `content-visibility`, gzip/brotli pre-compression, viewport windowing and a reserved layout to avoid shift
- **Resilience**: error boundary, automatic recovery from stale chunks after a deploy, multi-device push self-healing and token de-duplication
- **SEO**: sitemap generated at build time and served dynamically, plus `robots.txt`
- **Automated tests**: 299 tests on the native Node.js test runner

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Vite 8, React Router 7 |
| Styling and motion | Tailwind CSS 3, Framer Motion, Lucide icons |
| Data and auth | Supabase (PostgreSQL, Auth, RLS), TMDB API |
| Notifications | Firebase Cloud Messaging (FCM v1), Web Push, service workers, Resend (email), Telegram |
| Edge | Cloudflare Pages and Pages Functions |
| Serverless API | Vercel Functions (Node.js) |
| Backend service | Node.js, Express 5, `node-telegram-bot-api`, Razorpay SDK, `node-cache` |
| Scheduling | Render heartbeat, GitHub Actions (cron), Vercel cron |
| Testing | Node.js test runner (`node:test`), oxlint |

---

## Architecture

### System Architecture

```mermaid
flowchart TB
    subgraph Clients["Clients"]
        V["Visitor browser / PWA"]
        A["Admin browser"]
        T["Telegram user / admin"]
    end

    subgraph CF["Cloudflare Pages (moviex.sbs)"]
        SPA["React + Vite SPA"]
        EDGE["Pages Functions<br/>API proxy, share pages, sitemap"]
    end

    subgraph Vercel["Vercel"]
        API["Serverless API<br/>notifications, site-lock, share"]
    end

    subgraph Render["Render Web Service"]
        EXP["Express API<br/>TMDB proxy, Razorpay, admin auth,<br/>email digests, Zyan watchdog"]
        BOT["Telegram bot"]
        BEAT["Autopilot heartbeat<br/>every 2 min"]
    end

    subgraph SB["Supabase"]
        AUTH["Auth: Google + email"]
        DB[("Postgres + RLS")]
        RPC["RPCs and triggers"]
    end

    TMDB["TMDB API"]
    FCM["Firebase Cloud Messaging"]
    RZP["Razorpay"]
    RES["Resend email"]
    GHA["GitHub Actions<br/>fallback cron"]

    V --> SPA
    A --> SPA
    SPA -- "/api requests" --> EDGE
    EDGE -- "notifications, site-lock, share" --> API
    EDGE -- "all other API calls" --> EXP
    SPA -- "Sign in, session" --> AUTH
    SPA -- "Reviews, reports, links" --> DB
    SPA -- "Posters and backdrops" --> TMDB
    SPA -- "Checkout" --> RZP
    EXP --> TMDB
    EXP --> DB
    EXP -- "Create and verify order" --> RZP
    EXP -- "Digests" --> RES
    RES -. "Email" .-> V
    T --> BOT
    BOT --> DB
    BOT --> TMDB
    BEAT -- "Dispatch" --> API
    GHA -- "Fallback dispatch" --> API
    API --> DB
    API --> RPC
    API -- "Send push" --> FCM
    FCM -. "Push to device" .-> V
```

### Payment Flow

```mermaid
sequenceDiagram
    actor U as Visitor
    participant F as React SPA
    participant B as Render API
    participant R as Razorpay

    U->>F: Choose amount
    F->>B: POST /api/razorpay/create-order
    B->>R: Create order in INR
    R-->>B: order_id
    B-->>F: order_id, key_id
    F->>R: Open Checkout and pay
    R-->>F: payment_id, signature
    F->>B: POST /api/razorpay/verify-payment
    B->>B: HMAC-SHA256 signature check
    B-->>F: success true or false
```

---

## Screenshots

> Add your screenshots to `docs/screenshots/` and update the paths below.

| Home | Title Details |
| --- | --- |
| ![Home](docs/screenshots/home.png) | ![Details](docs/screenshots/details.png) |

| Notifications | Admin Console |
| --- | --- |
| ![Notifications](docs/screenshots/notifications.png) | ![Admin](docs/screenshots/admin.png) |

---

## Getting Started

### Prerequisites

- Node.js 20+
- A [TMDB](https://www.themoviedb.org/settings/api) account (v4 read access token)
- A [Supabase](https://supabase.com) project (Google provider enabled for sign-in)
- A [Firebase](https://firebase.google.com) project with Cloud Messaging (only for push notifications)
- A [Resend](https://resend.com) account with a verified domain (only for email digests)
- A Telegram bot token from BotFather (only for the bot)

### Installation

```bash
# 1. Clone
git clone https://github.com/akramiyi/movieverify.git
cd movieverify

# 2. Install dependencies
npm install

# 3. Configure environment
cp .env.example .env     # then fill in the values (see below)

# 4. Start the dev server
npm run dev
```

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Production build, then generate the sitemap |
| `npm run sitemap` | Generate `sitemap.xml` only |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run oxlint |
| `npm test` | Run all API and client tests |
| `npm run test:api` / `npm run test:client` | Run one half of the suite |

### Backend service

The Telegram bot, payment API, proxy, email digests and watchdog live in `telegram-bot/`:

```bash
cd telegram-bot
npm install
npm run dev        # or: npm start
```

> Run **only one** instance of the bot at a time, otherwise Telegram returns `409 Conflict`.

---

## Environment Variables

> Never commit `.env` files. Anything prefixed with `VITE_` is bundled into the browser, so never put secrets there.

### Frontend (`.env`)

| Variable | Description |
| --- | --- |
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon (public) key |
| `VITE_API_URL` | Base URL of the API (backend or edge proxy) |
| `VITE_TMDB_TOKEN` | TMDB read token, used only where a direct call is still made |
| `VITE_USE_IMAGE_PROXY` | Optional: route TMDB images through the backend image proxy |
| `VITE_APP_URL` | Canonical site URL |
| `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`, `VITE_FIREBASE_MEASUREMENT_ID` | Firebase web app config |
| `VITE_FIREBASE_VAPID_KEY` | Web Push certificate key for FCM |

### Vercel serverless functions (`api/`)

| Variable | Description |
| --- | --- |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key (**server only**) |
| `SUPABASE_ANON_KEY` | Anon key used to validate user JWTs |
| `INTERNAL_WORKER_SECRET`, `CRON_SECRET` | Secrets that authenticate the dispatch endpoint |
| `NOTIFICATION_DISPATCH_ENABLED` | Kill switch, must be `true` to send |
| `CAMPAIGN_API_SECRET` | Secret for machine-to-machine campaign ingestion |
| `FIREBASE_SERVICE_ACCOUNT` *or* `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY` | Firebase Admin credentials for FCM v1 |
| `TMDB_READ_TOKEN` | TMDB token used by share previews and scheduled campaigns |
| `SITE_LOCK_SECRET` | Pepper for site lock hashing |
| `VITE_APP_URL` | Public site URL used when registering push endpoints |

### Render backend (`telegram-bot/`)

| Variable | Description |
| --- | --- |
| `PORT` | Provided by the host (defaults to `3000`) |
| `FRONTEND_URL` | Allowed CORS origin(s) |
| `PUBLIC_SITE_URL` | Public site URL used in emails and alerts |
| `VERCEL_APP_ORIGIN` | Origin of the Vercel API, used by the watchdog |
| `TELEGRAM_BOT_TOKEN` | Bot token from BotFather |
| `TELEGRAM_ADMIN_IDS` | Comma-separated Telegram user IDs allowed to administer |
| `TELEGRAM_CHANNEL_ID` | Optional channel for poster broadcasts |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Supabase connection (**server only**) |
| `TMDB_TOKEN` | TMDB read access token |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Razorpay credentials (**secret is server only**) |
| `ADMIN_MASTER_PASSWORD`, `ADMIN_HMAC_SALT` | Admin token authentication |
| `SITE_LOCK_KEY` | Fallback site lock secret |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Email delivery (the from address must be on a verified domain) |
| `ADMIN_EMAIL` | Admin address(es) for digests |
| `CRON_SECRET` | Secret for external cron triggers |

### GitHub Actions

| Name | Type | Description |
| --- | --- | --- |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | Repository secrets | Used by the keep-alive ping |
| `INTERNAL_WORKER_SECRET` | Repository secret | Authenticates the dispatch call |
| `PRODUCTION_NOTIFICATION_DISPATCH_ENABLED` | Repository variable | Set to `false` to pause the production dispatcher |

---

## Database

### Schema

All tables, RLS policies, RPCs and triggers live in `supabase/migrations/` (17 ordered migrations):

```bash
supabase db push
```

| Group | Tables |
| --- | --- |
| Catalog and community | `download_links`, `movie_reviews`, `movie_reports` |
| Access control | `admin_users`, `site_settings` |
| Devices and preferences | `notification_endpoints`, `notification_tokens` (view), `user_notification_preferences`, `notification_opt_outs` |
| Subscriptions | `movie_notify_requests`, `actor_notify_requests`, `genre_notify_requests` |
| Campaigns and delivery | `notification_campaigns`, `notification_deliveries` |
| Inbox and onboarding | `user_notifications`, `user_welcome_dispatches` |
| Telegram and watchdog | Poster subscribers and Agent Zyan tables (see the `20261206*` migrations) |

A baseline migration (`core_tables_and_rls_baseline`) defines the core application tables. All notification tables have RLS **enabled and forced**: anonymous access is revoked, authenticated users can only reach their own rows, and campaign and delivery data is admin- or service-role-only. Dispatch, scheduling, welcome and telemetry logic runs through RPCs that only the service role may execute.

> Tables created through the SQL editor need explicit grants, otherwise requests fail with `403`:
>
> ```sql
> GRANT SELECT, INSERT ON movie_reviews TO anon, authenticated;
> GRANT DELETE ON movie_reviews TO authenticated;
> ```

---

## API Reference

### Vercel serverless (`/api`)

| Endpoint | Auth | Purpose |
| --- | --- | --- |
| `GET /api/share` | None | Open Graph HTML for shared titles, then redirects to the app |
| `POST /api/site-lock/verify` | None (rate-limited) | Verify the site passcode with server-side PBKDF2 hashing |
| `GET, POST /api/notifications/preferences` | User JWT | Read and update notification preferences |
| `POST /api/notifications/register` | User JWT or anonymous | Register or refresh an FCM token |
| `POST /api/notifications/revoke` | User JWT or anonymous | Revoke a device token |
| `GET, POST, DELETE /api/notifications/subscriptions` | User JWT | Manage release subscriptions |
| `GET, PATCH /api/notifications/user` | User JWT | Fetch the inbox, mark as read, clear all |
| `POST /api/notifications/welcome` | User | Issue the first-login welcome notification |
| `POST /api/notifications/telemetry` | User | Record delivery and engagement events |
| `POST /api/notifications/campaigns` | Admin JWT or service key | Create or cancel campaigns |
| `POST /api/notifications/events` | Admin JWT or service key | Publish a release or update event |
| `POST /api/notifications/dispatch` | Worker secret + kill switch | Promote scheduled campaigns and send due deliveries |

### Render backend

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Health check, returns `{ "status": "ok" }` |
| `GET /api/home-feed` | Cached home feed of top titles |
| `GET /api/tmdb/*` | TMDB proxy with the token kept server-side |
| `GET /api/image/:size/*` | Cached image proxy for posters and backdrops |
| `POST /api/razorpay/create-order` | Create a Razorpay order (INR) |
| `POST /api/razorpay/verify-payment` | Verify the payment signature server-side |
| `POST /api/admin-login` | Exchange the admin credential for a salted HMAC token |
| `GET /api/admin-verify` | Validate an admin token |
| `GET, POST /api/admin/daily-digest` | Send the daily releases or trending digest by email |
| `GET /api/admin/email-broadcast/stats` | Registered-user count and past email campaigns |
| `GET /api/admin/zyan/status` | Agent Zyan watchdog status |
| `POST /api/admin/zyan/scan`, `POST /api/admin/zyan/action` | Run a scan or a repair action |

### Cloudflare Pages Functions (`functions/`)

| Route | Behaviour |
| --- | --- |
| `/api/notifications/*`, `/api/site-lock/*` | Proxied to the Vercel API |
| `/api/*` (everything else) | Proxied to the Render backend, with edge caching for images and the home feed |
| `/share/*` | Proxied to the Vercel share endpoint |
| `/sitemap.xml` | Generated dynamically |

---

## Telegram Bot

| Command | Access | Description |
| --- | --- | --- |
| `/start`, `/help` | Everyone | Welcome message and command guide |
| `/search <query>` | Everyone | Search TMDB and get quality buttons or season/episode keyboards for titles that have links |
| `/admin` | Admin | Open the admin menu |
| `/stats` | Admin | Live metrics for the catalog and notification system |
| `/list` | Admin | Recently updated titles and link configurations |
| `/searchadmin <query>` | Admin | Search and edit links through a guided 480p → 720p → 1080p flow |
| `/broadcast <msg>` (alias `/notify`) | Admin | Send a custom push alert to subscribers |
| `/zyan` | Admin | Agent Zyan watchdog alerts and status |

Release notifications are also mirrored to Telegram subscribers and an optional channel, with posters. Admin access is enforced by checking the sender's numeric Telegram ID against `TELEGRAM_ADMIN_IDS`.

---

## Notification System

```mermaid
flowchart LR
    A1["Admin saves a title"] --> EV["POST /api/notifications/events"]
    A2["Campaign manager"] --> CP["POST /api/notifications/campaigns"]
    A3["Automated release radar"] --> SCH["Smart IST scheduler<br/>8 daytime slots, max 8 per day"]
    SCH --> CP
    EV --> CAMP["Idempotent campaign"]
    CP --> CAMP

    BEAT["Render heartbeat<br/>every 2 min"] --> DIS["POST /api/notifications/dispatch"]
    GHA["GitHub Actions<br/>fallback"] --> DIS
    CAMP --> DIS
    CAMP --> TG["Telegram poster broadcast"]

    DIS --> PROMO["Promote scheduled campaigns"]
    PROMO --> LEASE["Reserve deliveries with a lease<br/>FOR UPDATE SKIP LOCKED"]
    LEASE --> SEND["Send via FCM v1"]
    SEND -- "failure" --> RETRY["Retry, fail or sweep expired leases"]
    SEND --> SW["Service worker shows notification<br/>deduplicated for 24 h"]
    SW --> TEL["Telemetry: open and click events"]
```

Quiet hours, per-category opt-outs and daily caps are enforced before a push is leased. An in-app inbox copy is always kept (and cleaned up after 30 days), even when push is suppressed. Email digests follow the user's email-channel preference.

---

## Agent Zyan Watchdog

Agent Zyan is a proactive health monitor that runs on the backend. It scans the database, APIs and edge proxy, auto-heals known failure patterns, raises Telegram alerts and exposes a dashboard in the admin console. A dedicated migration also protects against a false "running" status from `pg_cron`.

---

## Testing

The project uses the native Node.js test runner.

```bash
npm test
```

- `tests/api/`: API contracts, campaign scheduling, the dispatch worker, authorization, rate limiting, Telegram poster notifications and the watchdog
- `tests/client/`: component rendering, hooks and the notification sound fallback
- `tests/db/`: database fixtures and preflight scripts

Current status: **299 / 299 passing**.

---

## Project Structure

```
movieverify/
├── .github/workflows/        # Dispatch cron, diagnostics, Supabase keep-alive
├── api/                      # Vercel serverless functions
│   ├── notifications/        # campaigns, events, dispatch, register, ...
│   ├── site-lock/            # Passcode verification
│   ├── share.js              # Open Graph share pages
│   └── _lib/                 # Supabase server client, FCM worker, schedulers
├── docs/                     # Runbooks and implementation notes
├── functions/                # Cloudflare Pages Functions (API proxy, share, sitemap)
├── public/                   # manifest, service workers, _headers, robots.txt, sitemap
├── scripts/                  # Sitemap generator
├── src/
│   ├── components/           # UI, admin console, notification centre, legal modal, ...
│   ├── hooks/                # useTMDB, useSubscriptions, usePushNotifications, ...
│   ├── pages/                # Genre and actor listing pages
│   ├── services/             # Firebase client
│   ├── utils/                # Image optimisation, release scheduler, moderation, ...
│   ├── data/                 # Supabase client
│   ├── App.jsx
│   └── main.jsx
├── supabase/migrations/      # Schema, RLS, RPCs, triggers
├── telegram-bot/             # Express API, bot, Razorpay, proxy, email, watchdog
│   ├── handlers/             # userHandlers.js, adminHandlers.js
│   ├── telegramPosterNotifier.js
│   ├── zyanAgent.js
│   └── index.js
├── tests/                    # api, client and db tests
└── vercel.json               # Rewrites, cron and function settings
```

### Routes

| Route | Access | Description |
| --- | --- | --- |
| `/` | Public (site lock aware) | Home feed, releases views, search, support section, modals |
| `/genre/:genreSlug` | Public | Genre listing with load-more |
| `/actors`, `/actresses` | Public | Full actor and actress directories |
| `/admin` | Admin only | Admin console |
| `/share/:type/:id` | Public | Served by the share endpoint for crawlers, redirects people to `/?type=…&id=…` |

---

## Deployment

| Part | Platform | Notes |
| --- | --- | --- |
| Frontend and edge routing | **Cloudflare Pages** (`moviex.sbs`) | Serves the SPA and runs `functions/`; `public/_headers` sets caching and compression headers |
| Serverless API | **Vercel** | Notifications, site lock and share previews. Set the server variables and redeploy after changes |
| Backend service | **Render** (Web Service) | Root directory `telegram-bot`, build `npm install`, start `node index.js`, health check `/health` |
| Scheduling | Render heartbeat, **GitHub Actions**, Vercel cron | Dispatch every 2 minutes from the backend, with GitHub (every 5 minutes) and a daily Vercel cron as fallbacks, plus a twice-daily Supabase keep-alive |

---

## Security Notes

- **Admin access** needs a valid Supabase session **and** a row in `admin_users`. Backend admin endpoints use salted HMAC tokens.
- **Site lock** passcodes are hashed with PBKDF2 and verified on the server with rate-limited lockout.
- **CORS** on the backend uses an explicit origin allow-list.
- **Notification tables** use forced RLS, column-scoped grants and an append-only audit log.
- **Payments** are trusted only after **server-side signature verification**. A Razorpay webhook and payment ledger are not implemented yet.
- Keep the Supabase **service role key**, Razorpay **secret**, Firebase **private key**, Resend key, admin salts and worker secrets on the server only.

---

## Roadmap

- [ ] Razorpay webhook and payment ledger
- [ ] Route the remaining direct TMDB usage (genre pages) through the proxy
- [ ] Complete `.env.example` files for the frontend and the backend
- [ ] Add a `LICENSE` file
- [ ] Frontend end-to-end tests

---

## Disclaimer

MovieX does **not** host or store any media files. Titles, images and metadata are provided by TMDB, and trailers are embedded from third-party video platforms. Any external download links are entered manually by the site administrator, who is solely responsible for ensuring they have the right to distribute that content. This repository is intended for educational and portfolio purposes.

---

## Acknowledgements

- [TMDB](https://www.themoviedb.org/): *This product uses the TMDB API but is not endorsed or certified by TMDB.*
- [Supabase](https://supabase.com), [Firebase](https://firebase.google.com), [Cloudflare](https://www.cloudflare.com), [Vercel](https://vercel.com), [Render](https://render.com), [Razorpay](https://razorpay.com), [Resend](https://resend.com)
- [Framer Motion](https://www.framer.com/motion/), [Lucide](https://lucide.dev), [Tailwind CSS](https://tailwindcss.com)

---

## Author

**Akram**
B.Tech Computer Science, Brainware University

[![GitHub](https://img.shields.io/badge/GitHub-akramiyi-181717?style=flat-square&logo=github)](https://github.com/akramiyi)

If you like this project, consider giving it a ⭐