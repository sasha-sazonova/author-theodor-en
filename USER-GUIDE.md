# Author Theodor — User Guide

**How to write a book from scratch together with the agent: what the human does, what the agent does, and what carries over to the next stage.**

---

## 1. What it is and what it can do

**Author Theodor** is a writing framework for an AI agent. It does not write the book *for* you — it writes *with* you and does not move on until you say "yes".

What's inside:

| What | How many | Why |
|---|---:|---|
| Work stages (gates) | 7 (0–6) + 4 sub-stages | from idea to manuscript; every stage comes with an artifact file and your approval |
| Specialist subagents | 5 + Editor and researcher | idea generator, critic, character designer, worldbuilder, futurologist, editor of the passes |
| Craft guides | 14 | Hero's Journey, Save the Cat, McKee, Truby, Jung, enneagram, dialogue, style, genre, world |
| Templates | 14 | brief, concept, style, world, casting, characters, beat sheet, continuity, revision, etc. |
| "Literary editor-jeweller" skill | 1 | the final polish of the whole book: 12 facets, 5 polishing stages, 6 readers |

**What you need:** AutoClaw (or OpenClaw) with support for subagent sessions and search. Nothing to install.

**What you control:** you are the author. The agent proposes, you decide. Every stage has a "gate": the agent shows the result and asks whether to go on. Without your "yes" it does not move to the next stage.

---

## 2. How to start

1. **The agent is ready.** The repository *is* the agent's workspace (`~/.openclaw-autoclaw/agents/agent-theodor-author/workspace`).
2. **Fill in `USER.md`** (how to address you, time zone; template — `USER.example.md`). Session memory is kept by AutoClaw itself; you do not need to create `memory/` files.
3. **Write to the agent:** "I want to write a book" — or go straight in with an idea: "I want a novel about …".
4. The agent will then determine on its own which stage you are at (by which files are still missing from the project folder) and propose the next step.

**Project layout** — the folder `projects/<book>/`:

```
projects/<book>/
├── brief.md          the seed of the idea and the audience
├── synopses/         synopsis batches (batch-01…), filtered.md — after the filter
├── scorecard.md      the critic's scores (the winner only)
├── concept.md        the concept: theme, logline, genre
├── style-dna.md      style: tone, references, taboos
├── world-bible.md    the world and the era
├── casting.md        who we take as the leads
├── characters/       detailed character files
├── beat-sheet.md     15 beats + Transformation Spine
├── outline.md        the outline: 20–30 chapters
├── continuity.md     what has already been said in the text (facts, names, dates)
├── drift-log.md      where the book departed from the plan
├── futures-analysis.md  (sci-fi) trend analysis from the futurologist
├── chapters/         the chapters
├── editorial/        pass-NN-*.md — pass reports; checks/NN-*.md — refinements for the book
├── reviews/          review-ch-NN.md — the critic's scores per chapter
├── revision-notes.md the editorial log (the stage 5 gate)
└── manuscript.md     the manuscript (stage 6)
```

In progress at the same time — **no more than two books**.

---

## 3. The book's route: who does what

At every stage there are three things: **what the agent does**, **what you do**, **which file carries over**.

### Stage 0. Ideation — from "I want a book" to a synopsis

| | |
|---|---|
| **Agent** | Creates the project folder and `brief.md`. Launches the generator subagent: 100 short synopses (in batches of 20). Itself shortlists ~20–30 that pass (the 10-second test: is there a protagonist? a conflict? a hook? an audience?) → `filtered.md`. Calls in the critic: a score for each on a 100-point scale → `scorecard.md`. Shows you the top 5. |
| **Human** | Fills in `brief.md`: the seed (idea, theme, scene, emotion) and the audience. Reads the synopses and picks one — or mixes several. |
| **Result → next** | The approved synopsis — the basis of `concept.md`. |

> Without a seed generation does not start: `brief.md` needs at least one seed (an idea, a theme, a scene or an emotion).

### Stage 1 → 1a → 1b. Concept, style, world

**1. Concept (concept.md)**

| | |
|---|---|
| **Agent** | Discusses the idea, checks it against the genre conventions, fills in the `concept-template.md` template: premise, logline, theme, genre, the genre's mandatory scenes, conflict, tone, stakes. |
| **Human** | Answers to the point: what the book is about, for whom, what the theme is, what the ending is. Approves. |
| **Result → next** | `concept.md` — the "map of the book" on one screen. |

**1a. Style DNA (style-dna.md)** — *what is allowed and what is not in your text*

