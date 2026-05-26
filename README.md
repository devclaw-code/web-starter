# web-starter

Opinionated starter for shipping web apps fast.

## Stack

- **Next.js 16** (App Router, Turbopack)
- **React 19**
- **TypeScript** (strict)
- **Tailwind CSS v4**
- **Biome** for lint + format (one tool, no ESLint/Prettier zoo)
- **pnpm**

## Scripts

```bash
pnpm dev         # start dev server (turbopack)
pnpm build       # production build
pnpm start       # serve production build
pnpm typecheck   # tsc --noEmit
pnpm lint        # biome lint
pnpm format      # biome format --write
pnpm check       # biome check --write (lint + format + import sort)
```

## Setup

```bash
pnpm install
pnpm dev
```

Open http://localhost:3000.

## Conventions

- TypeScript strict, no `any`
- Path alias `@/*` → `src/*`
- Server components by default; mark client with `"use client"` only when needed
- Tailwind for styling; co-locate component styles via utility classes
- Run `pnpm check && pnpm typecheck && pnpm build` before pushing

## License

MIT
