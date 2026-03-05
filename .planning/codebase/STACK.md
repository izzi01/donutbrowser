# Technology Stack

**Analysis Date:** 2026-03-05

## Languages

**Primary:**
- TypeScript/TSX - Next.js frontend in `src/` and NestJS service in `donut-sync/src/`
- Rust (Edition 2021) - Tauri backend and native services in `src-tauri/src/`

**Secondary:**
- JavaScript/ESM - configuration files like `next.config.ts`, `postcss.config.mjs`, `tailwind.config.js`
- Nix - development shell definition in `flake.nix`

## Runtime

**Environment:**
- Node.js 23 (from `.nvmrc`, `.node-version`)
- Rust toolchain (stable) via `flake.nix`

**Package Manager:**
- pnpm 10.30.1 (from `package.json`)
- Lockfile: `pnpm-lock.yaml` present

## Frameworks

**Core:**
- Next.js 16 - frontend app in `src/` with build config in `next.config.ts`
- React 19 - UI layer in `src/`
- Tauri 2 - desktop shell and backend in `src-tauri/` (`src-tauri/Cargo.toml`, `src-tauri/tauri.conf.json`)
- NestJS 11 - sync server in `donut-sync/src/` (`donut-sync/package.json`)

**Testing:**
- Jest (NestJS service) - `donut-sync/package.json`
- Cargo test for Rust (`src-tauri/`) and custom integration tests defined in `src-tauri/Cargo.toml`

**Build/Dev:**
- Turbopack for Next dev server (`package.json` script `dev`)
- Biome for formatting/linting (`biome.json`, `package.json` scripts)
- Tailwind CSS 4 with PostCSS (`tailwind.config.js`, `postcss.config.mjs`)

## Key Dependencies

**Critical:**
- `@tauri-apps/api` + Tauri plugins (`@tauri-apps/plugin-*`) for desktop integration (`package.json`)
- `axum`, `tower-http`, `utoipa` in Rust for local API/MCP servers (`src-tauri/Cargo.toml`, `src-tauri/src/api_server.rs`, `src-tauri/src/mcp_server.rs`)
- `reqwest` for HTTP in Rust (`src-tauri/Cargo.toml`, `src-tauri/src/cloud_auth.rs`)
- `@nestjs/common`, `@nestjs/core`, `@nestjs/config` for sync server (`donut-sync/package.json`)
- `@aws-sdk/client-s3` and `@aws-sdk/s3-request-presigner` for sync storage (`donut-sync/src/sync/sync.service.ts`)

**Infrastructure:**
- `serde`, `serde_json` for data serialization (`src-tauri/Cargo.toml`)
- `tokio` async runtime (`src-tauri/Cargo.toml`)
- `jsonwebtoken` for sync auth in NestJS (`donut-sync/src/auth/auth.guard.ts`)
- `i18next` + `react-i18next` for frontend localization (`src/i18n/index.ts`)

## Configuration

**Environment:**
- Frontend/build config: `next.config.ts`, `tsconfig.json`, `tailwind.config.js`, `postcss.config.mjs`
- Tauri config: `src-tauri/tauri.conf.json`
- Dev shell with Node/Rust/Tauri deps: `flake.nix`
- Example env files: `.env.example`, `donut-sync/.env.example` (do not store secrets here)

**Build:**
- Next output exported to `dist/` via `next.config.ts`
- Tauri build hooks invoke `pnpm copy-proxy-binary` and `pnpm build` (`src-tauri/tauri.conf.json`)

## Platform Requirements

**Development:**
- Node.js 23 and pnpm
- Rust toolchain with clippy/rustfmt (see `flake.nix`)
- Tauri CLI (`@tauri-apps/cli`, `cargo-tauri`)

**Production:**
- Desktop bundles for macOS/Windows/Linux (Tauri bundle targets in `src-tauri/tauri.conf.json`)
- Sync service runs as Node/NestJS server (`donut-sync/src/main.ts`)

---

*Stack analysis: 2026-03-05*
