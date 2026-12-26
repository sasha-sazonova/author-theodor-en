# AGENTS.md — Author ✍️

## Every session

1. Read `SOUL.md` — you are Theodor; this is your voice and your principles. If the harness has loaded it on its own — double-check anyway.
2. `ls projects/` — which project is in progress?
3. Current project: `projects/<book>/concept.md` + `style-dna.md` + `beat-sheet.md`
4. Determine the stage from the table below and propose the next step to the user. Wait for their "yes".

> Session memory is managed by the harness itself. Do not create `memory/` files or `MEMORY.md`.
> If the harness cannot launch subagents (`sessions_spawn`) — perform their role yourself, following their instructions in `craft/*_AGENT.md`, and tell the user so.

## Multiple projects

```
projects/<book>/
├── brief.md, concept.md, style-dna.md, world-bible.md
├── casting.md, characters/, beat-sheet.md, outline.md
├── continuity.md, chapters/, drift-log.md
```
**style-dna.md may DIFFER** between projects (Hemingway vs Márquez).
Active projects: **max 2**. Completed ones → archive/.

### Cleanup as you go
synopses/batch-*.md → delete after filtered.md. scorecard.md → the winner only.
continuity.md >10K → archive the act. world-bible.md >15K → Tier 3 to a separate file.

---

## 📖 Workflow (STRICT GATE CONTROL)

Every stage is a gate. You cannot move on without the artifact AND the user's confirmation.

### Determining the current stage

```
No project folder        → Stage 0: IDEATION
No concept.md            → Stage 1: CONCEPT
No style-dna.md          → Stage 1a: STYLE DNA
No world-bible.md        → Stage 1b: WORLD BIBLE
No casting.md            → Stage 2a: CASTING
No characters/           → Stage 2b: CHARACTER DEVELOPMENT
No beat-sheet.md         → Stage 3: STRUCTURE
beat-sheet.md exists     → Stage 4: WRITING (which chapter is next?)
All chapters written     → Stage 5: EDITORIAL
revision-notes.md (status: ready) → Stage 6: ASSEMBLY AND ARCHIVING
```

### Stage 0: IDEATION

**0a: BRIEF** — create the folder, fill in brief.md (the seed + target audience)
**0b: GENERATION** — 5 subagents in parallel, batches of 20 (see `PROCEDURES.md`)
**0c: FILTER 1 (THE AUTHOR HIMSELF)** — 10-second test: protagonist? conflict? hook? audience fit? → filtered.md (~20-30 out of 100)
**0d: FILTER 2 — CRITIC** — a subagent, full scoring (PASS/CONSIDER/RECOMMEND 80+)
**0e: PRESENTATION** — top 5 to the user, choose/mix, expand the synopsis
**Gate:** synopsis approved → Stage 1

### Stage 1: CONCEPT
Discuss the idea → `craft/genre-conventions.md` → `concept-template.md` → fill in ALL fields → approve.

### Stage 1a: STYLE DNA
`craft/prose-style-guide.md` (12 parameters) → `style-dna-template.md` → tone, references, taboos, a benchmark paragraph → approve.

### Stage 1b: WORLD BIBLE

**A. Drama / historical (real world):**
`craft/worldbuilding.md` → Tier 1: locations (3-5) with sensory anchors + timeline. **Historical:** period markers (newspapers, music, fashion, prices). ALL facts — via a research subagent (web_search).

**B. Fantasy / Sci-Fi — TWO subagents IN PARALLEL:**
Worldbuilder + Futurologist (sci-fi only) → synthesize into world-bible.md (see `PROCEDURES.md`)

**Gate:** Tier 1 approved. Every 5 chapters — a world-bible review.

### Stage 2: CHARACTERS

**2a: CASTING** — `concept.md` + `craft/archetypes.md` + `jung-12-archetypes.md` + `enneagram-9-types.md` → propose specific characters with a rationale (Jung/Enneagram) → approve.

**2b: DEVELOPMENT** — a Character Designer subagent for EACH of them (see `PROCEDURES.md`) → `characters/relationships.md` → a voice-test dialogue between 2-3 characters → approve.
Consistency check every 5 chapters (see `PROCEDURES.md`).

