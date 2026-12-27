# LeadFlow — Lead Follow-Up Workspace

A full-stack TypeScript workspace for sales-lead follow-up, with a React client, an Express server, end-to-end tests (including encrypted-backup flows), and a full user guide.

## What's inside

- `client/` — the React front end.
- `server/` — the API server.
- `shared/` — shared constants and types.
- `e2e/` — Playwright specs: `backup-import.spec.ts`, `encrypted-backup.spec.ts`.
- `LEADFLOW_USER_GUIDE.md` — the complete user guide.
- `ideas.md` — product notes; `.github/workflows/` — CI.

## Tech

TypeScript, React, Vite, Express, Drizzle ORM, Playwright, pnpm.

## Run

```sh
pnpm install
pnpm dev
```

## Status

Functional development build with a user guide and e2e coverage of the backup features.
