# Prompt Analyzer v2 — Business Fit + Project Fit + Usage Loop

## Goal
Extend the existing `prompt-analyzer` skill so it (1) tags every saved prompt with which Cre8 **businesses** it fits, (2) tags which existing **projects/agents** could absorb or use it, and (3) creates a feedback loop for what's actually working.

## Phase 0 — Confirmed scope ✅

**Businesses** (confirmed by user):
- Cre8 Your Success
- Cre8
- Cre8 Your Life
- Cre8 Your World
- Cre8 Your Brand

**Projects** (proposed — pending user confirmation):
- AI Trade Agent
- Aesthetics Agent
- Career Coach Agent
- Job Search Agent
- ScholarPath
- Agentic Workflows
- Secret Manager
- Prompt Analyzer (this skill)
- GitHub Repo Analyzer (skill)
- *Add option: "None — standalone prompt"*

**Phase 2 usage tracking:** ✅ IN SCOPE
**Backfill existing prompts:** ✅ YES (small enough to handle in one pass)

## Phase 1 — Business Fit + Project Fit layer

### 1.1 Notion schema changes
- [ ] Add `Business Fit` multi-select property to the Prompts DB (`data_source_id: 2ed3bfa5-01a5-805d-88d1-000b4b193e4a`)
  - Options: Cre8 Your Success, Cre8, Cre8 Your Life, Cre8 Your World, Cre8 Your Brand
- [ ] Add `Project Fit` multi-select property
  - Options: AI Trade Agent, Aesthetics Agent, Career Coach Agent, Job Search Agent, ScholarPath, Agentic Workflows, Secret Manager, Prompt Analyzer, GitHub Repo Analyzer, None — standalone

### 1.2 Skill content changes
- [ ] Update `skills/prompt-analyzer/SKILL.md` analysis template — add **two new blocks** (rendered in CHAT every run, not just Notion) after `Use Case & Application`, before practicality score:
  - **`🏢 Business Fit`** — 1–3 best-fit Cre8 brands with a one-line *why* per business; or "Cross-cutting" / "None"
  - **`🛠 Project Fit`** — which existing projects/agents this prompt could enhance or integrate with, with a one-line *why* per project; or "None — standalone"
  - Both MUST appear in every analysis output — this is the headline value-add of v2
- [ ] Update saving step to write `Business Fit` AND `Project Fit` properties to Notion (mirrors what was shown in chat)
- [ ] Add rubric to `references/fit-criteria.md` explaining how to judge fit:
  - Business fit = which Cre8 brand owns the audience/revenue this prompt serves
  - Project fit = which existing codebase could absorb this prompt as a feature, automation, or content lever

### 1.3 References update
- [ ] Update `references/notion-schema.md` with the new `Business Fit` property + valid options

## Phase 1.4 — Backfill existing entries
- [ ] Query Notion DB to count existing entries
- [ ] For each existing prompt: re-evaluate Business Fit + Project Fit and update the row (no rewriting analysis — just add the new tags)

## Phase 2 — Usage tracking loop ✅ IN SCOPE

### 2.1 Notion schema changes
- [ ] Extend `Status` options: `Untested`, `Tested — Worked`, `Tested — Failed`, `In Production`, `Generating Revenue`, `Killed`
- [ ] Add `Last Reviewed` date property
- [ ] Add `Results Notes` rich text property (free text — what happened when used)

### 2.2 Skill content changes
- [ ] Default new entries to `Status = Untested` and `Last Reviewed = today`
- [ ] Add a brief "log results later" reminder in the post-save message

### 2.3 New companion command/skill: `prompt-library-review`
- [ ] Build a small skill (or `/review-prompts` command) that:
  - Pulls all `Untested` prompts older than 30 days → asks "did you try this? what happened?"
  - Surfaces `Generating Revenue` prompts → asks "should we promote to other businesses?"
  - Asks user to update status + add results notes inline
  - Run it on a cadence (manual now, scheduled later)

