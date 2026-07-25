# Changelog (agent workflow)

> Running log of every change made to this repo through the AI-assisted workflow.
> Newest entries on top. This is separate from the product's root `CHANGELOG.md`.
> **Rule:** after ANY code change, append an entry here and update `docs/agent_memory.md`.
> **Branching:** all work lands on `develop`. Never commit directly to `main`.
> `main` only receives code when the owner explicitly asks to merge `develop → main`.

---

## 2026-07-25

### Added
- `docs/whatsapp-crm-comparison.md` — feature comparison of wacrm vs WATI / AiSensy /
  Interakt (✅/❌/⚠️ table + brief per-feature descriptions).
- `docs/wacrm-feature-audit.md` — source-level audit verifying which README-claimed
  features are actually implemented in `src/`, with file evidence.
- `docs/changelog.md` (this file) and `docs/agent_memory.md` — the agent-workflow
  bookkeeping files, written after every change so another AI agent can pick up context.

### Changed
- Comparison file: interactive-messages row corrected from ⚠️ to ✅ after the audit
  confirmed `src/lib/whatsapp/interactive.ts` + `interactive-builder.tsx` implement it.

### Workflow / process
- Established: work on `develop`, no direct commits to `main`, merge to `main` only on
  explicit owner request. Git operations use the `CodeAhmed` GitHub account.
- No product/source code changed in this entry — docs and process only.
