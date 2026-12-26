# Editorial pass registry (Stage 5)

The single place with the list of passes. `AGENTS.md` links here instead of listing them.
The order is fixed: 01 → 07. The language of pass names and reports is the language of the project; the Name EN column is for documentation only.

| # | slug | Name | Name EN | Checklist | Report | Input | Required |
|---|------|------|---------|-----------|--------|-------|----------|
| 01 | structural | Structural | Structural | `checks/01-structural.md` | `editorial/pass-01-structural.md` | chapters, beat-sheet, outline, mckee-principles, save-the-cat | yes |
| 02 | line | Line edit | Line edit | `checks/02-line.md` | `editorial/pass-02-line.md` | chapters, prose-techniques | yes |
| 03 | consistency | Consistency | Consistency | `checks/03-consistency.md` | `editorial/pass-03-consistency.md` | continuity, world-bible, characters, casting, drift-log | yes |
| 04 | dialogue | Dialogue | Dialogue | `checks/04-dialogue.md` | `editorial/pass-04-dialogue.md` | dialogue-mastery, Voice Samples, style-dna | yes |
| 05 | style | Style check | Style check | `checks/05-style.md` | `editorial/pass-05-style.md` | style-dna, prose-style-guide (12 parameters) | yes |
| 06 | theme | Theme | Theme | `checks/06-theme.md` | `editorial/pass-06-theme.md` | concept (theme/message), Transformation Spine | yes |
| 07 | fact-check | Fact-check | Fact-check | `checks/07-fact-check.md` | `editorial/pass-07-fact-check.md` | world-bible, continuity, chapters, sources (web_search) | yes by default* |

\* Pass 07 is mandatory if the book has a plotline bound to time and to facts of the external environment
(history, era, profession, city, dates, prices, laws, science in the plot). For a scholarly / non-fiction book
or pure fantasy not bound to real events the pass can be switched off — with a `skipped`
entry and the reason in `revision-notes.md`.

Order and rules:
- 01 → 07 run in sequence; each pass is a separate `EDITORIAL_AGENT` call (`sessions_spawn`).
- A new pass = a row in this table + `checks/NN-<slug>.md`; `AGENTS.md` is not edited.
- The verifier — `craft/CRITIC_AGENT.md`, "Chapter review" mode (12 criteria × 1–5 = /60;
  48–60 publish, 36–47 minor edits, 24–35 rewrite scenes, <24 rewrite the chapter).
- Closing a pass: 0 blockers and ≤3 majors with a plan (major — in the "Deferred" / "Plan" section of `revision-notes.md`).
- A late pass that uncovers a structural problem reopens 01 (`reopened`).
- The shared checklist `checks/NN-<slug>.md` is a library and is not edited. Book-specific refinements —
  in `projects/<book>/editorial/checks/NN-<slug>.md` (template `craft/templates/check-extra-template.md`),
  the subagent creates them "on the fly" on the first run (see `CHECKLIST_ON_THE_FLY.md`).
  If several books live in one folder — the refinements go next to the chapters, and the report names the book.
- Pass 07 follows `SOURCES.md`: search via built-in `web_search` / `web_fetch` / the user's MCP server
  (not tied to a provider); "2 independent sources" is verifiable — the fields url_1/url_2,
  domain_1/domain_2, type, data_date; statuses confirmed / contradicted / not found / n/a / unverified.
- Two "editors": `EDITORIAL_AGENT` — passes 01–07 of stage 5; the `literature-text-redactor` skill —
  the final literary polish of the whole book after the passes are closed (before Stage 6).
