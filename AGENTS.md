# Obol: agent primer

A Paseo plugin that runs more than one subscription behind the same provider, switches which one the agents
use without restarting the daemon, and shows what they consume. `README.md` explains how the swap works.

This file stands alone. Codex and Antigravity load no primer from the folders above this
repository, so nothing here relies on one. `CLAUDE.md` holds `@AGENTS.md`: edit this file only.

## Before a change

- There is no CI. Before a commit run `npm run typecheck` and `npm test` (Vitest), and the audit that `README.md` gives for `client/`, which must come back empty.
- `package-lock.json` is the tracked lockfile: install with `npm ci`.
- Branch off `main` before the first edit. A change lands through a pull request on `broomva/obol`; do not push to `main`.

## What the files here do not say

- An account here is a credential store, selected through `CLAUDE_CONFIG_DIR` or `CODEX_HOME`. Never read, print, log or copy a credential from one. The one copy between stores is the conversation mirror in `server/history.ts`; do not widen it to anything else in a store.
- The swap depends on Paseo calling the `agent.session_open` hook on create, resume, refresh and import. A change that assumes the hook runs once per agent breaks it.

## Boundaries

- This repository is public. Keep credentials, client or personal data, and text from a private repository out of its files, commit messages and pull requests.
- Owner: Broomva. Work is tracked as a ticket in the Broomva team in Linear; name the ticket in the branch and in the pull request.