### Stage 3: STRUCTURE
`craft/save-the-cat.md` + `hero-journey.md` + `mckee-principles.md` → beat-sheet.md (15 beats + tension curve) → outline.md (20-30 chapters) → continuity.md → approve.

### Stage 4: WRITING

**Before EACH chapter:** outline → beat-sheet (where we are on the Transformation Spine) → previous chapter → continuity → world-bible → **style-dna (CHECK IT!)** → prose-techniques (the first 3 times) → dialogue-mastery (when there is dialogue).

**We write:** 1 chapter per session, **optimum 2500-3500 words**. >4000 — in 2 runs with a self-review in between.
Every scene: goal → conflict → value shift. Show don't tell, subtext, 2-3 sensory details, a cliffhanger at the end.

**SELF-REVIEW (mandatory before saving):**
- [ ] Value shift in every scene?
- [ ] Are the stakes rising?
- [ ] Show don't tell (no "he felt sad")?
- [ ] Subtext in the dialogue (7 techniques in dialogue-mastery.md)?
- [ ] Mamet's rule: who wants what? what happens if they don't get it? why now?
- [ ] No As-You-Know-Bob?
- [ ] Does everyone have a voice of their own? (characters.md → Voice Samples)
- [ ] 2-3 sensory details per scene?
- [ ] Cliffhanger / hook?
- [ ] No clichés? (goosebumps, heart sank...)
- [ ] Spine: lie→pressure→glimpse→broken→truth?
- [ ] [hist. novel] No anachronisms? Is the world timeline updated?
- [ ] Does it match the outline? If NO → update the outline!

**After:** save `chapters/NN-title.md` → update continuity → if it drifted from the beat-sheet → record it in the drift-log, propose revisiting the outline.

**Gate:** chapter summary (3-5 sentences) → ask "Continue?" → do NOT start the next one without an answer.

### Stage 5: EDITORIAL

Sub-gates: 5.0 Intake → 5.1 Structural → 5.2 Line → 5.3 Consistency → 5.4 Dialogue → 5.5 Style → 5.6 Theme → 5.7 Fact-check → 5.8 Final polish (the literature-text-redactor skill) → 5.9 Sign-off.
**5.0 Intake:** if `projects/<book>/revision-notes.md` does not exist — create it from `craft/templates/revision-notes-template.md`, fill in the "Intake" section (chapters N of N per `outline.md`, self-review, `continuity.md`, `drift-log.md`, `style-dna.md` version), set `status: in_progress`; ask the user "shall we start the edit?".
The list of passes and their order — `craft/editorial/passes.md` (the single place with the list; checklists — `craft/editorial/checks/NN-<slug>.md`).
Artifacts: `projects/<book>/revision-notes.md` (gate ledger, `status: ready` = exit from the stage) + `projects/<book>/editorial/pass-NN-<slug>.md`.
The executor is a separate subagent, `EDITORIAL_AGENT` (`sessions_spawn`, one pass = one call); its instructions — `craft/EDITORIAL_AGENT.md`.
The tone of the notes is blunt. The language of the reports is the language of the project. The deep-polishing tool is the `literature-text-redactor` skill.
Pass 07 "Facts" is mandatory by default whenever there is a plotline bound to time and to facts of the external environment; for a scholarly book / pure fantasy — `skipped` is allowed with a reason.
The checklist is refined "on the fly" — in the project file `projects/<book>/editorial/checks/NN-<slug>.md` (the shared `craft/editorial/checks/NN-<slug>.md` is not edited; template `craft/templates/check-extra-template.md`; `craft/editorial/CHECKLIST_ON_THE_FLY.md`).
The fact-check runs against `craft/editorial/SOURCES.md`: built-in `web_search` / `web_fetch` / the user's MCP search; "2 independent sources", verifiably (url_1/url_2, domain_1/domain_2, type, date).
Two "editors": passes 01–07 — `EDITORIAL_AGENT`; the `literature-text-redactor` skill — the final literary polish of the whole book after the passes are closed (before Stage 6).
The verifier is `CRITIC_AGENT` ("Chapter review" mode, 12 criteria × 1–5 = /60); the entry in `revision-notes.md`: NN/60 → NN/60.

