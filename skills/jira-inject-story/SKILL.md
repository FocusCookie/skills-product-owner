---
name: jira-inject-story
description:
  Create a single Jira Story from a local story markdown file (as produced by
  create-story) via the Atlassian Rovo MCP. Resolves the parent epic from the
  invocation, the linked epic file, or an interactive prompt; resolves site and
  project; maps the story's metadata to schema-valid Jira fields with graceful
  degradation; and requires an explicit preview confirmation before writing.
  Writes the created issue key + URL back into the file. Use when the user wants
  to inject/push/sync/create a story file into Jira, or runs /jira-inject-story
  with a story markdown path. Creates exactly one Story and does not decompose
  into sub-stories.
disable-model-invocation: true
---

# jira-inject-story

Create **exactly one Jira Story** from one story markdown file, using the
Atlassian Rovo MCP. The story-level sibling of `jira-inject-epic`. No
decomposition into further stories.

Invocation: `/jira-inject-story @path/to/story.md [under EPIC-KEY]`

## Workflow

### 1. Resolve the input file
- If no path was given, ask for it. Do not guess from `stories/`.
- Read the file. Hard-fail (stop) only if: file not found, OR no H1/title, OR
  empty body.
- The metadata section is **optional**.
- One file per run. No globbing/batch.

### 2. Parse the file (bilingual DE+EN, tolerant)
- Recognize both English and German metadata labels **case-insensitively**,
  ignoring an optional `(for Jira)`/`(für Jira)` suffix: `Metadata|Metadaten`,
  `Parent epic|Parent-Epic`, `Priority|Priorität`, `Story points|Story Points`,
  `Labels`.
- **Summary** = the H1 title. Stories have no `Epic Name (short)` equivalent —
  just use the title.
- **Description body** = the full markdown **minus** the metadata section (strip
  whichever header matched). Use `contentFormat: "markdown"`.
- Any unrecognized field stays in the description body and is **reported as
  skipped** — nothing is lost.

### 3. Resolve the parent epic (three-tier precedence)
1. **Invocation** — if an epic was handed over (`under CORE-348` or a full
   browse URL) → use it, skip lookups.
2. **Linked epic file** — else read the story's `Parent-Epic:` path → open that
   epic markdown → read its `Jira: KEY — URL` line. If found, use it **silently**
   (no extra question) but show it at the preview gate as
   `Parent: KEY — Name (from linked epic file)` so the user can still reject it.
3. **Ask** — else ask "Does this story belong to an epic?"
   - **Yes** → prompt for a Jira link/key OR a name to search via MCP
     (`searchJiraIssuesUsingJql` / project epic list).
   - **No** → create the story **unparented**. This is a valid path — not every
     story needs an epic. Never treat it as an error.
- **Broken chain:** epic file exists but has no `Jira:` key → tell the user to
  run `/jira-inject-epic` on that file first (**never** auto-run it), then fall
  to the tier-3 ask. `Parent-Epic:` line missing or file not found → skip
  silently to the tier-3 ask.

### 4. Resolve site (cloudId)
- Call `getAccessibleAtlassianResources`.
- Exactly one site → use it silently. Multiple → list them and ask which.
- Prefer passing the site hostname as `cloudId` to subsequent calls.

### 5. Resolve project
- If a project (key or name) was named in the invocation → resolve via
  `getVisibleJiraProjects(action: "create", searchString: ...)`; confirm the
  single match, disambiguate if several.
- If none was named → call `getVisibleJiraProjects(action: "create")`, present
  the list as `KEY — Name`, and ask the user to pick (one question at a time).
- Only offer projects where the user can create issues **and** that expose a
  **Story** issue type.

### 6. Resolve Story type + parent-linkage field (schema-driven)
- Call `getJiraProjectIssueTypesMetadata` / `getJiraIssueTypeMetaWithFields`.
  Don't hardcode `"Story"`; if the project has no Story type, list available
  types and ask.
- Detect the parent-linkage field from the Story type schema and use whichever
  exists, in order: (1) a settable **`parent`** field → `parent = {key: EPIC-KEY}`;
  (2) else an **"Epic Link"**-style custom field → set it to the epic key.
- If the epic key is known but **neither** field is settable → create the story
  anyway, then fall back to a generic issue link via `createIssueLink` and report
  it. **Never silently drop a known parent.**

### 7. Map fields (schema-aware, graceful degradation)
- Always set: `summary`, `description` (markdown), the parent/Epic-Link field.
- Set only if present & settable: `labels`, `priority`. For priority, match
  case-insensitively against `allowedValues` plus a DE↔EN synonym map
  (Hoch↔High, Höchste↔Highest, Mittel↔Medium, Niedrig↔Low). Infer the instance
  language from `allowedValues` — don't hardcode.
- **Story Points: NEVER set on injection.** The team estimates after review. The
  value stays in the description body as text but is never written to any Jira
  points field. Do not guess/convert T-shirt sizes to numbers.
- `fixVersions`: only if explicitly present in metadata; **never auto-create** a
  version. Stories usually have none.
- Unresolved enum-ish values (no schema match) → drop the field and report it.
  Never invent values.

### 8. Sub-tasks (optional)
- If the story has an `Unteraufgaben`/`Sub-tasks` checklist, ask at the preview
  gate: "Create these N items as Jira sub-tasks under the new story, or leave
  them in the description?"
- Create them only on explicit `yes` **and** only if the project exposes a
  **Sub-task** issue type. Never create sub-tasks silently. Default/fallback is
  leave-in-description.

### 9. Duplicate check
- Before creating, scan the story metadata for an existing `Jira:` key line. If
  present → warn the user and require explicit confirmation before creating
  another issue.

### 10. Preview & confirm (mandatory, every run)
Show a dry-run preview, then a single gate. No auto-create flag.
- Target: site + project `KEY — Name` + issue type (Story)
- Summary
- Resolved parent (`KEY — Name`, or `unparented`)
- Fields that **will** be set; fields **skipped** and why (e.g. priority not in
  `allowedValues`; Story Points always left to the team; non-numeric values)
- First ~5 lines of the description body
- The sub-task decision (create N as sub-tasks / leave in description)
- Ask: **Create this Story? (yes / edit / cancel)**. Create only on explicit
  `yes`.

### 11. Create & write back
- On `yes`, call `createJiraIssue` (cloudId, projectKey, issueTypeName = resolved
  Story type, summary, description, and the mapped `additional_fields` including
  the parent/Epic-Link). Create sub-tasks if the user opted in.
- On success: report the new issue key + browse URL.
- Write `Jira: KEY — https://<site>/browse/KEY` back into the matched metadata
  block (`## Metadaten (für Jira)` / `## Metadata (for Jira)`). Add the line if
  absent; do not clobber existing `Links:`/`Outline:` lines. Always use the
  English `Jira:` token (even in German files) so the duplicate check has one
  stable token.

## Notes
- Creating a Story is a shared-state write: never skip the step-10 confirmation.
- If a field can't be mapped, the information still survives in the description
  body — surface what was skipped, don't fail the run.
- An unparented story is valid. Refuse only to create a *duplicate* (step 9) or
  to auto-run the epic injector for a missing parent.
