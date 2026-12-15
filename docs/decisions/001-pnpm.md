# 001: Use pnpm as the frontend package manager

- Date: 2026-12-15
- Status: Accepted

## Decision
Use pnpm for apps/web. No npm or yarn commands in this repo.

## Reasons
- Disk Packages content addressable hotey hain.
- You wont have to create a separate npm Packages everytime. 
- Installation are much faster.
- Disk: packages live once in a content-addressable store and are hard-linked
  into node_modules, so repeated installs use far less space.
- Speed: packages already in the store are linked, not downloaded again.
- Strict node_modules: code can only import packages declared in package.json,
  which catches phantom dependencies early.
- Security: from pnpm 10, dependency install scripts do not run by default,
  which reduces supply-chain attack risk.
- Monorepo: workspaces support fits apps/web + apps/api.

## Alternatives considered
- npm: ships with Node, but hoists everything and runs install scripts by default.
- yarn: popular, but no clear advantage over pnpm for a new project.

## When we would revisit
If a required tool or deployment platform does not support pnpm.