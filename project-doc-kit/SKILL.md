---
name: project-doc-kit
description: Use when starting a new project or cleaning up project documentation. Sets up a minimal doc skeleton (plan, spec, tracking & acceptance, MOC) and enforces single-source-of-truth, audience-based files, and a date-change checklist. 開新專案或整理專案文件時使用。
---

# Project Doc Kit

Keep project documentation small, consistent, and safe to share.
Reply in the user's language. Keep sentences short; use bullet points.

## 1. Document skeleton (max 4 files)

Put new content into an existing file first. Open a new file only when it clearly does not fit.

| File | Audience | Contents | Single source of truth for |
| --- | --- | --- | --- |
| `MOC-<project>.md` | Owner only | Doc index, date-change checklist, private notes (one section per doc) | Confidentiality rules, internal notes |
| `<project>-plan.md` | Management, internal team | Goals, timeline, Gantt chart, roles | All dates and owners |
| `<project>-spec.md` | Developers (may include vendors) | Requirements, interfaces, must-pass criteria, acceptance standards | Specifications |
| `<project>-tracking.md` | Internal executors | Progress, observations, pre-acceptance prep, test flow, acceptance records | Acceptance results |

- Task **status** lives only in your task tracker (spreadsheet, issue tracker, etc.). Documents do not carry status columns.
- Export Word/PDF only when you actually need to send something out, and keep only one current external version.

## 2. Rules

1. **Single source of truth** – Dates and owners are written only in the plan. Other docs reference it ("see plan §X.X"). If a date must be repeated, add that location to the MOC date-change checklist.
2. **Split by audience** – The first line of every doc states "Audience: …". Docs for external parties never mention internal arrangements, parallel versions, or internal name mappings.
3. **No to-dos in documents** – Anything that needs someone to act goes into the task tracker or the pre-acceptance prep table (with owner and due date). Documents keep only *observations* and *decisions*.
4. **One line per revision** – The changelog records only which decision changed. Fold older versions into a collapsible block. Unreleased edits merge into the next unreleased version; don't bump versions for them.
5. **Ask before creating a new file** – Can it go into a section of the existing four? Only if not, create it and register it in the MOC doc index.
6. **No empty sections** – Don't add placeholder headings with no content.

## 3. When a date or owner changes

1. Update the plan first.
2. Walk through the MOC date-change checklist and update every listed location.
3. Update planned start/end dates and notes in the task tracker.
4. Add one changelog line to each changed doc.
5. Re-open each file before editing (avoids overwriting with a stale copy from an open editor).

## 4. MOC template

```markdown
# MOC-<project>

## Documents
| Doc | Purpose | Audience | Location |
| --- | --- | --- | --- |

## Progress & records
- Task tracker: <link> (single source of task status)
- External exports: <file name> (<location>)

## Date-change checklist
- Plan: timeline, Gantt chart, roles
- Spec: project schedule, acceptance dates
- Tracking: Gantt chart, pre-acceptance prep, test flow
- Task tracker: planned start/end, notes

## Private notes
### <doc name>
- Confidentiality rules, who knows what
```

## 5. Before changing anything

Ask the user before editing files, exporting PDFs, or syncing to shared drives.
