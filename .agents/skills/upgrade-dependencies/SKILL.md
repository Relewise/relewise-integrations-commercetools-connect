---
name: upgrade-dependencies
description: Inventory or upgrade commercetools Connect npm dependencies in relewise-integrations-commercetools-connect. Use for dependency audits, refreshes and upgrade PRs. Explicit upgrades include validation and shared Trello delivery by default.
---

# Upgrade Dependencies

## Upgrade scope and delivery

An explicit upgrade invocation authorizes Trello, commit, push and PR creation by default. Never publish packages, merge or deploy. Respect narrower requests.

Choose one path. These scope rules override later Git and delivery instructions.

- Inventory or audit only: run read-only checks and stop before Git changes or external writes.
- Local only: inspect local status and diff, preserve unrelated work and stop on overlapping edits. Skip Git preflight, branch changes, remote Git operations, card requirements, both handoffs and delivery. Use read-only discovery, apply eligible changes locally, run repository validation, report and stop.
- Full delivery: before fresh preflight, inspect local status, branch and diff. Use the global skill for read-only card lookup. Check the task context, existing branches, cards and PRs for a matching unfinished run. This lookup must not create anything. If matched, use Resume. Otherwise use New full delivery.

### Resume: existing full delivery

For a card without an existing branch or implementation, follow New full delivery with that card. Otherwise verify the task, branch, diff and card. Preserve their identifiers and any in-scope edits. Use the existing worktree on the task branch or switch safely to it from a clean checkout. Stop if unrelated work makes this unsafe, the match is ambiguous or the branch cannot be verified. Confirm `git branch --show-current` matches the task branch before continuing. Skip new-run preflight, discovery and branch creation. Continue at the first unfinished step, including validation and delivery even if the updated branch now looks current.

### Read-only discovery

Apply all exclusions, range rules and compatibility policies below before deciding what qualifies. Keep reports outside the checkout. Do not edit manifests or lockfiles during discovery.

- npm: inspect each in-scope manifest and lockfile. Compare direct registry dependencies with stable releases using `npm view <package> versions --json` without installing. If using `npm outdated --json`, exit 1 can indicate outdated packages. Check the JSON and errors before interpreting it. Defer all installs and lockfile regeneration until implementation.

### New full delivery only

1. Apply repository preflight. When a card is supplied, invoke **Start work** in the global `$deliver-pr-with-trello` skill with that card before discovery.
2. Run read-only discovery. Stop and report incomplete results on failure. If no updates qualify, record the result on any supplied card and stop without creating a card, branch or PR.
3. For eligible changes, inspect local and remote branches and all PRs including closed ones. If no card was supplied, invoke **Start work** with that context. This phase must search for matching cards and reuse a confirmed match before considering creation. If an unfinished run is identified, leave this procedure immediately and follow Resume instead of step 4. For a new run, resolve the sequence across all three sources before creating a card. Exclude the supplied or reused task card itself from collision checks. Require a card before implementation and for every PR.
4. Create the selected branch before editing. Apply the repository upgrade rules and validation below.

With the local start date, use `chore/upgrade-dependencies-yyyyMMdd`, PR title `chore: upgrade dependencies (yyyy-MM-dd)` and new card title `Upgrade dependencies (yyyy-MM-dd)` with the shared routing prefix. For another independent run that day use the next unused sequence across branches, PRs and cards, e.g. branch ending `-2` and both titles ending `(2026-12-15 #2)`. Never overwrite an existing branch.

### Full delivery only

After validation, review the diff. Pass only intended dependency and compatibility changes to **Deliver work** in `$deliver-pr-with-trello`, targeting `main`. Supply versions before and after, fixes, deferrals with reasons and validation results for the card and PR. Let the global skill own delivery and review. Report the branch, card and PR links when created.

If the global skill is unavailable, stop before the first required lookup or handoff. Ask the user to sync the shared OneDrive folder `Development/Codex/.agents/skills/deliver-pr-with-trello` and expose it globally. On Windows, a directory junction at `$CODEX_HOME/skills/deliver-pr-with-trello` (default `~/.codex/skills/deliver-pr-with-trello`) can point to their local synced skill folder containing `SKILL.md`. Reload skills and resume. Never bypass the handoff.

Upgrade direct runtime and development dependencies in `full-sync` and resolve compatibility changes that are a direct consequence of the upgrade.

## Preflight

From repository root:

1. Require `git status --porcelain` to be empty.
2. Confirm `origin` exists and fetch it with pruning.
3. Switch to `main` and update it with `git pull --ff-only origin main`.
4. Create `chore/upgrade-dependencies-yyyyMM`; stop if it already exists locally or remotely.

Do not discard local changes or continue after a failed safety check.

## Upgrade policy

Target `full-sync/package.json`. Upgrade direct `dependencies` and `devDependencies`; do not edit transitive versions manually.

Preserve each declaration's range style. Keep Node tooling aligned with the Node 24 runtime and do not upgrade `@types/node` to a different Node major.

Review these package families together because their compatibility is coupled:

- `@commercetools/platform-sdk`, `@commercetools/sdk-client-v2`, and `@commercetools-backend/loggers`.
- `@relewise/client` and `@relewise/integrations`; confirm the integrations peer range accepts the selected client version.
- `typescript`, `ts-jest`, `jest`, `@types/jest`, ESLint, and TypeScript ESLint. Respect all peer ranges instead of forcing installation.
- `express`, `@types/express`, and `supertest`; re-check middleware and error-handler behavior after majors.

Prefer a clean lockfile regeneration when a major toolchain upgrade cannot be resolved from the existing lockfile. Follow it with both `npm install` and `npm ci`; never use `--force` or `--legacy-peer-deps` to hide an incompatible graph.

Remove dependencies that are no longer needed and keep test-only packages in `devDependencies`.

## Compatibility and invariants

Fix manageable API, type, lint, build, and test fallout caused by the upgrades. Preserve the authoritative sync invariants in `AGENTS.md`, especially awaited writes, safe finalization, deterministic pagination, and bounded concurrency.

Pause for direction if compatibility work becomes a business-logic redesign, changes mapping keys, changes identity semantics, or requires the automatic Connect API Client credential migration.

## Required validation

From `full-sync`, run and treat failures as blocking:

```powershell
npm ci
npm run type-check
npm run lint
npm run format:check
npm run build
npm run test:ci
npm start
npm audit
npm outdated
```

For `npm start`, provide valid-shape non-production environment values, verify the compiled server listens on port 8080, and stop it without triggering a live sync. Record remaining outdated packages or audit findings with reasons.

## Repository PR content

Group dependency declarations, lockfile and direct compatibility fixes together. Include the following in the PR.

- Upgraded packages grouped by family.
- Compatibility changes.
- Lockfile regeneration status.
- Every validation command and result.
- Remaining outdated packages, audit findings, or constraints.