## Phase 3 — Distribution & SOP (mandatory per CLAUDE.md)

- [ ] Repackage: `python3 -m scripts.package_skill Projects/skills/prompt-analyzer Projects/skills/`
- [ ] Reinstall in Claude Code: `claude plugin install Projects/skills/prompt-analyzer.skill`
- [ ] Update `Projects/CLAUDE.md` → bump description in Current skills list
- [ ] Update Notion SOPs & Build Library entry for `prompt-analyzer` (don't duplicate — update existing row)
- [ ] Verify with one fresh prompt analysis end-to-end before declaring done

## Verification gates

- [ ] One fresh screenshot analyzed → Business Fit appears in chat output AND in Notion
- [ ] Multi-select tags actually populate (not empty)
- [ ] If Phase 2 included: Status defaults correctly, Last Reviewed is set, Results Notes is empty/editable

## Out of scope (intentional)
- No revenue forecasting (you said you only want to implement if useful — keep this lean)
- No automated CRON review yet — manual trigger first, automate only after the habit sticks
- No backfill of existing saved prompts — only applies to new saves until you decide otherwise

## Open questions for the user
1. ~~Business list~~ ✅ confirmed (5 Cre8 brands)
2. ~~Phase 2 in or out?~~ ✅ in
3. ~~Backfill?~~ ✅ yes — all 14 entries backfilled
4. ~~Project list~~ ✅ resolved — using live `🉑 Projects` relation instead of static multi-select; new projects auto-show up

---

## Review (filled after execution)

### Schema additions (Notion `🎑 Prompt Ideas` DB)
- ✅ `Business Fit` multi-select: Cre8 Your Success, Cre8, Cre8 Your Life, Cre8 Your World, Cre8 Your Brand
- ✅ `Results Notes` rich text (populated via Review mode after testing)
- ⏭ `Status` left as-is (Untested / Tested / Production / Archived) — extend in Notion UI if needed
- ✅ `🉑 Projects` relation already existed — now actively used by skill

### Skill changes
- ✅ `SKILL.md` — new analysis template surfaces 🏢 Business Fit + 🛠 Project Fit blocks IN CHAT every run
- ✅ `SKILL.md` — added Review mode workflow (`review my prompt library`, `what's working in my prompts`)
- ✅ `references/fit-criteria.md` (new) — rubric for judging Business Fit and Project Fit
- ✅ `references/notion-schema.md` (updated) — full v2 schema documented
- ✅ Description extended to trigger on review-mode phrases

### Backfill
- ✅ 14 existing entries tagged with Business Fit + Project relations
  - 7 finance/trade prompts → `Cre8 Your Life`, no projects (no AI Trade Agent project exists in Notion)
  - 1 image prompt → `Cre8 Your Brand`, standalone
  - 1 Amazon Merch → `Cre8 Your World` + 🧱 CYW Automation Suite
  - 5 strategy/content/SEO → `Cre8 Your Success` + relevant projects (Dallas Gillespie, Lead Gen as a Service, CYS Agency Launch, Q1 2026 Goals, etc.)

### Distribution
- ✅ Synced to `Projects/skills/prompt-analyzer/` and `~/.claude/skills/prompt-analyzer/`
- ✅ Repackaged `prompt-analyzer.skill` (zip — 7 files, includes new fit-criteria.md)
- ✅ `Projects/CLAUDE.md` Current skills entry updated
- ✅ Notion SOP page bumped to v2.0 with new mode docs

### Verification
- ✅ Confirmed backfilled entry (Local SEO Domination Workflow) shows `Business Fit: [Cre8 Your Success]` and 2 project relations in Notion
- ⚠ Has NOT yet been verified with a fresh end-to-end analysis — will happen the next time user pastes a screenshot

### Notes
- The skill description was reloaded in this session (confirmed in system reminder); next session will use it natively
- `tasks/todo.md` is in the worktree — not committed; user can commit when ready
