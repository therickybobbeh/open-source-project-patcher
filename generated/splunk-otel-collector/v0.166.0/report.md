## ✅ splunk-otel-collector `v0.166.0` — success

Upstream: https://github.com/signalfx/splunk-otel-collector @ `444badc2061b` (line `v0`)

> **Upgrade:** `v0.164.0` → `v0.166.0`, a minor release ([release notes](https://github.com/signalfx/splunk-otel-collector/releases/tag/v0.166.0)). The daily merge round leaves it for a person: merge it by hand once you've read what changed.
Attempts: full plan: tests failed → unpatched baseline: tests passed → capped at patch: tests passed

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 1 / 0 / 0 / 0 | 1 / 0 / 0 / 0 | 0 | 0 |
| image `splunk-otel-collector` | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 | 0 | 0 |

### Release gate (reported only (`gate.enforce: false`))

- image `splunk-otel-collector`: ✅ passes

### Changes applied

| Ecosystem | File | Package | From | To | Why |
|---|---|---|---|---|---|
| dockerfile | `cmd/otelcol/Dockerfile` | `docker.io/alpine` | `alpine:3.24` | `alpine:3.24@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf` | base image refresh |
| dockerfile | `cmd/otelcol/Dockerfile` | `docker.io/alpine` | `alpine:3.17.0` | `alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf` | 3.17.0 -> 3.24.4 (minVersions: the 3.24 line) |
| dockerfile | `cmd/otelcol/Dockerfile` | `docker.io/debian` | `debian:13` | `debian:13@sha256:3cda3ca472ce45507a5109c6a3907093e24d9ae67d55954c9a07a45665dafba2` | base image refresh |

### Still fixable after patching

| Severity | Vulnerability | Package | Installed | Fixed in | Where | Reason |
|---|---|---|---|---|---|---|
| CRITICAL | CVE-2026-130001 | `mustache` | `0.99.8` | `>= 1.1.3` | source (`trivy fs`): `instrumentation/packaging/fpm/Gemfile.lock` | not addressed - investigate |
| UNKNOWN | GO-2026-5932 | `golang.org/x/crypto` | `v0.58.0` | `0.58.1-0.20261009181718-2f1f834330b2` | source (`trivy fs`): `internal/signalfx-agent/go.mod` | needs-human: fix requires a bump beyond the `patch` policy |
| UNKNOWN | GO-2026-5932 | `golang.org/x/crypto` | `v0.58.0` | `0.58.1-0.20261009181718-2f1f834330b2` | source (`trivy fs`): `pkg/receiver/smartagentreceiver/go.mod` | needs-human: fix requires a bump beyond the `patch` policy |

### Newer releases beyond the policy (not applied)

- `docker.io/alpine` → `3.25` in `cmd/otelcol/Dockerfile`: newer tag 3.25 exists beyond the `patch` level for base images (set `level: minor` on this dockerfile ecosystem, or bump it in patches/)
- `docker.io/alpine` → `3.25.0` in `cmd/otelcol/Dockerfile`: newer tag 3.25.0 exists beyond the `patch` level for base images (set `level: minor` on this dockerfile ecosystem, or bump it in patches/)

### Upstream tests

✅ passed in 3.1 min — `make test-all`

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| splunk-otel-collector | `patcher.local/splunk-otel-collector:0.166.0-patched.dev` | `999:999` | ✅ `--version`, ✅ `validate` | no fixable OS packages |

### VEX suggestions (govulncheck reachability)

Draft statements in `vex-suggestions.yaml`; review, then copy what you accept into `vex/splunk-otel-collector.yaml`.

| Vulnerability | Package | Suggested | Evidence |
|---|---|---|---|
| GO-2026-5932 | `golang.org/x/crypto` | vulnerable_code_not_present | govulncheck (v1.9.0): the vulnerable package of golang.org/x/crypto is not imported |

### Notes

- Published on quay.io only (not Docker Hub). Every command except --version and --help needs SPLUNK_ACCESS_TOKEN and SPLUNK_REALM, so the smoke tests pass placeholders.
- We ran 0.147.0, which still has the Smart Agent bundle; this recipe patches the newest release to upgrade to.