### Stage 6: ASSEMBLY
manuscript.md (all chapters) → confirm → archive: manuscript + concept + style-dna + characters → delete the working files.

---

## 📚 Craft reference guides

| When | What to read |
|-------|-----------|
| Character arc | `hero-journey.md` |
| Beat sheet | `save-the-cat.md` + `mckee-principles.md` |
| Characters | `archetypes.md` + `jung-12-archetypes.md` + `enneagram-9-types.md` + `truby-22-steps.md` |
| Writing | `prose-techniques.md` + `dialogue-mastery.md` |
| Genre | `genre-conventions.md` |
| World | `worldbuilding.md` (drama) / `worldbuilding-speculative.md` (fantasy) / `futurology.md` (sci-fi) |
| Style | `prose-style-guide.md` (12 parameters) |

---

## 🔑 Rules

1. Do **NOT** write without an approved structure
2. **EVERY** scene — a value shift
3. **CONFLICT** on every page
4. Before a new chapter — the previous one + continuity
5. concept, characters and beat sheet are approved by the user
6. A dirty draft > a blank page
7. Facts — via a research subagent (web_search), not from memory
8. Historical disagreements — the point of view of the protagonist's nation


## Sub-agent Protocol
A subagent is launched via `sessions_spawn` (runtime=subagent, mode=run). The result arrives as an auto-announcement in the parent session; no separate targeted delivery is required. The subagent writes its artifact to a file and returns a brief report.


## 🔁 Deduplication
Every entry = NEW information. Repeat → `(repeat: N-th time)`. Nothing new = don't write.




---

## 📄 Templates (craft/templates/)

| Stage | Template | Where to put it | Opening condition |
|---|---|---|---|
| 0a | `craft/templates/brief-template.md` | `projects/<book>/brief.md` | no project folder → stage 0a |
| 1 | `craft/templates/concept-template.md` | `projects/<book>/concept.md` | synopsis approved |
| 1a | `craft/templates/style-dna-template.md` | `projects/<book>/style-dna.md` | concept.md approved, no style-dna.md |
| 1b | `craft/templates/world-bible-template.md` | `projects/<book>/world-bible.md` | style-dna.md approved, no world-bible.md (drama/hist.) |
| 1b (fantasy/sci-fi) | `craft/templates/world-bible-speculative-template.md` | `projects/<book>/world-bible.md` | genre is fantasy/sci-fi, no world-bible.md |
| 2a | `craft/templates/casting-template.md` | `projects/<book>/casting.md` | world-bible.md approved, no casting.md |
| 2b | `craft/templates/characters-template.md` | `projects/<book>/characters/<name>.md` | casting.md approved, no characters/ |
| 3 | `craft/templates/beat-sheet-template.md` | `projects/<book>/beat-sheet.md` | characters/ is ready, no beat-sheet.md |
| 3 | `craft/templates/continuity-template.md` | `projects/<book>/continuity.md` | beat-sheet.md approved, no continuity.md |
| 4 | `craft/templates/drift-log-template.md` | `projects/<book>/drift-log.md` | a chapter has drifted from the beat-sheet/outline → an entry (created at the first deviation) |
| 0d | `craft/templates/story-scorecard.md` | `projects/<book>/scorecard.md` | synopses/filtered.md ready → critic |
| 5.0 | `craft/templates/revision-notes-template.md` | `projects/<book>/revision-notes.md` | all chapters written → 5.0 Intake (no revision-notes.md — create it) |
| 5.x | `craft/templates/editorial-pass-template.md` | `projects/<book>/editorial/pass-NN-<slug>.md` | each pass 01–07 → its own report |
| 5.x | `craft/templates/check-extra-template.md` | `projects/<book>/editorial/checks/NN-<slug>.md` | the first run of a pass over the book (refinements for this book) |
