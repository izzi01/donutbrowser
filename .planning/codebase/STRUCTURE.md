# Codebase Structure

**Analysis Date:** 2026-03-05

## Directory Layout

```
[project-root]/
├── src/                     # Next.js frontend (App Router)
├── src-tauri/               # Tauri Rust backend + binaries
├── donut-sync/              # NestJS sync server (self-hosted)
├── public/                  # Static frontend assets
├── assets/                  # Marketing/branding assets
├── scripts/                 # Node scripts (build/test helpers)
├── docs/                    # Documentation
├── src-tauri/tests/         # Rust integration tests
├── src-tauri/src/vpn/        # VPN submodule
└── src-tauri/src/camoufox/   # Camoufox integration
```

## Directory Purposes

**src/**
- Purpose: Frontend UI and client logic.
- Contains: App Router entrypoints (`src/app/layout.tsx`, `src/app/page.tsx`), UI components (`src/components/*.tsx`), hooks (`src/hooks/*.ts[x]`), utilities (`src/lib/*`), i18n (`src/i18n/*`).
- Key files: `src/types.ts`, `src/styles/globals.css`.

**src-tauri/**
- Purpose: Rust backend for Tauri, core services, and daemon.
- Contains: Backend modules in `src-tauri/src/*`, binaries in `src-tauri/src/bin/*`, config in `src-tauri/tauri.conf.json`.
- Key files: `src-tauri/src/lib.rs`, `src-tauri/src/main.rs`.

**donut-sync/**
- Purpose: Optional self-hosted sync API (NestJS).
- Contains: `donut-sync/src/main.ts`, `donut-sync/src/sync/*`, `donut-sync/src/auth/*`.
- Key files: `donut-sync/src/app.module.ts`, `donut-sync/src/sync/sync.controller.ts`.

**public/**
- Purpose: Next.js public assets (served at root).
- Contains: static assets referenced by frontend.

**scripts/**
- Purpose: build/test helper scripts.
- Contains: e.g., `scripts/sync-test-harness.mjs` referenced in `package.json`.

## Key File Locations

**Entry Points:**
- `src/app/layout.tsx`: UI shell/providers, global styles, logging.
- `src/app/page.tsx`: Main UI screen.
- `src-tauri/src/main.rs`: Tauri executable entry point.
- `src-tauri/src/lib.rs`: Tauri command registry + backend wiring.
- `donut-sync/src/main.ts`: Sync server bootstrap.

**Configuration:**
- `next.config.ts`: Next.js configuration.
- `src-tauri/tauri.conf.json`: Tauri app config + build integration.
- `tsconfig.json`: TypeScript configuration.
- `tailwind.config.js`, `postcss.config.mjs`: CSS tooling.
- `package.json`: scripts and JS deps.

**Core Logic:**
- `src/components/*`: UI dialogs, tables, widgets.
- `src/hooks/*`: domain hooks for backend event handling.
- `src/lib/*`: shared helpers (logging, utils, theme, toast).
- `src-tauri/src/profile/*`: profile domain logic.
- `src-tauri/src/proxy_*`: proxy domain logic.
- `src-tauri/src/vpn/*`: VPN domain logic.
- `src-tauri/src/sync/*`: sync engine (client) for desktop app.

**Testing:**
- `src-tauri/tests/*`: Rust tests for proxy/sync/vpn.
- `donut-sync/src/*.spec.ts`: NestJS tests (e.g., `donut-sync/src/app.controller.spec.ts`).

## Naming Conventions

**Files:**
- React components use kebab-case filenames (e.g., `src/components/profile-data-table.tsx`).
- Hooks use `use-*.ts[x]` (e.g., `src/hooks/use-profile-events.ts`).
- Rust modules use snake_case (e.g., `src-tauri/src/profile/manager.rs`).

**Directories:**
- Feature grouping via domain folders (`src/components/ui`, `src-tauri/src/vpn`, `donut-sync/src/sync`).

## Where to Add New Code

**New Feature:**
- Primary UI: `src/components/` and `src/app/page.tsx`.
- State/event handling: `src/hooks/`.
- Backend commands: `src-tauri/src/lib.rs` + domain module in `src-tauri/src/*`.

**New Component/Module:**
- UI component: `src/components/<feature>.tsx` (or `src/components/ui/<primitive>.tsx`).
- Backend module: `src-tauri/src/<domain>.rs` or nested folder `src-tauri/src/<domain>/`.

**Utilities:**
- Shared frontend helpers: `src/lib/*.ts`.
- Shared types: `src/types.ts`.

## Special Directories

**src/components/ui/**
- Purpose: Reusable UI primitives and design system wrappers.
- Generated: No.
- Committed: Yes.

**src-tauri/src/bin/**
- Purpose: Rust binaries for daemon/proxy (`donut_daemon.rs`, `proxy_server.rs`).
- Generated: No.
- Committed: Yes.

**src-tauri/src/camoufox/**
- Purpose: Camoufox-specific integration, data, and fingerprinting.
- Generated: Partially (includes data files like `src-tauri/src/camoufox/data/*`).
- Committed: Yes.

---

*Structure analysis: 2026-03-05*
