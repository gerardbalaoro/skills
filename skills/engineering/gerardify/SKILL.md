---
name: gerardify
description: Set up a new JavaScript or TypeScript project, migrate an existing project to Vite+, or update selected tools.
disable-model-invocation: true
---

# Gerardify

## Choose the Scope

Read the project instructions, manifests, lockfiles, workspace definitions, scripts, CI, hooks, and configuration.
Identify the runtime, framework, build outputs, test runner, and packages that share each tool.
For existing projects, run the affected checks first to record existing failures.

Use the user's request to select the scope.

- **New project.** Use `vp create` with a template that matches the requested app, library, or workspace.
  For an existing scaffold, complete the missing parts in place.
- **Full migration.** Move each supported workflow to Vite+.
  Read the [migration rules](https://viteplus.dev/guide/migrate-rules) before you run `vp migrate` at the workspace root.
  Review dependency aliases, imports, scripts, configuration, and formatting changes across all packages.
  If automatic migration risks unrelated edits, migrate manually.
- **Tooling only.** Install checks, formatting, linting, and hooks manually.
  Keep the existing dev server, build, test runner, and application code.
- **Selected tools or packages.** Change only the requested parts and their direct integrations.
  For example, a formatter update needs no lint preset or hook migration.

For an unspecified scope in an existing project, default to tooling only.
If the request leaves a consequential choice unresolved, ask about that choice.
For a partial migration, compare each requested workflow with the current setup.
Keep working integrations and add only the missing parts.

## Apply Gerard's Skills

If available, use `typescript-standards` for TypeScript and TSX changes.
If available, use `testing` for test selection, test migration, and behavior changes.

Offer missing project-local skills from `gerardbalaoro/skills`.

- Offer `git-conventions` and `writing-documentation` for all projects.
- For projects with tests or a requested test setup, include `testing`.
- For TypeScript projects, include `typescript-standards`.

Install only the skills the user selects.
Use the package runner, for example `pnpm dlx skills add gerardbalaoro/skills --skill testing`.
Preserve existing skills and agent targets.
Continue independent work while the user decides.

## Prepare the Toolchain

Keep the package manager and version that the manifest, lockfile, and CI specify.
For new projects without a preference, use pnpm for Node or Bun for Bun.
Keep the application runtime independent of the package manager.
Record the version in `packageManager` and update the matching lockfile.

Use the project-local `vite-plus` development dependency for scripts, hooks, and CI.
Check Node, Git, and plugin requirements against the selected versions.
Use the [local CLI guide](https://viteplus.dev/guide/local-cli) for manual installation.
For Vite and Vitest migrations, match dependency overrides to the versions that `vp toolchain` reports.
Keep those overrides out of unrelated workflows.

For new projects and full migrations, use the applicable commands.

| Workflow                       | Command                             |
| ------------------------------ | ----------------------------------- |
| Dependencies                   | `vp install`, `vp add`, `vp remove` |
| App development and production | `vp dev`, `vp build`, `vp preview`  |
| Library packaging              | `vp pack`                           |
| Vitest                         | `vp test`, `vp test run` in CI      |
| Workspace tasks                | `vp run <task>`                     |

Preserve framework commands that supply required behavior outside Vite+.
Keep public script names, package exports, deployment steps, and test coverage intact.

## Unify the Configuration

Merge the requested sections into the root `vite.config.ts` with `defineConfig` from `vite-plus`.
Preserve existing plugins, aliases, environment handling, and mode-specific behavior.
For migrated workflows, move test, library, and task configuration into `test`, `pack`, and `run` respectively.
Keep package-specific app configuration where the workspace requires it.

Use the bundled Rust-based Oxlint and Oxfmt through Vite+.
For linting, install [`@cloudflare/oxlint-config`](https://github.com/cloudflare/oxlint-config#vite) as a development dependency.
Use its Vite+ entry with Vite+ 1.7 or later.

Start with these sections for a TypeScript project with hooks.

```ts
import cloudflare from "@cloudflare/oxlint-config/vite-plus";
import { defineConfig } from "vite-plus";

export default defineConfig({
  lint: {
    extends: [cloudflare],
    env: cloudflare.env,
    ignorePatterns: cloudflare.ignorePatterns,
    options: { typeAware: true, typeCheck: true },
  },
  fmt: { printWidth: 100, proseWrap: "always" },
  staged: { "*": "vp check --fix" },
});
```

Merge project environments and ignore patterns with the Cloudflare defaults at the root.
Preserve custom rules, plugin registrations, generated file exclusions, and Markdown or MDX prose wrapping.
Scope package differences with root `lint.overrides` and `fmt.overrides`.
For Tailwind packages, follow [the Tailwind integration](references/tailwind.md) for `@shadcn/lint` and class sorting.

Keep both lint options active for TypeScript diagnostics.
Preserve project references, generated types, framework checks, and existing JavaScript `checkJs` coverage.
For JavaScript without type checks, disable both options explicitly.

## Connect Scripts and CI

Use [`vp check`](https://viteplus.dev/guide/check) for the combined static check in scripts and CI.
Keep separate commands where contributors or CI use them.

| Purpose                    | Command                       |
| -------------------------- | ----------------------------- |
| Safe fixes and formatting  | `vp check --fix`              |
| Format or check formatting | `vp fmt`, `vp fmt --check`    |
| Lint or fix lint errors    | `vp lint`, `vp lint --fix`    |
| Type checks only           | `vp check --no-fmt --no-lint` |

Keep CI checks read-only.
Update affected editor tasks and contributor instructions.
After each replacement works, remove the obsolete dependencies, presets, configuration files, and script references.
Remove Ultracite from the migrated workflows.

## Configure Git Hooks

Inspect active hooks, lifecycle scripts, and `core.hooksPath` before installation.
Move existing hook commands into [Vite+ hooks](https://viteplus.dev/guide/commit-hooks) in their original order.
Replace staged lint and format commands with `vp staged` in `.vite-hooks/pre-commit`.
Merge existing staged tasks without concurrent writes to the same files.
Keep project-wide type checks in CI.

Add `vp config --no-agent` to the appropriate install lifecycle script, usually `prepare`.
Preserve unrelated lifecycle commands.
In a Git repository, run `vp config --no-agent` and inspect `vp hooks status`.
Respect local hook opt-outs.
If another manager must remain, call `vp staged` from its pre-commit hook.
If Git is absent, report the pending activation command.

## Check the Result

Run the affected checks through the project's package manager.
For combined checks, use `vp check --continue-on-error` to collect diagnostics across all stages.
Run affected tests and builds in each relevant package.
For hook changes, exercise `vp staged` on a disposable staged change without a commit.
Check that unrelated unstaged edits remain intact.
For partial migrations, check the diff for changes outside the selected scope.

Correct setup errors without weakening the selected rules.
Report the scope, active commands, skill installations, and check results.
Separate existing failures, new source diagnostics, and any gaps in coverage.
