# Multi-Tenant IMS - Angular Frontend

An Angular frontend for a flexible, multi-tenant inventory system.
It will let each company manage products, stock, and warehouses, with reminders and email planned.

## Project Structure

`src/main.ts` bootstraps Angular. Organize `src/app/` by responsibility:

- `core/`: application-wide singleton services, guards, and interceptors.
- `shared/`: reusable components, directives, and pipes without domain-specific logic.
- `features/`: views and logic for each domain, such as `inventory/`, `warehouses/`, and `reminders/`.

Keep each component's files together (`product-card.ts`, `.html`, `.css`, and `.spec.ts`). Use `src/styles.css` for global styles and `public/` for static assets. Application routes and configuration live in `src/app/app.routes.ts` and `src/app/app.config.ts`.

## Tenants and Sample Data

The design assumes one account per tenant, identified after sign-in and by its own route. Views and sample data should make tenant ownership clear; never reuse one tenant's state for another. Centralize sample data in dedicated feature files instead of scattering hardcoded arrays or values across components. Avoid repeated logic and code that does not support a visible user flow.

## Memory

- Read `MEMORY.md` before starting work to understand the current project state and past decisions.
- Always update `MEMORY.md` when finishing any task. Record the current state, important decisions and their reasons, and mistakes to avoid; summarize unchanged sections instead of adding filler.
- Keep it brief (about 50 lines maximum); summarize or remove details that no longer help.
- If a decision becomes a lasting rule, propose moving it to `AGENTS.md` instead of keeping it in memory.
- Never store secrets, tokens, or personal data in `MEMORY.md`.

## Style and Commands

Use Tailwind CSS for most styling; use component CSS and `src/styles.css` where Tailwind does not express the design clearly. Follow `.editorconfig` (two spaces, UTF-8, final newline) and `.prettierrc` (single quotes, 100-character print width). Keep TypeScript compatible with `tsconfig.json`.

- `npm ci`: install dependencies from the lockfile.
- `npm start`: start the local server at `http://localhost:4200/`.
- `npm run build`: create a production build in `dist/`.
- `npm test`: run unit tests with Vitest.
- `npx prettier --check .`: check formatting.

## Tests and Contributions

Place `*.spec.ts` tests beside the code they cover; use Angular `TestBed` where appropriate. Test new navigation and visible behavior. No coverage threshold, linter, or end-to-end test runner is configured. Run tests and a build before submitting changes. The current commit history uses messages such as `feat: ...`; follow an imperative `type: summary` format. In each PR, explain the change and verification, and include screenshots for visual changes.
