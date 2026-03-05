# Coding Conventions

**Analysis Date:** 2026-03-05

## Naming Patterns

**Files:**
- kebab-case for components and hooks: `src/components/window-resize-warning-dialog.tsx`, `src/hooks/use-browser-state.ts`, `src/components/profile-data-table.tsx`
- camelCase for utility modules: `src/lib/error-utils.ts`, `src/lib/flag-utils.ts`, `src/lib/name-utils.ts`

**Functions:**
- camelCase with verb-first for actions/helpers: `src/lib/error-utils.ts`, `src/hooks/use-profile-events.ts`, `src/lib/browser-utils.ts`

**Variables:**
- camelCase for locals and state: `src/hooks/use-profile-events.ts`, `src/components/profile-data-table.tsx`
- UPPER_SNAKE_CASE for constants: `src/types.ts` (`CLOUD_PROXY_ID`)

**Types:**
- PascalCase for interfaces/types: `src/types.ts`, `src/components/window-resize-warning-dialog.tsx`

## Code Style

**Formatting:**
- Tool: Biome (`biome.json`)
- Key settings: 2-space indentation, double quotes in JS/TS, recommended lint rules, Tailwind directives enabled (`biome.json`)
- Secondary formatter (donut-sync): Prettier with single quotes and trailing commas (`donut-sync/.prettierrc`)

**Linting:**
- Tool: Biome with recommended rules plus specific overrides (`biome.json`)
- Type checking: `tsc --noEmit` via `package.json` script (`package.json`)

## Import Organization

**Order:**
1. External packages (React, Tauri, Radix, libraries): `src/components/window-resize-warning-dialog.tsx`, `src/hooks/use-profile-events.ts`
2. Internal aliases via `@/` for app modules: `src/components/window-resize-warning-dialog.tsx`, `src/hooks/use-cloud-auth.ts`
3. Relative imports for sibling modules: `src/components/profile-data-table.tsx`, `donut-sync/src/sync/sync.controller.ts`

**Path Aliases:**
- `@/*` → `src/*` (`tsconfig.json`)

## Error Handling

**Patterns:**
- Try/catch with console logging and fallback handling: `src/hooks/use-cloud-auth.ts`, `src/lib/logger.ts`, `src/app/page.tsx`
- User-facing errors via toast helpers: `src/lib/error-utils.ts`, `src/lib/toast-utils.ts`
- Optional error state stored as strings in hooks: `src/hooks/use-profile-events.ts`, `src/hooks/use-proxy-events.ts`

## Logging

**Framework:** `@tauri-apps/plugin-log` in app, console fallback (`src/lib/logger.ts`)

**Patterns:**
- `logger` wrapper with `error|warn|info|debug|log` methods (`src/lib/logger.ts`)
- `console.error` in hooks and catch blocks (`src/hooks/use-cloud-auth.ts`, `src/hooks/use-profile-events.ts`)

## Comments

**When to Comment:**
- JSDoc style for utilities and hooks to document intent and parameters (`src/lib/name-utils.ts`, `src/hooks/use-browser-state.ts`)
- Inline comments for non-obvious logic or flows (`src/app/page.tsx`, `src/components/profile-data-table.tsx`)

**JSDoc/TSDoc:**
- Used for function docs and parameter descriptions (`src/lib/name-utils.ts`, `src/hooks/use-browser-state.ts`)

## Function Design

**Size:**
- Small utility functions in `src/lib/*` are short and single-purpose (`src/lib/utils.ts`, `src/lib/flag-utils.ts`)
- Larger React components keep helpers scoped in file with descriptive comments (`src/components/profile-data-table.tsx`)

**Parameters:**
- Typed parameters with explicit types for public helpers and hooks (`src/hooks/use-cloud-auth.ts`, `src/lib/error-utils.ts`)

**Return Values:**
- Hooks return typed objects with state and callbacks (`src/hooks/use-profile-events.ts`, `src/hooks/use-proxy-events.ts`)
- Utilities return primitives and typed objects (`src/lib/error-utils.ts`, `src/lib/utils.ts`)

## Module Design

**Exports:**
- Named exports for functions and components (`src/lib/utils.ts`, `src/components/ui/button.tsx`)
- Default export used for top-level page component (`src/app/page.tsx`)

**Barrel Files:**
- Not detected; imports are direct from file paths (`src/components/profile-data-table.tsx`, `src/app/page.tsx`)

---

*Convention analysis: 2026-03-05*
