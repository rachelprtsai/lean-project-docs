---
name: lean-project-docs
description: Use when starting a new project, cleaning up or merging existing project docs, or when a project date, deadline or owner changes (e.g. "launch moved to March 29") and every doc that mentions it must be updated. Sets up a minimal doc skeleton (plan, spec, tracking & acceptance, MOC) and enforces single-source-of-truth, audience-based files, and a date-change checklist.
---

# Lean Project Docs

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

## 5. Templates for the other three files

Fill only the sections that have content (rule 6). Every file starts with its "Audience:" line.

```markdown
Audience: management, internal team

# <project>: plan

## 1. Goals
## 2. Timeline
| Phase | Start | End | Owner |
| --- | --- | --- | --- |
## 3. Roles
## Changelog
```

```markdown
Audience: developers (may include vendors)

# <project>: requirements

## 1. Scope
## 2. Requirements
## 3. Interfaces
## 4. Acceptance standards
## 5. Schedule
- See plan §2.
## Changelog
```

```markdown
Audience: internal team

# <project>: tracking and acceptance

## 1. Schedule
- See plan §2.
## 2. Observations
## 3. Decisions
## 4. Pre-acceptance prep
| Item | Owner | Due |
| --- | --- | --- |
## 5. Test flow
## 6. Acceptance records
| Date | Test | Result |
| --- | --- | --- |
```

A spec sent to outsiders may need real dates. If so, copy them from the plan and add that spot to the MOC date-change checklist.

## 6. Cleaning up existing docs

1. List every current doc with its audience and what it holds. Show the list to the user before changing anything.
2. Map each section to one of the four files. Dates and owners go to the plan; to-dos go to the task tracker; status goes to the task tracker.
3. Where two docs disagree on a date or owner, ask the user which is right. Don't pick one.
4. Replace repeated dates in the other files with "see plan §X.X". Add any copy that must stay to the MOC date-change checklist.
5. Propose which old files to archive. Archive only after the user agrees, and record them in the MOC doc index.

## 7. Before changing anything

Ask the user before editing files, exporting PDFs, or syncing to shared drives.
