## ✅ maven `3.10.3` — success

Upstream: https://github.com/carlossg/docker-maven @ `052a0698e6bb` (line `maven3`)

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 | 0 | 0 |
| image `maven-temurin-21-noble` | 0 / 0 / 2 / 2 | 0 / 0 / 0 / 0 | 4 | 0 |
| image `maven-temurin-17-noble` | 0 / 0 / 2 / 2 | 0 / 0 / 0 / 0 | 4 | 0 |

### Release gate (reported only (`gate.enforce: false`))

- image `maven-temurin-21-noble`: ✅ passes
  - ⚠️ maven-temurin-21-noble runs as root: give it a numeric non-root user (`user` on the recipe's image), or run it with runAsUser
- image `maven-temurin-17-noble`: ✅ passes
  - ⚠️ maven-temurin-17-noble runs as root: give it a numeric non-root user (`user` on the recipe's image), or run it with runAsUser

### Changes applied

| Ecosystem | File | Package | From | To | Why |
|---|---|---|---|---|---|
| dockerfile | `eclipse-temurin-17-noble/Dockerfile` | `eclipse-temurin` | `eclipse-temurin:17-jdk-noble` | `eclipse-temurin:17-jdk-noble@sha256:5f91a9572227f2c3a4bc660386ca2c07eb2d280eec1d5f395fa08f4d18c9712e` | base image refresh |
| dockerfile | `eclipse-temurin-17-noble/Dockerfile` | `eclipse-temurin` | `eclipse-temurin:17-jdk-noble` | `eclipse-temurin:17-jdk-noble@sha256:5f91a9572227f2c3a4bc660386ca2c07eb2d280eec1d5f395fa08f4d18c9712e` | base image refresh |
| dockerfile | `eclipse-temurin-21-noble/Dockerfile` | `eclipse-temurin` | `eclipse-temurin:21-jdk-noble` | `eclipse-temurin:21-jdk-noble@sha256:a14f6874e06bff96fbb3eba067a30fdb3581cf6ec59e1666b0e32b8635242138` | base image refresh |

### Upstream tests

✅ passed in 2.7 min — `for t in eclipse-temurin-21-noble eclipse-temurin-17-noble; do TAG=$t bats tests/tests.bats ; done`

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| maven-temurin-21-noble | `patcher.local/maven:3.10.3-eclipse-temurin-21-noble-patched.dev-copa` | root (no `USER`) | ✅ `mvn -v`, ✅ `mvn -B -emp smoke` | patched (OS): 4 total, 4 patched, 0 skipped |
| maven-temurin-17-noble | `patcher.local/maven:3.10.3-eclipse-temurin-17-noble-patched.dev-copa` | root (no `USER`) | ✅ `mvn -v`, ✅ `mvn -B -emp smoke` | patched (OS): 4 total, 4 patched, 0 skipped |

### Notes

- Maven's own jars (/usr/share/maven) only change with a Maven release (upstream's update-maven-version.sh). Until then, vulnerable ones are swapped for fixed releases from Maven Central (`bundledJars`); a swapped jar keeps its old file name.
