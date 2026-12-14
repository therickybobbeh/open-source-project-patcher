## ✅ strimzi-maven-builder `1.4.0` — success

Upstream: https://github.com/strimzi/strimzi-kafka-operator @ `9c7d2e670383` (line `1`)

> **Upgrade:** `1.3.1` → `1.4.0`, a minor release ([release notes](https://github.com/strimzi/strimzi-kafka-operator/releases/tag/1.4.0)). The daily merge round leaves it for a person: merge it by hand once you've read what changed.

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 | 0 | 0 |
| image `strimzi-maven-builder` | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 | 0 | 0 |

### Release gate (reported only (`gate.enforce: false`))

- image `strimzi-maven-builder`: ✅ passes

### Changes applied

| Ecosystem | File | Package | From | To | Why |
|---|---|---|---|---|---|
| dockerfile | `docker-images/maven-builder/Dockerfile` | `registry.access.redhat.com/ubi9/ubi-micro` | `ubi-micro:latest` | `ubi-micro:latest@sha256:9a20f9b755ac6d976f5259bc482b244d61afc340fd3b435f4465d5b4c7ba6d50` | base image refresh |
| dockerfile | `docker-images/maven-builder/Dockerfile` | `registry.access.redhat.com/ubi9/ubi-minimal` | `ubi-minimal:latest` | `ubi-minimal:latest@sha256:969c614c9128a36df6652a1b2a4e8cd20f3bb8ee0e95b4a2942389d374e82d74` | base image refresh |
| dockerfile | `docker-images/maven-builder/Dockerfile` | `registry.access.redhat.com/ubi9/ubi-micro` | `ubi-micro:latest` | `ubi-micro:latest@sha256:9a20f9b755ac6d976f5259bc482b244d61afc340fd3b435f4465d5b4c7ba6d50` | base image refresh |

### Upstream tests

Not run.

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| strimzi-maven-builder | `patcher.local/strimzi-maven-builder:1.4.0-patched.dev` | `1001` | ✅ `mvn -v` | no fixable OS packages |
