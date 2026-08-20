---
name: jira-inject-bug
description:
  Create a single Jira Bug from a local bug markdown file (as produced by
  create-bug) via the Atlassian Rovo MCP. Resolves site and project, resolves
  the Bug issue type from the project schema, maps the report's environment
  (test / production / joseph-westiform / modulex), layer (sensors / dali /
  modbus / core), severity/priority, affected version, and evidence to
  schema-valid Jira fields with graceful degradation, optionally links related
  issues, and requires an explicit preview confirmation before writing. Writes
  the created issue key + URL back into the file. Use when the user wants to
  inject/push/sync/create a bug file into Jira, or runs /jira-inject-bug with a
  bug markdown path. Creates exactly one Bug.
disable-model-invocation: true
---

# jira-inject-bug

Create **exactly one Jira Bug** from one bug markdown file, using the Atlassian
Rovo MCP. The bug-level sibling of `jira-inject-story`. No decomposition.

Invocation: `/jira-inject-bug @path/to/bug.md [to project XYZ] [related to KEY]`

## Workflow

### 1. Resolve the input file

- If no path was given, ask for it. Do not guess from `bugs/`.
- Read the file. Hard-fail (stop) only if: file not found, OR no H1/title, OR
  empty body.
- The metadata section is **optional**.
- One file per run. No globbing/batch.

### 2. Parse the file (bilingual DE+EN, tolerant)

- Recognize both English and German section/label names **case-insensitively**,
  ignoring an optional `(for Jira)`/`(für Jira)` suffix: `Metadata|Metadaten`,
  `Environment|Umgebung`, `Core Version|Core Version`, `Layer|Ebene`,
  `Steps to reproduce|Schritte zur Reproduktion`,
  `Expected behavior|Erwartetes Verhalten`,
  `Actual behavior|Tatsächliches Verhalten`,
  `Reproducibility|Reproduzierbarkeit`, `Severity|Schweregrad`,
  `Priority|Priorität`, `Affects version|Betroffene Version`, `Labels`,
  `Component|Komponente`.
- **Summary** = the H1 title.
- **Description body** = the full markdown **minus** the metadata section (strip
  whichever header matched). Use `contentFormat: "markdown"`. Keep the repro
  steps, expected/actual, and evidence in the body — they are the heart of the
  ticket.
- Any unrecognized field stays in the description body and is **reported as
  skipped** — nothing is lost.

### 3. Extract the structured signals (for field mapping)

Pull these out for step 7, but **leave them in the description body too**:

- **Environment** — one or more of `test`, `production`, `joseph-westiform`,
  `modulex` (accept combos like `production / modulex`).
- **Layer** — `sensors`, `dali`, `modbus`, or `core` (or
  `unknown — needs triage`).
- **Reproducibility**, **Severity/impact**, **Priority**, **Affects version**,
  **Labels**.

### 4. Resolve site (cloudId)

- Call `getAccessibleAtlassianResources`.
- Exactly one site → use it silently. Multiple → list them and ask which.
- Prefer passing the site hostname as `cloudId` to subsequent calls.

### 5. Resolve project (always ask / confirm)

**Never inject into a project the user hasn't confirmed this run.** Determine
the target project this way:

