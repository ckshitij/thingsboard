# Agent instructions

## Build and test (non-interactive)

Run from the repository root. Use Maven batch mode (`-B`) and disable transfer progress (`-ntp`) for scriptable, non-interactive CI and automation:

```bash
mvn clean install -B -ntp
mvn test -B -ntp
```

For faster local builds and parallel test runs, see [TEST_FAST.md](TEST_FAST.md).
