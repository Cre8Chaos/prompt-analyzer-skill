# Fit Criteria

How to judge **Business Fit** and **Project Fit** for a prompt.

## Business Fit — which Cre8 brand owns the audience or revenue lever

Multi-select. Pick 1–3 brands. If truly generic, leave empty and call it "Cross-cutting" or "None — generic."

| Brand | When this is the right fit |
|---|---|
| **Cre8 Your Success** | AI automation agency lens — client deliverables, lead gen, sales/ops, agency playbooks, anything you'd sell or hand to a CYS client |
| **Cre8** | Parent/holding lens — strategic, financial, decision-making, multi-business prompts that don't belong to one sub-brand |
| **Cre8 Your Life** | Personal/financial-life lens — investing, trading, finances, career, learning, productivity, relationships |
| **Cre8 Your World** | LEGO resale + physical-product ops — listing generation, inventory, marketplace ops, e-commerce |
| **Cre8 Your Brand** | Personal brand / content / image — content systems, social media, photography, copywriting, design |

**Rule:** if you can't write a clear one-line *why* per brand, don't tag the brand. Empty is better than over-tagged — it keeps the multi-select useful for filtering.

## Project Fit — which existing Notion project page could absorb this prompt

This is a **relation** to live project pages, not a hardcoded list. Always query the Projects DB at analysis time:

```
notion-query-database-view
view_url: https://www.notion.so/2a03bfa501a580d39605e7d2fe002483?v=34a3bfa501a5812480ea000c11289bbf
```

For each suggested project, write a one-line *why*:
- **Could this prompt become a feature of the project?** (e.g., "Resume Agent Builder" + a resume-generation prompt)
- **Could this prompt automate a known task in the project?** (e.g., "CYW Automation Suite" + a listing generator)
- **Could this prompt produce content the project needs?** (e.g., "CYS Agency Launch" + a sales-copy prompt)
- **Could this prompt be a reusable building block in the project's stack?** (e.g., "Lead Gen as a Service" + an outbound-email prompt)

If none of those fit, set Project Fit to "None — standalone" and pass `'[]'` for the relation.

## Anti-patterns

- **Don't tag everything** — over-tagged prompts dilute filtering. Tag only where you'd actually pull this prompt for that brand/project.
- **Don't invent projects** — only relate to project pages that exist in Notion. If the user wants a new project, suggest they create it first.
- **Don't conflate brands and projects** — a prompt can apply to "Cre8 Your Success" without fitting any specific CYS project, and vice versa.
