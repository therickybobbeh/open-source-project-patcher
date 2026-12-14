## ✅ strimzi `1.4.0` — success

Upstream: https://github.com/strimzi/strimzi-kafka-operator @ `9c7d2e670383` (line `1`)

> **Upgrade:** `1.3.1` → `1.4.0`, a minor release ([release notes](https://github.com/strimzi/strimzi-kafka-operator/releases/tag/1.4.0)). The daily merge round leaves it for a person: merge it by hand once you've read what changed.

### Fixable vulnerabilities (critical / high / medium / low)

| Artifact | Before | After | Fixed | New |
|---|---|---|---|---|
| source (`trivy fs`) | 0 / 21 / 14 / 7 | 0 / 0 / 0 / 0 | 42 | 0 |
| image `strimzi-operator` | 0 / 3 / 2 / 1 | 0 / 0 / 0 / 0 | 6 | 0 |

### Release gate (reported only (`gate.enforce: false`))

- image `strimzi-operator`: ✅ passes

### Changes applied

| Ecosystem | File | Package | From | To | Why |
|---|---|---|---|---|---|
| maven | `pom.xml` | `at.yawk.lz4:lz4-java` | `1.11.2` | `1.11.4` | CVE-2026-106449, CVE-2026-106450, CVE-2026-106451 |
| maven | `pom.xml` | `org.xerial.snappy:snappy-java` | `1.1.10.7` | `1.1.10.9` | CVE-2026-108106, CVE-2026-116590, CVE-2026-93451 |
| dockerfile | `docker-images/base/Dockerfile` | `registry.access.redhat.com/ubi9/ubi-micro` | `ubi-micro:latest` | `ubi-micro:latest@sha256:9a20f9b755ac6d976f5259bc482b244d61afc340fd3b435f4465d5b4c7ba6d50` | base image refresh |
| dockerfile | `docker-images/base/Dockerfile` | `registry.access.redhat.com/ubi9/ubi-minimal` | `ubi-minimal:latest` | `ubi-minimal:latest@sha256:969c614c9128a36df6652a1b2a4e8cd20f3bb8ee0e95b4a2942389d374e82d74` | base image refresh |
| dockerfile | `docker-images/base/Dockerfile` | `registry.access.redhat.com/ubi9/ubi-micro` | `ubi-micro:latest` | `ubi-micro:latest@sha256:9a20f9b755ac6d976f5259bc482b244d61afc340fd3b435f4465d5b4c7ba6d50` | base image refresh |

### Upstream tests

✅ passed in 11.8 min — `mvn -B -ntp -DskipITs -Dsurefire.rerunFailingTestsCount=2 -pl '!systemtest'  install`

### Images

| Image | Ref | Runs as | Smoke | Copa |
|---|---|---|---|---|
| strimzi-operator | `patcher.local/strimzi-operator:1.4.0-patched.dev` | `1001` | - | no fixable OS packages |

### Notes

- The Kafka image (quay.io/strimzi/kafka, Strimzi's default Kafka version) is its own recipe (strimzi-kafka).
- The maven-builder image is its own recipe (strimzi-maven-builder).
