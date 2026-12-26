# SOURCES.md — working with sources (pass 07 "Fact-check")

> Universal rules for AutoClaw / OpenClaw: no ties to any specific provider.
> Search — via the harness's built-in `web_search` or an MCP search server the user has
> configured. Our rules are about HOW to search and record, not with what.

**Status tokens (English edition).** Evidence statuses are machine-readable tokens. The Russian original → English edition mapping:

| Russian original | English edition (this repo) |
|---|---|
| ПОДТВЕРЖДЁН | `confirmed` |
| ПРОТИВОРЕЧИТ | `contradicted` |
| НЕ НАЙДЕНО | `not found` |
| Н/П | `n/a` |
| НЕ ПРОВЕРЕНО | `unverified` |
| ПОДТВЕРЖДЁН (1 источник) | `confirmed (1 source)` |
| ПО СНИППЕТУ | `from snippet` |

Field names (machine-readable): `url_1`, `url_2`, `domain_1`, `domain_2` stay as they are; the Russian `тип` → `type`, the Russian `дата_данных` → `data_date`; `проверено` → `verified`.

## 0. What to search with (it varies from user to user)

The order of actions — take the first one available in the current session:

1. **Built-in tool `web_search`** — present in OpenClaw/AutoClaw, the provider is chosen in the settings (Brave, DuckDuckGo, Exa, Tavily, Perplexity, SearXNG, etc.). Call:
   `web_search(query="...")`.
2. **Built-in `web_fetch`** — open the found page and read the text (if enabled).
   For JS-heavy pages — `browser`, if it is available.
3. **MCP search server** (if the user has one configured) — for example, `tavily_search`,
   `brave_search`, `exa_search`, `fetch_url` and the like. Tool names depend on the server;
   first look at which MCP tools are available in the session (`tool_search` / the tool list),
   then call them.
4. **A search skill** (if the user has one connected) — for example `web-search-plus`,
   `multi-search-engine`. Use only if there are no built-in tools.

**What matters:** do not hard-code a provider and do not mention other people's tools (no `autoglm-*`).
If the session has no search tool at all — say so honestly in the report
("search unavailable") and mark the facts as `unverified`; do not invent.

## 1. What counts as a fact

A fact is a statement about the external world (date, name, event, number, norm, law, price, technology,
geography) that can be checked against a source. The opinion of a character or narrator is not a fact.

## 2. The verification chain

1. **The query** — in Russian and in English separately (if the topic is international).
2. **Open the source** — do not cite what you did not open. If fetch is unavailable,
   use the search engine's snippet and mark it `from snippet`.
3. **Two independent sources** — see §3 (a mandatory, verifiable rule).
4. **Numbers:** give the date of the data and the source. Data older than a year — "may be out of date".
5. **For science** — the evidence hierarchy: meta-analysis → systematic review → RCT →
   cohort → case study → expert opinion → anecdote.
6. **What not to do:** do not invent a source, do not confirm a fact from memory, do not write
   "according to research" without a link.

## 3. "Two independent sources" — how it is verified

**Definition of independence.** Two sources are independent if:
- they have **different domains** (not subdomains of one site);
- one is **not a reprint** of the other (the verbatim text/date does not coincide);
- for official facts (law, norm, statistic) — one of them is a **primary source**
  (the agency's website, the document), the second is a confirmation (media, a reference work).

**The rule:**
- `confirmed` — 2 independent sources OR 1 primary source (law / document / official statistic).
- `confirmed (1 source)` — one source, the second not found (severity no higher than major; in the comment — what you tried).
- `contradicted` — the sources disagree (give both and what exactly they disagree about).
- `not found` — the search gave no answer.
- `n/a` — not applicable (the author's invention).
- `unverified` — search unavailable.

**Verifiability (mandatory fields in the report):**
- `url_1`, `url_2` — two URLs (or `—` with the reason);
- `domain_1`, `domain_2` — the domains (so that it is visible they are different);
- `type` — `primary` / `secondary`;
- `data_date` — as of what date the data is;
- `verified` — `yes` / `no` + the reason.

If a row with `confirmed` in the table lacks two different domains (or a primary source) —
the row is invalid, and this is recorded in the "Verdict" block as `invalid: N`.

## 4. Record format in the report (pass 07)

```
| ID | Chapter | Fact (quote) | Status | url_1 | url_2 | domain_1 | domain_2 | type | data_date | severity |
|----|---------|--------------|--------|-------|-------|----------|----------|------|-----------|----------|
| F-01 | ch. 3 | "in 1943..." | confirmed | https://... | https://... | a.ru | b.ru | secondary | 1943 | — |
| F-02 | ch. 7 | "a loaf costs 2 rubles" | contradicted | https://... | https://... | a.ru | b.ru | secondary | 1943 | major |
| F-03 | ch. 11 | "the decree of 12 June" | not found | — | — | — | — | — | — | major |
```

## 5. Default rules

- **Pass 07 is mandatory** if the book has a plotline bound to time and to facts of the
  external environment (history, era, profession, city, dates, prices, laws, science in
  the plot). For a scholarly book / pure fantasy — `skipped` with the reason in `revision-notes.md`.
- **Historical disagreements** — we take the point of view of the protagonist's nation (the AGENTS.md rule).
- **The author's invention** (a made-up city, character, event) is not checked; only what
  claims to be real is checked.
- **An anachronism** — a separate finding: even a correct detail cannot run ahead of its time.

## 6. Where the report lives

`projects/<book>/editorial/pass-07-fact-check.md` — the table of findings + the block "Checklist: what this run added" + the verdict. Open questions — in `revision-notes.md`.
Book-specific checks — `projects/<book>/editorial/checks/07-fact-check.md`.
The pass checklist — `craft/editorial/checks/07-fact-check.md`.
