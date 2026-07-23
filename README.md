# skills-product-owner

A set of [Claude Code](https://claude.com/claude-code) **agent skills** for
product-owner work: turning a rough idea into a well-formed epic, decomposing it
into story outlines just-in-time, authoring Ready user stories, and pushing both
epics and stories into Jira — each step gated so nothing half-baked gets written.

Every authoring skill runs a **grilling interview** (one question at a time,
always with a recommended draft answer) and refuses to write the file until it
passes explicit quality gates. The output is plain markdown you own, kept under
version control, with Jira injection as a separate, confirmation-gated step.

## The pipeline

```
idea ──▶ create-epic ──▶ create-story-outlines-from-epic ──▶ create-story
            │                                                     │
            ▼                                                     ▼
      jira-inject-epic                                     jira-inject-story

defect ──▶ create-bug ──▶ jira-inject-bug
```

Each skill stays strictly in its lane — authoring never touches Jira, and
decomposition never writes Ready stories.

## Skills

| Skill | What it does | Writes to |
|-------|--------------|-----------|
| **create-epic** | Grills toward a single, coarse-grained epic — a validated persona, a measurable outcome tied to a product goal, directional acceptance criteria. Deliberately stays a sketch, not a mini-spec. | `epics/YYYY-MM-DD-<slug>.md` |
| **create-story-outlines-from-epic** | The context-economy step. Narrows a big epic to the one part you're working on now and emits a few shallow vertical-slice outline stubs to feed `create-story`. Splits just-in-time (the "asteroid rule"). | `outlines/<epic>/NN-<slug>.md` |
| **create-story** | Grills toward one Ready user story — validated persona, the "so that" outcome, testable acceptance criteria. Gated on INVEST + Clear/Feasible/Testable. | `stories/YYYY-MM-DD-<slug>.md` |
| **create-bug** | Grills toward one actionable bug report — reproducible steps, environment (test / production / joseph-westiform / modulex), layer (sensors / dali / modbus / core), expected vs actual, evidence. Gated on Reproducible + Specific + Environment-set + Layer-identified + Diagnosable. | `bugs/YYYY-MM-DD-<slug>.md` |
| **jira-inject-epic** | Creates exactly one Jira Epic from an epic file via the Atlassian Rovo MCP. Resolves site/project interactively, maps metadata to schema-valid fields with graceful degradation, previews before writing, then writes the issue key + URL back into the file. | one Jira Epic |
| **jira-inject-story** | The story-level sibling. Creates one Jira Story, resolving the parent epic from the invocation, the linked epic file, or a prompt. Never sets story points (the team estimates after review). | one Jira Story |
| **jira-inject-bug** | The bug-level sibling. Creates one Jira Bug, mapping environment (test / production / joseph-westiform / modulex) and layer (sensors / dali / modbus / core) to schema-valid fields (environment/component, else labels), with optional related-issue links. Never auto-creates versions. | one Jira Bug |

## Why gates

Each authoring skill blocks the file write until **all** its hard gates pass:

- **create-epic** — validated persona · measurable outcome · still coarse ·
  directional AC · decomposable.
- **create-story-outlines-from-epic** — vertical slice · traceable to epic ·
  stays an outline · refinable seam · first slice marked.
- **create-story** — INVEST · Ready (Clear/Feasible/Testable).
- **create-bug** — Reproducible · Specific · Environment-set · Layer-identified ·
  Diagnosable.

The Jira-injection skills add a mandatory dry-run preview and an explicit
`yes / edit / cancel` confirmation before any shared-state write.

## Usage

Each skill is invokable as a slash command in Claude Code:

```
/create-epic                         a rough idea
/create-story-outlines-from-epic     @epics/2026-06-05-my-epic.md
/create-story                        @outlines/my-epic/01-walking-skeleton.md
/create-bug                          a defect + any logs/configs
/jira-inject-epic                    @epics/2026-06-05-my-epic.md [to project XYZ]
/jira-inject-story                   @stories/2026-06-05-my-story.md [under EPIC-KEY]
/jira-inject-bug                     @bugs/2026-07-23-my-bug.md [to project XYZ] [related to KEY]
```

The Jira skills require the **Atlassian Rovo MCP** server to be configured.

## Layout

```
skills/
  create-epic/                       SKILL.md + REFERENCE.md (epic-writing knowledge, question bank)
  create-story-outlines-from-epic/   SKILL.md
  create-story/                      SKILL.md + REFERENCE.md (story-writing knowledge, question bank)
  create-bug/                        SKILL.md
  jira-inject-epic/                  SKILL.md
  jira-inject-story/                 SKILL.md
  jira-inject-bug/                   SKILL.md
```

The `REFERENCE.md` files hold the deeper craft knowledge (what an epic/story is,
INVEST, the Ready bar, split seams, common mistakes, Jira field mapping) and the
full question banks the interviews walk through.
