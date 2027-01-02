## ✅ trivy `v0.77.0` — success

Upstream: https://github.com/aquasecurity/trivy @ `4443afacf0ed` (line `v0`)

> **Upgrade:** `v0.76.2` → `v0.77.0`, a minor release ([release notes](https://github.com/aquasecurity/trivy/releases/tag/v0.77.0)). The daily merge round leaves it for a person: merge it by hand once you've read what changed.

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 0 / 1 / 10 / 0 | 0 / 0 / 2 / 0 | 9 | 0 |
| image `trivy` | 0 / 14 / 19 / 7 | 0 / 0 / 0 / 0 | 40 | 0 |

### Release gate (reported only (`gate.enforce: false`))

- image `trivy`: ✅ passes
  - ⚠️ trivy runs as root: give it a numeric non-root user (`user` on the recipe's image), or run it with runAsUser

### Changes applied

| Ecosystem | File | Package | From | To | Why |
|---|---|---|---|---|---|
| gomod | `go.mod` | `go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc` | `v1.47.0` | `v1.48.0` | CVE-2026-162186, CVE-2026-162188, CVE-2026-162195 |
| gomod | `go.mod` | `go.opentelemetry.io/otel/exporters/otlp/otlptrace` | `v1.47.0` | `v1.48.0` | CVE-2026-162188 |
| gomod | `go.mod` | `go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc` | `v1.47.0` | `v1.48.0` | CVE-2026-162186, CVE-2026-162188, CVE-2026-162195 |
| gomod | `go.mod` | `golang.org/x/net` | `v0.62.0` | `v0.64.0` | CVE-2026-97044, CVE-2026-97047 |
| dockerfile | `Dockerfile` | `alpine` | `alpine:3.24.3` | `alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf` | 3.24.3 -> 3.24.4 |

### Still fixable after patching

| Severity | Vulnerability | Package | Installed | Fixed in | Where | Reason |
|---|---|---|---|---|---|---|
| MEDIUM | CVE-2026-33997 | `github.com/docker/docker` | `v28.5.2+incompatible` | `29.3.1` | source (`trivy fs`): `go.mod` | needs-human: fix requires a bump beyond the `minor` policy |
| MEDIUM | CVE-2026-92542 | `github.com/docker/docker` | `v28.5.2+incompatible` | `25.0.19-0.20260930191804-250d0dd1b699` | source (`trivy fs`): `go.mod` | no fixed version above installed (fixed: 25.0.19-0.20260930191804-250d0dd1b699) |

### Newer releases beyond the policy (not applied)

- `alpine` → `3.25.1` in `Dockerfile`: newer tag 3.25.1 exists beyond the `patch` level for base images (set `level: minor` on this dockerfile ecosystem, or bump it in patches/)

### Upstream tests

✅ passed in 8.3 min — `go tool mage test:unit`

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| trivy | `patcher.local/trivy:0.77.0-patched.dev` | root (no `USER`) | ✅ `--version` | no fixable OS packages |

### Notes

- Trivy's release channels were compromised in March 2026 (GHSA-69fq-xp46-6x23). The patcher image should use this rebuilt Trivy, pinned by digest.
