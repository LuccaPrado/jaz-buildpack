# Microsoft JAZ Buildpack

A [Cloud Native Buildpack](https://buildpacks.io) that installs [Microsoft JAZ (Azure Command Launcher for Java)](https://learn.microsoft.com/java/jaz/overview) and configures it as the application launch process, replacing the standard `java` command.

JAZ automatically tunes JVM flags for cloud-native and containerized workloads — heap sizing, GC selection, and diagnostics — with zero configuration.

## How It Works

1. **Detect** — passes if the app contains `pom.xml`, `mvnw`, or `target/*.jar`
2. **Build** — installs `jaz` from the Microsoft Linux package repository into a launch layer
3. **Launch** — the container starts with `jaz -jar app.jar` instead of `java -jar app.jar`

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [pack CLI](https://buildpacks.io/docs/install-pack/)

## Usage

### With a Maven/Spring Boot project

```bash
pack build my-app \
  --path ./my-maven-project \
  --buildpack paketo-buildpacks/ca-certificates \
  --buildpack paketo-buildpacks/bellsoft-liberica \
  --buildpack paketo-buildpacks/maven \
  --buildpack paketo-buildpacks/executable-jar \
  --buildpack ./jaz-buildpack \
  --builder paketobuildpacks/builder-jammy-base
```

Then run:

```bash
docker run -d -p 8080:8080 my-app
```

### With a pre-built JAR

If you already have a `target/*.jar`:

```bash
pack build my-app \
  --path ./my-project \
  --buildpack paketo-buildpacks/bellsoft-liberica \
  --buildpack paketo-buildpacks/executable-jar \
  --buildpack ./jaz-buildpack \
  --builder paketobuildpacks/builder-jammy-base
```

## Configuration

JAZ is configured through environment variables at runtime (not build time):

| Variable | Description |
|----------|-------------|
| `JAZ_BYPASS=1` | Disable jaz tuning, pass through to plain `java` |
| `JAZ_IGNORE_USER_TUNING=1` | Override user-provided JVM flags with jaz tuning |
| `JAZ_DRY_RUN=1` | Print the `java` command that would be executed |

Example:

```bash
docker run -e JAZ_DRY_RUN=1 my-app
```

## Packaging the Buildpack

To create a distributable buildpack image:

```bash
pack buildpack package my-registry/jaz-buildpack:latest --config package.toml
```

## Project Structure

```
jaz-buildpack/
├── buildpack.toml    # Buildpack descriptor (id, version, stacks)
├── bin/
│   ├── detect        # Detection logic (is this a Java/Maven app?)
│   └── build         # Installs jaz, sets launch process
├── package.toml      # Pack packaging config
├── sample/
│   └── project.toml  # Example project config with Paketo buildpacks
└── README.md
```

## Compatibility

- **Stacks**: `io.buildpacks.stacks.jammy` and any Ubuntu/Debian-based stack
- **JDKs**: Microsoft Build of OpenJDK 11/17/21/25, Eclipse Temurin 8+
- **Frameworks**: Spring Boot, Quarkus, Micronaut, or any executable JAR

## How JAZ Improves Your App

By replacing `java` with `jaz`, your containerized app automatically gets:

- Optimized heap sizing based on container memory limits (cgroup v1/v2)
- Cloud-tuned garbage collector selection
- Better startup and warmup performance
- Reduced memory waste

No code changes required — it's a drop-in replacement.
