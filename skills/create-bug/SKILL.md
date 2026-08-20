---
name: create-bug
description:
  Grill-then-generate a single, actionable bug report and write it as a markdown
  file in bugs/. Interviews the user one question at a time to nail reproducible
  steps, the environment (test / production / joseph-westiform / modulex), the
  affected layer (sensors, dali, modbus, core), expected vs actual behavior, and
  any supporting evidence (files, configs, logs), then blocks the write until
  the report is Reproducible, Specific, and Diagnosable. Use when the user wants
  to report, file, or write a bug or defect. Does not author epics or user
  stories (create-epic / create-story do) and does not touch Jira (a separate
  injection skill does).
disable-model-invocation: true
---

# create-bug

Produce **one** clear, actionable bug report through a relentless interview,
then write it to a markdown file. Feature authoring, decomposition, and Jira
injection are out of scope.

A good bug report answers three things — **what you did** (repro steps), **what
you expected**, **what happened instead** — with enough environment, layer, and
evidence that someone else can reproduce and diagnose it without a round-trip.

## The vocabulary (this project)

- **Environment** — one or more of: `test`, `production`, `joseph-westiform`,
  `modulex`. (`test`/`production` are stages; the other two are customer
  instances — combos like `production / modulex` are normal, and a
  stage-/instance-specific bug is itself a diagnostic signal.)
- **Layer** — where the defect lives: `sensors`, `dali`, `modbus`, or `core`
  (`unknown — needs triage` only if genuinely undetermined; push to decide first
  — the reporter usually knows from _where_ it surfaces).

## How to run the interview

Interview the user **relentlessly** until the report is writable. Walk the
topics below in order, one branch at a time — don't stop at the first vague
answer, keep pressing that branch until it's concrete. Let each answer open the
next question (an instance-specific bug → probe whether the layer/data differ
there; an error naming a module → pin the layer).

- **One question at a time.** Never batch. Wait for the answer.
- **Always propose a recommended draft answer** so the user reacts to something
  instead of a blank page.
- **Skip** what the opening message or pasted evidence already answered; **don't
  skip** a topic because it's awkward.
- **Investigate before asking** — if a pasted log, config, stack trace, or the
  codebase answers it, read that instead of asking.
- **Stop** once every hard gate holds and further answers wouldn't change the
  ticket; move to the summary.

## Interview topics

- **Summary** — in one line, what breaks and where (symptom + surface).
- **Steps to reproduce** — from what starting state, what exact steps trigger
  it? Can any step be stripped and still reproduce? (minimize)
- **Expected behavior** — what should happen, by what standard (spec / prior
  behavior)?
- **Actual behavior** — what happens instead? Capture the exact error message /
  code / stack trace **verbatim** — never paraphrase an error.
- **Environment** — which of the values above? Which version / build, if known?
- **Layer** — sensors, dali, modbus, or core? What makes you say so?
- **Reproducibility** — always, intermittent, or once? If intermittent, under
  what conditions (load, timing, specific data)?
- **Severity / impact** — who/what is blocked, how badly? Is there a workaround?
  (Keep this separate from priority — a crash with a workaround can rank below
  an annoyance with none.)
- **Evidence** — affected files/modules/configs; logs, stack traces,
  screenshots, or the specific input/data that triggers it. Inline the key
  excerpt, link the rest; redact secrets.
- **Scope check** — is it a defect against _existing_ behavior (not a feature
  request)? Is it one bug, or several to split?
- **Metadata** — layer, affects-version, labels, priority, related issues.

## Hard gates (must ALL pass before writing)

- **Reproducible** — numbered steps another person could follow, or, if
  intermittent, an explicit frequency + conditions. "Sometimes it breaks" fails.
- **Specific** — a summary naming _what_ breaks and _where_; a concrete actual
  behavior (not "it doesn't work") distinct from the expected behavior.
- **Environment set** — never blank.
- **Layer identified** — sensors / dali / modbus / core (or explicit
  needs-triage).
- **Diagnosable** — enough evidence (version/build, affected files/configs, log
  excerpt or stack trace) to start without a round-trip. Mark what's missing.

If a gate fails, keep grilling it. Never write a half-formed report. When all
pass, summarize the report back, **show the target path**, and ask "Ready to
write the file?" — write only on yes.

## Output file

Write to `./bugs/YYYY-MM-DD-<slug>.md` (today's date; `<slug>` = kebab-case of
the summary). Create `bugs/` if missing. Use this template verbatim, dropping
optional sections that would be empty:

```md
# <summary>

## Environment

- Stage / instance: <test | production | joseph-westiform | modulex (one or
  more)>
- Layer: <sensors | dali | modbus | core | unknown — needs triage>
- Version / build: <if known>

## Steps to reproduce

1. ...
2. ...

## Expected behavior

<what should happen>

## Actual behavior

<what actually happens — concrete, error messages verbatim>

## Reproducibility

<always | intermittent (frequency + conditions) | happened once>

## Severity / impact

<who/what is blocked, how badly; user-facing? data loss? workaround?>

## Context / evidence

- Affected files / modules:
- Relevant config:
- Logs / stack trace: (inline the key excerpt or link the attachment)
- Screenshots / recordings:
- Other notes:

## Metadata (for Jira)

- Layer: <digital inputs | analog inputs | digital output | dali | modbus | core
  | events | operations | alarms>
- Core Version: <1 | 2 | Eco | Alle>
- Affects version:
- Labels:
- Priority:
- Links: related issues / story / epic
```

## Scope — stay in your lane

- **One bug per run.** For multiple defects, run again — don't bundle unrelated
  issues into one report.
- **Bug report only.** A bug is a defect against existing behavior; a change
  request is a story (`create-story`) or epic (`create-epic`) — say so and
  redirect.
- **No Jira here.** Pushing into Jira is `jira-inject-bug`. This skill stops at
  the markdown file.
- **Don't diagnose or fix.** Capture what's observed; root-causing is the
  `diagnose` skill. Record a suspected cause only if offered, labeled a
  hypothesis.
