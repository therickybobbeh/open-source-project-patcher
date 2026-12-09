## ✅ otelcol-contrib `v0.166.0` — success

Upstream: https://github.com/open-telemetry/opentelemetry-collector-releases @ `d104c3ca0d40` (line `v0`)

> **Upgrade:** `v0.165.0` → `v0.166.0`, a minor release ([release notes](https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0)). The daily merge round leaves it for a person: merge it by hand once you've read what changed.

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 | 0 | 0 |
| image `opentelemetry-collector-contrib` | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 | 3 | 0 |

- `CVE-2026-97044` is still in image `opentelemetry-collector-contrib` (`otelcol-contrib`), in `golang.org/x/net` v0.63.0, fixed in 0.64.0: not counted as fixed
- `CVE-2026-97047` is still in image `opentelemetry-collector-contrib` (`otelcol-contrib`), in `golang.org/x/net` v0.63.0, fixed in 0.64.0: not counted as fixed

### Release gate (reported only (`gate.enforce: false`))

- image `opentelemetry-collector-contrib`: ✅ passes

### Still fixable after patching

| Severity | Vulnerability | Package | Installed | Fixed in | Where | Reason |
|---|---|---|---|---|---|---|
| UNKNOWN | CVE-2026-97044 | `golang.org/x/net` | `v0.63.0` | `0.64.0` | source (`trivy fs`): `distributions/otelcol-contrib/gen/go.mod` | cooldown: v0.64.0 released 0 day(s) ago (eligible 2026-12-15) |
| UNKNOWN | CVE-2026-97047 | `golang.org/x/net` | `v0.63.0` | `0.64.0` | source (`trivy fs`): `distributions/otelcol-contrib/gen/go.mod` | cooldown: v0.64.0 released 0 day(s) ago (eligible 2026-12-15) |
| UNKNOWN | CVE-2026-97044 | `golang.org/x/net` | `v0.63.0` | `0.64.0` | image `opentelemetry-collector-contrib` | cooldown: v0.64.0 released 0 day(s) ago (eligible 2026-12-15) |
| UNKNOWN | CVE-2026-97047 | `golang.org/x/net` | `v0.63.0` | `0.64.0` | image `opentelemetry-collector-contrib` | cooldown: v0.64.0 released 0 day(s) ago (eligible 2026-12-15) |
| UNKNOWN | CVE-2026-97050 | `stdlib` | `v1.26.12` | `1.27.5` | image `opentelemetry-collector-contrib` | the Go toolchain used for the build is older than the fix (no newer patch release of that Go line yet?) |

### Newer releases beyond the policy (not applied)

- `alpine` → `3.25` in `distributions/otelcol-contrib/Dockerfile`: newer tag 3.25 exists beyond the `patch` level for base images (set `level: minor` on this dockerfile ecosystem, or bump it in patches/)

### Upstream tests

Not run.

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| opentelemetry-collector-contrib | `patcher.local/opentelemetry-collector-contrib:0.166.0-patched.dev` | `10001:10001` | ✅ `--version`, ✅ `components`, ✅ `validate --config /etc/otelcol-contrib/config.yaml` | no fixable OS packages |

### Notes

- The generated module has no tests of its own (the components' tests live in opentelemetry-collector-contrib, 1,000+ modules); the build, `components` and `validate` against the default config are the checks.
- Releases come every two weeks. The v0 line follows the newest; the pinned line patches the version we run.
- No dependency bumps: this patch set is a rebuild of upstream's source, whose image(s) fix 5 finding(s) that upstream's have.
