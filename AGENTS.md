# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

HiveBoard is a workforce/project management platform consisting of three sub-projects:

| Sub-project | Stack | Dev port | Dev command |
|---|---|---|---|
| `hive-board-Api` | Express.js + TypeScript + Drizzle ORM + PostgreSQL | 3000 | `npm run dev` |
| `hive-board-dashboard` | Next.js 14 + React 18 + Tailwind + GlueStack UI | 3001 (use `--port 3001`) | `npm run dev -- --port 3001` |
| `HiveBoard` | React Native / Expo 52 (mobile) | N/A | Optional; requires simulator |

### Prerequisites

- **PostgreSQL** must be running. Start it with `sudo pg_ctlcluster 16 main start`.
- The API needs a `.env` file at `hive-board-Api/.env` with `DATABASE_URL=postgresql://hiveboard:hiveboard@localhost:5432/hiveboard`.
- The dashboard needs a `.env.local` file at `hive-board-dashboard/.env.local` with `NEXT_PUBLIC_API_URL=http://localhost:3000`.

### Running services

1. Start PostgreSQL: `sudo pg_ctlcluster 16 main start`
2. Start API: `cd hive-board-Api && npm run dev` (port 3000)
3. Start Dashboard: `cd hive-board-dashboard && npm run dev -- --port 3001` (must use port 3001 to avoid conflict with API)
4. Run migrations (if needed): `cd hive-board-Api && npm run db:migrate`

### Gotchas

- **Port conflict**: Both API and dashboard default to port 3000. Always start the dashboard with `--port 3001`.
- **Login endpoint bug**: The `loginSchema` in `src/db/usersSchema.ts` uses `.pick({email: true, password: true})` but the actual schema keys are `user_email` and `user_password`. This results in an empty validation schema and `req.cleanBody` being `{}`, so login always fails with "Authentication failed". Registration works correctly.
- **Missing `@/config` module**: Some dashboard files import `API_URL` from `@/config`, but this module doesn't exist. The `src/api/auth.ts` and `src/api/products.ts` files read `process.env.NEXT_PUBLIC_API_URL` directly instead. This causes `next build` to fail on prerendering the products page.
- **TypeScript errors**: The API has pre-existing TS errors (especially in `taskController.ts`). The dev script uses `tsx` which skips type checking, so the server runs fine.
- **ESLint**: Only the dashboard has lint configured (`npm run lint`). Pre-existing lint errors exist in GlueStack UI component wrappers.
- **No automated tests**: Neither sub-project has automated test suites configured.
- **drizzle.config.ts typo**: References `projectFilesSechema.ts` but the actual file is `projectFilesSchema.ts`. Migrations still work because the SQL migration files in `drizzle/` are already generated.