| | |
|---|---|
| **Agent** | Across 12 parameters (sentence length, vocabulary, rhythm, metaphors, dialogue, etc.) proposes options, the tone, reference authors, a list of taboos, a model paragraph. |
| **Human** | Chooses "how my book sounds"; edits the model paragraph. Approves. |
| **Result → next** | `style-dna.md` — every chapter is checked against it. |

**1b. World Bible (world-bible.md)** — *where and when this happens*

| | |
|---|---|
| **Agent** | For realism/history: locations with sensory detail, a timeline, markers of the era (newspapers, music, fashion, prices); all facts are checked through the research subagent. For fantasy/sci-fi: launches the worldbuilder (and the futurologist for sci-fi) — the rules of magic/technology, the history of the world, its peoples, plus real trends. |
| **Human** | Approves the Tier 1 world (the basics); decides which rules are "iron". |
| **Result → next** | `world-bible.md` — the world the chapters are checked against (a review every 5 chapters). |

### Stage 2. Characters: casting → development

**2a. Casting (casting.md)**

| | |
|---|---|
| **Agent** | From the concept, proposes the cast: protagonist, antagonist, supporting roles — with a rationale (Jung archetype, enneagram). |
| **Human** | Chooses who stays, who goes, who to add. Approves. |
| **Result → next** | `casting.md` — the list of characters with their roles. |

**2b. Development (characters/)** — *one file per character*

| | |
|---|---|
| **Agent** | A character designer subagent for each: three layers of typing, need / desire / ghost, the arc, five Voice Sample lines, a relationship map. Shows a test dialogue (**voice-test**) between 2–3 characters. |
| **Human** | Reads, edits, checks the "voices": can you tell the characters apart without name tags? Approves. |
| **Result → next** | `characters/*.md` — every line in the chapters is checked against them. |

### Stage 3. Structure: beat sheet → outline → continuity

| | |
|---|---|
| **Agent** | Using Save the Cat + McKee + the Hero's Journey, builds `beat-sheet.md`: 15 beats and the **Transformation Spine** (lie → pressure → glimpse → broken → truth). Then `outline.md`: 20–30 chapters with what happens in each. Plus `continuity.md` — the starting "fact bible". |
| **Human** | Approves the structure. This is the most important gate: after it the book is "ready to write". |
| **Result → next** | `beat-sheet.md`, `outline.md`, `continuity.md`. |

### Stage 4. Writing — with you, chapter by chapter

| | |
|---|---|
| **Agent** | Before the chapter: checks against the outline, beat sheet, previous chapter, continuity, world-bible, style-dna; reads the craft guides on prose and dialogue. Writes 1 chapter per session (2500–3500 words), runs a self-review against a checklist. Afterwards — updates continuity; if it departed from the plan — writes it in `drift-log.md` and proposes revising the outline. At the end shows a chapter summary (3–5 sentences) and asks: "Do we continue?" |
| **Human** | Reads the chapter. Edits or asks for a rewrite. Say "continue" — the agent goes on to the next. Say "stop" — it works out what is wrong. |
| **Result → next** | `chapters/NN-title.md` — a chapter; each new chapter appears only after your "yes". |

### Stage 5. Editorial — 7 passes, blunt and by checklists

Starts when all the chapters are written. First — **5.0 Intake**: the agent creates `revision-notes.md` from the template, checks that all the chapters are in place, and asks "do we start the edit?".

| # | Pass | What it looks for |
|---|---|---|
| 01 | Structural | chapters against `beat-sheet.md` / `outline.md`, the arc and the pace |
| 02 | Line edit | the text at the sentence level: show, don't tell, clichés, extra words |
| 03 | Consistency | names, dates, ages, geography, timeline; `continuity.md`, `world-bible.md` |
| 04 | Dialogue | subtext, attribution, character voices (`dialogue-mastery`, Voice Samples) |
| 05 | Style check | 12 parameters of `style-dna.md`, rhythm, repetition, clichés |
| 06 | Theme | the theme in every act, the ending answers the book's question |
| 07 | Fact-check | dates, names, anachronisms, realities of the era, science, prices; every fact — with sources |

*The source of the list — `craft/editorial/passes.md`. The checklist items are blanks: before the first run the editor subagent refines them for your book (`projects/<book>/editorial/checks/NN-<slug>.md`).*

