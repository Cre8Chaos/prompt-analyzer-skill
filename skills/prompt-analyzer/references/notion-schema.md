# Notion Schema Reference

## Prompt Ideas Database

**Database URL:** https://www.notion.so/2ed3bfa501a58013af7bd68e3b85ea63
**Data Source ID:** `collection://2ed3bfa5-01a5-805d-88d1-000b4b193e4a`
**UUID (for MCP parent):** `2ed3bfa5-01a5-805d-88d1-000b4b193e4a`
**Default view (for queries):** https://www.notion.so/2ed3bfa501a58013af7bd68e3b85ea63?v=2ed3bfa501a5806a9b79000c15e83e2c

---

## Projects Database (for `🉑 Projects` relation)

**Database URL:** https://www.notion.so/2a03bfa501a580d39605e7d2fe002483
**Data Source ID:** `collection://2a03bfa5-01a5-8067-9320-000be2cb22d1`
**Query view (all projects):** https://www.notion.so/2a03bfa501a580d39605e7d2fe002483?v=34a3bfa501a5812480ea000c11289bbf

Always query this view at analysis time to get current project pages — the list grows over time. Use the `url` field of each result as the relation value.

---

## MCP Call to Create a Page

```json
{
  "parent": {
    "type": "data_source_id",
    "data_source_id": "2ed3bfa5-01a5-805d-88d1-000b4b193e4a"
  },
  "pages": [{
    "properties": {
      "Prompt Title": "My Prompt Title",
      "Prompt Text": "Verbatim original prompt text",
      "Category": "Content",
      "Use Case": "Description of use case",
      "Source": "Twitter / @username",
      "Tags": "[\"Claude\"]",
      "Rating": "⭐⭐⭐⭐ Works Well",
      "Practicality Score": 7,
      "Legitimacy": "Legit",
      "Status": "Untested",
      "Business Fit": "[\"Cre8 Your Success\", \"Cre8 Your Brand\"]",
      "🉑 Projects": "[\"https://www.notion.so/35a3bfa501a581e3ae42dfaa07901727\"]",
      "Results Notes": "",
      "date:Date Added:start": "2026-05-08"
    },
    "content": "## Original Prompt\n[verbatim]\n\n## Legitimacy Analysis\nVerdict: Legit\n[explanation]\n\n## Refined Prompt\n[rewrite]\n\n## Use Case & Application\n[description]\n\n## Business Fit\n- Cre8 Your Success: [why]\n- Cre8 Your Brand: [why]\n\n## Project Fit\n- ScholarPath — Platform Launch & Funding (https://www.notion.so/35a3bfa501a581e3ae42dfaa07901727): [why]\n\n## Score Reasoning\nPracticality Score: 7/10\n[reasoning]\n\n## Notes\nNone."
  }]
}
```

---

## Property Reference

| Property | Type | Valid Values |
|---|---|---|
| `Prompt Title` | title | Any string |
| `Prompt Text` | text | Verbatim original |
| `Category` | select | Content, Automation, Analysis, Sales, Marketing, Customer Support, Research, Other |
| `Use Case` | text | Free-text description |
| `Source` | text | e.g. "Twitter / @username" or "Unknown" |
| `Tags` | multi_select | JSON array: `["ChatGPT", "Claude", "GPT-4", "n8n", "Marketing", "SEO", "Email", "Social Media", "AI Agent"]` |
| `Rating` | select | See star rating values below |
| `Practicality Score` | number | Integer 1–10 |
| `Legitimacy` | select | Legit, Vague-Generic, Overhyped, Prompt Injection |
| `Status` | status | Untested, Tested, Production, Archived |
| `Business Fit` | multi_select | JSON array: `["Cre8 Your Success", "Cre8", "Cre8 Your Life", "Cre8 Your World", "Cre8 Your Brand"]` |
| `🉑 Projects` | relation | JSON array of Notion page URLs from the Projects DB query |
| `Results Notes` | text | Empty on creation; populated via Review mode after testing |
| `date:Date Added:start` | date | ISO date YYYY-MM-DD |
| `date:Last Used:start` | date | ISO date YYYY-MM-DD; updated via Review mode |

---

## Status Values

| Value | Group | When to use |
|---|---|---|
| `Untested` | to_do | Default on save — haven't tried it yet |
| `Tested` | in_progress | Tried it; outcome inconclusive or still evaluating |
| `Production` | complete | Working — actively in use, valuable |
| `Archived` | complete | Tested and didn't work, OR retired from active use |

To add new statuses (e.g. `Generating Revenue`, `Killed`), update them directly in the Notion UI on the Status property — no skill change needed. Then add them to this table.

---

## Star Rating Exact Values

Use these exact strings for the `Rating` property:

| Score | Exact Rating Value |
|---|---|
| 9–10 | `⭐⭐⭐⭐⭐ Excellent` |
| 7–8 | `⭐⭐⭐⭐ Works Well` |
| 5–6 | `⭐⭐⭐ Decent` |
| 3–4 | `⭐⭐ Needs Work` |
| 1–2 | `⭐ Poor` |

---

## Page Body Revision Format (for Update flow)

When updating an existing prompt rather than creating a new one (dedupe → "update" path), append a revision block to the bottom of the page body:

```
## Revision YYYY-MM-DD
**Source:** [new source — e.g., "Twitter / @newhandle"]
**What's new:** [one-line summary of what was added or sharpened]
**Folded into:** [which fields changed — e.g., "Prompt Text + Use Case"]
```

Use `notion-update-page` with `command: update_content` and a `content_updates` entry that anchors on the last existing line of the page body. If the body is short or the anchor is ambiguous, use `replace_content` with the full new body.

Multiple revisions stack chronologically — never overwrite older revision blocks. They serve as the audit trail for how the prompt evolved.

---

## SOPs & Build Library (for SOP tracking)

**Database URL:** https://www.notion.so/5357247630a24e3c897873bd573d2a4c
**Data Source ID:** `collection://ebb5fb31-2d3f-481d-aa7f-8aca28d8deb3`
**Prompt Analyzer SOP page:** https://app.notion.com/p/3513bfa501a581789ce9e92e0adfb225
