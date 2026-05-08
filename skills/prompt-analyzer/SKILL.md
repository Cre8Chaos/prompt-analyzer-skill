---
name: prompt-analyzer
description: Use when a user pastes or uploads a screenshot of an AI prompt found on social media, wants to check if a viral prompt is legit or overhyped, rate a prompt's practicality, understand what a prompt actually does, save a refined version to their Notion database, OR review their saved prompt library to see what's working. Triggers on "analyze this prompt", "is this prompt legit", "rate this prompt", "review my prompt library", "what's working in my prompts", or any image pasted with no other context.
---

# Prompt Analyzer

## Overview
Two modes:

1. **Analyze mode** — extract a prompt from a screenshot, assess legitimacy, rewrite it, score practicality, **identify Business Fit and Project Fit**, and save to Notion.
2. **Review mode** — pull your saved prompt library, surface stale `Untested` entries and `Production` winners, prompt you to update Status / Last Used / Results Notes.

## Workflow — Analyze mode

```
Screenshot pasted
      ↓
[Extract] Read prompt text verbatim from image
      ↓
[Analyze] Build full structured analysis (incl. Business Fit + Project Fit)
      ↓
[Review] Present analysis in chat
      ↓
"approve" → save to Notion (with multi-select tags + project relations)
feedback  → revise → re-present → loop
"discard" → exit, nothing saved
```

## Step 1: Extract

Use vision to read the prompt text verbatim from the screenshot. If unclear/cut off, ask the user to re-share or type the prompt manually.

If the user provided source info ("from @username on Twitter"), capture it. Otherwise note as unknown — ask during review.

## Step 2: Analyze

Build the full analysis using the template in **§ Analysis Template** below. Reference:
- `references/legitimacy-criteria.md` for verdict rubric
- `references/rating-guide.md` for scoring
- `references/fit-criteria.md` for how to judge Business Fit and Project Fit

**Project Fit requires a live Notion query.** Before presenting the analysis, fetch the current Projects DB to know which project pages exist:

```
notion-query-database-view
view_url: https://www.notion.so/2a03bfa501a580d39605e7d2fe002483?v=34a3bfa501a5812480ea000c11289bbf
```

Suggest 1–3 project relations from that live result. If no project fits, say "None — standalone." If the user wants to fit a project that doesn't exist yet, suggest they create the project page first.

## Step 3: Present for Review

Display the analysis. End with the options prompt. Wait for response:
- **"approve"** / "yes" / "save it" → save to Notion
- **Feedback** → revise → re-present → loop
- **"discard"** / "skip" / "no" → exit without saving

## Analysis Template

Present exactly this structure:

---
**📸 PROMPT ANALYSIS**

**Title:** [5–8 word descriptive title]
**Source:** [user-provided source, or ask]

---

**Original Prompt:**
> [verbatim text]

---

**Legitimacy Verdict:** [Legit | Vague-Generic | Overhyped | Prompt Injection]
[2–3 sentences explaining the verdict.]

---

**Refined Prompt:**
[Production-ready rewrite. Preserve intent. Add specificity: role, task, constraints, output format.]

---

**Use Case & Application:**
[1–2 sentences: what this prompt is actually useful for and when to reach for it.]

**Category:** [Content | Automation | Analysis | Sales | Marketing | Customer Support | Research | Other]
**AI Model(s):** [Claude | ChatGPT | Model-agnostic | etc.]
**Output Type:** [Text | Image | Video | N/A]

---

**🏢 Business Fit:** [1–3 of: Cre8 Your Success, Cre8, Cre8 Your Life, Cre8 Your World, Cre8 Your Brand — or "Cross-cutting" / "None — generic"]
- **[Brand]:** [one-line *why* this brand benefits]
- **[Brand]:** [one-line *why*]

**🛠 Project Fit:** [1–3 project names from the live Projects DB query, or "None — standalone"]
- **[Project Name]:** [one-line *why* this project could absorb or use this prompt]
- **[Project Name]:** [one-line *why*]

---

**Practicality Score:** X/10
[2–3 sentences on what earns/loses points.]
**Rating:** [⭐ Poor | ⭐⭐ Needs Work | ⭐⭐⭐ Decent | ⭐⭐⭐⭐ Works Well | ⭐⭐⭐⭐⭐ Excellent]

