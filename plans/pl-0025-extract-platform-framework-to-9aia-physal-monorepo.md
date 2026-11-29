+++
id = "PL-025"
title = "Extract platform framework to 9aia/physal monorepo"
status = "open"
created = "2026-11-29"
priority = "high"
labels = ["architecture", "platform"]
links = ["P-103", "PL-024"]
+++

Supersedes `PL-024` (upgrades `physal` from library to full framework with Vite plugin, absorbs `@physal/ui` + `apps/storybook`, moves `document-store` to `physal`, and uses Scarab/Peregrin `gate.yaml` CI with no `*.sh`).

## Goal

Extract the entire domain-free platform into **`9aia/physal`** as a **full framework** (multi-package monorepo `@physal/*` + Vite plugin `physal()` + design system `@physal/ui`), so `ktbhealth/product` becomes **pure KTB Health clinical domain + thin framework config**.

`physal` knows zero about KTB. `ktbhealth/product` declares its `physal({ ... })` config directly inside `vite.config.ts` — pulling only the `@physal/*` plugins it uses (tree-shakeable, Vite+ lib mode) while composing naturally with its own local `plugins/*` glob.

## Decisions locked in

- **Framework, not just a lib**: `physal` owns the web host (`apps/web` harness / entrypoints), CLI harness (`apps/cli`), generic Storybook (`apps/storybook`), and a **Vite plugin (`@physal/vite` / `physal()`)**. Consumer apps like `ktbhealth/product` configure `physal({ ... })` in `vite.config.ts` instead of maintaining boilerplate composition roots and `tools/gen-*.mjs` scripts.
  - The `physal()` Vite plugin owns: virtual-module composition (route tree, plugin registry, DB schema aggregation, i18n manifest/baseline/types, cipher specs), explicit `@physal/*` + local `plugins/*` glob merging, client/server manifest splitting, tree-shaking of unused plugins, and edge/SSR optimizations.
- **UI & Storybook**: Move generic design system (`ktbhealth/ui`) into `physal/packages/ui` (`@physal/ui`) and generic UI stories into `physal/apps/storybook`. Generic `physal` plugins import directly from `@physal/ui` (no `PhysalUI` adapter/context indirection needed). KTB-specific clinical blocks, tokens/themes, and clinical stories stay in `ktbhealth/product` + `ktbhealth/storybook`.
- **Generic `document-store`**: Moves to `9aia/physal` (`@physal/plugin-document-store`); KTB clinical document templates/schemas stay in `product`.
- **CI via Scarab/Peregrin YAMLs (no `*.sh`)**: No `scripts/ci.sh` or shell-script CI wrappers. Define CI gates declaratively as **scarab/peregrin YAMLs** (e.g. `gate.yaml`), alongside `bupha` CI gate, `mimus standard`, and `peregrin` workflows (`docs-deploy`, `decoupling-chief`, `kill-mutants`, `release` via `tarsi`). *(Note: flag `9aia-standard` `scripts/ci.sh` / `scripts/docs-check.sh` shell-script expectations when adding `specs/physal.toml` so `gate.yaml` satisfies the gate without `.sh` scripts.)*
- **Repo & org**: Public `github.com/9aia/physal` — `9aia` standard (`specs/base.toml`, `specs/physal.toml`, `cypera.toml`, `project/` myco worktree, orphan `docs/` VitePress worktree using `vitepress-theme-9aia` + Diátaxis deployed to `9aia.com/physal/`, `SECURITY.md`, `CONTRIBUTING.md`, `LICENSE`, no `CHANGELOG.md`, `loc.yaml`, `projects.yaml`), `sturn`-wired (no PRs, WAL review).
- **Toolchain**: `bun` + `vp` (Vite+ / Vite lib mode) + Effect TS. Multi-package monorepo (`@physal/*`) with `"sideEffects": false`, ESM + `.d.ts`, externalized peers (`effect`, `drizzle-orm`, `react`, `@tanstack/react-start`), distributed via `tarsi` tags (`github:9aia/physal#vX.Y.Z@<pkg>`).
- **Arch lint**: Generic boundary rules (`port-boundary`, `no-platform-api`, `provider-lockin`) move to `@physal/arch-lint` (wired automatically or exported for `vite.config.ts`); `ktbhealth/product` extends it with product-only rules.
- **Evals**: Generic eval substrate & plugins (`eval-core`, `eval-cli`, `eval-adapter-*`, `llm-eval`, plus generic eval runner/review plugins) move to `physal`; KTB clinical eval instances, datasets, prompts, and personas (`evals/consultation`, clinical validator/persona configs) stay in `product`.

