# CodeWash — Level Up RPG

[![CI](https://github.com/seanmesman/codewash/actions/workflows/ci.yml/badge.svg)](https://github.com/seanmesman/codewash/actions/workflows/ci.yml)

Takeover of an existing educational game for children (reading, writing, maths, memory, patterns, tidying), built with React 19 and packaged for Windows with Electron: we made a legacy codebase safe to change, then shipped new features on top of it.

![Title screen](CodeWashGame/screenshots/image1.png)

![Maths battle](CodeWashGame/screenshots/image6.png)

## Features

- Six skill mini-games with levels, XP, badges and several save profiles
- Trivia mini-game using Open Trivia DB, with an offline question set
- English and Spanish interface, extensible through dictionary files
- In-game bug report form with optional screenshots and diagnostics
- Windows desktop build with Electron, plus a browser version

## What changed during the takeover

| Before (received code) | After (delivered) |
|---|---|
| 43 tests, 16.6 % line coverage, coverage check failing | 371 Vitest tests, ~99 % line coverage |
| Packaging workflow in a folder GitHub ignored, no quality checks | Quality gate on every pull request: ESLint, Prettier, coverage thresholds, build |
| Monolithic `App.jsx` | 576 lines, split into hooks, views and context |
| 36 `npm audit` vulnerabilities | 0 (Electron 39 → 45.5) |
| One feature note | 14 ADRs, technical-debt register, architecture overview, runbook, changelog |

## Tech stack

React 19 · Vite · Tailwind CSS · Electron · Vitest · Testing Library · ESLint · Prettier · GitHub Actions

## Run locally

Requirements: Node.js ≥ 22.12 and npm ≥ 11.4.

```bash
git clone https://github.com/seanmesman/codewash.git
cd codewash/CodeWashGame
npm ci
npm run dev             # browser version on http://localhost:5173
npm run electron:dev    # desktop version
```

## Tests and CI

```bash
npm run test:coverage   # full test suite with coverage thresholds (same command as CI)
npm run lint
npm run format:check
```

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs lint, format check, tests with coverage and build on every pull request; `main` is protected and requires it to pass. [`build-exe.yml`](.github/workflows/build-exe.yml) builds the Windows executable.

## My part

Two-person Epitech project with Valentin Fontaine. I set up the safety net and the delivery pipeline:

- Vitest with characterization tests of the game rules and of the `localStorage` saves, plus jsdom and Testing Library for component tests
- The pull-request quality gate (lint, Prettier, coverage thresholds, build) and the Prettier setup
- The technical-debt register: provenance, baseline metrics and new debt items
- Fixes: subtractions with a negative answer, backup of unreadable save files; dead-code removal and the language button
- Handover docs: README, changelog, architecture overview and runbook

Valentin led the large refactors (App, mini-games, storage), the bug-report feature, Trivia, the Spanish translation, the performance work and the ADRs.

## Documentation

- [Full handover guide (French)](docs/HANDOVER.md): setup details, bug-report configuration, CI rules, contributing
- [Architecture](docs/ARCHITECTURE.md) · [Technical debt](docs/DEBT.md) · [ADRs](docs/adr/) · [Changelog](CHANGELOG.md) · [Performance](docs/PERFORMANCE.md) · [Runbook](docs/RUNBOOK.md)
