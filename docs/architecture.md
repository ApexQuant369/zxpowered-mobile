# Architecture

## Layer responsibilities

- `src/app` — routing only. Expo Router file-based routes. Screens here stay thin: layout, navigation, and composition of feature components. No business logic, no direct network calls.
- `src/features` — feature ownership. Each feature folder (`auth`, `dashboard`, `bot`, `analytics`, `billing`, `referral`, `vps`, `notifications`, `profile`) owns its client-side business-facing logic: screens' supporting components, hooks, and feature-scoped state for that domain.
- `src/components` — globally reusable UI only (buttons, inputs, layout primitives, feedback states). Nothing feature-specific belongs here — if a component only makes sense for one feature, it lives in that feature's folder instead.
- `src/services` — infrastructure and shared integrations: API client, storage, notifications transport. Services are thin wrappers around external systems, not business rule holders.
- `src/stores`, `src/hooks`, `src/utils`, `src/types`, `src/config`, `src/theme` — cross-cutting shared concerns used by multiple features.

## Backend authority

- The backend is the single source of truth. The mobile app never accesses a database directly and never embeds database credentials or connection logic.
- All state mutation (auth, billing, referral, VPS provisioning, bot control) goes through backend APIs. The app renders and requests — it does not decide.
- Payment, referral, and license business rules (pricing, entitlement checks, commission calculation, license validation) are owned by the backend. Feature modules must not duplicate or re-implement these rules client-side; they only display data and call the corresponding API.

## Dependency direction

```
app  →  features  →  services  →  (external: API, storage, notifications)
              ↓
        components / hooks / stores / utils / types / theme / config
```

- `app` may depend on `features` and shared layers, never the other way around.
- `features` may depend on `services` and shared layers, never on `app`.
- `services` may depend on shared layers (`types`, `config`) only — never on `features` or `app`.
- Shared layers (`components`, `hooks`, `stores`, `utils`, `types`, `theme`, `config`) must not depend on `features` or `app`.

## Avoiding circular imports

- A lower layer never imports from a higher layer (see direction above).
- Two features never import from each other directly. Cross-feature data flows through `services` or shared `stores`/`types`.
- If two features need to share logic, extract the shared piece into `components`, `hooks`, `utils`, or `services` — do not have one feature reach into another feature's folder.
