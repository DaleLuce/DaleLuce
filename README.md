<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img alt="Dale Luce. Full-stack TypeScript product engineer. I build whole products, front to back." src="./assets/header-light.svg" width="100%">
</picture>

I've built production React for clients since 2022, and for the last two years I've been building **[Buxly](https://buxly.cash)** on my own: a cash-flow calendar for iOS, Android and web. That means the app, the backend, bank syncing, billing, an AI assistant and the release pipeline, all mine.

Before I wrote code I spent 10+ years in print, and started a commercial printing company that's still running. I still work like an owner: what does the user actually need, what will it cost, and how will we know it works.

**Open to contract work and remote roles.** The quickest way to reach me is [LinkedIn](https://www.linkedin.com/in/daleowenluce/).

<br>

## Now shipping: Buxly

> A calendar-first money app for people whose lives cross borders and currencies. Every paycheck, bill and transfer sits on the day it lands, so you can see what your cash looks like next month, not just last month.

In closed beta on iOS and Android. Built solo: about 2,600 commits since December 2024.

| | What I built |
|---|---|
| **App** | Expo and React Native, one codebase for iOS, Android and web. Offline outbox, push notifications, over-the-air updates, d3 charts. |
| **Backend** | Convex for real-time data, server functions, scheduled jobs, webhooks, rate limiting and migrations. Clerk for auth. |
| **Bank data** | Plaid end to end: OAuth linking, transaction sync, webhooks, liabilities, recurring streams, retries. Multi-currency throughout. |
| **Billing** | RevenueCat across the App Store, Google Play and Stripe web billing, with entitlements enforced on the server. |
| **AI** | A tool-calling assistant (Gemini, Vercel AI SDK, Convex Agent) that logs spending by voice or text, imports PDF and CSV statements and reads receipts on device. It asks before it writes anything, and every user has a daily cap with model costs tracked. |
| **Quality** | About 600 Jest and Vitest test files, including financial-correctness and multi-currency suites. 50+ scripted AI conversations checked in CI. Maestro end-to-end flows and Sentry. |

The code is private. I'm happy to walk through it on a call.

<br>

## Client work: Gridmarket

Contract frontend engineer on Gridmarket's energy and property platform, 2022 to now.

- Joined to a backlog of 200+ bug reports, triaged it and cleared every high-priority bug in my first month.
- Built 15+ product pages, including customer onboarding, account and user management, and property portfolio workflows.
- Built map and data dashboards with DeckGL, Turf.js and Nivo.
- Built a 20+ component MUI library that cut feature delivery time by about 25%.
- Built the Playwright suite from scratch. Post-release incidents dropped by about 90%.
- Ran the React version upgrades.

<br>

## How I work

- **Tests ship with the feature.** Money math, map layers and AI replies all get checked before they reach a user.
- **AI is a teammate with guardrails.** I work with Claude Code and Codex every day, keep their skills and briefs in the repo, and test AI features as strictly as everything else.
- **I finish the unglamorous parts.** App Store review, billing edge cases, data migrations, help docs.
- **Remote by default.** Fully remote since 2022, working across time zones.

<br>

## The short version

```console
$ git log --oneline --reverse --author=dale
0a11d0e  init: start a commercial printing company with about $500
cafe16b  refactor: sell my share, then help open and run a cafe
f5a2022  feat: graduate Fullstack Academy and switch to code
9d1f0e2  feat: join Gridmarket as a contract frontend engineer
b0c51ee  feat: start Buxly, solo
ca5f10e  release: Buxly beta on iOS and Android
(HEAD)   open to contract and remote roles
```

<br>

## Toolbox

**Daily:** TypeScript · React · React Native · Expo · Node.js · Convex  
**Services:** Plaid · RevenueCat · Stripe · Clerk · REST and webhooks  
**AI:** Vercel AI SDK · Gemini · tool calling · conversation evals · Claude Code · Codex  
**UI and data:** MUI · d3 · Nivo · DeckGL · Turf.js  
**Quality:** Jest · Vitest · Playwright · Maestro · GitHub Actions · EAS · Sentry
