+++
id = "P-122"
title = "Deploy rollback path — redeploy by sha or last-good tag"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "med"
labels = ["cd", "deploy"]
+++

## Problem

The deploy workflow (`workflows/deploy`) only moves forward: a push to
`refs/heads/main` checks out that sha in the persistent worktree and
runs `deploy_cmd`. There is no supported way to redeploy a previous
known-good revision — rollback today means pushing a revert commit or
hand-driving `lasius`/`bun run deploy` outside the pipeline.

## Proposal

Two complementary mechanisms, both riding existing primitives:

### 1. `deploy/last-good` tag (detection)

On each **successful** deploy, the run node creates/updates a git tag
`deploy/last-good` on the deployed sha (`lasius forge` tag or
`git tag` + push). Gives operators and automation a stable pointer to
"what prod is running" — needed before any rollback can name a target.

### 2. Rollback trigger (action)

A `rollback` verb on the deploy service — options:

- **Synthetic push event**: POST a signed `push` payload with
  `after=<target-sha>` to the campaign listener (the same path a real
  push takes — statuses, cooldown, supersede all apply). Works today
  with zero code changes; formalize as a small `peregrin deploy
  rollback <service> [sha|tag]` helper that mints the payload.
- **`deploy.rollback` workflow node**: a second entry in `main.yaml`
  triggered by a `rollback` event type carrying `{repo, sha}` —
  cleaner long-term, reuses `deploy.run` with `SHA` overridden.

### 3. Tag-pinned rollback

`rollback <service> deploy/last-good~1` or an explicit `v*` release
tag resolves the sha, then feeds mechanism 2. Tags become the
operator-facing vocabulary; shas remain the escape hatch.

## Notes

- Cooldown (`cooldown_secs: 900`) should probably be bypassed or
  shortened for rollbacks — a bad deploy shouldn't wait 15 min.
- Rollback deploys still run `install_cmd` + `deploy_cmd` — alchemy
  deploy of the older tree is the actual revert; no DB/state rollback
  is implied (same as today).
- Verification: first real rollback should be rehearsed on
  `deploy-storybook` or `deploy-website-draft` before prod services.