## Scope split

### Moves to `9aia/physal`
- **Framework core (`packages/`)**: `vite` (`physal()` Vite plugin + virtual codegen), `kernel`, `dsl`, `driver-framework`, `platform`, `admin-store`, `statemachine`, `json-schema`, `server-fns`, `app-host`, `arch-lint`, `ui` (moved from `ktbhealth/ui`)
- **Infra ports & generic adapters (`packages/`)**: `db`, `db-sqlite`, `db-testing`, `dev-node`, `auth`, `auth-better`, `authz`, `rbac`, `tenant`, `crypto`, `crypto-stub`, `vault-keyring`, `email*`, `captcha*`, `i18n`, `observability*`, `jobs-port`, `jobs-transport-redis`, `queues-port`, `pubsub-port`, `pubsub-transport-redis`, `cron-port`, `scheduler-port`, `scheduler-do`, `outbox`, `notifications-port`, `media`, `builder`, `seed`, `calendar` (port)
- **Orchestration & generic AI/eval (`packages/`)**: `pipeline`, `orchestrator`, `orchestrator-ai`, `ai-bridge`, `ai-adapter-acp`, `ai-adapter-node`, `ai-adapter-openai`, `eval-core`, `eval-adapter-stub`, `eval-adapter-local`, `eval-adapter-cloud`, `eval-cli`
- **Generic plugins (`plugins/`)**: `auth`, `users`, `groups`, `rbac`, `tenant`, `audience`, `portal`, `platform-header`, `manager`, `dashboard`, `audit`, `invites`, `notifications`, `vault`, `kv`, `credentials`, `i18n`, `theme`, `fonts`, `site`, `site-builder`, `builder-blocks`, `pages`, `layouts`, `templates`, `rich-text`, `image`, `forms`, `schemas`, `views`, `wizards`, `flows`, `triggers`, `api`, `middleware`, `document-store`, `jobs`, `queue`, `pubsub`, `cron`, `machines`, `ai-model`, `ai-prompt`, `ai-provider`, `llm-eval`, `pipeline`, `storage-dataset`, `integrity`, `sign-in-page`, `verify-email`, `error-page`, `not-found-page` (+ generic parts of `eval-persona`/`eval-validator` split from clinical config)
- **Framework apps (`apps/`)**: `apps/web` (reusable framework web host/shell), `apps/cli` (reusable framework CLI), `apps/storybook` (generic `@physal/ui` catalog)

### Stays in `ktbhealth/product` (KTB domain only)
- **Clinical packages**: `anamnesis`, `anamnesis-llm`, `transcript-cleanup`, `transcription*`, `interop*`, `export-pdf`, `bot*`, `ai-adapter-systemone`
- **Clinical plugins**: `patients`, `consultations`, `doctors`, `clinician`, `secretaries`, `agenda`, `patient-portal`, `patient-access`, `pipeline-transcript`, `transcription-asr`, `transcription-tts`, clinical `eval-persona`/`eval-validator` domain configs, `dev-capture-test`
- **Thin consumer config & domain ops**: `vite.config.ts` (`physal({ ... })`), domain drivers/seed/theme overrides, `evals/consultation`, `infra/`, and KTB-specific blocks/stories in `ktbhealth/storybook`

## Phases

