# create-epic — Reference (epic-writing knowledge & question bank)

Self-contained knowledge for grilling and writing a single coarse-grained epic.
Distilled from Pichler (_Epics and Ready Stories_, _Product Backlog_,
_Definition of Ready_) and Patton (_User Story Mapping_).

---

## 1. What an epic is

An epic is a **big, coarse-grained user story** — a deliberate placeholder that
sketches a feature or outcome **without committing to detail yet**. Keep it
"sketchy" on purpose, then break it into small, implementable _ready_ stories
**just in time** for the sprint that will build them.

> Analogy (Pichler): Homer's _Odyssey_ is the whole journey (the epic); the
> individual adventures are the ready stories.

Three levels to keep straight:

1. **Epic** — large, coarse placeholder; lives on the backlog / roadmap.
2. **Ready story** — small, detailed, implementable story derived from an epic.
3. **User story** — any narrative of how a user interacts with the product.

In **Jira**: an Epic sits _above_ Stories/Tasks and _below_ an Initiative.
Stories link to it as children (the parent / Epic Link). The epic is the
container; the stories are the shippable increments.

## 2. Why epics exist

- **Sketch without commitment** — outline functionality before locking detail.
- **Buy time to learn** — defer detailed specs until the user need is
  understood.
- **Less rework** — revising a few epics is cheaper than re-editing dozens of
  fine-grained stories that drift into inconsistency.
- **Readable backlog** — most of it stays coarse, themed epics; only the top,
  goal-relevant ones get decomposed.

## 3. The golden rule: just-in-time decomposition

Don't pre-split everything up front. Patton's **"asteroid" rule**: split an epic
only when its time comes (approaching the sprint that builds it). Keep
lower-priority items coarse; refine only as much as the team consumes next
sprint.

**Decomposition is a _separate_ skill (`create-story-outlines-from-epic`).** This skill stops at
the epic. But a good epic should be _decomposable_ — you can see how it would
split, without splitting now.

## 4. What a _good_ epic answers

An epic is intentionally light, but the best ones still answer:

- **Who** — the persona it serves. Derive from validated personas (persona goal
  → epic → ready stories), never "users".
- **What & why** — the outcome/capability as a big user story: _"As <persona>, I
  want <capability> so that <benefit>."_
- **The goal it advances** — tie it to a **product goal** (a specific,
  measurable outcome for the next ~2–3 months). An epic serving no goal is a
  wish-list item.
- **Sketchy acceptance criteria** — directional, not exhaustive. Detail arrives
  later with the ready stories.
- **Risks / open questions / assumptions** — what you still need to learn.
- **Rough size & priority** — coarse estimate; prioritise by value, risk, cost,
  and dependencies (tackle highest risk first).

## 5. Coarseness — stay a sketch (the core discipline)

The signature failure mode of an epic is **over-detailing too early**. If the
draft is creeping into implementation detail, exhaustive acceptance criteria, or
reads like a mini-spec, **pull it back** to placeholder level. That detail
belongs in the ready stories derived later, not here.

Definition of Ready (Clear/Feasible/Testable) is a useful standard for the
_derived stories_, **not** a rigid contract for the epic. Don't let it kill
collaboration.

## 6. Epic definition of done

The epic is done when the **goal/outcome is achieved and validated** — not
merely "all child stories closed." Treat it as done when the intended change in
the user's world is real.

## 7. Common epic mistakes (avoid / flag)

- **Over-detailed too early** (the big one) — start sketchy, evolve from
  feedback.
- **Goal-less** — a wish-list item that serves no current product goal.
- **Persona assumed, not validated.**
- **Unmeasurable outcome** ("make it better", "improve engagement").
- **Pre-decomposed** — splitting into stories now instead of just-in-time.
- **Neglecting non-functional aspects** when they're genuinely load-bearing.

## 8. Jira field mapping (for the metadata block)

| Concept here        | Jira field                            | Note                                                   |
| ------------------- | ------------------------------------- | ------------------------------------------------------ |
| Short handle        | **Epic Name**                         | Keep short — it's the board/roadmap label.             |
| One-liner           | **Summary**                           | "As <persona>, I want <capability> so that <benefit>". |
| Full context        | **Description**                       | Who/what/why, goal, sketchy AC, risks, links.          |
| Outcome it advances | **Parent (Initiative)** / linked goal | Epic → strategy.                                       |
| Theme / grouping    | **Labels** / **Components**           | Group related items.                                   |
| Release             | **Fix Version/s**                     | Ties to a roadmap slice.                               |
| Priority & risk     | **Priority** + risk note              | Prioritise by value/risk/cost.                         |

> Caveat: this mapping draws partly on general Jira knowledge, not just repo
> sources — verify against the actual Jira setup (team- vs company-managed
> projects differ). Jira creation itself is a separate injection skill.

---

## 9. Grilling question bank

Ask **one at a time**, recommend a concrete draft answer, prefer reading
context/files over asking. Walk the backbone **in order**; skip what the opening
message already answered; don't skip a topic just because it's awkward. Stop
drilling a branch once it's resolved.

**Persona (Who)**

- Whom is this for? A named, validated persona — not "users". Validated or
  assumed?
- What is that persona's goal that this serves?

**Outcome / Goal**

- What measurable change in the user's world does this advance?
- Which product goal (specific, measurable, ~2–3 months) does it tie to? Reject
  unmeasurable goals and goal-less epics.

**The story**

- Frame it: _"As <persona>, I want <capability> so that <benefit>."_

**Coarseness**

- Is this still a sketch, or has it crept into detail / a mini-spec? Pull it
  back.

**Acceptance criteria (directional)**

- What directional signals show the outcome was delivered? Sketchy on purpose,
  not exhaustive.

**Risks / open questions**

- Biggest uncertainty? What would you build or learn first to retire it?

**Non-functional / constraints**

- Any performance / security / interoperability constraints to make explicit and
  testable — or none?

**Dependencies**

- What must exist first? What does this block?

**Decomposability (check, don't do)**

- Can you see how it would split into ready stories — _without_ splitting now?

**Scope boundary**

- What is explicitly **out of scope** for now?

**Metadata (for the file's Jira block)**

- Epic Name (short)? Theme labels/components? Priority? Release? Goal/initiative
  link? Journey / story map / Product Canvas link?