| | |
|---|---|
| **Agent** | Launches an **editor subagent** for every pass (`EDITORIAL_AGENT`): it refines the checklist for your book (writes to the project file `editorial/checks/NN-<slug>.md`), goes through the chapters, finds violations, gives 2–3 fix options. The tone of the notes is **blunt**: "this sags here", "that's a cliché", "the logic of the metaphor is broken". For facts — it searches with the built-in search / MCP; every fact has two independent sources (or a primary source) and links. The verifier — `CRITIC_AGENT`: the chapter's score `NN/60 → NN/60`. |
| **Human** | Approves or disposes of the edits: accepted / rejected / deferred. Closes the pass (the rule: 0 blockers and ≤3 majors with a plan). Decides whether pass 07 is needed (by default — yes, if the book is tied to time and facts). |
| **Result → next** | `editorial/pass-NN-<slug>.md` (the pass report), `revision-notes.md` (`status: ready` — the exit from stage 5). |

**After the passes — the final polish.** The `literature-text-redactor` skill: 12 facets, 5 polishing stages, 6 readers — these are no longer passes but the literary polishing of the whole book. By the framework's rules it comes before assembly.

### Stage 6. Assembly and archive

| | |
|---|---|
| **Agent** | Assembles `manuscript.md` from all the chapters. On your "yes" — archives: manuscript + concept + style-dna + characters; asks you to confirm that the working files can be removed. |
| **Human** | Reads the result, confirms. Say "stop" — we go back to the chapter you need. |
| **Result** | The finished manuscript `manuscript.md`. |

---

## 4. Gates: where you decide

| Stage | The gate question | What you approve |
|---|---|---|
| 0 | "Which of these synopses do we take?" | the synopsis |
| 1 | "Is this how we phrase the theme and the logline?" | `concept.md` |
| 1a | "Is this how your book sounds?" | `style-dna.md` |
| 1b | "Do we take this world?" | `world-bible.md` |
| 2a | "This cast?" | `casting.md` |
| 2b | "Are the voices distinguishable?" | `characters/` |
| 3 | "Structure: more edits or do we approve?" | `beat-sheet.md`, `outline.md` |
| 4 | "Do we continue with the next chapter?" | the chapter |
| 5.0 | "Do we start the edit?" | `revision-notes.md` (created, `status: in_progress`) |
| 5.1–5.7 | "Close the pass? Start the next one?" | `editorial/pass-NN-*.md`, `revision-notes.md` |
| 5.8 | "Ready for the final polish?" | the polish by the `literature-text-redactor` skill |
| 5.9 | "Is the edit closed?" | `revision-notes.md` (`status: ready`) |
| 6 | "Do we assemble the manuscript?" | `manuscript.md` |

Without your "yes" the agent does not move to the next stage.

---

## 5. Commands worth knowing

| What to say | What happens |
|---|---|
| "I want to write a book" | the agent starts at stage 0: the brief and idea generation |
| "Here is my idea: …" | the agent picks the seed straight up into `brief.md` |
| "Show me the top 5 synopses" | goes back to the stage 0 choice |
| "Rewrite chapter 7" | edits `chapters/07-*.md` with a self-review |
| "Check the character <name>" | launches the character designer subagent in check mode |
| "Check chapter 7" | the critic: 12 criteria, a score out of /60 |
| "Let's start the edit" | stage 5: 5.0 Intake → 7 passes |
| "Fact-check" | pass 07 against the sources, 2 independent sources per fact |
| "Polish the book with the literary editor" | the `literature-text-redactor` skill: 12 facets, 5 polishing stages, 6 readers (after the passes) |
| "Assemble the manuscript" | stage 6: `manuscript.md` |

---

## 6. Good to know

- **Two active projects at most** — the rest go to `archive/`.
- **Do not manage memory** — AutoClaw keeps it; the files `memory/` and `MEMORY.md` are not needed.
- **A blunt tone is the norm.** The editor speaks plainly: "this scene doesn't work". It is about the text, not about you.
- **Facts do not come from the head.** Dates, names and events are checked by search; if there is no access to search, the fact is marked as unverified.
- **Change the plan — change the file.** If the book has departed from the structure, this is recorded in `drift-log.md` and `outline.md`.
- **An example of the first stage** — `examples/o-chem-molchit/`: a list of chapter titles and chapter 1.

---

## 7. If something goes wrong

| Symptom | What to do |
|---|---|
| "The agent keeps asking the same thing" | say which stage is approved, and give your "yes" in words |
| "The chapter came out wrong" | "rewrite chapter N" — or clarify `style-dna.md` |
| "The character is silent" | ask to revise `characters/<name>.md` and the Voice Samples |
| "The editor is a nag" | that is by design. Reject findings — through accepted/rejected, not by asking to "soften it" |
| "I don't understand where we are" | ask: "what stage are we at?" — the agent will tell from the project files |
| "I want a different title" | the book's title — `brief.md` / `concept.md`; the chapter titles — `outline.md` |
