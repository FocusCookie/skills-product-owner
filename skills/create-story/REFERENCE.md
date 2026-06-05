# create-story — Reference (story-writing knowledge & question bank)

Self-contained knowledge for grilling and writing a single Ready user story.
Distilled from Patton (*User Story Mapping*), Pichler (*Epics and Ready Stories*,
Product Backlog & User Stories), and Martin (*Clean Agile*).

---

## 1. What a story is

A user story is **a token for a conversation**, not a mini-spec. Its value is the
**shared understanding** of *who* the user is and *why* they care — outcomes over
output. The written card is a reminder; the real work is the discussion and the
agreed "done".

**The 3 Cs (Patton):**
- **Card** — short title + a 1–2 sentence who/what/why. Deliberately small.
- **Conversation** — the real work: clarifying together, surfacing assumptions,
  edge cases, and cheaper/better solutions.
- **Confirmation** — shared **acceptance criteria** that define "done".

A story sits below an **epic** (its parent) and above sub-tasks. It is the
shippable increment of user value. (Epics are authored by a separate skill.)

## 2. The statement frame

> **As a** \<persona>, **I want** \<capability/task>, **so that** \<outcome/why>.

- Anchor on a **validated persona**, never "the user" (persona goal → story).
- Push the *why* with the **5 Whys**; the "so that" justifies the work.
- One sentence. Detail belongs in acceptance criteria, not the title.

## 3. INVEST — the quality bar (all must hold; hard gates)

- **I**ndependent — minimal coupling; can be ordered/built on its own.
- **N**egotiable — a placeholder for discussion, **not a fixed contract**. If the
  story reads like a locked spec, it fails this — loosen it.
- **V**aluable — delivers value to a user/customer (not a tech task in disguise).
- **E**stimable — clear enough for the team to size.
- **S**mall — fits one sprint (≈1–2 devs / one iteration). If not, **split**.
- **T**estable — a concrete way to verify it (i.e. it has acceptance criteria).

## 4. Ready — Clear, Feasible, Testable (also hard gates)

- **Clear** — shared understanding of what it means.
- **Feasible** — small/simple enough for one sprint.
- **Testable** — a concrete pass/fail way to confirm it works.

A useful standard — not a rigid bureaucratic gate that kills collaboration, but
for this skill all of INVEST + Clear/Feasible/Testable must pass before writing.

## 5. Acceptance criteria (the Confirmation)

Define "done" **before** building, so the team can write acceptance tests.
Preferred format:

```
Given <context>
When  <action>
Then  <observable outcome>
```

…or a simple pass/fail checklist. Either way: **be testable**. Always cover the
**unhappy paths** — boundaries, empty/error states, "what goes wrong". Capture
**non-functional requirements** (performance, security, accessibility,
interoperability) explicitly as constraints — make them testable, not implicit.
A story isn't "done" until its acceptance tests pass.

## 6. Card anatomy (Patton) — what a story carries

Title · 1–2 sentence who/what/why · estimate/size · value · success metric ·
dependencies · status · acceptance criteria · (where relevant) UI sketch and
operational/NFR constraints.

## 7. Split seams — when Small fails

Split while preserving INVEST. Pick **one** vertical slice, write that story, and
run the skill again for each remaining slice. **Do not** split into epics here.

- by **workflow step** / user-task sequence,
- by **business rule** or variation,
- **happy path first**, then alternate/error paths,
- by **data type** or input variation,
- a thin **walking-skeleton** slice (end-to-end but shallow) before depth,
- **defer NFRs**/optimisation into a later story.

Avoid **horizontal** slices ("just the backend") that aren't independently
valuable. Build breadth before depth.

## 8. Common story mistakes (avoid / flag)

- **Too big** (won't fit a sprint) or **too detailed too early**.
- **Missing acceptance criteria.**
- **Written in isolation** by one person — skip the conversation and you lose the
  point. Keep the user in the loop.
- **Treated as a mini-specification / contract** (fails Negotiable).
- **Neglecting UX and non-functional aspects.**

---

## 9. Grilling question bank

Ask **one at a time**, recommend an answer, prefer reading context/files over
asking. Stop drilling a branch once it's resolved. The story is writable only
when every INVEST letter and Clear/Feasible/Testable is satisfied.

**Persona (Who)**
- Whom is this for? Is the persona validated, or assumed?
- What is that persona's goal that this serves?

**Why (the "so that")**
- What's the outcome — what changes in the user's world if it ships? (5 Whys)
- Is this the real motivation, or a restatement of the feature?

**Valuable (V)**
- Is it valuable to a user/customer, or a technical task dressed as a story?

**Size & split (S)**
- Does it fit in one sprint? If not, where are the split seams (§7)?
- Which single slice are we writing now?

**Independent (I)**
- Can it be built/ordered on its own? What does it depend on?

**Negotiable (N)**
- Is the "how" left open, or has it hardened into a contract/spec? Loosen if so.

**Estimable (E)**
- Is it clear enough for the team to size? What's still ambiguous?

**Acceptance / Testable (T)**
- What are the concrete, testable acceptance criteria (Given/When/Then)?
- Do they cover the unhappy paths — errors, empties, boundaries?

**Non-functional**
- Any performance / security / accessibility / interoperability constraints to
  make explicit and testable?

**Conversation**
- Did this come from a team conversation, or was it written solo?

**Detail timing**
- Is it appropriately ready *now*, or over-detailed too early?

**Dependencies**
- What must exist first? What does this block?

**Scope boundary**
- What is explicitly **out of scope** for now?

**Metadata (for the file's Jira block)**
- Parent epic? Labels/components/theme? Rough story points? Priority? Links to
  designs / story map?

---

The output file template lives in `SKILL.md` (single source of truth).
