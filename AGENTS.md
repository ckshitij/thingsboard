# AGENTS.md

Guidance for AI agents working in the ThingsBoard Community Edition repository.

## Project context map

Multi-module Maven monorepo (Spring Boot 3.x, Java 25). Core server modules and where long-lived context lives:

| Module | Path | Role | Start here |
|--------|------|------|------------|
| **application** | `application/` | Main Spring Boot server: REST controllers, business services, actors, install/upgrade, rule-engine integration. Entry point: `org.thingsboard.server.ThingsboardServerApplication`. | `application/src/main/java/org/thingsboard/server/` — `controller/`, `service/`, `config/`, `actors/` |
| **dao** | `dao/` | Persistence layer: JPA/SQL repositories, Cassandra timeseries, entity CRUD for devices, assets, tenants, alarms, etc. | `dao/src/main/java/org/thingsboard/server/dao/` — one package per entity domain |
| **transport** | `transport/` | Device protocol ingress (standalone Spring Boot services): `http/`, `mqtt/`, `coap/`, `lwm2m/`, `snmp/`. Shared transport APIs live in `common/transport/`. | `transport/<protocol>/src/main/java/org/thingsboard/server/<protocol>/` |
| **ui-ngx** | `ui-ngx/` | Angular 20 frontend; built via Maven `frontend-maven-plugin`, served as static assets by the server. | `ui-ngx/structure.md` (route-to-source map), `ui-ngx/src/app/` |

### Related modules (outside the core four)

| Module | Path | Role |
|--------|------|------|
| **common** | `common/` | Shared libraries: data models, queue, cache, proto, transport-api, script-api, etc. |
| **rule-engine** | `rule-engine/` | Rule chain nodes and API (`rule-engine-api/`, `rule-engine-components/`). |
| **msa** | `msa/` | Microservices packaging: Docker images, `tb-node`, transport containers, js-executor, black-box tests. |
| **edqs** | `edqs/` | Entity Data Query Service. |
| **rest-client** | `rest-client/` | Java REST client for the platform API. |

Build from repo root: `mvn clean install` (see `pom.xml` for module order). Fast test workflow: `TEST_FAST.md`.

## Key documentation paths

### Repository root

| Path | Contents |
|------|----------|
| `README.md` | Project overview, features, links to external docs |
| `TEST_FAST.md` | Parallel test execution, `pkg.skip.*` flags, Testcontainers notes |
| `security.md` | Vulnerability reporting policy |
| `pull_request_template.md` | PR checklist (backend/frontend requirements) |
| `pom.xml` | Module list, dependency versions, build profiles |

### Module READMEs and in-repo docs

| Path | Contents |
|------|----------|
| `ui-ngx/structure.md` | Frontend navigation, route-to-source mapping, testing guide |
| `docker/README.md` | Docker Compose microservices setup (Postgres/Cassandra, Valkey cache) |
| `msa/tb/README.md` | Single-instance Docker images (`thingsboard/tb`, `-postgres`, `-cassandra`) |
| `msa/black-box-tests/README.md` | End-to-end microservices test execution |
| `tools/src/main/java/org/thingsboard/client/tools/migrator/README.md` | Data migration tool |

### External documentation

Product and API documentation is maintained at [thingsboard.io/docs](https://thingsboard.io/docs/) (not vendored in this repo). There is no top-level `docs/` directory; use the paths above plus module source trees for implementation context.
