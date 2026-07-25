# WhatsApp CRM — Feature Comparison

**wacrm (free / open-source)** vs **WATI** vs **AiSensy** vs **Interakt**

> ✅ = available · ❌ = not available · ⚠️ = partial / limited / plan-dependent
> Paid platforms' features vary by plan tier — verify against their current pricing pages.
> wacrm rows reflect its README/feature list; some rich-message types may need UI work as it's a template.

| # | Feature | wacrm (free/OSS) | WATI | AiSensy | Interakt |
|---|---------|:----------------:|:----:|:-------:|:--------:|
| 1 | Send / receive text messages | ✅ | ✅ | ✅ | ✅ |
| 2 | Rich media (image, video, audio, docs, location, contacts) | ✅ | ✅ | ✅ | ✅ |
| 3 | Interactive messages (buttons, list menus, CTA) | ✅ | ✅ | ✅ | ✅ |
| 4 | Meta-approved template messages | ✅ | ✅ | ✅ | ✅ |
| 5 | Broadcast / bulk campaigns (with personalization) | ✅ | ✅ | ✅ | ✅ |
| 6 | Shared team inbox (multi-agent, assignment, notes) | ✅ | ✅ | ✅ | ✅ |
| 7 | Contacts + tags + custom fields + CSV import | ✅ | ✅ | ✅ | ✅ |
| 8 | Sales pipeline / Kanban deals | ✅ | ⚠️ | ❌ | ⚠️ |
| 9 | No-code chatbot / automation builder | ✅ | ✅ | ✅ | ✅ |
| 10 | AI reply / GPT bot | ✅ (BYO key + KB/RAG) | ⚠️ add-on | ⚠️ add-on | ⚠️ add-on |
| 11 | Knowledge base (answers from your own docs) | ✅ | ❌ | ❌ | ❌ |
| 12 | Analytics / delivery + read tracking dashboard | ✅ | ✅ | ✅ | ✅ |
| 13 | Roles & permissions (owner/admin/agent/viewer) | ✅ | ✅ | ✅ | ✅ |
| 14 | Public REST API / developer API | ✅ | ✅ | ✅ | ✅ |
| 15 | Webhooks | ✅ | ✅ | ✅ | ✅ |
| 16 | Click-to-WhatsApp Ads tooling | ❌ | ✅ | ✅ | ✅ |
| 17 | E-commerce / product catalog / Shopify | ❌ | ✅ | ✅ | ✅ |
| 18 | Pre-built integrations (HubSpot, Zoho, Zapier…) | ❌ (DIY via API) | ✅ | ✅ | ✅ |
| 19 | Mobile app for agents (iOS/Android) | ❌ (responsive web) | ✅ | ✅ | ✅ |
| 20 | Managed Meta onboarding + green-tick help | ❌ | ✅ | ✅ | ✅ |
| 21 | Dedicated support / SLA | ❌ (community) | ✅ | ✅ | ✅ |
| 22 | MCP server (drive from Claude / Cursor) | ✅ | ❌ | ❌ | ❌ |
| 23 | Full data ownership / self-host | ✅ | ❌ | ❌ | ❌ |
| 24 | Free of subscription cost | ✅ | ❌ | ⚠️ free tier | ❌ |

---

## Brief feature descriptions

1. **Send / receive text messages** — The baseline: two-way plain-text chat over the WhatsApp Business API.
2. **Rich media** — Send/receive images, video, audio notes, PDFs/documents, location pins, and contact cards — not just text.
3. **Interactive messages** — Tappable reply **buttons**, **list menus**, and call-to-action buttons (open URL / call number) that make chats feel like an app instead of typing. *(wacrm: verified implemented — `src/lib/whatsapp/interactive.ts` + user-facing `interactive-builder.tsx`.)*
4. **Template messages** — Pre-approved-by-Meta message formats. Required to message a customer **first** or outside the 24-hour reply window (e.g. order updates, OTPs, promos).
5. **Broadcast / bulk campaigns** — Send one template to many contacts at once, with per-recipient variables (name, order #), plus delivery/read stats.
6. **Shared team inbox** — One WhatsApp number staffed by multiple agents: assign chats, set status, add private notes — so nobody double-replies.
7. **Contacts + tags + custom fields + CSV import** — A lightweight contact database: label people, add your own fields, bulk-import, and de-duplicate.
8. **Sales pipeline / Kanban** — Track deals through stages (New → Qualified → Won) on a drag-and-drop board, linked to conversations. *(wacrm's strength; the paid marketing tools are weaker here.)*
9. **No-code chatbot / automation builder** — Visually build flows: triggers (keyword, new contact, schedule) → conditions → actions (reply, tag, webhook, wait). No coding.
10. **AI reply / GPT bot** — AI drafts or auto-sends replies. *wacrm bundles this with your own OpenAI/Anthropic key (no per-seat AI fee); the paid tools charge for it as an add-on.*
11. **Knowledge base (RAG)** — Feed it your FAQs/policies/product docs and the AI answers **from your own content** via hybrid search (full-text + vector). *Unique to wacrm here.*
12. **Analytics dashboard** — Response times, daily volume, pipeline value, delivery/read rates, activity feed.
13. **Roles & permissions** — Access levels: owner, admin, agent, viewer — so agents don't see admin settings or each other's data.
14. **Public REST API** — Programmatic access to your CRM (scoped, revocable keys) to build custom automations/integrations.
15. **Webhooks** — Push events (new message, new contact) to your own systems in real time.
16. **Click-to-WhatsApp Ads tooling** — Run/track Facebook & Instagram ads that open a WhatsApp chat, with lead capture and retargeting. *(Marketing platforms' specialty; not in wacrm.)*
17. **E-commerce / catalog** — Show products, carts, and checkout inside WhatsApp; sync with Shopify. *(Interakt's specialty; not in wacrm.)*
18. **Pre-built integrations** — One-click connectors to HubSpot, Zoho, Zapier, Shopify, etc. With wacrm you wire these yourself via the API/webhooks.
19. **Mobile app for agents** — Native iOS/Android apps so agents reply on the go. wacrm is a responsive web app (works on mobile browsers, no native app).
20. **Managed Meta onboarding + green tick** — The provider gets your number approved on the WhatsApp Business API and helps secure the verified green-tick badge. With wacrm you do this Meta setup yourself.
21. **Dedicated support / SLA** — Human support with response guarantees. wacrm is self-support / community.
22. **MCP server** — Model Context Protocol server that lets AI assistants (Claude, Cursor) read/act on your CRM. *Unique to wacrm.*
23. **Full data ownership / self-host** — You run it on your own server; your data never sits on a vendor's SaaS. *Unique to wacrm.*
24. **Free of subscription** — No monthly software fee. wacrm is fully free (MIT); AiSensy has a limited free tier; WATI and Interakt are paid-only. **Note:** none of them make Meta's per-message WhatsApp charges free — that bill always applies.

---

### The bottom line
- **wacrm** wins on **cost, data ownership, built-in AI + knowledge base, open API, and MCP** — best for solo operators / dev-capable teams doing **support + sales pipeline**.
- **WATI / AiSensy / Interakt** win on **convenience & ecosystem** — managed onboarding, mobile apps, e-commerce/catalog, click-to-WhatsApp ads, pre-built integrations, and human support.
- **Everyone still pays Meta** per message (free inbound/service replies today; broadcasts & templates paid; metered from Oct 1, 2026). wacrm just removes the **subscription + BSP markup**.

*Specialties:* AiSensy → marketing/broadcast + ads · WATI → all-round inbox + chatbot · Interakt → e-commerce/Shopify.
