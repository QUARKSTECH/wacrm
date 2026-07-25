# wacrm — Source-Level Feature Audit

**Date:** 2026-07-25
**Repo audited:** `QUARKSTECH/wacrm` (branch: `develop`), a mirror of upstream `ArnasDon/wacrm`.
**Method:** Direct inspection of `src/` — routes, libs, and UI components — not the README's marketing copy.
**Legend:** ✅ implemented (code verified) · ⚠️ partial / receive-only / backend-only · ❌ not found in code.

---

## 1. Summary verdict

wacrm's README claims are **largely accurate**. Core CRM + WhatsApp messaging, interactive
messages, media, reactions, templates, a public API, two automation systems, AI with a
knowledge base, and an MCP server are **all present in code**. The genuine gaps are the
"ecosystem" pieces: **no e-commerce/catalog, no pre-built third-party integrations, no native
mobile app** — consistent with it being a self-host template rather than a managed SaaS.

One correction to the earlier README-based comparison: **interactive messages are fully
implemented and user-facing** (not "may need UI work" as first assumed).

---

## 2. Verified feature map (with code evidence)

| Feature | Status | Evidence (path) |
|---|:---:|---|
| Send/receive text | ✅ | `src/lib/whatsapp/send-message.ts` (`VALID_MESSAGE_TYPES` includes `text`) |
| Rich media (image/video/document/audio) | ✅ | `send-message.ts` `MEDIA_KINDS = ['image','video','document','audio']`; `meta-api.media.test.ts` |
| Interactive messages (buttons + list menus) | ✅ | `src/lib/whatsapp/interactive.ts`; UI: `src/components/interactive/interactive-builder.tsx`, `interactive-preview.tsx` |
| Message reactions | ✅ | `src/app/api/whatsapp/react/route.ts`; `meta-api.ts` (`type: 'reaction'`) |
| Meta-approved templates (full builder + lifecycle) | ✅ | `template-send-builder.ts`, `template-components.ts`, `template-validators.ts`, `template-webhook.ts`, `template-lifecycle.test.ts` |
| WhatsApp Flows (form flows) | ⚠️ | Referenced in `send-message.ts` / `meta-api.ts` (`type: 'flow'`); not a full standalone builder |
| Location / contact-card messages | ⚠️ | Inbound handled (`resolve-conversation.ts` `contacts`); not in outbound `VALID_MESSAGE_TYPES` |
| Sticker messages | ❌ | Not in `MEDIA_KINDS` or send path |
| Broadcast / bulk campaigns | ✅ | `src/lib/whatsapp/broadcast-core.ts`; `src/app/(dashboard)/broadcasts`; `api/whatsapp/broadcast` |
| Shared team inbox (assign/status/notes) | ✅ | `src/app/(dashboard)/inbox`; `src/components/inbox/*` (message-thread, composer, bubble) |
| Contacts + tags + custom fields + CSV import | ✅ | `src/app/(dashboard)/contacts`; `api/contacts/[id]/tags`; `custom-fields-manager.tsx` |
| Sales pipeline / Kanban | ✅ | `src/app/(dashboard)/pipelines` |
| No-code automations (trigger-based engine) | ✅ | `src/lib/automations/engine.ts`, `validate.ts`; `api/automations/{engine,cron}`; `automation-builder.tsx` |
| Visual flow builder (separate from automations) | ✅ | `src/app/(dashboard)/flows`; `src/components/flows/flow-canvas.tsx`; `api/flows/*` |
| AI reply drafts | ✅ | `api/ai/draft`; providers in `src/lib/ai/providers/` (OpenAI + Anthropic) |
| AI auto-reply bot | ✅ | `api/ai/autoreply/[conversationId]` |
| Knowledge base (RAG, hybrid search) | ✅ | `api/ai/knowledge`, `.../reindex`; playground `api/ai/playground` |
| Analytics dashboard | ✅ | `src/app/(dashboard)/dashboard`; `src/lib/dashboard/` |
| Roles & permissions (owner/admin/agent/viewer) | ✅ | `src/app/(dashboard)/agents`; `api/account/members`, `transfer-ownership` |
| Team invites (by link/token) | ✅ | `api/invitations/[token]/{peek,redeem}`; `src/app/join/[token]` |
| Public REST API (`/api/v1`, scoped keys) | ✅ | `api/v1/{contacts,conversations,messages,broadcasts,webhooks,me}`; `api/account/api-keys` |
| Outbound webhooks | ✅ | `api/v1/webhooks/[id]`; `src/lib/webhooks/` |
| MCP server (drive from Claude/Cursor) | ✅ | `mcp-server/` (has `src/`, `server.json`, README) |
| Notifications | ✅ | `src/app/(dashboard)/notifications` |
| Encryption of WhatsApp tokens (AES-256-GCM) | ✅ | `src/lib/whatsapp/encryption.ts` |
| Webhook signature verification (HMAC) | ✅ | `src/lib/whatsapp/webhook-signature.ts` |
| Rate limiting | ✅ | `src/lib/rate-limit.ts` |
| E-commerce / product catalog / Shopify | ❌ | No catalog/product-message/shopify code (grep hits were false positives in custom-fields/themes) |
| Pre-built integrations (HubSpot/Zoho/Zapier/Salesforce) | ❌ | None found; integrate via public API + webhooks instead |
| Native mobile app (iOS/Android) | ❌ | Web app only (Next.js, responsive) |
| Click-to-WhatsApp Ads tooling | ❌ | No dedicated ad-campaign module |
| Managed Meta onboarding / green-tick service | ❌ | N/A — self-host; you configure Meta yourself |

---

## 3. Architecture notes (for future dev/AI-agent context)

- **Framework:** Next.js 16 App Router. Routes under `src/app/(dashboard)` (UI) and `src/app/api` (server).
- **Data/services:** Supabase (Postgres + Auth + Storage + RLS + Realtime). Migrations in `supabase/migrations/`.
- **WhatsApp core** lives in `src/lib/whatsapp/`. Outbound send goes through `send-message.ts`
  (`VALID_MESSAGE_TYPES = text | template | interactive | image | video | document | audio`);
  reactions have their own route.
- **Two automation systems coexist:** `automations/` (trigger→condition→action engine, cron-driven)
  and `flows/` (visual canvas). Don't conflate them when editing.
- **AI** is provider-abstracted (`src/lib/ai/providers/`), bring-your-own OpenAI/Anthropic key;
  knowledge base supports hybrid retrieval (full-text + pgvector).
- **Security primitives already present:** AES-256-GCM token encryption, HMAC webhook verification,
  RLS, rate limiting. Preserve these when modifying request paths.
- **Tests:** extensive `*.test.ts` colocated (vitest). Run before committing changes.

---

## 4. Gaps to build if you want feature-parity with WATI/AiSensy/Interakt

1. **Product catalog / commerce** (Shopify sync, product messages, carts).
2. **Pre-built integration connectors** (or a Zapier/webhook recipe library).
3. **Native/PWA mobile app** for agents.
4. **Click-to-WhatsApp ad** campaign + attribution tooling.
5. **Sticker + outbound location/contact-card** message types (partial today).
6. **Full WhatsApp Flows builder** (currently only referenced, not a standalone builder).
