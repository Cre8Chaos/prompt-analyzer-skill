# Prompt Analyzer Skill

A Claude Code skill that analyzes AI prompts from social media — from a screenshot *or* a link to the post — checking legitimacy, scoring practicality, rewriting a refined version, and saving to your Notion database.

## What It Does

Paste a screenshot **or a link** to any viral prompt you find online. The skill will:

1. **Extract** the prompt text — from the image using vision, or by fetching the post link
2. **Analyze** it for legitimacy (Legit / Vague-Generic / Overhyped / Prompt Injection)
3. **Rewrite** a refined, production-ready version
4. **Score** it 1–10 on practicality with reasoning
5. **Let you review** the analysis before anything is saved
6. **Save** approved entries to your 🎑 Prompt Ideas Notion database

## Installation

```bash
claude plugin install github:Cre8Chaos/prompt-analyzer-skill
```

Or clone and install locally:

```bash
git clone https://github.com/Cre8Chaos/prompt-analyzer-skill.git
claude plugin install ./prompt-analyzer-skill/prompt-analyzer.skill
```

## Prerequisites

- [Claude Code](https://claude.ai/code) installed (desktop, mobile, or Mac app)
- Notion MCP authenticated in Claude Code
- Access to the 🎑 Prompt Ideas Notion database

## Usage

In any Claude Code session, paste a screenshot **or a link to a post** from social media and say:

- `"analyze this prompt"` — full analysis + save to Notion
- `"is this prompt legit"` — focus on legitimacy check
- `"rate this prompt"` — focus on practicality score

Or just paste the image (or URL) with no text — the skill will trigger automatically.

### Screenshot vs. Link

| Input | Behavior |
|---|---|
| **Screenshot** | Vision reads the prompt text directly. Works for any platform. |
| **Public link** (many blogs, Reddit, some X posts) | The skill fetches the post and extracts the text automatically. The URL is saved as the **Source**. |
| **Blocked link** (Facebook, Instagram) | These platforms block automated reading. The skill saves the URL as the **Source**, then asks you to paste the prompt text or drop a screenshot so analysis can still run. |

> **Note:** Facebook and Instagram require a logged-in session and return `403 Forbidden` to automated fetches, so their links can't be read directly — the link is still captured as the source.

### Review Loop

After the analysis is presented, you have three options:

- **`approve`** — save to Notion with all fields populated
- **Give feedback** — "change the category to Automation" / "refine the prompt more" — the skill revises and re-presents
- **`discard`** — exit without saving anything

## What Gets Saved to Notion

Each approved prompt creates a new entry in 🎑 Prompt Ideas with:

| Field | Value |
|---|---|
| Prompt Title | Auto-generated (5–8 words) |
| Prompt Text | Verbatim original from screenshot |
| Category | Auto-detected |
| Use Case | Description of practical application |
| Source | Where you found it (e.g. Twitter / @username) |
| Tags | AI model(s) detected |
| Rating | Star rating (⭐ to ⭐⭐⭐⭐⭐) |
| Practicality Score | 1–10 numeric |
| Legitimacy | Legit / Vague-Generic / Overhyped / Prompt Injection |
| Status | Always starts as "Untested" |

Plus a rich page body with: original prompt, refined prompt, legitimacy analysis, score reasoning, and notes.

## Input Tips

- **Screenshots:** capture the **full prompt text** — partial screenshots may miss context
- **Links:** paste the full post URL; it's stored as the Source automatically
- Include the **creator's handle** if visible (auto-populates the Source field)
- For Facebook/Instagram links, have the prompt text or a screenshot ready — those platforms can't be read automatically
- Multiple prompts can be analyzed in one session, sequentially

## Notion Database

**Prompt Ideas DB:** https://www.notion.so/2ed3bfa501a58013af7bd68e3b85ea63

## Files

```
prompt-analyzer-skill/
├── README.md
├── skills/
│   └── prompt-analyzer/
│       ├── SKILL.md                      ← core skill definition
│       └── references/
│           ├── legitimacy-criteria.md    ← rubric for each verdict
│           ├── rating-guide.md           ← 1–10 scoring breakdown
│           └── notion-schema.md          ← DB IDs and property mappings
└── prompt-analyzer.skill                 ← installable package
```
