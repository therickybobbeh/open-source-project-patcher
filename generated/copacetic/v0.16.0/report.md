## ❌ copacetic `v0.16.0` — build-failed

Upstream: https://github.com/project-copacetic/copacetic @ `52ed9252ec74` (line `v0`)

> **Upgrade:** `v0.15.0` → `v0.16.0`, a minor release ([release notes](https://github.com/project-copacetic/copacetic/releases/tag/v0.16.0)). The daily merge round leaves it for a person: merge it by hand once you've read what changed.

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 0 / 0 / 2 / 0 | 0 / 0 / 2 / 0 | 0 | 0 |

### Changes applied

| Ecosystem | File | Package | From | To | Why |
|---|---|---|---|---|---|
| dockerfile | `frontend.Dockerfile` | `gcr.io/distroless/static-debian12` | `static-debian12:nonroot` | `static-debian12:nonroot@sha256:afa5c872c891853ca7fcf1f12c3edb23f7eeef36189728842dd51042ff57f7ab` | base image refresh |
| dockerfile | `Dockerfile.copa` | `ARG GO_VERSION` | `1.26.10` | `1.26.12` | golang:1.26.10-trixie -> 1.26.12-trixie |
| dockerfile | `Dockerfile.copa` | `debian` | `debian:13-slim` | `debian:13-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0` | base image refresh |

### Still fixable after patching

| Severity | Vulnerability | Package | Installed | Fixed in | Where | Reason |
|---|---|---|---|---|---|---|
| MEDIUM | CVE-2026-33997 | `github.com/docker/docker` | `v28.5.2+incompatible` | `29.3.1` | source (`trivy fs`): `go.mod` | needs-human: fix requires a bump beyond the `minor` policy |
| MEDIUM | CVE-2026-92542 | `github.com/docker/docker` | `v28.5.2+incompatible` | `25.0.19-0.20260930191804-250d0dd1b699` | source (`trivy fs`): `go.mod` | no fixed version above installed (fixed: 25.0.19-0.20260930191804-250d0dd1b699) |

### Upstream tests

✅ passed in 1.1 min — `make test CODECOV_OPTS=""`

### Notes

- github.com/docker/docker is frozen at v28.x `+incompatible` (moby moved to github.com/moby/moby/v2); CVEs fixed only in moby v29+ need upstream code changes and are tracked in vex/copacetic.yaml.
- build failed: command failed (1): docker buildx build --platform linux/amd64 -t patcher.local/copa:v0.16.0-patched.dev --provenance=false -f /home/runner/work/_temp/work/copacetic/v0/src/Dockerfile.copa --build-arg CLI_VERSION=0.16.0 --label org.opencontainers.image.revision=52ed9252ec74b0efe4fd91779f942c4cf109c9
