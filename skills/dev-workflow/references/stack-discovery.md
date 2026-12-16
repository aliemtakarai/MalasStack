# Language-Agnostic Stack & Toolchain Discovery

Use this guide during **Phase 1 (Plan)** to map abstract workflow verification operations (`build`, `typecheck`, `lint`, `format`, `test`, `run`) to the target repository's native toolchain—never hardcoding assumptions about a project's ecosystem.

## 1. Discovery Priority Order

Always resolve commands from the highest-authority project source down:

1. **Project Task Orchestrators & Wrappers** (Highest Priority)
   - `Makefile`, `justfile`, `Taskfile.yml` / `Taskfile.yaml`, `mise.toml`, `.tool-versions`, `flake.nix`, `shell.nix`, `BUILD` / `WORKSPACE` / `MODULE.bazel`, `pants.toml`, `nx.json`, `turbo.json`.
   - Repository scripts in `scripts/`, `bin/`, or `hack/` (e.g., `./scripts/test`, `./gradlew`, `./mvnw`).
   - *Rule*: When a repository provides wrapper targets (e.g., `make test`, `just check`, `task lint`), prefer them over raw underlying tool invocations so project flags and environment variables are preserved.

2. **CI / Automation Definitions**
   - `.github/workflows/*.yml`, `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci/config.yml`, `azure-pipelines.yml`, `bitbucket-pipelines.yml`.
   - *Rule*: CI definitions are the authoritative source of truth for what must pass in **Phase 4 (Test)**.

3. **Project Documentation & Agent Instructions**
   - `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `CONTRIBUTING.md`, `README.md`.

4. **Ecosystem Manifests & Lockfiles**
   - Inspect root and subproject manifest files to determine language(s), package managers, and workspace layouts.
   - *Rule*: Respect lockfiles when choosing package runners (e.g., use the manager matching the committed lockfile rather than mixing tools).

---

## 2. Canonical Command Mapping Table

Fill out this mental (or written) command map during **Phase 1 (Plan)** before designing or editing code:

| Abstract Action | Purpose in Workflow | Used In | Example Resolved Command |
| :--- | :--- | :--- | :--- |
| **Fast Check** | Syntax / compile / type validation on changed slice | Phase 3 (Execute) | `<project typecheck or single-package compile>` |
| **Targeted Test** | Run a single test file, module, or filter | Phase 3 & Phase 4 | `<project test runner + path/filter>` |
| **Full Test Suite** | Regression verification across affected packages | Phase 4 (Test) | `<project full or workspace test command>` |
| **Static Quality** | Formatter check, linter, static security/code analysis | Phase 4 (Test) | `<project lint + format --check command>` |
| **Build / Package** | Produce final artifact, binary, bundle, or image | Phase 4 (Test) | `<project build command>` |
| **Smoke / Run** | Exercise real entrypoint (CLI, server, dry-run) | Phase 4 (Test) | `<project entrypoint invocation>` |

---

## 3. Common Manifest Clues (Reference Matrix)

Use manifest presence only as a clue—always inspect the file contents for custom scripts, plugins, and workspace definitions:

| Manifest / Marker Files | Typical Ecosystem | Places to Inspect for Scripts & Test Runners |
| :--- | :--- | :--- |
| `Cargo.toml` | Rust | `[workspace]`, `[dev-dependencies]`, `rust-toolchain.toml`, `.cargo/config.toml` |
| `go.mod`, `go.work` | Go | `*_test.go`, `.golangci.yml`, `Makefile` |
| `pyproject.toml`, `setup.cfg`, `requirements*.txt` | Python | `[project.scripts]`, `[tool.pytest]`, `[tool.ruff]`, `[tool.mypy]`, `tox.ini`, `noxfile.py` |
| `package.json`, `deno.json`, `jsr.json` | JS / TS | `"scripts"`, lockfile (`pnpm-lock.yaml`, `yarn.lock`, `bun.lock*`, `package-lock.json`), `tsconfig*.json` |
| `pom.xml`, `build.gradle*`, `settings.gradle*` | JVM (Java/Kotlin/Scala) | `./mvnw`, `./gradlew`, `<plugins>`, `test` / `check` tasks |
| `*.sln`, `*.csproj`, `*.fsproj`, `global.json` | .NET (C#/F#) | `dotnet test`, `Directory.Build.props` |
| `CMakeLists.txt`, `meson.build`, `Makefile`, `configure.ac` | C / C++ | `CTest`, `presets`, `compile_commands.json`, build directory layout |
| `build.zig`, `build.zig.zon` | Zig | `zig build`, `test` steps in `build.zig` |
| `mix.exs` | Elixir / Erlang | `aliases` in `mix.exs`, `test/` directory |
| `Gemfile`, `Rakefile`, `*.gemspec` | Ruby | `bin/rails`, `bin/rspec`, `Rakefile` tasks, `.rubocop.yml` |
| `composer.json` | PHP | `"scripts"`, `phpunit.xml*`, `phpstan.neon*` |
| `pubspec.yaml` | Dart / Flutter | `test/`, `analysis_options.yaml` |
| `Package.swift`, `*.xcodeproj` | Swift | `Package.swift` test targets |
| `*.tf`, `terragrunt.hcl`, `Pulumi.yaml` | Infrastructure as Code | `validate`, `fmt -check`, `plan`, policy test directories |

---

## 4. Handling Special Environments

- **Polyglot & Monorepos**: Map commands *per affected subproject* as well as any cross-workspace integration boundary. Do not assume root-level commands cover nested services unless verified.
- **Greenfield Repositories**: When starting in an empty workspace, explicitly choose and record the target stack, directory conventions, and test framework in **Phase 1 (Plan)**, and scaffold a minimal runnable test harness at the start of **Phase 3 (Execute)**.
- **Sandboxed / Offline Environments**: If network access, daemons, containers, or external services are unavailable, document the constraint during **Phase 1 (Plan)** and design deterministic local/unit verification in **Phase 2 (Design)**.
