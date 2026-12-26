# Minimal reproduction: `maven-wrapper` runs `./mvnw wrapper:wrapper -Dtype=script` for the `mvnw` package file

Renovate Discussion: https://github.com/renovatebot/renovate/discussions/49266

## Current behavior

The repo uses Maven Wrapper `3.3.4` in `only-script` mode (`.mvn/wrapper/maven-wrapper.properties`).

When Renovate proposes the bump to Maven Wrapper `3.4.0`, the `maven-wrapper` manager runs `updateArtifacts` once per package file:

1. `.mvn/wrapper/maven-wrapper.properties` runs `./mvnw wrapper:wrapper -Dtype=only-script`, which succeeds.
2. `mvnw` has no `distributionType`, so Renovate falls back to `./mvnw wrapper:wrapper -Dtype=script`. Maven Wrapper 3.4.0 [removed the `script` type](https://github.com/apache/maven-wrapper/releases), so the command fails and Renovate reports an "Artifact update problem" for `mvnw`.

The fallback is `distributionType ?? 'script'` in [`artifacts.ts`](https://github.com/renovatebot/renovate/blob/main/lib/modules/manager/maven-wrapper/artifacts.ts).

## Expected behavior

The `mvnw` run does not use a distribution type the target wrapper version no longer supports, for example by falling back to `only-script` or by reusing the type from the properties file.

## How to reproduce (self-hosted)

`./mvnw wrapper:wrapper` only runs when `mavenWrapper` is in `allowedUnsafeExecutions`, so this needs a self-hosted run:

```sh
docker run --rm \
  -e LOG_LEVEL=debug \
  -e RENOVATE_TOKEN="$(gh auth token)" \
  -e RENOVATE_ALLOWED_UNSAFE_EXECUTIONS=mavenWrapper \
  -e RENOVATE_DRY_RUN=full \
  renovate/renovate:45.55.0-full <owner>/<this-repo>
```

Search the log for `Updating maven wrapper`. There are two commands, one with `-Dtype=only-script` and one with `-Dtype=script`.
