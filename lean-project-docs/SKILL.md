---
name: lean-project-docs
description: Use when starting a new project, cleaning up or merging existing project docs, or when a project date, deadline, owner or requirement changes (e.g. "launch moved to March 29") and every related doc must be updated. Sets up 1 to 3 shared docs depending on project size (plan, spec, tracking & acceptance) plus a private MOC note for the owner, and enforces single-source-of-truth, audience-based files, a doc dependency table, and a change workflow (impact list, one-pass update, cross-check).
---

# Lean Project Docs

Keep project documentation small, consistent, and safe to share.
Reply in the user's language. Keep sentences short; use bullet points.

## 1. Document skeleton (1 to 3 shared files, plus the MOC)

Pick the number of shared files by project size. Suggest one, say why, and let the user decide.

| Shared files | Use when | Files |
| --- | --- | --- |
| 1 | Small project, one person or one audience | `<project>.md` (goals, dates, requirements, progress) |
| 2 | Has a schedule and several owners; requirements are short and internal | `<project>-plan.md` (requirements go here) + `<project>-tracking.md` |
| 3 | Developers or vendors need the requirements on their own | `<project>-plan.md` + `<project>-spec.md` + `<project>-tracking.md` |

- Start with the smallest number that fits. Split a file only when its audience differs or it gets too long to use.
- When splitting, move the sections; don't copy them. Then update the MOC doc index and date-change checklist.
- In a one-file project, "the plan" in the rules below means `<project>.md`.

**The MOC is always kept and is not counted in the 1 to 3 files.** `MOC-<project>.md` is the owner's own entry note: doc index with dependencies, date-change checklist, private notes. Never share, export or sync it with the shared files, and never link to it from them.

Put new content into an existing file first. Open a new file only when it clearly does not fit.

| File | Audience | Contents | Single source of truth for |
| --- | --- | --- | --- |
| `<project>.md` (1 file) | Project team | Goals, timeline, requirements, progress, acceptance records | Everything |
| `<project>-plan.md` | Management, internal team | Goals, timeline, Gantt chart, roles; requirements too when there is no spec | All dates and owners |
| `<project>-spec.md` | Developers (may include vendors) | Requirements, interfaces, must-pass criteria, acceptance standards | Specifications |
| `<project>-tracking.md` | Internal executors | Progress, observations, pre-acceptance prep, test flow, acceptance records | Acceptance results |
| `MOC-<project>.md` (private, not counted) | Owner only | Doc index, date-change checklist, private notes (one section per doc) | Confidentiality rules, internal notes |

- Task **status** lives only in your task tracker (spreadsheet, issue tracker, etc.). Documents do not carry status columns.
- Export Word/PDF only when you actually need to send something out, and keep only one current external version.

## 2. Rules

1. **Single source of truth** – Dates and owners are written only in the plan. Other docs reference it ("see plan §X.X"). If a date must be repeated, add that location to the MOC date-change checklist.
2. **Split by audience** – The first line of every doc states "Audience: …". Docs for external parties never mention internal arrangements, parallel versions, or internal name mappings.
3. **No to-dos in documents** – Anything that needs someone to act goes into the task tracker or the pre-acceptance prep table (with owner and due date). Documents keep only *observations* and *decisions*.
4. **One line per revision** – The changelog records only which decision changed. Fold older versions into a collapsible block. Unreleased edits merge into the next unreleased version; don't bump versions for them.
5. **Ask before creating a new file** – Can it go into a section of an existing shared file? Only if not, create it and register it in the MOC doc index.
6. **No empty sections** – Don't add placeholder headings with no content.

## 3. When something changes

Use this for a date, owner, requirement, version or feature name. Related docs are updated together in one conversation, not one conversation per file.

1. **List the impact first.** Read the MOC doc index ("Depends on" column) and, for dates and owners, the date-change checklist. Search the project docs for the old value. Show the user which files and sections will change, and wait for their OK. Read only the related docs, not the whole project.
2. **Update the source of truth first.** Dates and owners: the plan. Requirements: the spec (or the plan or `<project>.md` when there is no spec).
3. **Update every related doc in the same pass.** Re-open each file just before editing (avoids overwriting with a stale copy from an open editor). Update planned dates and notes in the task tracker too. Add one changelog line to each changed doc.
4. **Cross-check at the end.** Search again for the old value, then compare dates, versions, field names, feature names and "see plan §X.X" references across the docs. Report anything that still disagrees. Old values in changelogs are history; leave them.

If requirements contradict each other or the structure needs to change, stop and settle that with the user before editing.

## 4. MOC template

List only the files the project has. "Depends on" names the docs (and sections) a file takes its facts from, so when one changes you can see which others to check. Keep it to one short line per doc.

```markdown
Audience: project owner only (do not share)

# MOC-<project>

## Documents
| Doc | Purpose | Audience | Depends on | Location |
| --- | --- | --- | --- | --- |

## Progress & records
- Task tracker: <link> (single source of task status)
- External exports: <file name> (<location>)

## Date-change checklist
- Plan: timeline, Gantt chart, roles
- Spec (3 files only): project schedule, acceptance dates
- Tracking: Gantt chart, pre-acceptance prep, test flow
- Task tracker: planned start/end, notes

## Private notes
### <doc name>
- Confidentiality rules, who knows what
```

## 5. Templates for the shared files

Fill only the sections that have content (rule 6). Every file starts with its "Audience:" line.

One file (`<project>.md`):

```markdown
Audience: project team

# <project>

## 1. Goals
## 2. Timeline
| Phase | Start | End | Owner |
| --- | --- | --- | --- |
## 3. Requirements and acceptance standards
## 4. Observations and decisions
## 5. Acceptance records
| Date | Test | Result |
| --- | --- | --- |
## Changelog
```

Plan (2 or 3 files). With 2 files, keep section 4; with 3 files, leave it out and use the spec:

```markdown
Audience: management, internal team

# <project>: plan

## 1. Goals
## 2. Timeline
| Phase | Start | End | Owner |
| --- | --- | --- | --- |
## 3. Roles
## 4. Requirements and acceptance standards
## Changelog
```

Spec (3 files only):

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

Tracking (2 or 3 files):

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
2. Propose 1, 2 or 3 shared files (section 1), then map each section to one of them. Private notes go to the MOC. Dates and owners go to the plan; to-dos go to the task tracker; status goes to the task tracker.
3. Where two docs disagree on a date or owner, ask the user which is right. Don't pick one.
4. Replace repeated dates in the other files with "see plan §X.X". Add any copy that must stay to the MOC date-change checklist.
5. Propose which old files to archive. Archive only after the user agrees, and record them in the MOC doc index.

## 7. Before changing anything

Ask the user before editing files, exporting PDFs, or syncing to shared drives.
