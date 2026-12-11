## ✅ kafka-exporter `v1.11.0` — success

Upstream: https://github.com/danielqsj/kafka_exporter @ `c08240632142` (line `kafka-exporter-1.11.0`)

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 0 / 2 / 1 / 0 | 0 / 0 / 0 / 0 | 4 | 0 |

### Changes applied

| Ecosystem | File | Package | From | To | Why |
|---|---|---|---|---|---|
| gomod | `go.mod` | `github.com/klauspost/compress` | `v1.20.0` | `v1.20.2` | CVE-2026-116591 |
| gomod | `go.mod` | `golang.org/x/net` | `v0.60.0` | `v0.62.0` | CVE-2026-78661, CVE-2026-97045 |
| gomod | `go.mod` | `golang.org/x/crypto` | `v0.57.0` | `v0.59.0` | GO-2026-5932 |

### Still fixable after patching

| Severity | Vulnerability | Package | Installed | Fixed in | Where | Reason |
|---|---|---|---|---|---|---|
| UNKNOWN | CVE-2026-97044 | `golang.org/x/net` | `v0.62.0` | `0.64.0` | source (`trivy fs`): `go.mod` | cooldown: v0.64.0 released 3 day(s) ago (eligible 2026-12-15) |
| UNKNOWN | CVE-2026-97047 | `golang.org/x/net` | `v0.62.0` | `0.64.0` | source (`trivy fs`): `go.mod` | cooldown: v0.64.0 released 3 day(s) ago (eligible 2026-12-15) |

### Upstream tests

✅ passed in 0.3 min — `go test -short  ./...`

### VEX suggestions (govulncheck reachability)

Draft statements in `vex-suggestions.yaml`; review, then copy what you accept into `vex/kafka-exporter.yaml`.

| Vulnerability | Package | Suggested | Evidence |
|---|---|---|---|
| CVE-2026-97044 | `golang.org/x/net` | vulnerable_code_not_present | govulncheck (v1.9.0): the vulnerable package of golang.org/x/net is not imported |
| CVE-2026-97047 | `golang.org/x/net` | vulnerable_code_not_present | govulncheck (v1.9.0): the vulnerable package of golang.org/x/net is not imported |
