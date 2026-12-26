# Changelog

> **English edition.** This repository is a translation of the Russian original, [sasha-sazonova/author-theodor](https://github.com/sasha-sazonova/author-theodor). The log below is the project's history, translated; new entries are added here as the English edition evolves.


## v1.0.0 — 2026-12-22

- Migration of the author framework from OpenClaw to AutoClaw.
- Sanitization: server bindings, personal data and other people's paths removed.
- Stage 5 "Editorial": sub-gates 5.0–5.9, pass registry, checklists, templates, `EDITORIAL_AGENT.md` (a separate subagent).
- Editorial decisions of 22.12: blunt tone for notes; pass 07 "Facts" mandatory by default when there is an event-based plotline; the language of the reports is the language of the project; closing threshold — 0 blocker and ≤3 major.
- Checklists are refined "on the fly" in the project file (`projects/<book>/editorial/checks/NN-<slug>.md`); the shared checklist is not edited.
- Pass 07 runs against `SOURCES.md` via the built-in `web_search`/`web_fetch` or the user's MCP search; "2 independent sources", verifiably (url_1/url_2, domain_1/domain_2).
- The two "editors" are now separated: passes 01–07 — `EDITORIAL_AGENT`; the `literature-text-redactor` skill — the final polish of the whole book.
- References to `MEMORY.md`/`memory/` removed (memory is managed by the harness).
- "Opening condition" added to the templates table.
- The `literature-text-redactor` skill connected as an editorial tool.
- A worked example of the first stage: a list of chapter titles and chapter 1.
- USER-GUIDE.md — instructions for the user: an overview of the capabilities and the path of a book through the stages (human / agent / artifact).
- GitHub publication: `sasha-sazonova/author-theodor` (Russian edition).
