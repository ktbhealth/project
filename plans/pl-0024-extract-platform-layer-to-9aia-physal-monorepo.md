+++
id = "PL-024"
title = "Extract platform layer to 9aia/physal monorepo"
status = "cancelled"
created = "2026-11-29"
priority = "high"
labels = ["architecture", "platform"]
links = ["P-103"]
+++

## Goal

Extract all domain-free platform packages, generic plugins, codegen, and arch-lint rules out of `ktbhealth/product` into a public **`9aia/physal`** multi-package monorepo (`@physal/*`), so `ktbhealth/product` contains **only KTB Health clinical domain code + app composition roots**.

`physal` knows zero about KTB. `product` imports only the `@physal/*` packages/plugins it uses (tree-shakeable, Vite+ lib mode), while continuing to discover its own local `plugins/*` via `import.meta.glob`.

## Decisions locked in

- **Repo & org**: Public `github.com/9aia/physal` — follows full `9aia` standard (`specs/base.toml`, `specs/physal.toml`, `cypera.toml`, `project/` myco worktree, orphan `docs/` VitePress worktree using `vitepress-theme-9aia` + Diátaxis deployed to `9aia.com/physal/`, `SECURITY.md`, `CONTRIBUTING.md`, `LICENSE`, no `CHANGELOG.md`, `loc.yaml` entry, `projects.yaml` catalog).
- **Workflow & CI**: `sturn`-wired (no PRs, WAL review) + `bupha` CI gate (`scripts/ci.sh` + `9aia-standard` `mimus standard` check) + `peregrin` campaigns (`docs-deploy`, `decoupling-chief`, `kill-mutants`, `release` via `tarsi`).
- **Toolchain**: `bun` + `vp` (Vite+ / Vite lib mode) + Effect TS. Multi-package monorepo (`@physal/*`) with `"sideEffects": false`, ESM + `.d.ts`, externalized peers (`effect`, `drizzle-orm`, `react`, `@tanstack/react-start`), consumed via `tarsi` tags / git-tag deps (`github:9aia/physal#vX.Y.Z@<pkg>`).
- **UI boundary**: Injectable `PhysalUI` component kit (`@physal/ui-contract` context/provider). Generic `physal` plugins render against `usePhysalUI()` primitives (`Button`, `Input`, `Table`, `Dialog`, `Card`, `Badge`, `Shell`, etc.); `ktbhealth/product` binds `@ktbhealth/ui` once at the app root. Zero `ktbhealth/*` dependencies in `physal`.
- **Plugin discovery**: `buildApp({ plugins: [...physalPlugins, ...discoverPlugins(import.meta.glob(...))] })` — explicit imports for `@physal/*` plugins (tree-shakeable), native `import.meta.glob` for `product`'s local domain plugins.
- **Arch lint**: Generic boundary rules (`port-boundary`, `no-platform-api`, `provider-lockin`) move to `@physal/arch-lint`; `ktbhealth/product` extends it with product-only rules.
- **Evals**: Generic eval substrate & plugins (`eval-core`, `eval-cli`, `eval-adapter-*`, `llm-eval`, plus generic eval runner/review plugins) move to `physal`; domain eval instances, clinical datasets, prompts, and personas (`evals/consultation`, clinical validator/persona configs) stay in `product`.
- **Codegen (`@physal/cli` / `physal gen`)**: Parameterized generators (`db-schema`, `i18n`, `route-types`, `cipher-specs`) take an explicit list of enabled plugins (selected `@physal/*` plugins + local `plugins/*`) so unused `physal` plugins never emit tables, routes, or i18n keys into `product`.

## Scope split

### Moves to `9aia/physal`
- **Core (`packages/`)**: `kernel`, `dsl`, `driver-framework`, `platform`, `admin-store`, `statemachine`, `json-schema`, `server-fns`, `app-host`, `arch-lint`, `ui-contract`, `cli` (codegen)
- **Infra ports & generic adapters (`packages/`)**: `db`, `db-sqlite`, `db-testing`, `dev-node`, `auth`, `auth-better`, `authz`, `rbac`, `tenant`, `crypto`, `crypto-stub`, `vault-keyring`, `email*`, `captcha*`, `i18n`, `observability*`, `jobs-port`, `jobs-transport-redis`, `queues-port`, `pubsub-port`, `pubsub-transport-redis`, `cron-port`, `scheduler-port`, `scheduler-do`, `outbox`, `notifications-port`, `media`, `builder`, `seed`, `calendar` (port)
- **Orchestration & generic AI/eval (`packages/`)**: `pipeline`, `orchestrator`, `orchestrator-ai`, `ai-bridge`, `ai-adapter-acp`, `ai-adapter-node`, `ai-adapter-openai`, `eval-core`, `eval-adapter-stub`, `eval-adapter-local`, `eval-adapter-cloud`, `eval-cli`
- **Generic plugins (`plugins/`)**: `auth`, `users`, `groups`, `rbac`, `tenant`, `audience`, `portal`, `platform-header`, `manager`, `dashboard`, `audit`, `invites`, `notifications`, `vault`, `kv`, `credentials`, `i18n`, `theme`, `fonts`, `site`, `site-builder`, `builder-blocks`, `pages`, `layouts`, `templates`, `rich-text`, `image`, `forms`, `schemas`, `views`, `wizards`, `flows`, `triggers`, `api`, `middleware`, `jobs`, `queue`, `pubsub`, `cron`, `machines`, `ai-model`, `ai-prompt`, `ai-provider`, `llm-eval`, `pipeline`, `storage-dataset`, `integrity`, `sign-in-page`, `verify-email`, `error-page`, `not-found-page` (+ generic parts of `eval-persona`/`eval-validator` split from clinical config)

