# Lore

The history of Corvex Console as told by its Git graph. It began as a nine-minute build, became a generated wiki the next day, and then turned into a small laboratory for repeating and resetting the same marketing-copy change.

## Eras

### The initial build (2026-09-21)

The first 18 commits landed between 22:18:44 and 22:27:52 -04:00, a span of 9 minutes and 8 seconds. That burst has four recognizable phases:

1. **Scaffold and tooling:** `d2bbcad`, `713cea0`, and `1370181` created the Vite application, lint and commit hooks, and centralized brand system.
2. **Product surface:** nine feature commits from `50c3e33` through `ab5bb26` built marketing, mock data and authentication, the console, explorer, assistant, integrations, analytics, and settings.
3. **Quality and delivery:** `330617f` through `2bed7fa` added tests, CI, Netlify configuration, and contributor documentation.
4. **Marketing architecture:** `73ece1e` replaced two page-sized marketing components with the compositions and sections under `src/marketing/`.

That final refactor touched 19 files with 315 additions and 184 deletions. It deleted `src/pages/LandingPage.tsx` and `src/pages/PricingPage.tsx`, introduced `src/marketing/Landing.tsx`, `src/marketing/Pricing.tsx`, `src/marketing/PricingTierCard.tsx`, and the reusable sections under `src/marketing/sections/`, and kept pricing data centralized in `src/config/brand.ts`.

### The wiki arrives (2026-09-22)

Commit `22b96e0`, `docs: add generated codebase wiki`, added 31 Markdown pages and `droid-wiki/.wiki-meta.json`. Together with its `.gitignore` update, the commit changed 33 paths and added 1,713 lines. This was the single largest jump in the measured repository after the application scaffold.

### The copy-and-reset workshop (2026-09-23)

Commit `f6694d5` first added `AGENTS.md`. The rest of the day repeatedly exercised ticket CVX-42:

- `340250e` changed the hero call to action from “Start exploring” to “Start free trial,” added citation-oriented subcopy, renamed the Professional plan to Pro, and updated tests and mock account labels. `896d686` made the browser test derive its hero text from `src/config/brand.ts`.
- Merge `a1bc62f` brought that work in as pull request #1. Just 3 minutes and 5 seconds later, `ee7f722` restored the pre-experiment application tree.
- `4f4550e` applied the six-file version of the copy change again, and merge `1e89b5f` landed it as pull request #2. `f410e36` reversed it again; merge `9c76e4d` carried that reset through pull request #3.
- `00d0ae4` prepared the same six-file copy state for a third attempt.

The resulting tree states are unusually repetitive. Pull request merges #1 and #2 produced identical trees, and the tree at `00d0ae4` matched them. The reset commits `ee7f722` and `f410e36`, plus merge `9c76e4d`, all matched the tree at `f6694d5`.

### Naming rules split the timeline (2026-09-23)

While the third copy branch waited, `c13e956` took a separate branch from `9c76e4d` and formalized naming:

- `camelCase` for variables, parameters, and non-component functions
- `PascalCase` for components and type-like declarations
- optional `UPPER_CASE` for immutable constants
- explicit handling for destructured component values such as `Icon`

The rules live in `eslint.config.js` and are documented in `AGENTS.md` and `CONTRIBUTING.md`. Four components were reshaped to satisfy them: `src/layouts/ConsoleLayout.tsx`, `src/marketing/sections/FeatureGrid.tsx`, `src/pages/app/DashboardPage.tsx`, and `src/pages/app/SettingsPage.tsx`. Merge `2f145b0` landed that work as pull request #5.

The pull-request numbering tells the branch story: #5 merged on September 23 while the already-open #4 remained pending.

### The late merge and final reset (2026-09-27)

Four days later, merge `1c36187` landed the third copy attempt as pull request #4 on top of the naming changes. Commit `9243e1c` reversed the same six copy-related paths 15 minutes and 43 seconds later.

The final reset did not undo the naming work. Compared with `f6694d5`, current HEAD differs only in the seven naming-related paths, with 90 additions and 46 deletions. The hero, pricing, mock account labels, and their tests are back to their pre-CVX-42 state.

## What endured

Most feature files from the original burst were still written once and left alone. Later churn is concentrated in two bounded areas:

- the copy experiment repeatedly touched `src/config/brand.ts`, `src/marketing/sections/Hero.tsx`, `src/mocks/handlers.ts`, `src/store/auth.ts`, `src/test/app.test.tsx`, and eventually `e2e/smoke.spec.ts`
- naming enforcement changed configuration, guidance, and four component files

The architectural rewrite from `73ece1e`, the generated wiki from `22b96e0`, and the naming rules from `c13e956` all remain in HEAD. The experimental copy does not.

## Growth trajectory

These checkpoints count tracked lines while excluding `package-lock.json` and the generated `public/mockServiceWorker.js`.

| Commit | State | Cumulative lines |
| --- | --- | ---: |
| `d2bbcad` | Initial scaffold | 391 |
| `73ece1e` | Marketing refactor complete | 2,489 |
| `22b96e0` | Generated wiki added | 4,202 |
| `f6694d5` | Agent guidance added | 4,263 |
| `a1bc62f` | First copy merge | 4,278 |
| `ee7f722` | First reset | 4,263 |
| `1e89b5f` | Second copy merge | 4,278 |
| `9c76e4d` | Second reset merged | 4,263 |
| `2f145b0` | Naming convention merged | 4,307 |
| `1c36187` | Third copy merge | 4,322 |
| `9243e1c` | Final reset | 4,307 |

```mermaid
xychart-beta
    x-axis ["scaffold", "refactor", "wiki", "guidance", "copy 1", "reset 1", "copy 2", "reset 2", "naming", "copy 3", "HEAD"]
    y-axis "Cumulative lines" 0 --> 4500
    line [391, 2489, 4202, 4263, 4278, 4263, 4278, 4263, 4307, 4322, 4307]
```

The wiki, not the copy experiment, is the largest post-build growth event. Copy and reset oscillate by 15 lines, while naming enforcement leaves a net 44-line increase.

## History shape

HEAD contains 34 commits: 29 ordinary commits and five merges. Activity falls on four dates—18 commits on September 21, one on September 22, 13 on September 23, and two on September 27. There are no tags.

The graph also has two identities for one named author. Ordinary commits use RyanLauderback's personal email; the five GitHub merge commits use a no-reply address. See [By the numbers](by-the-numbers) for the trailer and churn counts.

## Date oddities

The longer history did not resolve the repository's calendar contradiction:

- Git begins on **2026-09-21** and reaches **2026-09-27**.
- `CHANGELOG.md` dates release **0.1.0** as **2025-01-15**.
- `package.json` agrees on version 0.1.0 but contains no release date.

The changelog therefore places the release more than a year before the first commit. For this fictional demo, its date is best understood as product framing rather than repository chronology. See [Fun facts](fun-facts) for more anomalies.
