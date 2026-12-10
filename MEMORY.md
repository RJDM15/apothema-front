# Multi-Tenant IMS - Angular Frontend

Project memory across sessions. Keep this file to about 50 lines; summarize or remove stale details.

## Current Status

- The repository is an Angular frontend with Tailwind CSS and a starter app. No inventory features have been implemented yet.
- `AGENTS.md` defines contributor guidance, and this file records cross-session project decisions.
- This phase prioritizes visual design, project structure, and understandable user flows over working integrations.
- There is no backend, persistence, authentication implementation, or defined role system.
- The starter `App` title test currently fails because it expects an `h1` with "Hello…" that the app does not render; the production build succeeds.

## Decisions

- The product is a flexible inventory manager: companies should be able to manage their own products and stock without a fixed product catalog.
- Plan UI flows for adding, viewing, editing, and deleting products, plus warehouse information, reminders, and email features. These are visual flows for now.
- Each tenant will have one account and its own route after sign-in. Keep tenant context visible in designs so ownership is clear.
- Organize Angular code by `core/`, `shared/`, and domain folders under `features/` to separate global services, reusable UI, and feature logic.
- Use Tailwind CSS for most styling; reserve component and global CSS for cases it does not express clearly.

## Lessons and Mistakes to Avoid

- Do not imply that sample changes persist, reminders run, or emails are sent before those capabilities exist.
- Do not create fake authentication or assume role permissions while backend and roles remain undefined.
- Keep sample data in dedicated feature files; avoid scattered hardcoded arrays, repeated logic, and unnecessary code.
- Do not reuse sample state across tenants.

## Next Steps

- Establish the visual system and feature layout for inventory and warehouse management.
- Design tenant-aware navigation and the product management flows using clearly labeled sample data.
- Add visual entry points for reminders and email; define real behavior when backend requirements are available.
