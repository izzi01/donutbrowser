# Codebase Concerns

**Analysis Date:** 2026-03-05

## Tech Debt

**Monolithic UI components:**
- Issue: Very large React components and dialogs make UI changes risky and slow to review.
- Files: `src/components/profile-data-table.tsx`, `src/components/create-profile-dialog.tsx`, `src/components/settings-dialog.tsx`, `src/components/shared-camoufox-config-form.tsx`, `src/app/page.tsx`
- Impact: Hard to isolate regressions, slow rendering updates, and difficult test coverage.
- Fix approach: Split into smaller subcomponents and hooks; move table rows, sections, and dialogs into dedicated files with focused props.

**Large hooks with mixed responsibilities:**
- Issue: Hooks combine networking, state, and UI orchestration in long files.
- Files: `src/hooks/use-version-updater.ts`, `src/hooks/use-browser-download.ts`
- Impact: Hard to reason about side effects; increases regression risk on updates.
- Fix approach: Extract API calls and long-running tasks into service helpers; isolate state machine logic into smaller hooks.

**Lint/a11y suppressions:**
- Issue: Explicit lint suppressions and TODOs indicate unresolved type/accessibility debt.
- Files: `src/components/custom-toast.tsx`, `src/components/multiple-selector.tsx`, `src/hooks/use-controlled-state.tsx`, `src/components/ui/chart.tsx`
- Impact: Accessibility regressions and weak typing (e.g., `any` usage).
- Fix approach: Replace `any` types with explicit unions, remove `biome-ignore`/`eslint-disable` blocks after implementing keyboard handlers and accessibility attributes.

**Daemon mode TODOs:**
- Issue: Daemon services start in minimal mode without API server due to AppHandle dependency.
- Files: `src-tauri/src/daemon/services.rs`
- Impact: Daemon-only mode is limited, complicating headless deployments.
- Fix approach: Refactor API server to decouple from `tauri::AppHandle`, or provide a daemon-specific server entrypoint.

**Auto-updater registry TODO:**
- Issue: Auto-updater still uses static registry checks rather than the registry instance.
- Files: `src-tauri/src/auto_updater.rs`
- Impact: Potential stale state or inconsistent registry behavior.
- Fix approach: Inject `DownloadedBrowsersRegistry::instance()` and replace static calls.

## Known Bugs

**Not detected in source review.**

## Security Considerations

**Permissive CORS on local API server:**
- Risk: `CorsLayer::permissive()` allows any origin to reach API endpoints if a token is leaked.
- Files: `src-tauri/src/api_server.rs`
- Current mitigation: Bearer token auth middleware.
- Recommendations: Restrict CORS to `tauri://localhost` and `http://127.0.0.1:*` with explicit origin allowlist.

**WebSocket events are unauthenticated:**
- Risk: `/ws/events` route does not enforce auth; if port is exposed, third parties can subscribe to daemon events.
- Files: `src-tauri/src/api_server.rs`, `src-tauri/src/daemon_ws.rs`
- Current mitigation: Server binds to `127.0.0.1`.
- Recommendations: Add token-based auth to WS routes or require a one-time session token negotiated by the GUI.

**Vault password compiled into binary:**
- Risk: `env!("DONUT_BROWSER_VAULT_PASSWORD")` is a compile-time secret; if the build environment is compromised, encrypted token files can be decrypted.
- Files: `src-tauri/src/settings_manager.rs`, `src-tauri/src/cloud_auth.rs`, `src-tauri/src/sync/encryption.rs`
- Current mitigation: AES-GCM with Argon2-derived key.
- Recommendations: Use OS keychain/credential store or runtime-provided secrets instead of compile-time env values.

## Performance Bottlenecks

**Full profile manifest scan on sync:**
- Problem: Sync builds manifests by walking entire profile directories and hashing every file.
- Files: `src-tauri/src/sync/engine.rs`
- Cause: `generate_manifest` scans all files for every sync cycle.
- Improvement path: Cache file hashes more aggressively, skip unchanged directories, or add incremental scanning to avoid O(N) walks on large profiles.

## Fragile Areas

**Extensive `unwrap`/`expect` usage in runtime paths:**
- Files: `src-tauri/src/extraction.rs`, `src-tauri/src/sync/engine.rs`, `src-tauri/src/proxy_manager.rs`, `src-tauri/src/api_client.rs`
- Why fragile: Panics can crash the Tauri process on unexpected data/state.
- Safe modification: Replace `unwrap`/`expect` with `?` and convert to `Result` where possible; add logging + user-facing errors.
- Test coverage: Limited coverage outside `src-tauri/tests/`.

## Scaling Limits

**Not detected in source review.**

## Dependencies at Risk

**Not detected in source review.**

## Missing Critical Features

**Not detected in source review.**

## Test Coverage Gaps

**Frontend UI and hooks untested:**
- What's not tested: UI components and hooks under `src/components/` and `src/hooks/`.
- Files: `src/components/profile-data-table.tsx`, `src/components/create-profile-dialog.tsx`, `src/hooks/use-version-updater.ts`
- Risk: Regressions in profile management and update flows go unnoticed.
- Priority: High

**Limited unit coverage for backend helpers:**
- What's not tested: Non-test modules in `src-tauri/src/` beyond integration tests.
- Files: `src-tauri/src/sync/engine.rs`, `src-tauri/src/extraction.rs`, `src-tauri/src/api_server.rs`
- Risk: Sync/extraction errors surface only in production.
- Priority: Medium

---

*Concerns audit: 2026-03-05*
