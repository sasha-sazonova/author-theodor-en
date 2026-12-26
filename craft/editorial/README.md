# craft/editorial — the editorial library (Stage 5)

How to add a pass:

1. Add a row to `passes.md` (#, slug, Name, Name EN, checklist, report, input).
2. Create `checks/NN-<slug>.md` following the neighbouring files.
3. The pass report will appear in `projects/<book>/editorial/pass-NN-<slug>.md` (template — `craft/templates/editorial-pass-template.md`).

**The checklist is refined "on the fly" — in the project file.** The shared `checks/NN-<slug>.md` is a library and is not edited. The first run of a pass creates `projects/<book>/editorial/checks/NN-<slug>.md` from `craft/templates/check-extra-template.md` and writes 8–15 checks tailored to the book there.
If several books live in one folder — the refinements go next to the chapters, and the report names the book.
The full task text — `CHECKLIST_ON_THE_FLY.md`.

Pass 07 "Fact-check" follows `SOURCES.md`: built-in `web_search`/`web_fetch` or the user's MCP search
(no hard-wired provider); "2 independent sources" is verifiable — the fields
url_1/url_2, domain_1/domain_2, type, data_date; statuses confirmed / contradicted /
not found / n/a / unverified.

Two "editors": `EDITORIAL_AGENT` — passes 01–07 of stage 5; the `literature-text-redactor` skill —
the final literary polish of the whole book after the passes are closed (before Stage 6).

Pass statuses: `todo` → `in_progress` → `closed` | `skipped` | `reopened`.

Do not change: the name `revision-notes.md` (the stage detector depends on it) and the order of the passes already closed.
