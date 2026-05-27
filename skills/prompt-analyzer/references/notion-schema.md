# Notion Schema Reference

## Prompt Ideas Database

**Database URL:** https://www.notion.so/2ed3bfa501a58013af7bd68e3b85ea63
**Data Source ID:** `collection://2ed3bfa5-01a5-805d-88d1-000b4b193e4a`
**UUID (for MCP parent):** `2ed3bfa5-01a5-805d-88d1-000b4b193e4a`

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
      "date:Date Added:start": "2026-04-29"
    },
    "content": "## Original Prompt\n[verbatim]\n\n## Legitimacy Analysis\nVerdict: Legit\n[explanation]\n\n## Refined Prompt\n[rewrite]\n\n## Use Case & Application\n[description]\n\n## Score Reasoning\nPracticality Score: 7/10\n[reasoning]\n\n## Notes\nNone."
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
| `Source` | text | A post URL (e.g. "https://www.facebook.com/share/p/...") , a handle like "Twitter / @username", or "Unknown" |
| `Tags` | multi_select | JSON array: `'["ChatGPT", "Claude", "GPT-4", "n8n", "Marketing", "SEO", "Email", "Social Media", "AI Agent"]'` |
| `Rating` | select | See star rating values below |
| `Practicality Score` | number | Integer 1–10 |
| `Legitimacy` | select | Legit, Vague-Generic, Overhyped, Prompt Injection |
| `Status` | status | Always set to "Untested" on creation |
| `date:Date Added:start` | date | ISO date string: YYYY-MM-DD |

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

## SOPs & Build Library (for SOP tracking)

**Database URL:** https://www.notion.so/5357247630a24e3c897873bd573d2a4c
**Data Source ID:** `collection://ebb5fb31-2d3f-481d-aa7f-8aca28d8deb3`
**Prompt Analyzer SOP page:** https://app.notion.com/p/3513bfa501a581789ce9e92e0adfb225
