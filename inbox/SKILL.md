---
name: inbox
description: Review CJ's Obsidian inbox together with him. Collects every unprocessed note in `~/cjbackman/Inbox/` (except today's), proposes a destination for every capture in one table, and writes agreed items to `~/cjbackman/Personal/Backlog.md` or to a topic note in `~/cjbackman/Zettelkasten/Fleeting/`. Marks notes `processed` when done. Triggers on `/inbox`, "triage my inbox", "process my inbox", "review my inbox".
---

# Inbox

Review new captures with CJ and decide on them together: propose, let CJ decide, then write. Keep turns short because CJ reads them in a terminal.

## Paths

All relative to the vault `~/cjbackman/`:

| What | Path | Who writes |
|---|---|---|
| Inbox (daily notes, `YYYY-MM-DD.md`, free-form bullets) | `Inbox/` | CJ; skill only adds a `processed` property |
| Current focus | `Personal/Now.md` | CJ (skill never edits) |
| Goals | `Personal/Growth/Goals/*.md` (props: `GoalID`, `Objective`, `Key Result`, `Status`, `Date`) | CJ (skill never edits) |
| Backlog | `Personal/Backlog.md` | Skill + CJ |
| TODO view | `Personal/TODO.md` — Dataview queries only; groups Backlog + Goals tasks by `scheduled`/`due` into Overdue · Today · This week · Later · Someday | Nobody (generated) |
| Topic notes | `Zettelkasten/Fleeting/*.md` (e.g. `Software Factory.md`) | Skill (append only) + CJ |

## 1. Gather

1. Read `Personal/Now.md` (Focus sections = priority order; Background / Not now = never tag toward them) and the frontmatter of goal notes linked from it, for tagging.
2. Read `Personal/Backlog.md` for dedupe.
3. List `Zettelkasten/Fleeting/` and read any topic note matching a Focus theme (e.g. `Software Factory.md` for G26.5). Items on that theme go there by default, and you use it for dedupe.
4. List `Inbox/*.md`. Collect every note **without** a `processed` property, **excluding today's note** (it may still be growing; it gets picked up on a later run).
5. Find **rolled-over tasks**: open tasks in `Backlog.md` and goal notes with `[scheduled:: …]` 3+ days before today. They're reviewed in step 2.
6. Nothing in the inbox and no rolled-over tasks → say "Inbox clear" in one line and stop.
7. Fetch URLs up front with WebFetch to get a real title and a one-line summary. If the fetch fails or the page is behind a login (LinkedIn often is), use the URL slug and CJ's own words, and mark the item `(unread)`.

## 2. Overview + proposal table

One short line: how many notes (date range), how many items, main themes. Then show **every** proposal in a single numbered table:

| # | Item | From | Destination | When | Note |
|---|---|---|---|---|---|

Group items that share a theme into one row. CJ replies in bulk ("all ok except 3 drop, 7 discuss"). Only the flagged items get discussed further. If the batch is tiny (≤3 items) or CJ asks for it, walk through them one at a time instead.

If there are rolled-over tasks, list them in a second short table after the proposals: `| # | Task | Scheduled | Proposal |`, proposing **reschedule `<date>`**, **someday** (remove `scheduled`), or **drop**. Number them on after the inbox rows so one bulk reply covers both.

### When

Proposes the task's `scheduled` date (the day CJ plans to do it) and, separately, a `due` date (hard deadline):

- **Default `—`** (no date → it shows under Someday on TODO.md). Don't schedule everything.
- Propose a `scheduled` date only when it's obvious: CJ wrote a time ("tomorrow", "this weekend", "before Friday"), the item is time-sensitive, or it directly unblocks a Focus goal. Write it as `Tue 12-08` in the table.
- Propose `due` only for real deadlines (booking, gift, event, expiry). Show both if both apply: `sched Tue 12-08 · due 12-24`.
- Only Backlog items get dates; topic-note bullets don't.

### Destinations

