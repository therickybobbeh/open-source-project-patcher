## ✅ redis `v8.10.4` — success

Upstream: https://github.com/redis/docker-library-redis @ `d391b7eac6f4` (line `v8.10`)

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 | 0 | 0 |
| image `redis` | 0 / 0 / 0 / 2 | 0 / 0 / 0 / 0 | 2 | 0 |
| image `redis-alpine` | 0 / 3 / 0 / 0 | 0 / 0 / 0 / 0 | 3 | 0 |

### Release gate (reported only (`gate.enforce: false`))

- image `redis`: ✅ passes
  - ⚠️ redis runs as root: give it a numeric non-root user (`user` on the recipe's image), or run it with runAsUser
- image `redis-alpine`: ✅ passes
  - ⚠️ redis-alpine runs as root: give it a numeric non-root user (`user` on the recipe's image), or run it with runAsUser

### Changes applied

| Ecosystem | File | Package | From | To | Why |
|---|---|---|---|---|---|
| dockerfile | `debian/Dockerfile` | `debian` | `debian:trixie-slim` | `debian:trixie-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0` | base image refresh |
| dockerfile | `alpine/Dockerfile` | `alpine` | `alpine:3.23` | `alpine:3.23@sha256:469c9ea410b9215eaee7976ba6c0639039b444be8e5d638f7abbada189971eb2` | base image refresh |

### Newer releases beyond the policy (not applied)

- `alpine` → `3.25` in `alpine/Dockerfile`: newer tag 3.25 exists beyond the `patch` level for base images (set `level: minor` on this dockerfile ecosystem, or bump it in patches/)

### Upstream tests

✅ passed in 12.3 min — `cd .redis-src && ./runtest --clients 8 --tags -slow --dump-logs `

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| redis | `patcher.local/redis:8.10.4-patched.dev-copa` | root (no `USER`) | ✅ `redis-server --version` | patched (OS): 2 total, 2 patched, 0 skipped |
| redis-alpine | `patcher.local/redis:8.10.4-alpine-patched.dev-copa` | root (no `USER`) | ✅ `redis-server --version` | patched (OS): 3 total, 3 patched, 0 skipped |
