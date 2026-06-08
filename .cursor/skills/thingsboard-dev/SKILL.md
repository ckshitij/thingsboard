---
name: thingsboard-dev
description: >-
  Build, test, and navigate the ThingsBoard monorepo (Maven Java backend,
  Angular ui-ngx frontend). Use when building modules, running tests, finding
  source by feature area, or working in application, common, dao, transport,
  rule-engine, msa, or ui-ngx.
---

# ThingsBoard Development

## Module map

Root Maven reactor (`pom.xml` modules):

| Module | Path | Role |
|--------|------|------|
| `application` | `application/` | Spring Boot server (`ThingsboardServerApplication`) |
| `common` | `common/` | Shared APIs, data models, transport, queue, cache |
| `dao` | `dao/` | Persistence layer |
| `rule-engine` | `rule-engine/` | Rule engine API and components |
| `transport` | `transport/` | MQTT, HTTP, CoAP, LwM2M, SNMP transports |
| `edqs` | `edqs/` | Entity data query service |
| `ui-ngx` | `ui-ngx/` | Angular 20 web UI |
| `msa` | `msa/` | Microservices (tb-node, js-executor, web-ui, docker) |
| `tools` | `tools/` | CLI utilities and migrators |
| `rest-client` | `rest-client/` | Java REST client |
| `monitoring` | `monitoring/` | Monitoring service |
| `netty-mqtt` | `netty-mqtt/` | Netty MQTT library |

**Frontend navigation:** `ui-ngx/structure.md` maps routes to `src/app/modules/home/pages/`. Path aliases: `@app/*`, `@core/*`, `@modules/*`, `@home/*`, `@shared/*`.

**Backend navigation:** Java packages under `org.thingsboard.server.*` in `application/src/main/java/`. Controllers, services, and transport tests mirror package names.

## Build

Full install (skip tests, skip packaging — fastest for dev):

```bash
export MAVEN_OPTS="-Xmx1024m"
export NODE_OPTIONS="--max_old_space_size=4096"
mvn clean install -T6 -DskipTests -Dpkg.skip=true
```

Build specific modules (also builds dependencies):

```bash
mvn clean install -T6 -DskipTests -Dpkg.skip=true --projects msa/web-ui --also-make
```

Or use `./build.sh [comma-separated-projects]` (same flags, formats license headers).

**Frontend only** (`ui-ngx/`):

```bash
cd ui-ngx && yarn install && yarn build:prod
```

**Packaging flags** (safe to skip for tests): `-Dpkg.skip=true` skips bootjar, deb, rpm, and zip. See `TEST_FAST.md` for details.

## Test

Set memory before running tests:

```bash
export MAVEN_OPTS="-Xmx1024m"
export NODE_OPTIONS="--max_old_space_size=4096"
export SUREFIRE_JAVA_OPTS="-Xmx1200m -Xss256k -XX:+ExitOnOutOfMemoryError"
```

Compile first, then test:

```bash
mvn clean install -T6 -DskipTests -Dpkg.skip=true
```

**Single module:**

```bash
mvn test -pl dao
mvn test -pl application -Dtest=org.thingsboard.server.controller.**ControllerTest
```

**Parallel test strategy** (heavy `application` module): split by package — see `TEST_FAST.md` for controller, edge, service, and transport splits with `-DforkCount` and `-Dparallel`.

**Black-box / integration tests:** `msa/black-box-tests/` — `mvn clean install -DblackBoxTests.skip=false`.

**Frontend lint:** `cd ui-ngx && yarn lint`

## Workflow checklist

```
- [ ] Identify target module from table above
- [ ] For UI features, check ui-ngx/structure.md route mapping
- [ ] Build: mvn install with -Dpkg.skip=true for speed
- [ ] Test: compile first, then mvn test -pl <module>
- [ ] For application tests, prefer package-scoped runs from TEST_FAST.md
```
