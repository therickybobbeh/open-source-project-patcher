## ✅ trivy-operator `v0.37.0` — success

Upstream: https://github.com/aquasecurity/trivy-operator @ `afd392c9a699` (line `v0`)

> **Upgrade:** `v0.36.1` → `v0.37.0`, a minor release ([release notes](https://github.com/aquasecurity/trivy-operator/releases/tag/v0.37.0)). The daily merge round leaves it for a person: merge it by hand once you've read what changed.

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 | 0 | 0 |
| image `trivy-operator` | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 | 0 | 0 |

### Release gate (reported only (`gate.enforce: false`))

- image `trivy-operator`: ✅ passes

### Changes applied

| Ecosystem | File | Package | From | To | Why |
|---|---|---|---|---|---|
| dockerfile | `build/trivy-operator/Dockerfile` | `alpine` | `alpine:3.24.2` | `alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf` | 3.24.2 -> 3.24.4 |

### Newer releases beyond the policy (not applied)

- `alpine` → `3.25.0` in `build/trivy-operator/Dockerfile`: newer tag 3.25.0 exists beyond the `patch` level for base images (set `level: minor` on this dockerfile ecosystem, or bump it in patches/)

### Upstream tests

✅ passed in 4.1 min — `go test -v -short -timeout 60s  ./...`

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| trivy-operator | `patcher.local/trivy-operator:0.37.0-patched.dev` | `10000` | - | no fixable OS packages |

### Notes

- Only the default Alpine image is built. Upstream's `-ubi9` and `-ubi9-fips` variants (and s390x/ppc64le) are not.
- Scan jobs run a separate Trivy image (Helm values `trivy.image.registry`, `trivy.image.repository`, `trivy.image.tag`); point them at the patched image of the `trivy` recipe.