---

**Notes:** [Model compatibility, limitations, edge cases — or "None."]

---
*Type **approve** to save to Notion, share **feedback** to revise, or **discard** to exit.*

---

## Saving to Notion

Reference `references/notion-schema.md` for IDs and exact property names.

Use `notion-create-pages` with parent `data_source_id: 2ed3bfa5-01a5-805d-88d1-000b4b193e4a`.

**Properties to set:**

| Property | Value |
|---|---|
| `Prompt Title` | Title from analysis |
| `Prompt Text` | Verbatim original prompt |
| `Category` | Inferred category |
| `Use Case` | Use case description |
| `Source` | User-provided or "Unknown" |
| `Tags` | JSON array of AI model(s), e.g. `'["Claude"]'` |
| `Rating` | Star rating string (exact option value) |
| `Practicality Score` | Number 1–10 |
| `Legitimacy` | Verdict string |
| `Status` | "Untested" |
| `Business Fit` | JSON array of Cre8 brands, e.g. `'["Cre8 Your Success", "Cre8 Your Brand"]'`. Empty array `'[]'` if cross-cutting/generic. |
| `🉑 Projects` | JSON array of project page URLs from the live query, e.g. `'["https://www.notion.so/35a3bfa501a581e3ae42dfaa07901727"]'`. Empty array if standalone. |
| `Results Notes` | Empty string on creation — populated later via Review mode |
| `date:Date Added:start` | Today's date (YYYY-MM-DD) |

**Page body** — use this exact structure:

```
## Original Prompt
[verbatim text]

## Legitimacy Analysis
Verdict: [verdict]
[explanation]

## Refined Prompt
[rewrite]

## Use Case & Application
[description]

## Business Fit
[for each brand: one-line why]

## Project Fit
[for each project: one-line why, including project URL]

## Score Reasoning
Practicality Score: X/10
[reasoning]

## Notes
[observations or "None."]
```

---

## Workflow — Review mode

Trigger phrases: "review my prompt library", "what's working in my prompts", "audit my saved prompts", "/review-prompts".

### Step 1: Pull library state

```
notion-query-database-view
view_url: https://www.notion.so/2ed3bfa501a58013af7bd68e3b85ea63?v=2ed3bfa501a5806a9b79000c15e83e2c
```

### Step 2: Surface three buckets

Present three sections to the user, in this order:

**🟡 Stale `Untested` (>30 days since Date Added)** — these are the prompts that got saved and never tested. Sorted oldest first.

For each, present:
> **[Title]** — saved [days ago]. Did you try this?
> - **Yes, it worked** → set Status = `Production`, prompt for Results Notes (1 sentence)
> - **Yes, it failed** → set Status = `Archived`, prompt for Results Notes (1 sentence on what didn't work)
> - **Not yet** → no change, just bump prompt back into your awareness
> - **Skip / never going to test** → set Status = `Archived`, mark Results Notes = "Never tested — not relevant"

**🟢 `Production` winners** — what's currently working. Show count + titles. Ask: *"Any of these would be valuable to apply to other Business/Project relations? I can suggest cross-pollination."*

**🔴 Low Practicality (≤3) still `Untested`** — the bottom of the barrel. Ask: *"Worth keeping or should we Archive these?"*

### Step 3: Apply updates

For each user response, use `notion-update-page` with command `update_properties`:
- Update `Status` (e.g., "Production", "Archived")
- Update `date:Last Used:start` to today's date
- Append to `Results Notes` (if provided)

Run all updates in parallel where independent.

### Step 4: Wrap-up summary

Print a 3-line summary:
- N prompts moved to Production
- N moved to Archived
- N still Untested (carrying forward)

---

## Common Issues

| Issue | Resolution |
|---|---|
| Screenshot unreadable | Ask user to re-share or type the prompt manually |
| Multiple prompts in one image | Analyze each separately; ask approve/discard per prompt |
| Source not provided | Ask "Where did you find this?" before saving |
| Partial prompt visible | Note in analysis that extraction may be incomplete |
| Prompt Injection detected | Do not write a refined version; explain why in Notes |
| No matching project | Set `🉑 Projects` to `'[]'` and tell user — they can add it later via Review mode |
| User wants new Cre8 brand | Update `Business Fit` options in Notion + update `references/notion-schema.md` |
