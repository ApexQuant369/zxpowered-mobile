# Development Guide

## Folder conventions

- `src/app` — Expo Router routes only. Mirrors the URL/navigation structure. Route groups in parentheses (e.g. `(auth)`, `(tabs)`) organize navigation without affecting the URL.
- `src/features/<domain>` — everything specific to one business domain.
- `src/components` — cross-feature, reusable UI primitives only.
- `src/services` — API client, storage, notifications, and other infrastructure integrations.
- `src/stores`, `src/hooks`, `src/utils`, `src/types`, `src/config`, `src/theme` — shared, feature-agnostic code.

See `docs/architecture.md` for the full dependency-direction rules.

## Naming conventions

- Files: `kebab-case` (e.g. `themed-text.tsx`, `use-color-scheme.ts`).
- Components: `PascalCase` export names.
- Hooks: `useCamelCase`, filename `use-kebab-case.ts`.
- Types/interfaces: `PascalCase`, colocated in `src/types` when shared, or alongside the owning feature when local.

## Route files stay thin

- A file in `src/app` should only: define layout/navigation options, and compose components from `src/features` or `src/components`.
- No `fetch`/API calls directly inside a screen component in `src/app`. Data access goes through `src/services`, called from a feature hook or feature logic layer.
- No inline business logic (pricing, entitlement, license checks) in route files.

## Secrets

- No production secrets, API keys, or credentials committed to source.
- Environment-specific values are read from `EXPO_PUBLIC_*` env vars (see `.env.example`); real values live in an untracked local `.env` or in the build/CI environment.

## Before closing a phase

- `npm run lint` must pass with 0 errors.
- `npx tsc --noEmit` must pass with 0 errors.
- No unresolved TODOs describing unfinished required behavior for that phase.
