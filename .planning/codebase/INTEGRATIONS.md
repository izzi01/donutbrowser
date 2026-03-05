# External Integrations

**Analysis Date:** 2026-03-05

## APIs & External Services

**Donut Cloud (First-party APIs):**
- Donut Cloud Auth/Profiles API - cloud login, OTP, profile usage, proxy config
  - SDK/Client: `reqwest` in `src-tauri/src/cloud_auth.rs`
  - Auth: stored tokens via encrypted files; base URL `https://api.donutbrowser.com` (`src-tauri/src/cloud_auth.rs`)
- Donut Cloud Sync API - hosted sync service
  - Client: `reqwest` in `src-tauri/src/sync/client.rs`
  - Auth: `Authorization: Bearer <token>` from cloud or self-hosted sync (`src-tauri/src/sync/engine.rs`)
  - Base URL `https://sync.donutbrowser.com` (`src-tauri/src/cloud_auth.rs`)

**Browser Version/Update Sources:**
- GitHub Releases API for app updates (`https://api.github.com/repos/zhom/donutbrowser/releases`) in `src-tauri/src/app_auto_updater.rs`
- GitHub Releases for browser binaries (Zen, Brave, Camoufox) in `src-tauri/src/browser_version_manager.rs`
- Mozilla product details and download endpoints for Firefox in `src-tauri/src/api_client.rs`, `src-tauri/src/browser_version_manager.rs`
- Chromium snapshots via Google storage in `src-tauri/src/browser_version_manager.rs`
- Wayfern version feed `https://donutbrowser.com/wayfern.json` in `src-tauri/src/api_client.rs`
- Wayfern binary downloads `https://download.wayfern.com/` in `src-tauri/src/browser_version_manager.rs`

**GeoIP:**
- GeoLite2 MMDB releases via GitHub repo `P3TERX/GeoLite.mmdb` in `src-tauri/src/geoip_downloader.rs`

**Public IP discovery:**
- External IP services (`api.ipify.org`, `checkip.amazonaws.com`, `ipinfo.io/ip`, `icanhazip.com`, `ifconfig.co/ip`, `ipecho.net/plain`) in `src-tauri/src/ip_utils.rs`

## Data Storage

**Databases:**
- SQLite embedded (`rusqlite` with bundled feature) for local data (`src-tauri/Cargo.toml`)

**File Storage:**
- Local filesystem for settings, profiles, caches in `src-tauri/src/settings_manager.rs`, `src-tauri/src/sync/engine.rs`

**Caching:**
- Local cache for browser version metadata and GeoIP (`src-tauri/src/api_client.rs`, `src-tauri/src/geoip_downloader.rs`)

## Authentication & Identity

**Auth Provider:**
- Donut Cloud OTP + token auth via `https://api.donutbrowser.com` (`src-tauri/src/cloud_auth.rs`)
  - Implementation: OTP request/verify, refresh tokens, encrypted local storage in `src-tauri/src/cloud_auth.rs`
- Sync server auth (self-hosted or cloud):
  - Self-hosted: shared `SYNC_TOKEN` (`donut-sync/src/auth/auth.guard.ts`)
  - Cloud: JWT with `SYNC_JWT_PUBLIC_KEY` (`donut-sync/src/auth/auth.guard.ts`)

## Monitoring & Observability

**Error Tracking:**
- None detected

**Logs:**
- Rust logging via `log` + `tauri-plugin-log` (`src-tauri/Cargo.toml`, `src-tauri/src/lib.rs`)
- NestJS logger for sync service (`donut-sync/src/sync/sync.service.ts`)

## CI/CD & Deployment

**Hosting:**
- Tauri desktop bundles built locally (`src-tauri/tauri.conf.json`)
- Sync service runs as Node/NestJS server (`donut-sync/src/main.ts`)

**CI Pipeline:**
- None detected (no CI config found in `.github/` for builds)

## Environment Configuration

**Required env vars:**
- Desktop signing: `APPLE_TEAM_ID`, `APPLE_ID`, `APPLE_PASSWORD`, `APPLE_SIGNING_IDENTITY` (`.env.example`)
- Sync server auth: `SYNC_TOKEN` or `SYNC_JWT_PUBLIC_KEY` (`donut-sync/src/main.ts`, `donut-sync/src/auth/auth.guard.ts`)
- Sync server storage: `S3_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_BUCKET`, `S3_FORCE_PATH_STYLE` (`donut-sync/src/sync/sync.service.ts`)
- Optional backend integration: `BACKEND_INTERNAL_URL`, `BACKEND_INTERNAL_KEY` (`donut-sync/src/sync/sync.service.ts`)

**Secrets location:**
- `.env.example` and `donut-sync/.env.example` provide templates; actual secrets loaded via environment variables in runtime

## Webhooks & Callbacks

**Incoming:**
- Local API server (Axum) started on localhost for programmatic control (`src-tauri/src/api_server.rs`)
- MCP server for AI assistants (local JSON-RPC over HTTP) (`src-tauri/src/mcp_server.rs`)

**Outgoing:**
- Sync client calls to `/v1/objects/*` on configured sync server (`src-tauri/src/sync/client.rs`)

---

*Integration audit: 2026-03-05*
