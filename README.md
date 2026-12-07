# Play with Friends 🎉

**Seven party games in one page: open it in your browser and play. Nothing to download, install or sign up for.**

### ▶️ [Play now in your browser](https://animeshhembram.github.io/Play-with-Friends/playground.html)

`https://animeshhembram.github.io/Play-with-Friends/playground.html`

Works on phones, tablets and computers, in Chrome, Edge, Firefox and Safari. Pass one phone around the group, or let everyone open the link on their own device.

---

## Contents

- [The games](#the-games)
  - [Truth or Dare](#-truth-or-dare)
  - [Never Have I Ever](#-never-have-i-ever)
  - [Who's Most Likely To?](#-whos-most-likely-to)
  - [Random Picker](#-random-picker)
  - [Dumb Charades](#-dumb-charades)
  - [Rolling Dice](#-rolling-dice)
  - [Hot Seat](#-hot-seat)
- [How to play together](#how-to-play-together)
- [Features](#features)
- [Privacy](#privacy)
- [Play offline](#play-offline)
- [Project status](#project-status)
- [For developers](#for-developers)

---

## The games

| Game                                           | Players | Best for                       | 18+ content         |
| ---------------------------------------------- | ------- | ------------------------------ | ------------------- |
| [Truth or Dare](#-truth-or-dare)               | 2+      | Breaking the ice, getting bold | Optional (Ultimate) |
| [Never Have I Ever](#-never-have-i-ever)       | 2–20    | Finding out who's done what    | Optional (Bold)     |
| [Who's Most Likely To?](#-whos-most-likely-to) | 2–12    | Voting on your friends         | Optional (Toughest) |
| [Random Picker](#-random-picker)               | Any     | Deciding anything fairly       | No                  |
| [Dumb Charades](#-dumb-charades)               | 2–12    | Acting it out, team play       | Optional (18+)      |
| [Rolling Dice](#-rolling-dice)                 | Any     | Board games, quick decisions   | No                  |
| [Hot Seat](#-hot-seat)                         | 2+      | Putting one person on the spot | No                  |

Adult (18+) levels are always optional and ask for confirmation before they open.

### 🔥 Truth or Dare

The classic. Each turn a player gets a truth to answer honestly or a dare to do.

**Before you start, choose three things (you can change any of them mid-game):**

1. **How to play**
   - _Spin one card:_ the card spins, slows down and lands on Truth or Dare. It's 50/50, but it never lands on the same side three times in a row.
   - _Pick a card:_ Truth on top, Dare below. The player taps the one they want.
2. **Who asks**
   - _Random ask:_ the game gives a truth or dare from the chosen level. You won't see a repeat until every one has come up.
   - _Ask by friends:_ the rest of the group makes one up.
3. **Level:** _Easy_, _Medium_ or _Ultimate_ (the toughest, 18+ only, asks for confirmation).

### ☝️ Never Have I Ever

One statement at a time, like "Never have I ever… lied about being sick." Anyone who **has** done it puts a finger down.

- Set how many are playing (2–20) with the − and + buttons, or type the number.
- Pick a level: _Easy_, _Medium_, _Hard_ or _Bold_.
- 40 statements per level, and none repeats until the whole level has been used.
- Change the player count or level at any time.

### 👉 Who's Most Likely To?

Everyone votes on who in the group is most likely to do something.

- Add 2–12 players by name.
- Pick a level: _Easy_, _Ultimate_ or _Toughest_ (18+, asks for confirmation). In Toughest you can add your own questions.
- Each round the phone goes around so everyone **votes in private**.
- Results show as bars (ties included), with a running tally of who's collected the most votes.

### 🎲 Random Picker

Four ways to let fate decide:

- **Card:** deal a classic deck to 2–12 players, or make your own challenge cards (finished ones get a red "done" line).
- **Spinning wheel:** add 2–50 options and spin.
- **Random number:** 1–10, or 1 up to any number you choose (as high as 1,000,000).
- **Random letter:** A to Z.

### 🎭 Dumb Charades

Act out a word or title without speaking while your team guesses.

- 2–12 players.
- Categories: Bollywood, Hollywood, Cartoons & Characters, Celebrities, Objects & Things, Animals & Nature, 18+ (asks for confirmation), or your own words.
- Choose a difficulty and a timer. The game keeps score for you.

### 🎯 Rolling Dice

Roll one, two or three 3D dice. Handy for board games or settling an argument.

### 🪑 Hot Seat

One player sits in the Hot Seat and answers whatever's thrown at them.

- A random letter is drawn, and whoever's name starts with it takes the seat.
- Choose who asks: everyone, one by one, or just the player next to them.
- Use the built-in questions, add your own, or mix both.

---

## How to play together

- **One device:** open the link on one phone or laptop and pass it around. Best for Who's Most Likely To?, Truth or Dare and Hot Seat.
- **Each on their own device:** everyone opens the same link. Every browser runs its own game, so this suits games like Random Picker or Rolling Dice where one person just needs a result.

There's no online multiplayer: devices don't talk to each other, and nobody needs to join a room.

## Features

- **Works everywhere:** phones, tablets and desktops, portrait or landscape, touch, mouse or keyboard.
- **Light, dark or system theme**, with your own background and accent colours (menu in the top-left corner).
- **Sound:** sound effects (on by default) and light background music (off by default), both in Settings → Sound. Every sound is generated in the page, so nothing extra downloads.
- **Accessible:** screen-reader friendly, keyboard friendly, and animations calm down when your device's reduce-motion setting is on.
- **Fast:** one small page, no ads, no loading screens.

## Privacy

- No account, no login, no sign-up.
- No cookies, no tracking, no analytics.
- Nothing is saved: names, scores and settings stay in that browser tab and disappear when you close it.

## Play offline

Want to play with no internet? Download [`playground.html`](playground.html) from this repo (open it, then **⋯ → Download** on GitHub) and double-click it. It's a single file with everything inside, so it runs in any modern browser with no network.

---

## Project status

All seven games are fully playable in the [**playground**](https://animeshhembram.github.io/Play-with-Friends/playground.html) (`playground.html`), a single self-contained file where games are built and tested first. They are being moved into a React app (`src/`) one by one. The React app currently opens on a minimal, responsive canvas with the appearance menu; the games show there as "coming soon".

| Game                  | Playground  | React app   | React folder                  |
| --------------------- | ----------- | ----------- | ----------------------------- |
| Truth or Dare         | ✅ Playable | Coming soon | `src/games/truth-or-dare`     |
| Never Have I Ever     | ✅ Playable | Coming soon | `src/games/never-have-i-ever` |
| Who's Most Likely To? | ✅ Playable | Coming soon | `src/games/most-likely-to`    |
| Random Picker         | ✅ Playable | Coming soon | `src/games/random-picker`     |
| Dumb Charades         | ✅ Playable | Coming soon | `src/games/dumb-charades`     |
| Rolling Dice          | ✅ Playable | Coming soon | `src/games/rolling-dice`      |
| Hot Seat              | ✅ Playable | Coming soon | `src/games/pick-a-card`\*     |

\* Hot Seat replaced Pick a Card in the playground. The React app still has the `pick-a-card` folder; it will be renamed when Hot Seat moves over.

Player counts in each game's React metadata are provisional and will be confirmed when that game is ported.

---

## For developers

### Live link setup (GitHub Pages)

The play link above is served by GitHub Pages straight from this repo:

1. Repo **Settings → Pages**.
2. **Source:** _Deploy from a branch_. **Branch:** `main`, folder `/ (root)`. Save.
3. After a minute or two, `https://animeshhembram.github.io/Play-with-Friends/playground.html` is live. Every push to `main` updates it.

Link to `playground.html` directly: the root `index.html` is the Vite entry for the React app and only works after a build.

### Technology stack

| Concern       | Choice                                                       |
| ------------- | ------------------------------------------------------------ |
| Playground    | One HTML file: vanilla HTML, CSS and JavaScript, Web Audio   |
| UI framework  | React 19                                                     |
| Language      | TypeScript 6 (strict)                                        |
| Build/dev     | Vite 8                                                       |
| Routing       | React Router 7 (data router, lazy routes)                    |
| State         | React state + pure TypeScript modules                        |
| Styling       | Plain CSS with custom properties; CSS Modules for components |
| Unit tests    | Vitest 5 + Testing Library + jsdom                           |
| Browser tests | Playwright (Chromium)                                        |
| Code quality  | ESLint 10 (typescript-eslint, react-hooks) + Prettier        |
| CI            | GitHub Actions (Ubuntu + Windows)                            |

Runtime dependencies: `react`, `react-dom`, `react-router`. Everything else is dev tooling. The reasons for each choice are in [docs/DECISIONS.md](docs/DECISIONS.md).

### Getting started

Requirements: **Node.js 22.22.2 or newer on the 22 line, or 24.15+** (`.nvmrc` pins 22) and npm. Node 20 is not supported: Vitest 5 and jsdom 31 need Node 22.

```bash
npm install
npm run dev          # http://localhost:5173
```

For the browser smoke tests, install Playwright's Chromium once per machine:

```bash
npx playwright install chromium
```

Optional: copy `.env.example` to `.env.local` to override settings. Only `VITE_`-prefixed variables reach the browser, and everything in them is public, so never put secrets there.

### Scripts

| Command                | What it does                                                 |
| ---------------------- | ------------------------------------------------------------ |
| `npm run dev`          | Start the dev server with hot reload                         |
| `npm run build`        | Type-check, then build for production into `dist/`           |
| `npm run preview`      | Serve the production build locally                           |
| `npm run typecheck`    | TypeScript check only (app, tests, e2e, config)              |
| `npm run lint`         | ESLint, including architecture boundary rules                |
| `npm run format`       | Format everything with Prettier                              |
| `npm run format:check` | Check formatting without changing files                      |
| `npm test`             | Run all unit and integration tests once                      |
| `npm run test:watch`   | Run tests in watch mode                                      |
| `npm run test:e2e`     | Build, then run the browser smoke tests                      |
| `npm run check`        | Typecheck, lint, format check, unit tests, build             |
| `npm run validate`     | `check` plus the browser smoke tests: the full suite CI runs |

### Testing

```bash
npm test             # unit + integration (Vitest, jsdom)
npm run test:e2e     # browser smoke tests (Playwright, real Chromium)
npm run validate     # everything
```

- **Unit tests** live next to the code they test (`*.test.ts`). They cover the platform core: players, sessions, randomization, content packs, the game registry and discovery, and player-count checks, with their edge cases.
- **Integration tests** in `tests/` render the real routes with fixture games: routing, new-tab launch, page titles, unknown routes, error containment, and retrying a game that failed to load. They also check the real game catalogue.
- **Browser smoke tests** in `e2e/` run against the production build. They visit every route, open the launch link in a real new tab, reload deep links, and **fail on any console error or warning**.

### Continuous integration

`.github/workflows/ci.yml` runs on every push to `main` and every pull request, on both Ubuntu and Windows:

1. `npm ci`
2. `npm run check`
3. `npx playwright install --with-deps chromium`
4. `npx playwright test`

That's the same as `npm run validate` locally. If the browser tests fail, the Playwright report is uploaded as a build artifact.

### Directory structure

```
├── playground.html          All seven games in one self-contained file (the live play link)
├── index.html               HTML entry for the React app
├── public/                  Static files served as-is (favicon)
├── src/
│   ├── main.tsx             Bootstraps React, router and error reporting
│   ├── app/                 Application layer: routes, paths, config, registry wiring, error pages
│   ├── landing/             Landing page (placeholder)
│   ├── play/                Gaming experience shell: layout, game selection, game route
│   ├── core/                Platform core: pure TypeScript, no UI
│   │   ├── games/           Game contract, registry, discovery, player-count check
│   │   ├── players/         Player list management
│   │   ├── session/         Session lifecycle
│   │   ├── random/          RNG sources, pick/shuffle, no-repeat pool, dice, cards
│   │   ├── content/         Content pack contract, validation, locale selection
│   │   └── lib/             Result type, id generation
│   ├── shared/              Reusable UI (ErrorBoundary, LaunchLink, LoadingMessage) and helpers
│   ├── games/               One folder per game, discovered automatically
│   │   └── <game-id>/index.ts
│   └── styles/              Global CSS
├── tests/                   App-level integration tests and test setup
├── e2e/                     Playwright browser smoke tests
├── .github/workflows/       CI
└── docs/                    Architecture and decision records
```

### Adding a game to the React app (short version)

1. Create `src/games/<game-id>/index.ts` that does `export default defineGame({ meta: {...} })`. The folder name must match `meta.id`. Keep this file metadata-only (lint enforces it).
2. When the game has an entry component, add `load: () => import('./MyGame')`.

That's it. The registry finds the folder automatically, and the game appears on the selection screen and at `/play/<game-id>`. See [CONTRIBUTING.md](CONTRIBUTING.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#adding-a-game).

### Deploying the React app (Cloudflare Pages)

`npm run build` produces a static site in `dist/`.

| Cloudflare Pages setting | Value                              |
| ------------------------ | ---------------------------------- |
| Build command            | `npm run build`                    |
| Build output directory   | `dist`                             |
| Node version             | 22 (`NODE_VERSION=22` or `.nvmrc`) |

**Deep links need no configuration.** When the output has no top-level `404.html`, Cloudflare Pages treats the project as a single-page app and serves `index.html` for any path that isn't a file. That makes links like `/play/rolling-dice` work. Do **not** add a `_redirects` rule like `/* /index.html 200`: Cloudflare rejects it as an infinite loop. Don't add a `404.html` either, because that turns the SPA behaviour off.

### Development workflow

- Keep the `main` branch stable.
- Build new features on dedicated feature branches.
- Run the relevant tests before opening a pull request.
- Submit changes through pull requests targeting `main`.
- Keep game-specific logic isolated within its respective game module.

### Documentation

- [CONTRIBUTING.md](CONTRIBUTING.md): workflow, conventions, adding a game
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): layers, game module contract, platform core, routing, error handling
- [docs/DECISIONS.md](docs/DECISIONS.md): technology and architecture decisions, with reasoning

---

## License

All rights reserved. This repository is not licensed for reuse.
