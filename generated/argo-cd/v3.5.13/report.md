## ✅ argo-cd `v3.5.13` — success

Upstream: https://github.com/argoproj/argo-cd @ `f06be9c84754` (line `v3.5`)

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 0 / 22 / 28 / 6 | 0 / 2 / 4 / 0 | 56 | 0 |
| image `argocd` | 0 / 33 / 45 / 2 | 0 / 0 / 1 / 0 | 105 | 0 |

### Release gate (reported only (`gate.enforce: false`))

- image `argocd`: ✅ passes

### Changes applied

| Ecosystem | File | Package | From | To | Why |
|---|---|---|---|---|---|
| gomod | `go.mod` | `go.opentelemetry.io/otel/sdk` | `v1.46.0` | `v1.47.0` | CVE-2026-128085 |
| gomod | `go.mod` | `go.opentelemetry.io/otel/trace` | `v1.46.0` | `v1.47.0` | CVE-2026-128085 |
| gomod | `go.mod` | `golang.org/x/net` | `v0.59.0` | `v0.64.0` | CVE-2026-78659, CVE-2026-78660, CVE-2026-78661, CVE-2026-78663, CVE-2026-78669, CVE-2026-97032, CVE-2026-97044, CVE-2026 |
| gomod | `go.mod` | `golang.org/x/crypto` | `v0.57.0` | `v0.59.0` | GO-2026-5932 |
| gomod | `gitops-engine/go.mod` | `go.opentelemetry.io/otel/trace` | `v1.41.0` | `v1.47.0` | CVE-2026-128085 |
| gomod | `gitops-engine/go.mod` | `golang.org/x/net` | `v0.53.0` | `v0.64.0` | CVE-2026-25680, CVE-2026-25681, CVE-2026-27136, CVE-2026-39821, CVE-2026-42502, CVE-2026-42506, CVE-2026-46600, CVE-2026 |
| gomod | `gitops-engine/go.mod` | `golang.org/x/sys` | `v0.43.0` | `v0.44.0` | CVE-2026-39824 |
| gomod | `gitops-engine/go.mod` | `golang.org/x/text` | `v0.36.0` | `v0.41.0` | CVE-2026-56851, CVE-2026-56852 |
| pnpm | `ui/pnpm-lock.yaml` | `brace-expansion` | `1.1.14` | `1.1.21` | CVE-2026-102276, CVE-2026-102277, CVE-2026-102278, CVE-2026-13149, CVE-2026-14257, CVE-2026-69152 |
| pnpm | `ui/pnpm-lock.yaml` | `brace-expansion` | `2.1.0` | `2.1.7` | CVE-2026-102276, CVE-2026-102277, CVE-2026-102278, CVE-2026-13149, CVE-2026-14257, CVE-2026-69152 |
| pnpm | `ui/pnpm-lock.yaml` | `dompurify` | `3.4.13` | `3.5.0` | CVE-2026-140391, CVE-2026-144292, GHSA-6688-9rhm-gjv2, GHSA-c6gr-qvv4-5v3f, GHSA-cg2g-xh64-v4q7, GHSA-mrv2-3pqr-j5jr, GH |
| pnpm | `ui/pnpm-lock.yaml` | `fast-xml-parser` | `5.8.0` | `5.12.1` | CVE-2026-126066, CVE-2026-141469 |
| pnpm | `ui/pnpm-lock.yaml` | `form-data` | `4.0.5` | `4.0.6` | CVE-2026-12143 |
| pnpm | `ui/pnpm-lock.yaml` | `js-yaml` | `4.1.1` | `4.3.2` | CVE-2026-53550, CVE-2026-59869, CVE-2026-84375, GHSA-5p4m-2wfm-xmqj |
| pnpm | `ui/pnpm-lock.yaml` | `js-yaml` | `4.3.0` | `4.3.2` | CVE-2026-84375, GHSA-5p4m-2wfm-xmqj |
| pnpm | `ui/pnpm-lock.yaml` | `moment` | `2.30.1` | `2.31.0` | CVE-2026-17495 |
| pnpm | `ui/pnpm-lock.yaml` | `qs` | `6.15.2` | `6.16.1` | CVE-2026-110816, CVE-2026-82417, CVE-2026-82562 |
| dockerfile | `Dockerfile` | `docker.io/library/golang` | `golang:1.26.12@sha256:805f66418d40714e1e2d270cf9f67d6e5e058bb059f0a39d3e51e924b27e33a8` | `golang:1.26.12@sha256:5f240956f965ebed294243ca174e775f8357e25d3a7bce8923d69c0909b08f7f` | base image refresh |
| dockerfile | `Dockerfile` | `docker.io/library/golang` | `golang:1.26.12@sha256:805f66418d40714e1e2d270cf9f67d6e5e058bb059f0a39d3e51e924b27e33a8` | `golang:1.26.12@sha256:5f240956f965ebed294243ca174e775f8357e25d3a7bce8923d69c0909b08f7f` | base image refresh |

### Still fixable after patching

