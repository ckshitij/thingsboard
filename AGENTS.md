# Agent instructions

ThingsBoard is a Maven multi-module Java project (`org.thingsboard:thingsboard:4.4.0-SNAPSHOT`) with an Angular UI in `ui-ngx/`. Run all Maven commands from the repository root unless noted.

## Prerequisites

- JDK 25
- Maven 3.x
- Node.js / Yarn (installed automatically by `ui-ngx` via `frontend-maven-plugin` when building that module)

Recommended environment for builds and tests:

```bash
export MAVEN_OPTS="-Xmx1024m"
export NODE_OPTIONS="--max_old_space_size=4096"
export SUREFIRE_JAVA_OPTS="-Xmx1200m -Xss256k -XX:+ExitOnOutOfMemoryError"
```

## Build

Full reactor build (skip tests):

```bash
mvn clean install -DskipTests
```

Fast local build (skip packaging artifacts not needed for tests):

```bash
mvn clean install -DskipTests -Dpkg.skip=true
```

Parallel build used by `build.sh`:

```bash
mvn -T6 license:format clean install -DskipTests -Dpkg.skip=true
```

Build a single top-level module and its dependencies:

```bash
mvn clean install -DskipTests -pl application --also-make
```

Build only the UI module (runs `yarn run build:prod` via Maven):

```bash
mvn clean install -DskipTests -pl ui-ngx
```

Build selected modules (example):

```bash
mvn clean install -DskipTests -Dpkg.skip=true --projects msa/web-ui,msa/tb-node --also-make
```

Useful packaging flags:

| Flag | Effect |
|------|--------|
| `-Dpkg.skip=true` | Skip boot jar, deb, rpm, and zip packaging |
| `-Dpkg.skip.bootjar=true` | Skip Spring Boot repackage |
| `-Dpkg.skip.deb=true` | Skip `.deb` packaging |
| `-Dpkg.skip.rpm=true` | Skip `.rpm` packaging |
| `-Dpkg.skip.zip=true` | Skip Windows ZIP packaging |

## Test

Compile and install all modules before running module tests:

```bash
mvn clean install -T6 -DskipTests -Dpkg.skip=true
```

Run all tests in the reactor:

```bash
mvn test
```

### Per-module tests (top-level Maven modules)

Use `-pl <module-path>` with paths relative to the repository root:

```bash
mvn test -pl netty-mqtt
mvn test -pl common
mvn test -pl rule-engine
mvn test -pl dao
mvn test -pl edqs
mvn test -pl transport
mvn test -pl tools
mvn test -pl application
mvn test -pl msa
mvn test -pl rest-client
mvn test -pl monitoring
```

UI module (Maven wrapper around the Angular app; no Java unit tests):

```bash
mvn test -pl ui-ngx
```

### Common submodules

```bash
mvn test -pl common/data
mvn test -pl common/dao-api
mvn test -pl common/message
mvn test -pl common/actor
mvn test -pl common/queue
mvn test -pl common/script/script-api
mvn test -pl common/transport/transport-api
```

### Transport submodules

```bash
mvn test -pl transport/http
mvn test -pl transport/mqtt
mvn test -pl transport/coap
mvn test -pl transport/lwm2m
mvn test -pl transport/snmp
```

### MSA submodules

```bash
mvn test -pl msa/tb-node
mvn test -pl msa/web-ui
mvn test -pl msa/js-executor
mvn test -pl msa/vc-executor
mvn test -pl msa/edqs
mvn test -pl msa/monitoring
mvn test -pl msa/transport
```

Black-box tests (separate Maven project root):

```bash
mvn clean install -DblackBoxTests.skip=false -f msa/black-box-tests/
```

### Focused / parallel application tests

```bash
mvn test -pl dao -Dparallel=packages -DforkCount=4
mvn test -pl application -Dtest='org.thingsboard.server.controller.**' -DforkCount=6 -Dparallel=classes
mvn test -pl application -Dtest='!**/nosql/**' -DforkCount=6 -Dparallel=packages
```

Run a single test class:

```bash
mvn test -pl application -Dtest=SomeTestClass
```

See `TEST_FAST.md` for additional parallel application test splits.

## Lint

License header check (runs automatically during `mvn verify`; run explicitly):

```bash
mvn license:check
mvn license:check -f msa/black-box-tests/
```

Apply license header formatting:

```bash
mvn license:format
mvn license:format -f msa/black-box-tests/
```

Angular / TypeScript lint (`ui-ngx` package root):

```bash
cd ui-ngx
yarn install
yarn lint
```

Or via npm script alias:

```bash
cd ui-ngx && yarn run lint
```

Configuration YAML validation (Python script):

```bash
python3 tools/src/main/python/check_yml_file.py
```