- If a project (key or name) was named in the invocation → resolve via
  `getVisibleJiraProjects(action: "create", searchString: ...)`, then **show the
  resolved `KEY — Name` and ask the user to confirm** ("Inject into KEY —
  Name?"). Disambiguate if several match.
- If none was named → call `getVisibleJiraProjects(action: "create")`, present
  the list as `KEY — Name`, and **ask the user which project** (one question at
  a time). Do not guess or default.
- Only offer projects where the user can create issues **and** that expose a
  **Bug** issue type.
- Carry the confirmed project into the step-10 preview so it's visible again
  before the write.

### 6. Resolve Bug type (schema-driven)

- Call `getJiraProjectIssueTypesMetadata` / `getJiraIssueTypeMetaWithFields`.
  Don't hardcode `"Bug"`; if the project has no Bug type, list available types
  and ask which to use (e.g. `Defect`, `Fehler`).
- Read the Bug type's field schema so mapping in step 7 is schema-aware.

### 7. Map fields (schema-aware, graceful degradation)

- Always set: `summary`, `description` (markdown).
- **Environment** → set the Jira `environment` system field (free text) if the
  Bug type exposes it, as e.g. `production / modulex`. If the field isn't
  available, keep it in the description and additionally add environment
  **labels** (`env:production`, `env:modulex`) if labels are settable. Never
  drop it silently — report where it landed.
- **Layer (sensors/dali/modbus/core)** → map to a **Component** if the project
  exposes a matching component (match the layer name case-insensitively against
  the project's components); else add a **label** (`layer:sensors`,
  `layer:dali`, `layer:modbus`, `layer:core`). Report which. Don't set a
  component that doesn't exist, and never auto-create one.
- **Priority** → set only if present & settable. Match case-insensitively
  against `allowedValues` plus a DE↔EN synonym map (Hoch↔High, Höchste↔Highest,
  Mittel↔Medium, Niedrig↔Low). Infer the instance language from `allowedValues`
  — don't hardcode.
- **Severity** → set a dedicated severity custom field only if the schema
  exposes one and the value matches its `allowedValues`; otherwise it stays in
  the description body (it already is). Never invent a severity field.
- **Affects version (`versions`)** → only if explicitly present in metadata
  **and** the value matches an existing project version. **Never auto-create** a
  version; if it doesn't exist, drop the field and report it.
- **Labels** → set if present & settable, merged with any env/layer labels added
  above.
- Unresolved enum-ish values (no schema match) → drop the field and report it.
  Never invent values.

### 8. Related-issue links (optional — bugs are usually unparented)

- Bugs need **no** parent epic. If the invocation named a related issue
  (`related to CORE-348`) or the metadata `Links:` line references a story/epic
  key, offer to link it at the preview gate.
- Create the link only on explicit `yes`, via `createIssueLink` (default type
  `Relates`, or `Blocks` if the user says so). Never link silently. No related
  issue is a valid, normal path.

### 9. Duplicate check

- Before creating, scan the bug metadata for an existing `Jira:` key line. If
  present → warn the user and require explicit confirmation before creating
  another issue.

### 10. Preview & confirm (mandatory, every run)

Show a dry-run preview, then a single gate. No auto-create flag.

- Target: site + project `KEY — Name` + issue type (Bug)
- Summary
- Environment + Layer, and **where each will land** (environment field vs label;
  component vs label)
- Fields that **will** be set; fields **skipped** and why (e.g. priority not in
  `allowedValues`; affects-version not an existing project version; no severity
  field in schema)
- Any related-issue link to be created (`KEY — type`), or `no links`
- First ~5 lines of the description body (should show the repro steps)
- Ask: **Create this Bug? (yes / edit / cancel)**. Create only on explicit
  `yes`.

### 11. Create & write back

- On `yes`, call `createJiraIssue` (cloudId, projectKey, issueTypeName =
  resolved Bug type, summary, description, and the mapped `additional_fields`
  including environment/component/priority/labels/versions as resolved). Create
  the related-issue link if the user opted in.
- On success: report the new issue key + browse URL.
- Write `Jira: KEY — https://<site>/browse/KEY` back into the matched metadata
  block (`## Metadaten (für Jira)` / `## Metadata (for Jira)`). Add the line if
  absent; do not clobber existing `Links:` lines. Always use the English `Jira:`
  token (even in German files) so the duplicate check has one stable token.

## Notes

- Creating a Bug is a shared-state write: never skip the step-10 confirmation.
- If a field can't be mapped, the information still survives in the description
  body (environment, layer, severity, repro all live there) — surface whatever
  was skipped, don't fail the run.
- A bug with no linked story/epic is valid. Refuse only to create a _duplicate_
  (step 9).
- This skill pushes an existing report; it does not author or re-grill it. Use
  `create-bug` to produce the file first.
