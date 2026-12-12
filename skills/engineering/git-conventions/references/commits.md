# Commits

Commits should be logical and focused on one concern or intent.

A commit may include multiple files and does not need to deliver a complete
feature on its own. Avoid mixing unrelated work.

## Commit Types

Use Conventional Commits:

```text
<type>(<scope>): <subject>
```

Prefer this small set of commit types:

| Type       | Use for                                                                            |
| ---------- | ---------------------------------------------------------------------------------- |
| `feat`     | Adding or changing functionality or behaviour.                                     |
| `fix`      | Correcting faulty or unintended behaviour.                                         |
| `refactor` | Restructuring without intentionally changing behaviour.                            |
| `chore`    | Maintenance, tooling, setup, tests, dependencies, or other non-functional changes. |
| `docs`     | Pure documentation changes.                                                        |

When changes span multiple types, use the dominant type. Use `refactor` when
more than 70% of the change is refactoring, and use `docs` for pure
documentation changes.

## Scope

Scopes are encouraged when useful, but optional.

Choose the scope based on the **main domain or subsystem affected by the
change**, not simply the file being edited.

When choosing a scope:

- Prefer an existing scope already used by the repository.
- Prefer product or technical domains such as `auth`, `api`, `database`, `cli`,
  or `billing`.
- In monorepos, a package or workspace name is often the best scope.
- For infrastructure or tooling changes, use the relevant technology or
  subsystem such as `docker`, `eslint`, `ci`, or `build`.
- Do not use filenames or overly specific implementation details as scopes.
- Do not create separate scopes for operating systems when the change belongs to
  a broader domain.
- If a change spans several files but serves one domain, use that domain as the
  scope.
- If a change is repository-wide or no single scope clearly fits, omit the
  scope.

## Grouping

When composing commits:

- Group changes by intent, not merely by file or directory.
- Keep tightly related changes together.
- Separate unrelated concerns.
- Prefer commits that can be reviewed and understood independently.

## Commit Messages

- Write an imperative subject line of 72 characters or fewer.
- Calibrate body bullets to the size of the change: use at most 2 bullets for
  1–3 files, 3–4 bullets for 4–10 files, and describe the theme for 10+ files.
  Never use more than 5 bullets.
- Focus body bullets on what changed and why, not implementation details.
- Do not start bullets with hollow verbs such as `Updated`, `Modified`, or
  `Changed`.

## Ticket and Issue References

Keep ticket IDs and issue numbers out of the subject, including tags from branch names and PR titles.
In the body, put each bracketed tag next to the sentence or bullet it supports.
Keep URLs out of the prose.
At the bottom of the body, list one reference definition per distinct tag.
Use the actual ticket or issue URL. If you cannot find the URL, keep the tag and omit its definition.

```text
fix(editor): preserve drafts after a failed save

- Keep the local draft until the server confirms the save [APP-123].
- Let users retry without reopening the editor [#87].

[APP-123]: https://example.atlassian.net/browse/APP-123
[#87]: https://github.com/example/editor/issues/87
```

## Squash Commits

Review the combined diff. Write one new commit message that explains the final change and its purpose.
Replace any generated list of commit messages. Do not concatenate the original subjects or bodies.
Attach each relevant tag to the new text that describes its change.
