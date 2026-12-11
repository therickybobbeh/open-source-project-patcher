## ✅ apollo-operator `1.7.1` — success

Upstream: https://hub.docker.com/r/apollograph/operator @ `n/a` (line `v1`)

> **Not published** (`publish: false` in the recipe): merging records this patch set, but the release workflow pushes no image for this recipe.

> **First release of line `v1`.** The daily merge round leaves it for a person: merge it by hand.

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | n/a | n/a | 0 | 0 |
| image `apollo-operator 1.7.1` | 0 / 4 / 10 / 1 | 0 / 0 / 0 / 0 | 26 | 0 |
| image `apollo-bundle-loader 0.4.3` | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 | 0 | 0 |

### Release gate (reported only (`gate.enforce: false`))

- image `apollo-operator 1.7.1`: ✅ passes
- image `apollo-bundle-loader 0.4.3`: ✅ passes

### Still fixable after patching

| Severity | Vulnerability | Package | Installed | Fixed in | Where | Reason |
|---|---|---|---|---|---|---|
| UNKNOWN | CVE-2026-97050 | `stdlib` | `v1.26.12` | `1.27.5` | image `apollo-operator 1.7.1` | component `docker-credential-ecr-login` (rebuilt from source): not fixed there, see `components/docker-credential-ecr-login/report.md` |
| UNKNOWN | CVE-2026-97050 | `stdlib` | `v1.26.12` | `1.27.5` | image `apollo-operator 1.7.1` | component `docker-credential-gcr` (rebuilt from source): not fixed there, see `components/docker-credential-gcr/report.md` |

### Upstream tests

Not run.

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| apollo-operator 1.7.1 | `docker.io/apollograph/operator:1.7.1` | `1000` | - | no fixable OS packages |
| apollo-bundle-loader 0.4.3 | `docker.io/apollograph/bundle-loader:0.4.3` | `1000` | - | no fixable OS packages |

### Bundled components (rebuilt from source and swapped in)

| Image | Component | Path | Version | Status | Bumps | Tests | Notes |
|---|---|---|---|---|---|---|---|
| apollo-operator | docker-credential-ecr-login | `/usr/bin/docker-credential-ecr-login` | 0.13.0 | success | 2 | passed | version from `/usr/bin/docker-credential-ecr-login version` |
| apollo-operator | docker-credential-gcr | `/usr/bin/docker-credential-gcr` | 2.2.2 | no-changes | 0 | passed | version from Go build info |

### Notes

- The images have no OS package database, so Copa has nothing to patch. The credential helpers are rebuilt and swapped in (components); findings in the closed-source operator binary are reported and tracked in vex/apollo-operator.yaml until the vendor releases fixes.
- To run a patched Apollo Router under the operator, set `spec.deployment.podTemplate.image` on the Supergraph to the apollo-router image from this repo.
