---
name: jira-inject-epic
description:
  Create a single Jira Epic from a local epic markdown file (as produced by
  create-epic) via the Atlassian Rovo MCP. Resolves the target site and project
  interactively when not given, maps the epic's metadata to schema-valid Jira
  fields with graceful degradation, and requires an explicit preview
  confirmation before writing. Writes the created issue key + URL back into the
  file. Use when the user wants to inject/push/sync/create an epic file into
  Jira, or runs /jira-inject-epic with an epic markdown path. Creates exactly one
  Epic and does not decompose into stories.
disable-model-invocation: true
---

# jira-inject-epic

Create **exactly one Jira Epic** from one epic markdown file, using the Atlassian
Rovo MCP. No child stories or sub-tasks — decomposition is a separate concern
(`create-story-outlines-from-epic`).

Invocation: `/jira-inject-epic @path/to/epic.md [to project XYZ]`

## Workflow

### 1. Resolve the input file
- If no path was given, ask for it. Do not guess from `epics/`.
- Read the file. Hard-fail (stop) only if: file not found, OR no H1/title, OR
  empty body.
- The `## Metadata (for Jira)` section is **optional**.
- One file per run. No globbing/batch.

### 2. Parse the file
- **Summary** = the `Epic Name (short):` value from the metadata block. If
  absent, use the H1 with a leading `Epic:` prefix stripped.
- **Description body** = the full markdown **minus** the `## Metadata (for Jira)`
  section.
- Collect candidate structured values from metadata: Priority, Labels/components,
  Release/fix version.
- **Duplicate check:** if the metadata already contains a `Jira: KEY — URL` line,
  warn the user and require explicit confirmation before creating another Epic.

### 3. Resolve site (cloudId)
- Call `getAccessibleAtlassianResources`.
- Exactly one site → use it silently. Multiple → list them and ask which.
- Prefer passing the site hostname as `cloudId` to subsequent calls.

### 4. Resolve project
- If a project (key or name) was named in the invocation → resolve via
  `getVisibleJiraProjects(action: "create", searchString: ...)`; confirm the
  single match, disambiguate if several.
- If none was named → call `getVisibleJiraProjects(action: "create")`, present
  the list as `KEY — Name`, and ask the user to pick (one question at a time).
- Only offer projects where the user can create issues **and** that expose an
  **Epic** issue type. Never proceed without a confirmed project + Epic type.

### 5. Map fields (schema-aware, graceful degradation)
- Call `getJiraProjectIssueTypesMetadata` / `getJiraIssueTypeMetaWithFields` for
  the Epic issue type in the chosen project.
- Always set: `summary`, `description` (`contentFormat: "markdown"`).
- Set only if present & settable in the schema: `labels`, `priority`,
  `fixVersions`, Epic Name custom field.
- **Value matching for enum-ish fields:** case-insensitive match against the
  field's `allowedValues`. For priority, also apply a small synonym map
  (Hoch↔High, Höchste↔Highest, Mittel↔Medium, Niedrig↔Low). Infer the instance
  language from the `allowedValues` you got back — don't hardcode.
- Unresolved values (no schema match) → **drop the field and report it**. Never
  invent values. **Never auto-create fix versions.**

### 6. Preview & confirm (mandatory, every run)
Show a dry-run preview, then a single gate. No auto-create flag.
- Target: site + project `KEY — Name` + issue type (Epic)
- Summary
- Fields that **will** be set; fields **skipped** and why (e.g.
  `Priority 'Hoch' not in [Highest, High, Medium] → left unset`)
- First ~5 lines of the description body
- Ask: **Create this Epic? (yes / edit / cancel)**. Create only on explicit
  `yes`.

### 7. Create & write back
- On `yes`, call `createJiraIssue` (cloudId, projectKey, issueTypeName `Epic`,
  summary, description, and the mapped `additional_fields`).
- On success: report the new issue key + browse URL.
- Write `Jira: KEY — https://<site>/browse/KEY` back into the file's
  `## Metadata (for Jira)` block (replace the `Links:`/`(offen)` placeholder for
  the Jira link if present, otherwise append).

## Notes
- Creating an Epic is a shared-state write: never skip the step-6 confirmation.
- If a field can't be mapped, the information still survives in the description
  body — surface what was skipped, don't fail the run.
