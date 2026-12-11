## ✅ trivy `v0.77.0` — success

Upstream: https://github.com/aquasecurity/trivy @ `4443afacf0ed` (line `v0`)

> **Upgrade:** `v0.76.2` → `v0.77.0`, a minor release ([release notes](https://github.com/aquasecurity/trivy/releases/tag/v0.77.0)). The daily merge round leaves it for a person: merge it by hand once you've read what changed.

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 0 / 0 / 2 / 0 | 0 / 0 / 2 / 0 | 0 | 0 |
| image `trivy` | 0 / 2 / 4 / 4 | 0 / 0 / 0 / 0 | 14 | 0 |

- `CVE-2026-97044` is still in image `trivy` (`usr/local/bin/trivy`), in `golang.org/x/net` v0.62.0, fixed in 0.64.0: not counted as fixed
- `CVE-2026-97047` is still in image `trivy` (`usr/local/bin/trivy`), in `golang.org/x/net` v0.62.0, fixed in 0.64.0: not counted as fixed

### Release gate (reported only (`gate.enforce: false`))

- image `trivy`: ✅ passes
  - ⚠️ trivy runs as root: give it a numeric non-root user (`user` on the recipe's image), or run it with runAsUser

### Changes applied

| Ecosystem | File | Package | From | To | Why |
|---|---|---|---|---|---|
| dockerfile | `Dockerfile` | `alpine` | `alpine:3.24.3` | `alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf` | 3.24.3 -> 3.24.4 |

### Still fixable after patching

| Severity | Vulnerability | Package | Installed | Fixed in | Where | Reason |
|---|---|---|---|---|---|---|
| MEDIUM | CVE-2026-33997 | `github.com/docker/docker` | `v28.5.2+incompatible` | `29.3.1` | source (`trivy fs`): `go.mod` | needs-human: fix requires a bump beyond the `minor` policy |
| MEDIUM | CVE-2026-92542 | `github.com/docker/docker` | `v28.5.2+incompatible` | `25.0.19-0.20260930191804-250d0dd1b699` | source (`trivy fs`): `go.mod` | no fixed version above installed (fixed: 25.0.19-0.20260930191804-250d0dd1b699) |
| UNKNOWN | CVE-2026-97044 | `golang.org/x/net` | `v0.62.0` | `0.64.0` | source (`trivy fs`): `go.mod` | cooldown: v0.64.0 released 3 day(s) ago (eligible 2026-12-15) |
| UNKNOWN | CVE-2026-97047 | `golang.org/x/net` | `v0.62.0` | `0.64.0` | source (`trivy fs`): `go.mod` | cooldown: v0.64.0 released 3 day(s) ago (eligible 2026-12-15) |
| UNKNOWN | CVE-2026-97044 | `golang.org/x/net` | `v0.62.0` | `0.64.0` | image `trivy` | cooldown: v0.64.0 released 3 day(s) ago (eligible 2026-12-15) |
| UNKNOWN | CVE-2026-97047 | `golang.org/x/net` | `v0.62.0` | `0.64.0` | image `trivy` | cooldown: v0.64.0 released 3 day(s) ago (eligible 2026-12-15) |

### Newer releases beyond the policy (not applied)

- `alpine` → `3.25.0` in `Dockerfile`: newer tag 3.25.0 exists beyond the `patch` level for base images (set `level: minor` on this dockerfile ecosystem, or bump it in patches/)

### Upstream tests

✅ passed in 11.8 min — `go tool mage test:unit`

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| trivy | `patcher.local/trivy:0.77.0-patched.dev` | root (no `USER`) | ✅ `--version` | no fixable OS packages |

### VEX suggestions (govulncheck reachability)

Draft statements in `vex-suggestions.yaml`; review, then copy what you accept into `vex/trivy.yaml`.

| Vulnerability | Package | Suggested | Evidence |
|---|---|---|---|
| CVE-2026-97047 | `golang.org/x/net` | vulnerable_code_not_in_execute_path | govulncheck (v1.9.0): golang.org/x/net is imported but the vulnerable function is never called |

### Notes

- Trivy's release channels were compromised in March 2026 (GHSA-69fq-xp46-6x23). The patcher image should use this rebuilt Trivy, pinned by digest.
