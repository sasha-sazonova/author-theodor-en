# PROMPT: refining the checklist "on the fly" — into the project file

> A ready-made task text for `EDITORIAL_AGENT` (`sessions_spawn`, runtime=subagent, mode=run).
> The shared checklist (`craft/editorial/checks/NN-<slug>.md`) is a library of checks, common to all books.
> Book-specific checks — in the **project file**, separately for each book.

---

## Why this way

Books may live in `projects/<book>/`, and by mistake in one shared folder. If "refined per project" notes were appended
to the shared file of the repository, edits from different books would mix together and it would no longer
be visible which book a check belongs to. Therefore:

- the shared checklist `craft/editorial/checks/NN-<slug>.md` — **not edited** by the subagent;
- refinements for a book — in `projects/<book>/editorial/checks/NN-<slug>.md` (created from the template
  `craft/templates/check-extra-template.md` and filled by the subagent);
- if the books happen to live in one folder (no `projects/<book>/`), the subagent does NOT write to the shared
  file: it puts the refinements next to the chapters — `<folder>/editorial/checks/NN-<slug>.md` and states in the report
  which book (by the title from `outline.md`/`concept.md`) these checks belong to.

---

## Prompt text

```
WS="${WS}"   # root of the agent's workspace
Read ${WS}/craft/EDITORIAL_AGENT.md (mode: pass) and your checklist
${WS}/craft/editorial/checks/<NN>-<slug>.md.

Pass <NN> — <slug>. Book: <book> (project folder: <path>).
Chapters: <chapters>. Report language: <project language>. Tone of the notes: blunt.

BEFORE THE PASS (refining the checklist "on the fly" — INTO THE PROJECT FILE ONLY):
1. Read the shared checklist ${WS}/craft/editorial/checks/<NN>-<slug>.md (do not edit it).
2. Open (or create from ${WS}/craft/templates/check-extra-template.md) the project file
   ${WS}/projects/<book>/editorial/checks/<NN>-<slug>.md.
3. If it has no checks yet ("- [ ] ..." or empty) — formulate 8–15 concrete checks
   FOR THIS BOOK SPECIFICALLY from its artifacts: concept.md, style-dna.md, beat-sheet.md, outline.md,
   continuity.md, world-bible.md, characters/. Each check — a yes/no question with a PASS criterion.
4. Add them to the project file (before the "Closure" section), put the date in the header:
   "Refined <date> for project <book>". Do NOT edit the shared checklist.
5. If the books live in one folder without projects/<book>/ — put the refinements file next to the chapters:
   <folder>/editorial/checks/NN-<slug>.md and state in the report which book these checks belong to.
6. A check that does not apply — mark it in the report as "n/a" with the reason; do not delete it from the file.

THE CHECK:
7. Go through the items: first the shared checklist, then the project refinements. For every violation —
   a finding: ID | chapter/scene | quote or location | problem | 2–3 fix options | severity.
8. Make the edits in chapters/NN-*.md after the user's confirmation.
9. The report — by the template ${WS}/craft/templates/editorial-pass-template.md in
   ${WS}/projects/<book>/editorial/pass-<NN>-<slug>.md.
10. At the end of the report — the block "Checklist: what this run added" (which checks you added
    to the project file, not to the shared checklist).

CLOSURE:
11. 0 blockers and ≤3 majors with a plan → PASS. Otherwise — PASS WITH NOTES / REOPEN.
12. Open questions — in ${WS}/projects/<book>/revision-notes.md.
```

---

## What lives where

| File | What it is | Who writes it |
|---|---|---|
| `craft/editorial/checks/NN-<slug>.md` | the shared checklist library (the same for all books) | nobody after creation — no edits are made |
| `craft/templates/check-extra-template.md` | template of book-specific refinements | — |
| `projects/<book>/editorial/checks/NN-<slug>.md` | refinements for a specific book | `EDITORIAL_AGENT` of the first run |
| `projects/<book>/editorial/pass-NN-<slug>.md` | pass report | `EDITORIAL_AGENT` |

## What this is for

- Each book has its own edits — it is visible what belongs to which book.
- The shared checklist does not get cluttered: checks common to all books stay in `craft/`.
- "One folder for two books" does not break things: the refinements go next to the chapters, and the report
  names the book.
