---
name: upgrade-dependencies
description: Inventory or upgrade commercetools Connect npm dependencies in relewise-integrations-commercetools-connect. Use for dependency audits, refreshes and upgrade PRs. Explicit upgrades include validation and shared Trello delivery by default.
---

# Upgrade Dependencies

## Upgrade scope and delivery

An explicit upgrade invocation authorizes Trello, commit, push and PR creation by default. Never publish packages, merge or deploy. Respect narrower requests.

- Inventory or audit only: run read-only checks and stop before Git changes or external writes.
- Local only: skip both handoffs, Trello and remote Git operations. Discover, apply and validate changes within the requested local scope, then report and stop.
- Resume: verify the existing task, branch, diff and card. Preserve their identifiers and unrelated work. Continue at the first unfinished step, including validation and delivery even if the updated branch now looks current. Skip fresh-run preflight, discovery and branch creation.

### New upgrade

1. Apply repository preflight within scope. When a card is supplied, invoke **Start work** in the global `$deliver-pr-with-trello` skill with that card before discovery.
2. Check for eligible updates without changing tracked files, using the policies below. Report failed discovery as incomplete. If no updates qualify, record the result on any supplied card and stop without creating a card, branch or PR.
3. For eligible changes, resolve the run identity before creating anything. Check local and remote branches and all PRs including closed ones. If no card was supplied, invoke **Start work** now. Check matching cards for this repository before creating a new one. Resume a confirmed unfinished run or use the resolved identity for a new run. Require a card before implementation and for every PR.

Use the local start date. Use `chore/upgrade-dependencies-yyyyMMdd`, PR title `chore: upgrade dependencies (yyyy-MM-dd)` and new card title `Upgrade dependencies (yyyy-MM-dd)` with the shared routing prefix. For another independent run that day use the next unused sequence across branches, PRs and cards, e.g. branch ending `-2` and both titles ending `(2026-12-15 #2)`. Never overwrite an existing branch.

### Delivery

After validation, review the diff. Pass only intended dependency and compatibility changes to **Deliver work** in `$deliver-pr-with-trello`, targeting `main`. Supply versions before and after, fixes, deferrals with reasons and validation results for the card and PR. Let the global skill own delivery and review. Report the branch, card and PR links when created.

If the global skill is unavailable, stop before the first required handoff. Ask the user to sync the shared OneDrive folder `Development/Codex/.agents/skills/deliver-pr-with-trello` and expose it globally. On Windows, a directory junction at `$CODEX_HOME/skills/deliver-pr-with-trello` (default `~/.codex/skills/deliver-pr-with-trello`) can point to their local synced skill folder containing `SKILL.md`. Reload skills and resume. Never bypass the handoff.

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
