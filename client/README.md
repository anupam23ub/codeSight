# CodeSight — Web Client

The CodeSight frontend is a Next.js application for connecting GitHub repositories and exploring indexed codebases through an AI-assisted chat interface.

## Stack

- Next.js 16 and React 19
- TypeScript
- TanStack Query
- Tailwind CSS

## Requirements

- Node.js version compatible with the installed Next.js release
- npm
- A running CodeSight backend

## Run locally

From this directory:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Quality checks

```bash
npm run lint
npm run build
```

## Code organization

The `app/`, `components/`, `hooks/`, and `lib/` directories contain application routes, UI components, reusable hooks, and client-side utilities. Keep API credentials and other secrets outside committed source files.

For backend setup, database configuration, and the system architecture, see the [root README](../README.md).
