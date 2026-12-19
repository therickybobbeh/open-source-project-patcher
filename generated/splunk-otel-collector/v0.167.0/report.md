## ✅ splunk-otel-collector `v0.167.0` — success

Upstream: https://github.com/signalfx/splunk-otel-collector @ `4981d502fee1` (line `v0`)

> **Upgrade:** `v0.164.0` → `v0.167.0`, a minor release ([release notes](https://github.com/signalfx/splunk-otel-collector/releases/tag/v0.167.0)). The daily merge round leaves it for a person: merge it by hand once you've read what changed.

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
| dockerfile | `cmd/otelcol/Dockerfile` | `docker.io/debian` | `debian:13` | `debian:13@sha256:a6a49c76a9f57125e5351d1fabd20e68b6ee5a0d4a2346dc95e793f240f081c9` | base image refresh |

### Still fixable after patching

| Severity | Vulnerability | Package | Installed | Fixed in | Where | Reason |
|---|---|---|---|---|---|---|
| CRITICAL | CVE-2026-130001 | `mustache` | `0.99.8` | `>= 1.1.3` | source (`trivy fs`): `instrumentation/packaging/fpm/Gemfile.lock` | not addressed - investigate |

### Newer releases beyond the policy (not applied)

- `docker.io/alpine` → `3.25` in `cmd/otelcol/Dockerfile`: newer tag 3.25 exists beyond the `patch` level for base images (set `level: minor` on this dockerfile ecosystem, or bump it in patches/)
- `docker.io/alpine` → `3.25.1` in `cmd/otelcol/Dockerfile`: newer tag 3.25.1 exists beyond the `patch` level for base images (set `level: minor` on this dockerfile ecosystem, or bump it in patches/)

### Upstream tests

✅ passed in 17.7 min — `make test-all`

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| splunk-otel-collector | `patcher.local/splunk-otel-collector:0.167.0-patched.dev` | `999:999` | ✅ `--version`, ✅ `validate` | no fixable OS packages |

### Notes

- Published on quay.io only (not Docker Hub). Every command except --version and --help needs SPLUNK_ACCESS_TOKEN and SPLUNK_REALM, so the smoke tests pass placeholders.
- We ran 0.147.0, which still has the Smart Agent bundle; this recipe patches the newest release to upgrade to.
