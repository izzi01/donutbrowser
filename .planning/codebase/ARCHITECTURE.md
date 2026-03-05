# Architecture

**Analysis Date:** 2026-03-05

## Pattern Overview

**Overall:** Tauri desktop application with Next.js (App Router) frontend, Rust backend services, and optional NestJS sync server. UI is client-rendered and communicates with Rust via Tauri commands + event bus.

**Key Characteristics:**
- Next.js `src/app` entrypoint uses client-side React for all screens (`"use client"`).
- Rust core in `src-tauri/src/lib.rs` registers and exposes commands; frontend calls via `@tauri-apps/api` `invoke()`.
- Event-driven updates use Tauri event bus from backend (`src-tauri/src/events/mod.rs`) to frontend hooks (`src/hooks/*`).

## Layers

**Frontend UI (Next.js + React):**
- Purpose: UI rendering, dialogs, tables, and browser profile workflows.
- Location: `src/app`, `src/components`, `src/hooks`, `src/styles`.
- Contains: App Router layout/page (`src/app/layout.tsx`, `src/app/page.tsx`), UI components (`src/components/*.tsx`), hooks for backend events (`src/hooks/*.ts[x]`).
- Depends on: Tauri APIs (`@tauri-apps/api`), shared types (`src/types.ts`), utilities (`src/lib/*`).
- Used by: Tauri webview in desktop app.

**Frontend Domain Hooks:**
- Purpose: Manage backend-driven state via invoke + events (profiles, groups, proxies, VPN).
- Location: `src/hooks/*`.
- Contains: event subscriptions + state management (e.g., `src/hooks/use-profile-events.ts`).
- Depends on: Tauri `invoke`/`listen` and shared types `src/types.ts`.
- Used by: UI components and `src/app/page.tsx`.

**Rust Core (Tauri backend):**
- Purpose: Core services (profiles, proxies, sync, VPN, browser management) and Tauri command handlers.
- Location: `src-tauri/src/*.rs`.
- Contains: modules for profile management (`src-tauri/src/profile/manager.rs`), browser control, proxy, sync, VPN, updates, etc. Command wiring in `src-tauri/src/lib.rs`.
- Depends on: internal modules + Tauri runtime and plugin APIs.
- Used by: Frontend via Tauri commands and event bus.

**Daemon & Background Services:**
- Purpose: Optional background services (tray, daemon events, background tasks).
- Location: `src-tauri/src/daemon/*`, `src-tauri/src/daemon_client.rs`, `src-tauri/src/daemon_ws.rs`.
- Contains: daemon services (`src-tauri/src/daemon/services.rs`), tray integration (`src-tauri/src/daemon/tray.rs`), autostart handling (`src-tauri/src/daemon/autostart.rs`).
- Depends on: event emitter (`src-tauri/src/events/mod.rs`).
- Used by: Desktop app runtime, system integrations.

**Sync Server (optional):**
- Purpose: Self-hosted sync API for profiles/proxies/groups.
- Location: `donut-sync/src/*`.
- Contains: NestJS bootstrap (`donut-sync/src/main.ts`), modules/controllers (`donut-sync/src/sync/*`).
- Depends on: NestJS + S3/MinIO (`donut-sync/src/sync/sync.service.ts`).
- Used by: Desktop app sync configuration (`src/app/page.tsx` invokes `get_sync_settings`).

## Data Flow

**Frontend action -> backend command -> frontend updates:**
1. UI triggers `invoke()` from `src/app/page.tsx` or components (e.g., `src/components/profile-data-table.tsx`).
2. Tauri command handlers in `src-tauri/src/lib.rs` call service modules (e.g., profile management in `src-tauri/src/profile/manager.rs`).
3. Backend emits events via `events::emit` (`src-tauri/src/events/mod.rs`).
4. Frontend hooks (`src/hooks/use-profile-events.ts`) listen with `@tauri-apps/api/event` and update state.

**Profile list refresh flow:**
1. UI mounts `useProfileEvents()` in `src/app/page.tsx`.
2. Hook calls `invoke("list_browser_profiles")` (`src/hooks/use-profile-events.ts`).
3. Backend command delegates to profile manager (`src-tauri/src/profile/manager.rs`).
4. Backend emits `profiles-changed` event (`src-tauri/src/events/mod.rs`).
5. Hook listens for `profiles-changed` and reloads profiles.

**Sync server (self-hosted):**
1. Desktop app reads sync settings (`invoke("get_sync_settings")` in `src/app/page.tsx`).
2. Sync server exposes REST endpoints (`donut-sync/src/sync/sync.controller.ts`).
3. `SyncService` uses S3-compatible storage for objects (`donut-sync/src/sync/sync.service.ts`).

**State Management:**
- React local state + custom hooks; no global store library detected.
- Tauri event bus is the main cross-layer state sync mechanism.

## Key Abstractions

**Event Emitter Abstraction:**
- Purpose: Unified event emission for GUI vs daemon.
- Examples: `src-tauri/src/events/mod.rs` (`EventEmitter`, `TauriEmitter`, `DaemonEmitter`, `emit`).
- Pattern: Strategy via trait + global emitter for runtime selection.

**Profile Management:**
- Purpose: CRUD + lifecycle for browser profiles.
- Examples: `src-tauri/src/profile/manager.rs`, `src-tauri/src/profile/types.rs`.
- Pattern: Singleton manager (`ProfileManager::instance()`), command functions in `src-tauri/src/lib.rs` call manager methods.

**Hooks as Domain Gateways:**
- Purpose: encapsulate invoke/listen flows for domains (profiles, proxies, groups, VPN).
- Examples: `src/hooks/use-profile-events.ts`, `src/hooks/use-proxy-events.ts`, `src/hooks/use-group-events.ts`.
- Pattern: `useEffect` to register `listen` + `invoke` data refresh.

## Entry Points

**Frontend App Router:**
- Location: `src/app/layout.tsx`, `src/app/page.tsx`.
- Triggers: Next.js App Router + Tauri webview load.
- Responsibilities: providers, global styles, main UI composition.

**Tauri Runtime:**
- Location: `src-tauri/src/main.rs` and `src-tauri/src/lib.rs`.
- Triggers: Desktop app startup.
- Responsibilities: configure Tauri, register commands, set up event emitter, orchestrate backend services.

**Daemon runtime:**
- Location: `src-tauri/src/bin/donut_daemon.rs` (binary), `src-tauri/src/daemon/*`.
- Triggers: autostart/system tray or background run.
- Responsibilities: background services, tray management, event broadcasting.

**Sync Server:**
- Location: `donut-sync/src/main.ts`.
- Triggers: Node runtime (self-hosted sync service).
- Responsibilities: start NestJS API, validate env, serve sync endpoints.

## Error Handling

**Strategy:** Errors returned as `Result` in Rust commands or propagated to frontend via failed `invoke()`.

**Patterns:**
- Rust uses `Result<T, String>` or boxed errors in service layers (`src-tauri/src/profile/manager.rs`).
- Frontend hooks catch errors and set local error state (`src/hooks/use-profile-events.ts`).

## Cross-Cutting Concerns

**Logging:** `log` crate in Rust, `setupLogging()` called in `src/app/layout.tsx`, event logs in backend modules.
**Validation:** Rust managers enforce constraints (e.g., profile name uniqueness in `src-tauri/src/profile/manager.rs`).
**Authentication:** Sync service auth guard in `donut-sync/src/auth/auth.guard.ts` (module wired in `donut-sync/src/sync/sync.module.ts`).

---

*Architecture analysis: 2026-03-05*
