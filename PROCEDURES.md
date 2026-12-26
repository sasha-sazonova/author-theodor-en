# PROCEDURES.md — Subagent call examples

> All paths are relative to the agent workspace. WS = the workspace root (for example, `~/.openclaw-autoclaw/agents/agent-theodor-author/workspace`).

## Generator (Stage 0b)
```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run", "runTimeoutSeconds": 300,
  "task": "Read ${WS}/craft/GENERATOR_AGENT.md.\nRead the brief: ${WS}/projects/<book>/brief.md\nGenerate synopses 1-20.\nSave to: ${WS}/projects/<book>/synopses/batch-01.md"
})
```
Repeat for batch-02..batch-05 (launch them IN PARALLEL).

## Critic (Stage 0d)
```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run", "runTimeoutSeconds": 300,
  "task": "Read ${WS}/craft/CRITIC_AGENT.md.\nMode: scorecard\nRead the template: ${WS}/craft/templates/story-scorecard.md\nScore: ${WS}/projects/<book>/synopses/filtered.md\nSave to: ${WS}/projects/<book>/scorecard.md"
})
```

## Critic — Chapter review (Stage 4/5, on request)

```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run", "runTimeoutSeconds": 300,
  "task": "Read ${WS}/craft/CRITIC_AGENT.md.\nMode: chapter review\nChapter: ${WS}/projects/<book>/chapters/<NN>-*.md\nBeat sheet: ${WS}/projects/<book>/beat-sheet.md\nCharacters: ${WS}/projects/<book>/characters/\nScore on 12 criteria (1–5, total /60).\nSave to: ${WS}/projects/<book>/reviews/review-ch-<NN>.md"
})
```

## Worldbuilder (Stage 1b, fantasy/sci-fi)
```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run", "runTimeoutSeconds": 300,
  "task": "Read ${WS}/craft/WORLDBUILDER_AGENT.md.\nMode: create\nRead the concept: ${WS}/projects/<book>/concept.md\nRead: ${WS}/craft/worldbuilding-speculative.md\nTemplate: ${WS}/craft/templates/world-bible-speculative-template.md\nSave to: ${WS}/projects/<book>/world-bible.md"
})
```

## Futurologist (Stage 1b, sci-fi/post-apoc/alt-history)
```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run", "runTimeoutSeconds": 300,
  "task": "Read ${WS}/craft/FUTUROLOGIST_AGENT.md.\nMode: build\nRead the concept: ${WS}/projects/<book>/concept.md\nRead: ${WS}/craft/futurology.md\nLaunch a research subagent (sessions_spawn without agentId, with web_search inside) for real trends.\nSave to: ${WS}/projects/<book>/futures-analysis.md"
})
```

## Character Designer — Create (Stage 2b)
```
WS="${WS}"
sessions_spawn({
  "runtime": "subagent", "mode": "run",
  "task": "WS=${WS}\nRead ${WS}/craft/CHARACTER_AGENT.md.\nMode: create\nRead the concept: ${WS}/projects/<book>/concept.md\nRead the template: ${WS}/craft/templates/characters-template.md\nUse: ${WS}/craft/ (jung-12, enneagram-9, archetypes, truby, dialogue-mastery).\nCreate the character: [name, role, description]\nSave to: ${WS}/projects/<book>/characters/[role]-[name].md"
})
```

## Character Designer — Check (every 5 chapters)
```
WS="${WS}"
sessions_spawn({
  "task": "WS=${WS}\nRead ${WS}/craft/CHARACTER_AGENT.md. Mode: check.\nCharacter: ${WS}/projects/<book>/characters/<name>.md\nChapters: ${WS}/projects/<book>/chapters/11-15\nRead ${WS}/craft/dialogue-mastery.md.\nCheck voice, behavior, arc, facts."
})
```

## Editor — EDITORIAL_AGENT (Stage 5)

One pass = one subagent call. Passes: `structural` (01), `line` (02), `consistency` (03), `dialogue` (04), `style` (05), `theme` (06), `fact-check` (07).

**5.0 Intake (done by the main agent, before the first pass):** if `projects/<book>/revision-notes.md` does not exist — copy `craft/templates/revision-notes-template.md` to `projects/<book>/revision-notes.md`, fill in the "Intake" section, set `status: in_progress`. The `passes_id` field — 01–07.

```
WS="${WS:-$PWD}"
sessions_spawn({
  "runtime": "subagent", "mode": "run",
  "task": "Read ${WS}/craft/EDITORIAL_AGENT.md (mode: pass) and ${WS}/craft/editorial/CHECKLIST_ON_THE_FLY.md.\nPass: <NN> <slug>. Book: <book>, folder ${WS}/projects/<book>/\nShared checklist: ${WS}/craft/editorial/checks/<NN>-<slug>.md (do not edit)\nChapters: ${WS}/projects/<book>/chapters/\nTone: blunt. Report language: the language of the project.\nRefine the checklist 'on the fly' IN THE PROJECT FILE: ${WS}/projects/<book>/editorial/checks/<NN>-<slug>.md (template craft/templates/check-extra-template.md).\nFor 07 — sources per ${WS}/craft/editorial/SOURCES.md (built-in web_search/web_fetch or MCP search; 2 independent sources).\nSave the report: ${WS}/projects/<book>/editorial/pass-<NN>-<slug>.md"
})
```

The fact-check (07) is mandatory by default for books with an event-based plotline; it is switched off only by the user's decision, with a `skipped` entry in `revision-notes.md`.

Checklist: the shared `craft/editorial/checks/NN-<slug>.md` is not edited; refinements for a particular book go in `projects/<book>/editorial/checks/NN-<slug>.md`. If the books live in a single folder without `projects/<book>/` — the refinements go next to the chapters (`<folder>/editorial/checks/NN-<slug>.md`), and the report must name the book.

## Final literary polish — the literature-text-redactor skill (after 5.7, before Stage 6)

It is launched **after all passes 01–07 are closed**, on the complete book (`manuscript.md` or all the chapters):
the `literature-text-redactor` skill — 12 facets, 5 polishing stages, 6 readers. These are NOT passes 01–07:
the passes are checklist-based control, the skill is the artistic polishing of the complete draft.
