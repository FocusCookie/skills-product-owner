---
name: create-story
description:
  Grill-then-generate a single, Ready user story and write it as a markdown file
  in stories/. Interviews the user one question at a time to nail a validated
  persona, the "so that" outcome, and testable acceptance criteria, then blocks
  the write until the story passes INVEST + Clear/Feasible/Testable. Use when
  the user wants to create or write a user story, or turn an idea or epic into a
  story. Does not author epics (create-epic does), does not decompose epics
  (create-story-outlines-from-epic does), and does not touch Jira (a separate
  injection skill does).
disable-model-invocation: true
---

# create-story

Produce **one** strong, Ready user story through a grilling interview, then
write it to a markdown file. Epic authoring, decomposition, and Jira injection
are out of scope.

Read [REFERENCE.md](REFERENCE.md) for the story-writing knowledge (3 Cs, INVEST,
Ready bar, acceptance-criteria format, split seams, mistakes) and the full
**question bank**. Use it as the source of truth while grilling.

## How to run the interview

- Ask **exactly one question at a time**. Never batch.
- With **every** question, propose a concrete **recommended draft answer** so
  the user reacts to something instead of a blank page.
- Walk the question bank in REFERENCE.md **in order**. **Skip** what the opening
  message or a referenced epic already answered; **don't skip** a topic just
  because it's awkward.
- Be relentless: challenge vague outcomes, assumed personas, missing acceptance
  criteria, and stories over-specified into a fixed contract.
- Prefer reading files/context (a referenced parent epic) over asking.

## Procedure

1. **Gather context.** Use free-text args, the conversation, and any referenced
   parent epic file. From an epic, pull the persona, the why, and the
   parent-epic link. Note what's already known so you don't re-ask it.
2. **Grill one question at a time.** Walk the REFERENCE.md question bank: ask,
   **recommend an answer**, wait, proceed.
3. **Draft the story statement** early: _As a \<persona>, I want \<capability>
   so that \<outcome>._ Then drive toward acceptance criteria.
4. **Hard gates — do NOT write the file until ALL pass** (see below).
5. **Sub-tasks (optional).** Only if the story is non-trivial, propose impl/QA
   sub-tasks, let the user confirm/edit, and include the section. **Omit the
   whole section for simple stories.**
6. **Summarize** the full story back to the user, **show the target path**, and
   ask "Ready to write the file?" Write only on yes.
7. **Write the file** to `./stories/YYYY-MM-DD-<slug>.md` (today's date;
   `<slug>` = kebab-case of the summary). Create `stories/` if missing. Use the
   template below verbatim, filling every section (drop Sub-tasks when not
   used). Report the path back.

## Hard gates (must ALL pass before writing)

- **INVEST** — Independent, Negotiable, Valuable, Estimable, Small, Testable.
- **Ready** — Clear, Feasible, Testable.
- _Negotiable_ = confirm it isn't over-specified into a fixed contract.
- _Small_ = if it won't fit one sprint, surface split seams (REFERENCE.md), pick
  one slice, write it, and tell the user to run the skill again per remaining
  slice. **Never** split a story into epics here.

If a gate fails, keep grilling that gate; never write a half-Ready story.

## Output file template (prose only — no YAML frontmatter)

```md
# <summary>

## The story

As a <persona>, I want <capability> so that <outcome>.

## Context / why

<background, validated persona need, 5-Whys insight>

## Acceptance criteria

Given <context> When <action> Then <outcome> (or a pass/fail checklist; always
cover the unhappy paths)

## Non-functional / constraints

- performance / security / accessibility / interoperability ...

## Out of scope (for now)

- ...

## Sub-tasks

- [ ] ... (omit this whole section for simple stories)

## Metadata (for Jira)

- Parent epic:
- Labels:
- Story points:
- Priority:
- Links: designs / story map
```

## Scope — stay in your lane

- **One story per run.** For multiple stories, run again.
- **Story only.** Authoring epics is **`create-epic`**; decomposing an epic into
  many stories is **`create-story-outlines-from-epic`**. Never split a story
  into epics here.
- **Do not create the Jira issue.** Pushing into Jira is a separate
  **Jira-injection** skill. This skill stops at the markdown file.
- Stories come from conversation, not solo writing — keep the user in the loop.
- Don't invent a persona or a metric; if unknown, ask or mark it open. Keep the
  statement to one sentence; detail lives in acceptance criteria.
