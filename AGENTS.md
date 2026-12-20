# AGENTS.md — pogi (Lidoku's fork)

**pogi** is "the whole cloud on your machine": one Go program that emulates **AWS (144 services),
Google Cloud (108) and Azure (103)** on a single port — **7644** ("pogi" on a phone keypad).
Offline, free, no account. Web console at `http://localhost:7644/_pogi/` shows every call.
Upstream: [`github.com/nrndev/pogi`](https://github.com/nrndev/pogi) (MIT). This checkout is
Jay's fork: `origin` = `jayaramcloud/pogi`, `upstream` = `nrndev/pogi`.

## Its role in Lidoku

The **`cloud` track** of lidoku.com's lab VMs (course "Cloud Training"):

- The VM image installs a **pinned upstream release**, not this checkout: `POGI_VERSION` +
  `POGI_SHA256` (`.deb` from `nrndev/pogi` releases) and `AWSCLI_VERSION` + sha256 (zip, PGP
  signature checked against the AWS CLI Team key) — all in
  `firecracker-backend/node/image/tracks/cloud.sh`. Bump version and sha256 **together**.
- Inside the VM, pogi runs as the **`pogi` system user, in memory, loopback only** — state is
  gone with the VM anyway. `/etc/profile.d/pogi.sh` (written at image-build time from
  `pogi env`, plus `AWS_PAGER=""`) points the AWS CLI at it — for learners *and* for the course's
  "Check my work" scripts (`bash -lc`).
- The learner opens the console through the web proxy: `web-h3.lidoku.com` → that VM's port 7644.
  **pogi refuses browser requests whose Host/Origin isn't local**, so lidoku-node's proxy
  (`node/internal/server/web.go`) rewrites Host/Origin/Referer to `localhost:<port>` and strips
  Set-Cookie `Domain=`. Don't "fix" that in pogi — it's the proxy's job.
- RAM budget 512 MiB; console paths are absolute (`/_pogi/...`), which is why a whole hostname is
  proxied to one VM, never a path prefix.
- E2E coverage lives in the sibling repo: `lidoku-turbo/e2e/cloud-console.spec.ts` and the
  Cloud Training course checks.

## State of this fork (verified 2026-12-19)

- Branch `fix/long-menus` (checked out): `upstream/main` + one commit — *"console: long menus
  scroll, so every item can be clicked"* (`ec5f1ca`). Also `fix/back-afterswap` locally.
- Tree was clean. **Important:** lidoku's VMs install the pinned *upstream* release — a fix here
  only reaches learners if it is released upstream (or the pin in `cloud.sh` is changed to a fork
  build). Keep fix branches rebased on `upstream/main`; don't let drift accumulate.

## Day-to-day

```bash
go run ./cmd/pogi                     # or: go install github.com/nrndev/pogi/cmd/pogi@latest
# console: http://localhost:7644/_pogi/   · docker: ghcr.io/nrndev/pogi (-p 127.0.0.1:7644:7644)
make test        # go vet + race tests (make test G=<group>: one CI test group)
make lint        # golangci-lint
make ci          # every CI check on this machine (scripts/ci.sh)
make gate        # full pre-release gate: race tests with Docker on, then conformance
make generate    # rewrite docs/reference/coverage.md + README Services table
# make release / make docker-release: goreleaser on a pushed tag — publishing is the
# release workflow's job, nothing local uploads.
```

Docs: `docs/README.md` (docs index), `CHANGELOG.md`, `CONTRIBUTING.md` (upstream's rules — they
apply to PRs you send upstream), `examples/`, `test/` (conformance suite).

## Rules for agents

- **Conformance is the contract**: `make gate` before proposing anything upstream; a service that
  changes behavior needs its conformance tests updated, not just added.
- **No Lidoku-only hacks here.** VM-specific wiring (profile.d, users, pins, proxy quirks) belongs
  in `firecracker-backend/node/image/tracks/cloud.sh`, not in pogi.
- Getting a change to learners = upstream release **or** a deliberate pin change in `cloud.sh`
  (Jay's call — it touches a production image rebuild: `deploy.sh track cloud` + smoke).
- Don't commit secrets. pogi uses fake test credentials by design; keep it that way.
- Bump `VERSION` in the Makefile only through the release flow.
- Upstream sync: `git fetch upstream && git rebase upstream/main fix/…` — this fork exists to
  carry small fixes, not to diverge.

Generated 2026-12-19 from the repo's README/Makefile/docs + `firecracker-backend/node/CLAUDE.md`
(cloud track notes) + `lidoku-turbo/docs/ARCHITECTURE.md` § Track model.