# Language-Agnostic Architecture Audit Rubric

Use this reference during **Mode 1 (Audit Mode)** to evaluate structural health systematically across any programming language, paradigm, or repository topology.

---

## 1. Structural Inspection Heuristics (Any Language)

Map real architecture from code artifacts rather than directory names alone:

| Signal to Map | Where to Inspect | What It Reveals |
| :--- | :--- | :--- |
| **Workspace / Package Graph** | Root & nested manifests (`Cargo.toml`, `go.mod`, `package.json`, `pyproject.toml`, `pom.xml`, `build.gradle*`, `*.sln`, `CMakeLists.txt`, `BUILD.bazel`) | Enforced compile-time boundaries vs. monolithic single-namespace sharing |
| **Import / Dependency Edges** | `import`, `use`, `require`, `#include`, `using`, module visibility modifiers (`pub`, `internal`, `package-private`, `export`) | Actual dependency direction, circular dependencies, and layer bypasses |
| **Entrypoints & Transport Layer** | `main*`, CLI command definitions, HTTP/RPC routers, message consumers, cron/worker runners | Where external untrusted inputs enter and whether business logic leaks into handlers |
| **State & Persistence Touchpoints** | DB queries/migrations, ORM models, file/cache clients, global singletons, environment readers | True data ownership boundaries and hidden cross-module state coupling |
| **Architectural Intent & Rules** | `docs/adr/`, `AGENTS.md`, `README.md`, linter boundary configs, architecture tests | Intended constraints to compare against actual implementation (ADR drift) |

---

## 2. Six-Dimension Evaluation Rubric

Rate each applicable dimension (`Healthy` | `Needs Attention` | `At Risk` | `Critical`) backed by file-level evidence:

### D1. Modularity & Cohesion
- **Healthy**: Each module/package encapsulates a single cohesive domain capability or technical concern; related changes stay localized to one module.
- **Warning / At Risk**: Generic catch-all buckets (`utils`, `common`, `helpers`, `shared`, `core`) accumulate unrelated domain logic; single features require edits across 5+ unrelated modules (*shotgun surgery*).
- **Critical**: High-churn "God files/modules" mix transport parsing, business rules, state mutation, and third-party I/O in one place.

### D2. Coupling & Dependency Hygiene
- **Healthy**: Dependency graph is a clean Directed Acyclic Graph (DAG); core domain logic depends only on stable internal contracts, never on outer transport or vendor SDKs.
- **Warning / At Risk**: Deep transitive coupling, wide public exports (everything marked public), or vendor SDK types leaking directly across multiple internal layers.
- **Critical**: Circular dependencies between modules/packages/services, or bidirectional runtime calls that prevent independent reasoning, compilation, or deployment.

### D3. Boundary & Contract Integrity
- **Healthy**: Untrusted inputs are validated/parsed into well-typed domain structures at system edges; inter-module and inter-service contracts have explicit schemas, invariants, and error semantics.
- **Warning / At Risk**: Raw maps/dictionaries/unvalidated strings passed deep into core logic; implicit assumptions about field presence, ordering, or units.
- **Critical**: Multiple services or unrelated modules read/write the same database tables or shared files directly without an owning contract boundary.

### D4. State, Concurrency & Data Flow
- **Healthy**: Single source of truth per entity; explicit state transitions and transaction boundaries; immutable or clearly synchronized data sharing across concurrent tasks.
- **Warning / At Risk**: Duplicated state caches with unclear invalidation; implicit side effects hidden inside read/query functions.
- **Critical**: Unsynchronized shared mutable global state, race-prone background mutations, or non-atomic multi-step writes leaving persistent state corrupted on partial failure.

### D5. Resilience, Security & Operability
- **Healthy**: Consistent error taxonomy and propagation; explicit timeouts, retries/idempotency, and resource cleanup on external I/O; clear auth/trust enforcement at boundaries; structured observability hooks.
- **Warning / At Risk**: Mixed error styles (swallowed errors, generic string catches, panics/unhandled exceptions in library code); unbounded network/queue calls without timeouts or backpressure.
- **Critical**: Trust/authorization checks scattered inconsistently across callers instead of enforced at domain/gateway boundaries; secrets or environment coupling hardcoded inside domain modules.

### D6. Testability & Evolutionary Fitness
- **Healthy**: Core logic can be tested deterministically without live network, database, clock, or filesystem setup; automated checks or clean package visibility prevent architectural regressions.
- **Warning / At Risk**: Testing business rules requires heavy end-to-end harnesses or fragile deep mocking of internal implementation details.
- **Critical**: Tight static/global I/O coupling makes unit/module verification nearly impossible, or codebase actively violates `Accepted` ADRs without superseding decisions.

---

## 3. Common Architectural Smells Catalog

| Smell | Detection Signature | Typical Remediation Direction |
| :--- | :--- | :--- |
| **Cyclic Dependency** | Module `A` imports `B` while `B` (directly or transitively) imports `A` | Extract shared contract/types into a lower-level leaf module, or invert one edge via an interface/callback. |
| **Layer Bypass (Sinkhole / Shortcut)** | UI/HTTP controller imports DB queries directly, or DB model formats HTTP responses | Route through application/domain service contract; separate transport DTOs from persistence schemas. |
| **Vendor / Framework Lock-In Leak** | Third-party SDK structs, annotations, or ORM entities appear in every module's function signatures | Wrap external SDK behind a narrow domain-owned port/adapter boundary. |
| **Shared-Storage Coupling** | Two independent modules/services mutate the same tables, files, or cache keys | Assign single write/read ownership to one module and expose narrow operations or events. |
| **God Module / Utility Dump** | One file/package has highest fan-in + fan-out and grows on almost every PR | Split by cohesive domain sub-capability and restrict visibility of internal helpers. |
| **Distributed Monolith** | Separate deployable services require lockstep deployments and synchronous chained calls | Consolidate coupled units back into a modular monolith, or decouple via asynchronous versioned contracts. |
| **ADR Drift** | Code introduces patterns/libraries explicitly rejected or constrained in `docs/adr/` | Either refactor code to comply with the ADR or author a new superseding ADR if constraints changed. |

---

## 4. Finding Severity & Remediation Horizon Matrix

Classify every audit finding along **Severity** (risk/impact if left unaddressed) and **Horizon** (scope of fix):

| Severity | Criteria |
| :--- | :--- |
| **Critical** | Active correctness, security, data-integrity, or availability hazard; severe cyclic/shared-state lock-in blocking safe changes. |
| **High** | Significant boundary violation, God-module bottleneck, or untestable core coupling that compounds maintenance cost on every feature. |
| **Medium** | Localized cohesion issue, leaky abstraction, inconsistent error boundary, or moderate ADR drift with bounded blast radius. |
| **Low** | Minor visibility tightening, naming/folder alignment, or small documentation/contract cleanup. |

| Remediation Horizon | When to Use | Action Handoff |
| :--- | :--- | :--- |
| **Quick Win** | Safe, localized boundary/visibility fix with zero external contract breakage | Execute directly via `dev-workflow` (`Small / Patch` tier). |
| **Incremental Refactor** | Multi-file seam extraction, cycle breaking, or adapter introduction | Plan & execute in slices via `dev-workflow` (`Standard / Feature` tier). |
| **Strategic / Needs ADR** | Cross-cutting boundary redesign, storage ownership change, or pattern shift | Record decision first in **Mode 2 (ADR Mode)**, then execute phased migration. |
