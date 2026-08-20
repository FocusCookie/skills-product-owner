---
name: create-story-outlines-from-epic
description:
  Narrow a big epic (from create-epic or another source) down to a few shallow
  story-outline stubs you'll work on now, written to a per-epic subfolder of
  outlines/ as small, self-contained starting points for create-story. Proposes the epic's parts,
  lets the user pick one part (or name their own), drafts a slate of
  vertical-slice outlines, prunes together, and blocks the write until each is a
  vertical, epic-traceable, still-shallow, refinable slice with the first slice
  marked. Use when the user wants to break an epic into story outlines, decompose
  an epic just-in-time, or create starter stubs to feed create-story. Does not
  author epics (create-epic does), does not write Ready stories (create-story
  does), and does not touch Jira (a separate injection skill does).
disable-model-invocation: true
---

# create-story-outlines-from-epic

This is the **context-economy step** between `create-epic` and `create-story`.
Big epics are huge; you don't want to drag a whole one into a `create-story` run.
So this skill narrows an epic down to the **part you're working on now** and emits
a few **shallow outline stubs** — each a small, self-contained starting point for
`create-story`. Identifying the pieces is cheap; the real **detailing waits** for
`create-story` (the "asteroid rule" — split just-in-time).

## How to run the interview

- Read the epic first; prefer pulling persona, outcome, scope, and AC from it over
  asking. Grill only what's genuinely missing.
- Decompose **only the one part the user picks** — never the whole epic at once.
- When drafting the slate, **propose concrete stubs** so the user reacts to
  something, not a blank page.
- Keep every stub a **shallow outline**. The moment one creeps toward
  Given/When/Then or a locked spec, pull it back — that's `create-story`'s job.
- **Partial is fine.** Even within the chosen part, writing just the first slice or
  two is valid; the user re-runs later for the rest.

## Procedure

1. **Ingest the epic.** Accept an `epics/*.md` path, pasted epic text, or another
   source (e.g. a PRD). If the **persona** or **measurable outcome** is missing,
   briefly grill just those before continuing.
2. **Propose the parts.** Lay out a short backbone of candidate parts/areas (the
   epic's major steps or capability chunks). Offer a **"none of these — name your
   own"** option. The user picks **exactly one** part to outline now.
3. **Draft a slate.** For the chosen part, draft **2–5** candidate outline stubs
   using vertical-slice seams (below). Show them; let the user **add / cut / merge
   / reorder**. Mark which slice is first (walking skeleton / top priority).
4. **Hard gates — do NOT write until ALL pass** (see below).
5. **Summarize** the pruned slate, **show the target paths**, and ask "Ready to
   write these stubs?" Write only on yes.
6. **Write the stubs** to `./outlines/<epic-slug>/NN-<slug>.md` (`<epic-slug>` =
   kebab-case of the epic name; `NN` = zero-padded sequence, **continuing from any
   files already in that folder**; `<slug>` = kebab-case of the stub title). Create
   the folder if missing. Use the template below verbatim. Report the paths back.

**Vertical-slice seams** (build breadth before depth): a thin **walking skeleton**
(end-to-end but shallow) first → **happy path** → **variation / business rule** →
**error / edge / NFR**. Also slice by workflow step or data type. **Avoid
horizontal slices** ("just the backend") that aren't independently valuable.

## Hard gates (must ALL pass before writing)

- **Vertical slice** — each stub delivers end-to-end user value, not a technical
  layer.
- **Traceable to epic** — persona and outcome inherited from the epic; no orphan
  slice that doesn't serve the epic's outcome, and none outside the chosen part.
- **Stays an outline** — shallow: a draft statement + directional AC sketch. No
  Given/When/Then, no locked spec.
- **Refinable seam** — each stub is a plausible **small, independent, valuable**
  future story (a real seam, not a fragment or a giant).
- **First slice marked** — the walking-skeleton / top-priority stub is flagged so
  `create-story` knows where to start.

If a gate fails, keep refining the slate; never write a half-baked stub.

## Output file template (prose only — no YAML frontmatter)

```md
# Outline: <story title>

**Parent epic:** <epic file / name>
**Part:** <chosen backbone part>
**Slice:** walking skeleton | happy path | variation | error/edge

## Draft story
As a <persona, inherited from epic>, I want <capability>, so that <outcome>.

## AC sketch (directional — not final)
- ... (1–3 bullets; NOT Given/When/Then yet)

## For refinement (create-story)
- rough size: S / M / L
- sequence within part:
- open questions to nail later:
```

## Scope — stay in your lane

- **Outlines only.** Produce shallow stubs for **one part**, then stop. Detailed,
  Ready stories are **`create-story`** (run it per stub).
- **Don't author the epic.** That's **`create-epic`**.
- **Don't over-detail.** No Given/When/Then, no Jira metadata block — those arrive
  when the stub becomes a Ready story in `create-story`.
- **Don't create the Jira issue.** Pushing into Jira is a separate
  **Jira-injection** skill.
- Stubs come from conversation — keep the user in the loop; don't invent a persona
  or outcome the epic doesn't support.