| Severity | Vulnerability | Package | Installed | Fixed in | Where | Reason |
|---|---|---|---|---|---|---|
| HIGH | CVE-2026-48801 | `linkify-it` | `3.0.3` | `5.0.1` | source (`trivy fs`): `ui/pnpm-lock.yaml` | needs-human: fix requires a bump beyond the `minor` policy |
| HIGH | CVE-2026-59887 | `linkify-it` | `3.0.3` | `5.0.2` | source (`trivy fs`): `ui/pnpm-lock.yaml` | needs-human: fix requires a bump beyond the `minor` policy |
| MEDIUM | GHSA-67mh-4wv8-2f99 | `esbuild` | `0.18.20` | `0.25.0` | source (`trivy fs`): `ui/pnpm-lock.yaml` | needs-human: fix requires a bump beyond the `minor` policy |
| MEDIUM | CVE-2026-118764 | `minimatch` | `9.0.9` | `11.0.1` | source (`trivy fs`): `ui/pnpm-lock.yaml` | needs-human: fix requires a bump beyond the `minor` policy |
| MEDIUM | CVE-2026-140006 | `minimatch` | `9.0.9` | `11.0.8` | source (`trivy fs`): `ui/pnpm-lock.yaml` | needs-human: fix requires a bump beyond the `minor` policy |
| MEDIUM | CVE-2026-97054 | `stdlib` | `v1.27.3` | `1.26.11, 1.27.4` | image `argocd` | in bundled artifact `usr/bin/pebble` (not built from this source) |
| MEDIUM | CVE-2026-41907 | `uuid` | `9.0.1` | `11.1.1, 12.0.1, 13.0.1` | source (`trivy fs`): `ui/pnpm-lock.yaml` | needs-human: fix requires a bump beyond the `minor` policy |
| UNKNOWN | CVE-2026-97044 | `stdlib` | `v1.27.3` | `1.26.12, 1.27.5` | image `argocd` | in bundled artifact `usr/bin/pebble` (not built from this source) |
| UNKNOWN | CVE-2026-97047 | `stdlib` | `v1.27.3` | `1.26.12, 1.27.5` | image `argocd` | in bundled artifact `usr/bin/pebble` (not built from this source) |
| UNKNOWN | CVE-2026-97048 | `stdlib` | `v1.27.3` | `1.26.12, 1.27.5` | image `argocd` | in bundled artifact `usr/bin/pebble` (not built from this source) |
| UNKNOWN | CVE-2026-97049 | `stdlib` | `v1.27.3` | `1.26.12, 1.27.5` | image `argocd` | in bundled artifact `usr/bin/pebble` (not built from this source) |
| UNKNOWN | CVE-2026-97050 | `stdlib` | `v1.27.3` | `1.27.5` | image `argocd` | in bundled artifact `usr/bin/pebble` (not built from this source) |
| UNKNOWN | CVE-2026-97053 | `stdlib` | `v1.27.3` | `1.26.12, 1.27.5` | image `argocd` | in bundled artifact `usr/bin/pebble` (not built from this source) |

### Newer releases beyond the policy (not applied)

- `docker.io/library/golang` → `1.27.5` in `Dockerfile`: newer tag 1.27.5 exists beyond the `patch` level for base images (set `level: minor` on this dockerfile ecosystem, or bump it in patches/)
- `docker.io/library/node` → `24.24.0` in `Dockerfile`: newer tag 24.24.0 exists beyond the `patch` level for base images (set `level: minor` on this dockerfile ecosystem, or bump it in patches/)

### Upstream tests

✅ passed in 8.4 min — `make test-local`

Skipped tests (from `skips/argo-cd.yaml`):

| Match | Reason | Owner | Expires |
|---|---|---|---|
| `^TestIndex$` | Downloads the live argo-helm index (argoproj.github.io); fails on network flakes, unrelated to dependency updates | platform-team | 2027-04-30 |
| `^Test_nativeHelmChart_ExtractChart$` | Pulls a chart from the live argo-helm repository | platform-team | 2027-04-30 |
| `^TestVerifyCommitSignature$` | Fetches the whole argo-cd repository with tags from GitHub (util/git); timed out after 90s on 2026-11-03 while the unpatched baseline's fetch made it, unrelated to dependency updates | platform-team | 2027-04-30 |

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| argocd | `patcher.local/argocd:v3.5.13-patched.dev` | `999` | ✅ `argocd version --client` | no fixable OS packages |

### Bundled components (rebuilt from source and swapped in)

| Image | Component | Path | Version | Status | Bumps | Tests | Notes |
|---|---|---|---|---|---|---|---|
| argocd | helm | `/usr/local/bin/helm` | 4.2.1 | success | 15 | passed | version from hack/tool-versions.sh |
| argocd | kustomize | `/usr/local/bin/kustomize` | 5.8.3 | no-changes | 0 | passed | version from hack/tool-versions.sh |
| argocd | git-lfs | `/usr/local/bin/git-lfs` | 3.8.1 | success | 5 | passed | version from hack/tool-versions.sh |

### Notes

- helm, kustomize and git-lfs are rebuilt from source at the versions in hack/tool-versions.sh (components); moving to a newer tool version still needs a patch that updates tool-versions.sh and hack/installers/checksums/.
- End-to-end tests (k3s cluster) are not part of `make test-local` and are not run.
- brace-expansion 3.0.3 was withdrawn by its registry (contains bloat files); 3.0.4 considered instead
