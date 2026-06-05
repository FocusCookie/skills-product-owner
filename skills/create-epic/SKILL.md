---
name: create-epic
description:
  Grill-then-generate a single, coarse-grained product epic and write it as a
  markdown file in epics/. Interviews the user one question at a time to nail a
  validated persona, a measurable outcome tied to a product goal, and a
  still-sketchy scope, then blocks the write until the epic passes its
  coarseness + outcome gates. Use when the user wants to create or write an
  epic, draft an epic, or turn an idea into an epic for a backlog or Jira. Does
  not decompose into stories (create-story-outlines-from-epic does) and does not
  touch Jira (a separate injection skill does).
disable-model-invocation: true
---

# create-epic

Produce **one** strong, coarse-grained epic through a grilling interview, then
write it to a markdown file. A good epic is a _sketchy placeholder_ tied to a
measurable outcome — never a mini-spec. Decomposition and Jira are out of scope.

Read [REFERENCE.md](REFERENCE.md) for the epic-writing knowledge (what an epic
is, just-in-time decomposition, coarseness discipline, Clear/Feasible/Testable,
Jira field mapping, common mistakes) and the full **question bank**. Use it as
the source of truth while grilling.

## How to run the interview

- Ask **exactly one question at a time**. Never batch.
- With **every** question, propose a concrete **recommended draft answer** so
  the user reacts to something instead of a blank page.
- Walk the question bank in REFERENCE.md **in order**. **Skip** what the opening
  message already answered; **don't skip** a topic just because it's awkward.
- Be relentless: challenge vague outcomes ("improve engagement"), assumed
  personas, and detail that's crept in too early.
- Prefer reading files/context (a referenced goal, journey, or canvas) over
  asking.

## Procedure

1. **Gather context.** Use free-text args, the conversation, and any referenced
   goal/journey/persona file. Note what's already known so you don't re-ask it.
2. **Grill one question at a time.** Walk the REFERENCE.md question bank: ask,
   **recommend an answer**, wait, proceed.
3. **Draft the epic statement** early: _As a \<persona>, I want \<capability> so
   that \<benefit>._ Keep pulling the epic back to placeholder level.
4. **Hard gates — do NOT write the file until ALL pass** (see below).
5. **Summarize** the full epic back to the user, **show the target path**, and
   ask "Ready to write the file?" Write only on yes.
6. **Write the file** to `./epics/YYYY-MM-DD-<slug>.md` (today's date; `<slug>`
   = kebab-case of the Epic Name). Create `epics/` if missing. Use the template
   below verbatim. Report the path back.

## Hard gates (must ALL pass before writing)

- **Validated persona** — a named, validated persona, not "users".
- **Measurable outcome** — tied to a specific product goal (~2–3 months), not an
  unmeasurable wish.
- **Still coarse** — a sketch/placeholder, not a mini-spec or exhaustive AC.
- **Directional AC present** — directional signals the outcome was delivered.
- **Decomposable** — you can see how it would split into ready stories,
  **without splitting now**.

If a gate fails, keep grilling that gate; never write a half-baked epic.

## Output file template (prose only — no YAML frontmatter)

```md
# Epic: <Epic Name>

**Summary:** As a <persona>, I want <capability> so that <benefit>.

## Outcome / Goal

<the measurable product goal this epic advances>

## Who

<validated persona(s)>

## The story

As a <persona>, I want <capability> so that <benefit>.

## Acceptance criteria (directional, not final)

- ...

## Non-functional / constraints

- ... (or: none)

## Risks & open questions

- ...

## Dependencies

- ...

## Out of scope (for now)

- ...

## Metadata (for Jira)

- Epic Name (short):
- Labels / components:
- Priority:
- Release / fix version:
- Links: goal / initiative · user journey / story map
```

## Scope — stay in your lane

- **Epic only.** Do **not** decompose into child stories — just-in-time
  splitting happens later in the **`create-story-outlines-from-epic`** skill
  (the "asteroid rule").
- **Do not write ready stories.** Single-story authoring is **`create-story`**.
- **Do not create the Jira issue.** Pushing into Jira (project, issue type,
  components, custom fields) is a separate **Jira-injection** skill. This skill
  stops at the markdown file.
