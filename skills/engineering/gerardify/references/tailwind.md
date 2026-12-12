# Tailwind Integration

Identify the Tailwind version, stylesheet, class helpers, and component imports for each package.
Keep the project's Tailwind version.

## Lint Design System Rules

For Tailwind v4, install [`@shadcn/lint`](https://github.com/shadcn-ui/lint#get-started) as a development dependency.
The Oxlint JavaScript plugin works without shadcn/ui.
For older Tailwind versions, keep compatible checks and report the plugin limitation.

Append the plugin to `lint.jsPlugins` in the root `vite.config.ts`.
Registration alone activates no rules.
Preserve existing design system rules and exceptions.
For a new setup, start with a warning for arbitrary values.

```ts
// Merge these fields into lint alongside the Cloudflare preset.
jsPlugins: ["@shadcn/lint"],
overrides: [
  {
    files: ["apps/web/src/**/*.{jsx,tsx}"],
    rules: { "shadcn/no-arbitrary-values": "warn" },
  },
],
```

Replace the example glob with the actual Tailwind source paths.
Keep component restrictions in consumer code and preserve exceptions inside the component library.
For custom imports, use `lint.settings.shadcn.ui` at the root.
For class helpers, match `mergeFunctions` and `variantFunctions` to the project.
Check discovery against each app's theme and shared components.
Oxlint checks scripts in Vue and Svelte files. Keep existing template checks.

If the project uses `oxlint-tailwindcss`, preserve distinct canonical class and conflict checks.
Remove duplicate diagnostics only after a probe shows equivalent coverage.

## Sort Classes

Use Oxfmt for class order.
For Tailwind v4, set `fmt.sortTailwindcss.stylesheet` to the CSS entry point.
For Tailwind v3, use `fmt.sortTailwindcss.config` for the Tailwind configuration file.
For multiple themes, scope formatting overrides to each package.
Match `functions` and `attributes` to the class locations that the editor recognizes.

## Check Coverage

Run `vp lint` on a temporary example that violates an active rule.
Check that the diagnostic appears only in the intended packages.
Run `vp fmt` on a temporary helper call with unsorted classes.
Check the result against the package theme.
Remove the temporary examples.
