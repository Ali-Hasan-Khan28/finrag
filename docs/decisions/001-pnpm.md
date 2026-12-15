# 001: Use pnpm as the frontend package manager

- Date: 2026-12-15
- Status: Accepted

## Decision
Use pnpm for apps/web. No npm or yarn commands in this repo.

## Reasons
- Disk: each package is stored once in a content-addressable store and linked into projects.
- No duplicates: a package is not downloaded again for every project.
- Speed: installs are much faster because stored packages are linked, not downloaded.
- Strict node_modules: code can only import packages listed in package.json,
  which catches phantom dependencies early.
- Security: from pnpm 10, dependency install scripts do not run by default,
  which reduces supply-chain attack risk.

## Alternatives considered
- npm: ships with Node, but hoists everything and runs install scripts by default.
- yarn: popular, but no clear advantage over pnpm for a new project.

## When we would revisit
If a required tool or deployment platform does not support pnpm.
