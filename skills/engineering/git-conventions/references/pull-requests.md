# Pull Requests

## Show What You Built

Every user-visible change requires visual evidence. Test results alone do not satisfy this requirement.

Before you open or update the PR, capture each affected scenario.

- For interactive changes, record the user journey from the first action through the visible result.
- For static changes to layout, colors, or text, take screenshots.
- For each comparison, use the same steps, data, and viewport on the PR base and the changed version.
- If a feature has no comparable state on the base, show the new feature in use.

If capture fails, try another available method.
If capture remains blocked, identify the missing evidence, the methods you tried, and the specific blocker.
Include all available evidence.

## Title

Pull request titles must follow this format:

```text
<ticket>: <name>
```

- Omit the optional `<ticket>:` prefix when no ticket exists.
- Make `<name>` an imperative description of the change, such as
  `Add Singapore country`.
- Match the ticket identifier and name to the [branch name](branches.md).
  Use the applicable ticket conventions for the identifier's format and casing.

Example: `<ticket>: Add minor feature`

## Body Template

Before opening a PR, look for an existing PR on the branch. Review the diff against its actual base. Check the title, body, and attachments for secrets and private details.

Use this template for writing the PR body:

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

<Show one comparison, a Before and After table, or a Preview.>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>

> [!NOTE]
> Created with <model name> in <harness name>.
```

Use the human-readable model name reported by the harness or model catalog. Include subagent models that contributed changes. If the model identity is unavailable, name the harness without guessing.

## Body Sections

Skip all preambles and keep prose brief. Use the user or project's domain language.

### Summary

Briefly explain the problem and the solution within this section. Lead with the user's goal rather than a list of implementation details.

Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.

### Evidence

Put recordings and screenshots first. Label each scenario with the action or result that reviewers can see.

For one comparison, use **Before** and **After** headings.
For multiple comparisons, replace those headings with a table.
Use one row per scenario. Put the PR base on the left and the changed version on the right.

```markdown
| Scenario      | Before            | After            |
| ------------- | ----------------- | ---------------- |
| Save a draft  | <base recording>  | <new recording>  |
| Mobile layout | <base screenshot> | <new screenshot> |
```

For features without a comparable base state, use **Preview**.
For multiple previews, use a **Scenario** and **Preview** table.
For mixed PRs, put previews after the comparisons.

For changes without visible results, show execution evidence.
Where possible, show the results of the same command or test on both versions.
Keep only permanent tests that meet the repository's testing criteria.
If you keep no permanent tests, state `Tests kept: none`.

After you publish or update the PR, check each screenshot and recording in the rendered body.
If a recording does not play in a table, link its labeled thumbnail to the recording.
Check that each link opens the correct recording.

### Merge Danger

Describe whether it's a one-way or two-way door. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors.

The blast radius is the potential impact or scope of the changes introduced by this PR. Consider all possibilities. Examples are layout shift, breakages for consumers, mobile responsiveness, etc.
