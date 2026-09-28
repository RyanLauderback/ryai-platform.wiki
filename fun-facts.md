# Fun facts

Oddities and curiosities found in the Corvex Console repository. Each is grounded in the committed tree or Git graph at `9243e1c`.

## 1. The app still appeared in about nine minutes

The first 18 commits run from 22:18:44 to 22:27:52 -04:00 on 2026-09-21: 9 minutes and 8 seconds from Vite scaffold to the marketing refactor. The repository now has 34 commits, but the original application, tests, CI, deployment setup, and contributor guides still arrived in that first burst. See [Lore](lore) for the timeline.

## 2. One copy change landed three times

The CVX-42 hero-and-pricing change was merged in pull requests #1, #2, and #4. The successful merge trees at `a1bc62f` and `1e89b5f` are identical, and the third branch tip `00d0ae4` has the same tree too. The experiment changed “Start exploring” to “Start free trial,” added hero subcopy, and renamed Professional to Pro across copy, mocks, and tests.

Three commits also share the exact subject `revert: restore pre-demo main state`: `ee7f722`, `f410e36`, and current HEAD `9243e1c`.

## 3. Pull request #5 beat pull request #4

Merge `2f145b0` landed pull request #5 on 2026-09-23, four days before merge `1c36187` landed pull request #4. The lower-numbered request was the third copy attempt; the newer request added naming enforcement while that copy branch waited.

## 4. The final reset kept the naming rules

Current HEAD restores the six copy-experiment files to their pre-experiment state, but it retains the seven paths changed for naming consistency. Compared with `f6694d5`, HEAD has no copy delta and only the 90 additions and 46 deletions from `c13e956`.

That survivor includes the `@typescript-eslint/naming-convention` rules in `eslint.config.js` and the documented policy in `AGENTS.md` and `CONTRIBUTING.md`.

## 5. Every non-merge commit records the bot

29 of 34 commits carry the `Co-authored-by: factory-droid[bot]` trailer. Those are exactly the 29 non-merge commits. The five commits without the trailer are GitHub-generated pull-request merges. Trailer presence proves recorded co-authorship, not how the work inside a commit was divided.

## 6. The repository predates itself

Git begins on **2026-09-21**, but `CHANGELOG.md` says version **0.1.0** shipped on **2025-01-15**. The release is dated more than a year before the repository's first commit. The changelog is product-demo framing rather than a reliable construction timeline.

## 7. The demo never ages because time is frozen

“Last N days” filtering in `src/mocks/handlers.ts` is anchored to a hard-coded date:

```ts
new Date("2024-12-31").getTime() - Number(range) * 86_400_000;
```

No matter when the demo runs, the range ends on New Year's Eve 2024. Seeded records therefore stay in a stable window for screenshots and demos. More detail is in [Mock API](features--mock-api).

## 8. Reveal-once secrets reveal their own joke

The integrations handler in `src/mocks/handlers.ts` issues demo API keys ending in `_demo_secret_reveal_once`. The UI really does reveal the value once, while `src/test/app.test.tsx` explicitly checks for `demo_secret_reveal_once`.

## 9. The application remains remarkably flat

The largest hand-written file is `src/config/brand.ts` at 141 lines. The largest application page, `src/pages/app/AssistantPage.tsx`, is 137 lines. Only the generated `public/mockServiceWorker.js`, at 361 lines, is larger.

The TypeScript and TSX application totals 1,877 lines outside `src/test/`, despite covering a marketing site, authentication, six console areas, mocks, and shared UI. The full breakdown is in [By the numbers](by-the-numbers).