- **Backlog** `<section> · <goal tag> · <size>`
  - **Section:** `Read` (article, post, paper, video) · `Try` (tool, skill, plugin, library, model, workflow) · `Build` (project or prototype idea) · `Do` (errand / task).
  - **Goal tag:** `G26.5` etc. if it clearly serves a Focus goal; `job-prep` for new-job items; `—` if none. Don't force a match.
  - **Size:** S (<30 min), M (an evening), L (a weekend or more).
- **Topic note** `→ [[<note>]] · <section>`: the default for references and ideas that feed an ongoing Focus theme with its own note. When 5+ items cluster on one theme and no topic note exists yet, propose creating one.
- **Drop.**

### Classification rules

- **Ideas aren't tasks.** Design thinking, mental models, half-formed concepts → topic note as plain bullets, under thematic headings. Never squeeze them into a Do/Build task.
- **Personal reflections** (lessons learned, feelings, retros on events) aren't tasks or references → propose drop.
- **Dupe** of a backlog line or topic-note bullet → propose `skip (dupe of: <line>)` or `merge`.
- **Conflict with Now.md** (e.g. an item contradicts a stated plan) → flag it in the Note column, but don't force a decision.
- **Ambiguous fragment** → say you can't read it and ask; don't guess.
- **Time-sensitive item** (booking, gift, event, deadline) with no clear date → propose a due date in the When column and flag it with `?` so CJ confirms.

CJ's possible replies: **ok** · **edit** (change destination, section, tag, size, date or wording) · **drop** · **discuss** · **merge** (fold into an existing line; CJ confirms the wording). Accept loose answers ("yes", "nah", "make it a Try") and infer the decision. Ask only if a reply is genuinely unclear.

## 3. Write

Write as soon as decisions are in, so stopping halfway loses nothing:

- **Backlog:** append to the right section of `Backlog.md`:
  `- [ ] Title — summary [goal:: G26.5] [size:: S] [added:: YYYY-MM-DD] [from:: [[YYYY-MM-DD]]] [scheduled:: YYYY-MM-DD] [due:: YYYY-MM-DD]`
  All metadata goes in these inline fields, after the human-readable title/summary (TODO.md hides the fields except size and due). Omit `goal` when there is none, and omit the date fields when When is `—`. Use exactly this syntax; Dataview parses it.
  For **M/L** items and any **Build/Try** item, add one indented context sub-bullet so the task could be handed to an agent: `    - Context: <why / which goal> · <relevant [[notes]] or URLs> · Done when: <concrete outcome>`. S errands stay one line.
- **Rolled-over tasks:** reschedule = replace the `scheduled` value; someday = remove the `[scheduled:: …]` field; drop = delete the line (CJ approved it). Leave the rest of the line untouched.
- **Topic note:** match CJ's fleeting-note style (loose bullets, no frontmatter unless the note already has one). Top line links the goal, related notes and plans. Ideas go under thematic headings as plain bullets, keeping CJ's wording. References go under `## Read` / `## Try` as `- [ ] [Title](url): one-line summary`. Embedded images (`![[...]]`) move with their ideas. Append to an existing note; never rewrite CJ's lines.
- Never delete or rewrite CJ's existing lines. The exceptions are a `merge` CJ approved and the date edits / drops on rolled-over tasks.
- Once **every** item in an inbox note is decided, add `processed: <today>` to that note's frontmatter. If the note has no frontmatter, create a block containing only `processed`. Never edit the bullets themselves.

## 4. Close

One line: `Added a (Read x · Try y · Build z · Do w) · scheduled s · to notes: t ([[note]]) · dropped d · rolled-over: r rescheduled / q to someday · notes marked: n`.

## Don'ts

- Don't plan the day beyond the When column: no daily agendas, no prioritising across the whole backlog, no suggestions of what to do next.
- Don't edit `Now.md`, goal notes, or inbox bullets. Don't add structure to inbox notes; the `processed` property is the only thing written there.
- Don't touch `Personal/TODO.md` (it's generated from Backlog + Goals) or anything under `Work/`.