### Stays in `ktbhealth/product`
- **Clinical packages**: `anamnesis`, `anamnesis-llm`, `transcript-cleanup`, `transcription*`, `interop*`, `export-pdf`, `bot*`, `ai-adapter-systemone`
- **Clinical plugins**: `patients`, `consultations`, `doctors`, `clinician`, `secretaries`, `agenda`, `patient-portal`, `patient-access`, `document-store` (clinical templates; generic store may move to `physal`), `pipeline-transcript`, `transcription-asr`, `transcription-tts`, clinical `eval-persona`/`eval-validator` domain configs, `dev-capture-test`
- **Apps & ops**: `apps/web`, `apps/jobs-worker`, `apps/cli`, `evals/consultation`, `infra/`

## Phases

- [ ] **Phase 0 — Scaffold `9aia/physal`**
  - Create repo in `9aia/workspace`, add to `lasius.toml`, `projects.yaml`, `repos/.github/packs/loc/loc.yaml`, `bupha` fleet (`fleet-add-9aia.py`), `sturn.toml`.
  - Add 9aia floor: `README.md`, `AGENTS.md`, `SECURITY.md`, `CONTRIBUTING.md`, `LICENSE`, `cypera.toml`, `specs/physal.toml`, `project/` myco worktree, `docs/` orphan VitePress worktree (`vitepress-theme-9aia` + Diátaxis), `scripts/ci.sh`, `scripts/docs-check.sh`.
  - Configure `bun` workspaces + `vp` (Vite+ lib mode) + Effect TS + shared `tsconfig` + `"sideEffects": false` + tree-shake bundle-size smoke test.
  - Wire `peregrin` workflows (`docs-deploy`, `decoupling-chief`, `kill-mutants`, `release`).
- [ ] **Phase 1 — Decouple blockers inside `ktbhealth/product` first**
  - Refactor `app-host` `buildApp` to accept `{ plugins: readonly Plugin[] }` with helper `discoverPlugins(globModules)` so explicit `@physal/*` imports compose cleanly with local `import.meta.glob`.
  - Parameterize `tools/gen-{db-schema,i18n-manifest,i18n-types,plugin-route-types,cipher-specs}.mjs` to read an explicit plugin list rather than hardcoding `plugins/*` fs-walks.
  - Design & land `@physal/ui-contract` (`PhysalUIProvider` + `usePhysalUI()`) and the `@ktbhealth/ui` adapter binding in `apps/web` — prove it on 2–3 plugins (`audit`, `kv`, `rbac`) before mass migration.
  - Extract generic arch-lint rules into `@physal/arch-lint`.
- [ ] **Phase 2 — Extract Tier 1: pure Effect infra (`packages/` without UI)**
  - Move `kernel`, `dsl`, `driver-framework`, `db*`, `auth*`, `authz`, `rbac`, `tenant`, `crypto*`, `email*`, `captcha*`, `observability*`, `jobs*`, `queues*`, `pubsub*`, `cron*`, `scheduler*`, `outbox`, `notifications-port`, `media`, `builder`, `seed`, `calendar`, `pipeline`, `orchestrator*`, `statemachine`, `json-schema`, `i18n`, `ai-bridge`, `ai-adapter-{acp,node,openai}`, `eval-{core,cli,adapter-*}`.
  - Tag `v0.1.0`; swap `product` imports `@ktb/*` -> `@physal/*`; delete moved packages from `product`; verify `vp check` + tests + bundle budget.
- [ ] **Phase 3 — Extract Tier 2: host + codegen**
  - Move `platform`, `server-fns`, `admin-store`, `app-host`, `ui-contract`, `arch-lint`, and `physal gen` CLI.
  - Tag `v0.2.0`; switch `product` composition root, `vite.config.ts` arch-lint, and codegen scripts to `@physal/*`.
- [ ] **Phase 4 — Extract Tier 3: generic plugins (by dependency wave)**
  - Wave A (foundation): `auth`, `users`, `groups`, `rbac`, `tenant`, `audit`, `vault`, `kv`, `i18n`, `notifications`, `invites`, `middleware`.
  - Wave B (shell/portal): `audience`, `portal`, `platform-header`, `dashboard`, `manager`, `sign-in-page`, `verify-email`, `error-page`, `not-found-page`, `theme`, `fonts`.
  - Wave C (CMS/dynamic platform): `pages`, `layouts`, `templates`, `rich-text`, `image`, `site`, `site-builder`, `builder-blocks`, `forms`, `schemas`, `views`, `wizards`, `flows`, `triggers`, `api`.
  - Wave D (ops/AI/eval): `jobs`, `queue`, `pubsub`, `cron`, `machines`, `credentials`, `ai-model`, `ai-prompt`, `ai-provider`, `pipeline`, `storage-dataset`, `integrity`, `llm-eval`, generic `eval-persona`/`eval-validator` split.
  - Tag per wave; swap `product` to import only used `@physal/plugin-*` entries; delete migrated dirs from `product`.
- [ ] **Phase 5 — Docs, conformance, and verification**
  - Author Diátaxis docs in `physal/docs` (`index.md`, `tutorials/first-app.md`, >=3 `how-to/`, `explanation/{architecture,concepts,boundaries,decisions}.md`, `cypera gen` reference).
  - Pass `cypera check`, `scripts/docs-check.sh`, `mimus standard` (9aia-standard), and `bupha` CI gate.
  - Verify `ktbhealth/product` bundle size & tree-shaking (unused `physal` plugins absent from worker bundle).
