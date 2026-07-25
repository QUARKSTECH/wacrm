# Agent Memory — wacrm

> Context handoff for any AI coding agent working on this repo. Read this first.
> Keep it current: after ANY code change, update this file **and** `docs/changelog.md`.

---

## What this project is
**wacrm** — a self-hostable, open-source (MIT) CRM template for WhatsApp. Fork → customise →
deploy model; not a SaaS. Upstream: `ArnasDon/wacrm`. This working copy: `QUARKSTECH/wacrm`.

## Repos & accounts
- **Origin remote:** `https://github.com/QUARKSTECH/wacrm.git`
- **Git identity for commits/pushes:** GitHub account **CodeAhmed** (owner: QUARKSTECH).
- Upstream source of truth: `ArnasDon/wacrm`.

## Branching & release rules (IMPORTANT — owner's policy)
- **All work happens on `develop`.**
- **Never commit or push directly to `main`.**
- `main` receives code **only** when the owner *explicitly* says to merge `develop → main`.
- After any code change: append to `docs/changelog.md` and update this file.

## Tech stack
- **Framework:** Next.js 16 (App Router), React 19, TypeScript, Tailwind v4.
- **Backend/data:** Supabase — Postgres + Auth + Storage + RLS + Realtime. Migrations in `supabase/migrations/`.
- **WhatsApp:** Meta Cloud API (official WhatsApp Business API). Core lib in `src/lib/whatsapp/`.
- **AI:** provider-abstracted (`src/lib/ai/providers/`), bring-your-own OpenAI/Anthropic key;
  knowledge base uses hybrid retrieval (Postgres full-text + pgvector).
- **Tests:** vitest, colocated `*.test.ts`. Run tests before committing.

## Code map (where things live)
- `src/app/(dashboard)/` — UI routes: inbox, contacts, pipelines, broadcasts, automations,
  flows, agents, dashboard, notifications, settings.
- `src/app/api/` — server routes. Public API under `src/app/api/v1/`. WhatsApp under `api/whatsapp/`.
- `src/lib/whatsapp/` — send/receive, templates, interactive, encryption, webhook signature.
- `src/lib/automations/` (trigger→action engine) and `src/lib/flows/` — TWO separate systems; don't conflate.
- `mcp-server/` — standalone MCP server to drive the CRM from Claude/Cursor.

## Key implementation facts (verified 2026-07-25 — see docs/wacrm-feature-audit.md)
- Outbound message types: `text | template | interactive | image | video | document | audio`
  (`src/lib/whatsapp/send-message.ts` → `VALID_MESSAGE_TYPES` / `MEDIA_KINDS`). Reactions via `api/whatsapp/react`.
- Interactive buttons + list menus are implemented AND user-facing (`interactive-builder.tsx`).
- NOT implemented: e-commerce/catalog, Shopify, third-party integrations (HubSpot/Zoho/Zapier),
  native mobile app, click-to-WhatsApp ads, stickers, outbound location/contact cards, full Flows builder.
- Security already in place — preserve when editing request paths: AES-256-GCM token encryption
  (`encryption.ts`), HMAC webhook verification (`webhook-signature.ts`), RLS, rate limiting.

## Business/context notes
- "Free" = the CRM software is free (MIT), replacing paid SaaS (WATI/AiSensy/Interakt).
  WhatsApp messaging still runs on Meta's metered API (free inbound/service replies today;
  broadcasts/templates paid; service messages become metered from 2026-10-01).
- Fully-free hosting path: self-host Supabase (Docker) + free Node host, connect direct to Meta
  (no BSP markup).

## Env / setup essentials (from .env.local.example)
Required: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`,
`ENCRYPTION_KEY` (64 hex chars), `META_APP_SECRET`. Recommended: `NEXT_PUBLIC_SITE_URL`.

## Current state
- On branch `develop`. Latest work: added `docs/` comparison, audit, and these workflow files.
  No product source code changed yet. See `docs/changelog.md` for the log.
