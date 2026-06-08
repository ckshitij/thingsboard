# AGENTS.md

Guide for AI agents and contributors working in this repository.

## Stack

- **Backend:** Java 25, Spring Boot 3.5, Maven multi-module
- **Frontend:** Angular 20 (`ui-ngx/`), Yarn
- **Build tool:** `./mvnw` (Maven Wrapper — use instead of a system `mvn` install)

## Repository layout

| Path | Role |
|------|------|
| `application/` | Monolith Spring Boot server (main entry point) |
| `common/` | Shared libraries (data, queue, transport, cache, …) |
| `dao/` | Data-access layer |
| `rule-engine/` | Rule-engine API and components |
| `transport/` | Standalone transport services (HTTP, MQTT, CoAP, LwM2M, SNMP) |
| `edqs/` | Entity Data Query Service |
| `monitoring/` | Monitoring service |
| `msa/` | Microservices packaging and Docker images |
| `ui-ngx/` | Angular web UI |
| `tools/` | CLI utilities |
| `rest-client/` | Java REST client library |
| `netty-mqtt/` | Netty MQTT library |
| `docker/` | Docker Compose configs for microservices mode |

Root `pom.xml` aggregates all modules. Config for the server lives in `application/src/main/resources/thingsboard.yml`; environment overrides use `${VAR:default}` placeholders (see `.env.example`).

## Runnable entry points

| Module | Main class | Purpose |
|--------|-----------|---------|
| `application` | `org.thingsboard.server.ThingsboardServerApplication` | Core monolith server |
| `application` | `org.thingsboard.server.ThingsboardInstallApplication` | DB schema install/upgrade |
| `transport/http` | `org.thingsboard.server.http.ThingsboardHttpTransportApplication` | HTTP transport |
| `transport/mqtt` | `org.thingsboard.server.mqtt.ThingsboardMqttTransportApplication` | MQTT transport |
| `transport/coap` | `org.thingsboard.server.coap.ThingsboardCoapTransportApplication` | CoAP transport |
| `transport/lwm2m` | `org.thingsboard.server.lwm2m.ThingsboardLwm2mTransportApplication` | LwM2M transport |
| `transport/snmp` | `org.thingsboard.server.snmp.ThingsboardSnmpTransportApplication` | SNMP transport |
| `edqs` | `org.thingsboard.server.edqs.ThingsboardEdqsApplication` | Entity Data Query Service |
| `monitoring` | `org.thingsboard.monitoring.ThingsboardMonitoringApplication` | Monitoring |
| `msa/vc-executor` | `org.thingsboard.server.vc.ThingsboardVersionControlExecutorApplication` | Version-control executor |

## Build

```bash
# Full build (skip tests for speed)
./mvnw clean install -DskipTests

# Full build with tests
./mvnw clean install

# Fast compile for testing (skip packaging artifacts)
./mvnw clean install -T6 -DskipTests -Dpkg.skip=true

# Single module
./mvnw clean install -pl application -am
```

Packaging flags: `-Dpkg.skip=true` skips boot-jar/deb/rpm/zip (safe for tests). See `TEST_FAST.md` for details.

## Test

```bash
# All tests in a module
./mvnw test -pl dao

# Single test class
./mvnw test -pl application -Dtest=SomeTest

# Parallel test strategy (memory-tuned)
# See TEST_FAST.md for the full recipe
```

Frontend tests/lint run from `ui-ngx/` with Yarn (see Lint below).

## Lint

```bash
# Java license headers (runs automatically during verify; check manually)
./mvnw license:check

# Angular ESLint
cd ui-ngx && yarn lint
```

## Configuration

- **`.env.example`** — discoverable template for common environment variables (local dev and Docker).
- **`docker/.env`** — active Docker Compose config (copy from `.env.example` Docker section).
- **`application/src/main/resources/thingsboard.yml`** — authoritative server config with `${ENV_VAR:default}` placeholders.

## Frontend (ui-ngx)

```bash
cd ui-ngx
yarn install
yarn start          # dev server
yarn build:prod     # production build (also invoked by Maven during full build)
yarn lint           # ESLint
```
