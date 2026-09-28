# Development workflow

Work flows from a prefixed branch, through Conventional Commits enforced by Husky hooks, into a pull request that must pass a single CI job. The rules live in `CONTRIBUTING.md`; this page walks through the cycle.

## Branch naming

Create a branch from the latest `main` with one of five prefixes:

| Prefix | Use |
| --- | --- |
| `feat/` | New features |
| `fix/` | Bug fixes |
| `chore/` | Maintenance, dependency bumps, config |
| `docs/` | Documentation only |
| `test/` | Test-only changes |

Example: `git switch -c feat/explorer-sector-filters`.

For ticket work, use `feat/<ticket-key>-<slug>`. For example:

```bash
git switch -c feat/cvx-142-hero-cta
```

## Commits

Commit messages must follow [Conventional Commits](https://www.conventionalcommits.org/). `commitlint.config.js` extends `@commitlint/config-conventional` with no overrides. Examples that pass:

```
feat(explorer): add sector filters
fix(assistant): read document deep-link param
chore(deps): bump vite to 5.4.11
docs(readme): document preview port
test(analytics): cover empty usage range
```

## Husky hooks

Two hooks are installed by `npm run prepare` (which runs automatically on `npm install` via the `prepare` script):

- `.husky/pre-commit` runs `npx lint-staged`. The `lint-staged` config in `package.json` runs `eslint --fix` and `prettier --write` on staged `*.{ts,tsx}` files, and `prettier --write` on staged `*.{json,md,css,yml,yaml}` files.
- `.husky/commit-msg` runs `npx --no -- commitlint --edit "$1"`, rejecting non-conventional messages before the commit is created.

Because hooks fix staged files in place, re-stage any files lint-staged modified before committing again.

## Pull request cycle

1. Push the branch and open a PR against `main`. `main` is protected; direct pushes are rejected.
2. Fill in `.github/pull_request_template.md`: summary, the five-item validation checklist, and screenshots for visible changes.
3. Request review from `@corvex-demo/platform` per `.github/CODEOWNERS` (a placeholder team; the maintainer reviews).
4. Address feedback with additional commits on the same branch. Merge once CI is green and review is approved.

Do not merge your own PR; a human merges it after review.

## Jira ticket workflow

When assigned a Jira ticket:

1. Read it through the Jira connector. Its summary, description, and acceptance
   criteria define the scope.
2. Create the ticket branch, implement only that scope, satisfy every acceptance
   criterion, and run the quality gates.
3. Push and open a PR to `main`. Include the ticket URL,
   `https://ryanpersonalorg.atlassian.net/browse/<KEY>`, in the PR body.
4. Comment the PR URL on the ticket and transition it to **In Review**, or the closest
   available status.
5. Report the branch, PR URL, and quality-gate results.

If the ticket is ambiguous, prefer the smallest change that satisfies its acceptance
criteria and note any assumptions in the PR body. Commit messages remain Conventional
Commits and should reference the ticket key in the body.

## What CI runs

`.github/workflows/ci.yml` triggers on pull requests and pushes to `main`. The single `quality` job on `ubuntu-latest` uses Node 20 with npm caching, then runs in order:

1. `npm ci`
2. `npm run lint` (ESLint, zero warnings allowed)
3. `npm run typecheck` (`tsc --noEmit`)
4. `npm run test:coverage` (Vitest with 70% thresholds)
5. `npm run build` (typecheck plus production build)
6. `npx playwright install --with-deps chromium`
7. `npm run test:e2e` (Playwright smoke test against `vite preview`)

Any step failure blocks the merge. For how the test suites behave, see [testing](how-to-contribute--testing); for the build and deploy output CI produces, see [deployment](deployment).
