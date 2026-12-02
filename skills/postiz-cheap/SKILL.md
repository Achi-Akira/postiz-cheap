---
name: postiz-cheap
description: Set up, run and use Postiz-cheap, a self-hosted Next.js social media scheduler with a content calendar, AI post writer and social marketing agent that publishes to YouTube, TikTok, Instagram, X, Facebook, LinkedIn, Threads and Pinterest through MuAPI. Use when the user mentions Postiz-cheap or wants to self-host a social scheduler, configure its .env (PostgreSQL, Google sign-in, MuAPI, Stripe), connect accounts, schedule or publish posts, call its API routes, deploy it safely, or debug posts that stay scheduled or fail.
---

# Postiz-cheap

A self-hosted social media scheduler: a calendar of scheduled, processing, published and failed posts, a composer with per-platform copy, options and previews, an AI writer, a chat agent for ideas, and a gallery of published videos. It's built with Next.js 16 (App Router), React 19, PostgreSQL through Prisma, NextAuth with Google sign-in, and MuAPI for AI, account connections and publishing.

This repo is the app, not a hosting service. The user pays for their own server, database and provider usage (MuAPI, and Stripe if they enable it).

## Set up

```bash
npm install
cp .env.example .env
npx prisma db push      # create the tables
npm run dev             # http://localhost:3000
```

`.env`:

| Variable | Needed | Notes |
|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL. The sample uses a pooled URL with `pgbouncer=true` |
| `DIRECT_URL` | Recommended | Direct PostgreSQL URL for Prisma commands |
| `NEXTAUTH_URL` | Yes | `http://localhost:3000` locally, or the HTTPS domain in production |
| `NEXTAUTH_SECRET` | Yes | A long random value, for example from `openssl rand -base64 32`. Never use the built-in fallback publicly |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Yes | Google OAuth client for sign-in |
| `MUAPIAPP_API_KEY` | For AI and publishing | Server-side only; never in a `NEXT_PUBLIC_` variable |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Optional | Only for credit checkout |

Google OAuth redirect URI: `<NEXTAUTH_URL>/api/auth/callback/google`, matching exactly.

Secrets come from the user. Never invent them, print them or commit `.env`. Rotate any that were exposed.

Before writing code, read `AGENTS.md`: this is Next.js 16, which differs from older versions, and its docs are in `node_modules/next/dist/docs/`.

## Use it

1. Sign in with Google.
2. **Integrations:** connect social accounts through MuAPI. Rename or disconnect them under the accounts list.
3. **Create a post** from a calendar slot or the composer: choose platforms, attach media, write copy per platform, and set options such as privacy, tags, YouTube category and made-for-kids, TikTok duet and stitch, or the Pinterest link.
4. Optionally draft with the **AI writer** (title, caption, tags for a platform and tone), or brainstorm in the **Agents** workspace.
5. Preview, then **publish now** or **schedule** it.

Text limits the composer checks: YouTube 5,000; TikTok and Instagram 2,200; X 280; Facebook 63,206; LinkedIn 3,000; Threads and Pinterest 500. Platforms may apply stricter rules.

Publishing posts to real accounts is public and hard to undo. Show the user the final text, media, accounts and time, and get a clear yes before publishing or scheduling on their behalf. AI drafts are a starting point: check them for accuracy, rights and each platform's rules.

## API routes (`src/app/api`, most need a signed-in session)

| Route | Methods | Does |
|---|---|---|
| `/api/posts` | GET, POST | List posts; create a scheduled post or publish now. **GET also triggers due posts and polls their status** |
| `/api/posts/[id]` | PATCH, DELETE | Edit, publish now, remove |
| `/api/social/connect` | POST | Start connecting an account |
| `/api/social/accounts`, `/api/social/accounts/[id]` | GET, PATCH, DELETE | List, rename, disconnect accounts |
| `/api/ai/generate` | POST | Title, copy and tags for a platform |
| `/api/agent/chat` | POST | Social marketing agent chat |
| `/api/upload`, `/api/media` | POST, GET | Upload and list media |
| `/api/stripe/checkout`, `/api/stripe/webhook` | POST | Optional credit checkout |

## Before deploying publicly

- **No background scheduler.** Due posts are only published when an authenticated `GET /api/posts` runs, for example when someone opens the calendar. For reliable scheduling, add a worker or a cron job that calls it, and tell the user.
- **Remove the demo login.** `src/lib/auth.js` has a "Demo / Admin Account" credentials provider that doesn't check a password. Remove or replace it before the app is reachable by anyone else.
- Use HTTPS, set `NEXTAUTH_URL` to the public domain, keep secrets in the host's secret manager, and back up PostgreSQL.
- With Stripe, point the webhook at `/api/stripe/webhook` and set its signing secret. The credit packs are defined in `src/lib/config.js`.

## Troubleshooting

| Problem | Check |
|---|---|
| Google callback error | The redirect URI exactly matches `${NEXTAUTH_URL}/api/auth/callback/google` |
| Prisma commands fail | `DIRECT_URL` reaches PostgreSQL directly |
| AI or connect routes report a missing key | `MUAPIAPP_API_KEY` is set server-side, then restart |
| Posts stay "scheduled" | Nothing is calling `GET /api/posts`; there's no background scheduler |
| Demo data instead of saved posts | Database unreachable; some routes fall back to an in-memory demo store |
| Stripe fails | All three Stripe variables, the webhook URL and the signing secret |

Postiz-cheap is independent and not affiliated with Postiz.