- [ ] **Phase 0 — Scaffold `9aia/physal`**
  - Create repo in `9aia/workspace`, register in `lasius.toml`, `projects.yaml`, `repos/.github/packs/loc/loc.yaml`, `bupha` fleet (`fleet-add-9aia.py`), `sturn.toml`.
  - Add 9aia floor: `README.md`, `AGENTS.md`, `SECURITY.md`, `CONTRIBUTING.md`, `LICENSE`, `cypera.toml`, `specs/physal.toml`, `project/` myco worktree, `docs/` orphan VitePress worktree (`vitepress-theme-9aia` + Diátaxis).
  - Add declarative scarab/peregrin CI YAMLs (`gate.yaml` — `vp check`, `vp test`, `cypera check`, `mimus standard`, tree-shake check; no `*.sh` scripts) + `peregrin` campaigns (`docs-deploy`, `decoupling-chief`, `kill-mutants`, `release`).
  - Configure `bun` workspaces + `vp` (Vite+ lib mode) + Effect TS + `"sideEffects": false`.
- [ ] **Phase 1 — Move `@physal/ui` + `apps/storybook` & build `@physal/vite` plugin**
  - Migrate generic UI components from `ktbhealth/ui` into `physal/packages/ui` (`@physal/ui`) and generic stories into `physal/apps/storybook`. Keep KTB clinical blocks/stories in `ktbhealth/storybook`.
  - Build `@physal/vite` (`physal()` Vite plugin) + `@physal/arch-lint`: virtual composition modules (explicit `@physal/*` plugins + local `plugins/*` glob), DB schema/i18n/route-types/cipher-specs generation for enabled plugins only, client/server manifest split.
- [ ] **Phase 2 — Extract Tier 1: pure Effect infra (`packages/`)**
  - Move `kernel`, `dsl`, `driver-framework`, `db*`, `auth*`, `authz`, `rbac`, `tenant`, `crypto*`, `email*`, `captcha*`, `observability*`, `jobs*`, `queues*`, `pubsub*`, `cron*`, `scheduler*`, `outbox`, `notifications-port`, `media`, `builder`, `seed`, `calendar`, `pipeline`, `orchestrator*`, `statemachine`, `json-schema`, `i18n`, `ai-bridge`, `ai-adapter-{acp,node,openai}`, `eval-{core,cli,adapter-*}`.
  - Tag `v0.1.0`; swap `product` imports `@ktb/*` -> `@physal/*`; delete moved packages from `product`; verify `vp check` + tests green.
- [ ] **Phase 3 — Extract Tier 2: framework host (`app-host`, `platform`, `server-fns`, `admin-store`, `apps/web`, `apps/cli`)**
  - Move host packages + reusable web/CLI harnesses into `physal`.
  - Tag `v0.2.0`; switch `ktbhealth/product` to `physal({ ... })` in `vite.config.ts`, deleting redundant host boilerplate and `tools/gen-*.mjs`.
- [ ] **Phase 4 — Extract Tier 3: generic plugins (by dependency wave)**
  - Wave A (foundation): `auth`, `users`, `groups`, `rbac`, `tenant`, `audit`, `vault`, `kv`, `i18n`, `notifications`, `invites`, `middleware`.
  - Wave B (shell/portal): `audience`, `portal`, `platform-header`, `dashboard`, `manager`, `sign-in-page`, `verify-email`, `error-page`, `not-found-page`, `theme`, `fonts`.
  - Wave C (CMS/dynamic platform): `document-store`, `pages`, `layouts`, `templates`, `rich-text`, `image`, `site`, `site-builder`, `builder-blocks`, `forms`, `schemas`, `views`, `wizards`, `flows`, `triggers`, `api`.
  - Wave D (ops/AI/eval): `jobs`, `queue`, `pubsub`, `cron`, `machines`, `credentials`, `ai-model`, `ai-prompt`, `ai-provider`, `pipeline`, `storage-dataset`, `integrity`, `llm-eval`, generic `eval-persona`/`eval-validator` split.
  - Tag per wave; `product` lists only the plugins it uses in `vite.config.ts` and deletes migrated dirs.
- [ ] **Phase 5 — Docs, conformance, and verification**
  - Complete Diátaxis docs in `physal/docs` (`index.md`, `tutorials/first-app.md`, >=3 `how-to/`, `explanation/{architecture,concepts,boundaries,decisions}.md`, `cypera gen` reference).
  - Pass `cypera check`, `mimus standard`, and `gate.yaml` (`bupha` CI).
  - Verify `ktbhealth/product` worker bundle size & tree-shaking (unused `physal` plugins absent from output).
