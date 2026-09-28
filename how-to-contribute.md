# How to contribute

Corvex Console is a demo repository, but it follows a real contribution workflow: protected `main`, pull requests with a template, CODEOWNERS review, and a five-command CI gate. This section covers how to pick up work, get it reviewed, and know when it is done.

## Work pickup

Work may start from a known repository gap or from an assigned Jira ticket. For Jira
work, read the ticket through the Jira connector and treat its summary, description,
and acceptance criteria as the source of truth. Keep the change inside that scope; if
the ticket is ambiguous, make the smallest change that satisfies the acceptance
criteria and record assumptions in the PR body. Follow the complete ticket lifecycle
in [development workflow](how-to-contribute--development-workflow).

## Pull request process

1. Branch from `main` using a prefix from `CONTRIBUTING.md`: `feat/`, `fix/`, `chore/`, `docs/`, or `test/`. For ticket work, use `feat/<ticket-key>-<slug>`, for example `feat/cvx-142-hero-cta`. Direct commits and pushes to `main` are not allowed; the branch is protected.
2. Open a pull request and fill in `.github/pull_request_template.md`: a summary of what changed and why, the validation checklist, and before/after screenshots for visible changes.
3. Request review from the CODEOWNERS entry. `.github/CODEOWNERS` assigns `* @corvex-demo/platform`, a placeholder team; in practice the sole human maintainer (RyanLauderback) reviews.

## Review expectations

- All five CI checks from `.github/workflows/ci.yml` must pass before merge. They mirror the local gate commands listed below.
- Reviewers look for the conventions in [patterns and conventions](how-to-contribute--patterns-and-conventions): focused components, dynamic data routed through MSW handlers, stable `data-testid` selectors, and branded copy centralized in `src/config/brand.ts`.
- ESLint enforces the repository's TypeScript naming rules. See [patterns and conventions](how-to-contribute--patterns-and-conventions) for the naming guidance and exceptions.
- Commit messages must follow Conventional Commits; commitlint rejects non-conforming messages at commit time.

## Definition of done

A change is done when every gate command passes locally and in CI:

```bash
npm run lint
npm run typecheck
npm run test:coverage
npm run build
npm run test:e2e
```

`npm run test:coverage` enforces 70% statement and line thresholds configured in `vite.config.ts`, so new source code generally needs tests. See [testing](how-to-contribute--testing) for how the suites work and [development workflow](how-to-contribute--development-workflow) for the branch-to-merge cycle.

## In this section

- [Development workflow](how-to-contribute--development-workflow) — branches, commits, hooks, and the PR cycle.
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) — code style and architectural rules.
- [Testing](how-to-contribute--testing) — Vitest, RTL, MSW, coverage, and Playwright.
- [Debugging](how-to-contribute--debugging) — common pitfalls and how to inspect failures.
- [Tooling](how-to-contribute--tooling) — what every root config file does.
