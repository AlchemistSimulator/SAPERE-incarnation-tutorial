# Agent instructions

Hands-on tutorial for the SAPERE incarnation of the [Alchemist](https://alchemistsimulator.github.io) simulator.
There is no application code: the content is a numbered series of YAML simulations, launched by Gradle.

## Layout

- `src/main/yaml/NN-name.yml`: the simulations, in teaching order. They are the solutions to the numbered exercises in `README.md`.
- `effects/NN-name.json`: GUI effects for the simulation with the same base name.
- `src/main/resources/`: classpath resources, such as the OpenStreetMap extract used by `16-maps`.
- `build.gradle.kts`: generates one task per file matching `\d{2}-.*\.yml`, plus `runAll`.
- `gradle/libs.versions.toml`: the Alchemist version, shared by all its modules.
- `Dockerfile`: its `FROM eclipse-temurin:N` line also sets the Gradle Java toolchain version. Keep that tag a bare integer.

## Running and checking

Always set `CI=true`. Without it, on a machine with a display, the task opens a Swing window and does not finish on its own.

```sh
CI=true ./gradlew 06-send   # one simulation
CI=true ./gradlew runAll    # all of them: the check CI runs on Linux, macOS, and Windows
```

- `CI=true` skips the GUI and stops each simulation at simulated time 10.
- Run each simulation you change, and `runAll` after changing the build, the Alchemist version, or shared resources. There are no unit tests.
- `JVMConstructor` warnings about discarded constructors, and warnings about missing seeds or environment, are normal. Judge by the exit code and by `Exception in thread "main"`.
- Headless runs do not load `effects/`, so they cannot validate changes there. Say so if you could not check the GUI.

## Editing simulations

- Keep each example minimal and focused on the concept it introduces. Do not refactor shared parts out: repetition between steps is intentional.
- Preserve explanatory comments; they are teaching material.
- `type:` names a class resolved by Alchemist, and `parameters:` are its constructor arguments. Names change between major versions: on `No valid match for type X`, choose from the valid subtypes the error lists.
- Top-level keys starting with `_` hold YAML anchors for reuse (`_send: &send`, then `*send`).
- SAPERE programs are strings such as `"{token, N} --> {token, N} *{token, N+1}"`: `+` sends to one random neighbor, `*` to all neighbors. Quote them or use `>`, as `{` is YAML syntax.
- A program without `time-distribution` runs as soon as possible.
- When adding, renaming, or renumbering a simulation, update the matching effects file and the exercise list in `README.md`.

## Commits and releases

- Use [Conventional Commits](https://www.conventionalcommits.org) (`docs:`, `build:`, `ci:`, `chore(deps):`): semantic-release derives versions from them.
- Do not edit `CHANGELOG.md` or create tags: the release job does both and publishes the Docker image.
- Renovate handles routine dependency updates.
