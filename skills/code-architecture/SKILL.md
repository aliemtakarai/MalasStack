---
name: code-architecture
description: >-
  Guides language-agnostic software architecture design, evidence-based codebase
  architecture audits (Audit Mode), and Architecture Decision Record (ADR)
  authoring and lifecycle management. Use this skill when auditing structural
  health and technical debt, designing or refactoring module/service boundaries,
  evaluating architectural trade-offs, or creating and superseding ADRs.
---

# Code Architecture (`Audit`, `Design`, & `ADR`)

Evaluate, design, and document software architecture across any programming language, paradigm, or repository layout through three focused operating modes: **Audit Mode**, **ADR Mode**, and **Architecture Design Mode**.

```text
                        ┌──────────────────────────────────────────────┐
                        │           code-architecture Skill            │
                        └──────────────────────┬───────────────────────┘
                 ┌─────────────────────────────┼─────────────────────────────┐
                 v                             v                             v
      [Mode 1: Audit Mode]          [Mode 2: ADR Mode]            [Mode 3: Design Mode]
   Discover -> Map -> Evaluate   Discover -> Compare -> Record   Drivers -> Boundaries -> Seams
                 │                             ^                             │
                 └────── Remediation / Trade-offs Requiring Decision ────────┘
```

## Core Principles

1. **Language & Topology Agnostic**: Evaluate structural concepts—cohesion, coupling, dependency direction, state ownership, contract boundaries, and operational seams—by inspecting actual manifests, imports, and entrypoints rather than assuming a specific framework.
2. **Actual Over Intended Architecture**: Never trust folder names or outdated diagrams alone. Verify real import graphs, runtime call paths, and data mutation boundaries in code.
3. **Evidence-Backed Claims**: Every audit finding or design recommendation must cite concrete repository files, module boundaries, or measurable trade-offs—never generic platitudes.
4. **Explicit Trade-Offs Over Dogma**: Every pattern (layered, hexagonal, modular monolith, event-driven, microservices) imposes costs. Recommend structures proportional to actual system constraints and team scale.
5. **Historical Integrity in Decisions**: Capture significant structural choices as immutable-context **Architecture Decision Records (ADRs)**; evolve architecture by superseding old ADRs rather than erasing past rationale.

---

## Mode Selection

Choose the mode matching the request (or chain them when an audit leads to new decisions):

| User Intent | Active Mode | Primary Output |
| :--- | :--- | :--- |
| Review codebase structure, find coupling/layer leaks, assess technical debt or ADR drift | **Mode 1: Audit Mode** | Evidence-backed Architecture Audit Report & prioritized remediation roadmap |
| Document, evaluate, update, or supersede a significant technical/structural choice | **Mode 2: ADR Mode** | Numbered ADR file (`NNNN-title.md`) + updated ADR index/status |
| Design new module/system boundaries, decompose a monolith, or plan a structural refactor | **Mode 3: Design Mode** | Target boundary & dependency specification (+ ADR when structurally significant) |

---

## Mode 1: Architecture Audit Mode (`Discover -> Map -> Evaluate -> Prioritize`)

Perform a structured, read-only diagnostic of an existing codebase (or targeted subsystem/diff) without making premature code edits.

### Step 1: Scope & Baseline Discovery
1. Confirm audit target: full repository, specific package/service, monorepo workspace, or pending change set.
2. Locate architectural intent sources: `README.md`, `AGENTS.md`, `docs/`, existing ADRs (`docs/adr/`, `adr/`), workspace manifests, and CI build/test boundaries.
3. Identify all runtime entrypoints (CLI mains, HTTP/RPC handlers, background workers, event consumers, scheduled jobs, public library exports).

### Step 2: Structural & Dependency Mapping
1. Map top-level modules/packages, their responsibilities, and their state/storage ownership.
2. Trace actual import/include/package dependencies across modules to construct the **real dependency direction**.
3. Detect structural anomalies:
   - **Dependency Cycles**: Mutual imports across packages, modules, or services (`A -> B -> A`).
   - **Layer / Boundary Bypasses**: Outer transport/UI code directly accessing persistence internals, or core domain code importing external SDK/transport details.
   - **God Modules / Bottlenecks**: Files or packages with extreme fan-in and fan-out mixing unrelated reasons to change.
   - **Hidden Shared State**: Cross-module globals, shared mutable singletons, or direct cross-boundary table/schema coupling.
   - **ADR Drift**: Codebase patterns that contradict `Accepted` ADRs.

### Step 3: Multi-Dimension Evaluation
Score and evaluate the target across six dimensions using [references/audit-rubric.md](./references/audit-rubric.md):
1. **Modularity & Cohesion**
2. **Coupling & Dependency Hygiene**
3. **Boundary & Contract Integrity**
4. **State, Concurrency & Data Flow**
5. **Resilience, Security & Operability**
6. **Testability & Evolutionary Fitness**

### Step 4: Report & Prioritized Remediation Roadmap
1. Produce an **Architecture Audit Report** using the template in [resources/architecture-templates.md](./resources/architecture-templates.md).
2. Cite exact file paths and dependency chains for every finding.
3. Classify each finding by **Severity** (`Critical` | `High` | `Medium` | `Low`) and **Horizon** (`Quick Win` | `Incremental Refactor` | `Strategic / Needs ADR`).
4. Highlight strengths worth preserving alongside risks, and sequence remediations so foundational boundary fixes happen before cosmetic cleanups.

### Audit Mode Exit Gate
- [ ] Intended vs. actual module boundaries and dependency directions are mapped.
- [ ] All six architectural dimensions are evaluated (or explicitly marked N/A for scope).
- [ ] Every finding cites concrete file/module evidence and has an actionable remediation step.
- [ ] Strategic remediations that alter system conventions are flagged for **ADR Mode**.

---

## Mode 2: Architecture Decision Record (ADR) Mode

Capture significant architectural decisions so future contributors and agents understand *what* was decided, *why*, *what alternatives were rejected*, and *how compliance is verified*.

### Step 1: Discover Repository ADR Conventions
1. Search existing ADR directories in priority order: `docs/adr/`, `docs/decisions/`, `doc/architecture/decisions/`, `adr/`, or paths configured in `.adr-dir` / `AGENTS.md`.
2. **Match existing conventions**: If ADRs already exist, adopt their directory, filename numbering style, status labels, and section format.
3. **Bootstrap cleanly when none exist**: Default to `docs/adr/NNNN-kebab-case-title.md` (starting at `0001-...`) and maintain an index table in `docs/adr/README.md` (see [references/adr-guide.md](./references/adr-guide.md)).

### Step 2: Validate ADR Significance & Drivers
1. Confirm the topic crosses the ADR threshold (e.g., module/service boundaries, data ownership/storage, cross-cutting error/auth/concurrency patterns, communication protocols, major dependency choices, or deliberate technical debt trade-offs).
2. List neutral **Context & Problem Statement** facts and ranked **Decision Drivers** (constraints, non-functional requirements, team/operational realities).

### Step 3: Compare Viable Options Honestly
1. Evaluate at least **2–3 realistic options** (include the status-quo / baseline option when evolving an existing system).
2. Document explicit **Pros**, **Cons**, and **Failure/Cost implications** for each option—avoid strawman comparisons.

### Step 4: Record Decision, Consequences & Fitness Checks
1. Write the ADR using the Full (MADR-style) or Lightweight (Nygard-style) template in [resources/architecture-templates.md](./resources/architecture-templates.md).
2. State the **Decision Outcome** (`Proposed` when awaiting human sign-off; `Accepted` once approved).
3. Document **Consequences** (positive outcomes, accepted negative trade-offs, and mitigation tasks).
4. Define **Compliance / Verification Checks** (how linters, boundary tests, CI rules, or future **Audit Mode** runs verify adherence).
5. **Lifecycle Rule (Superseding)**: Never overwrite the historical reasoning of an existing `Accepted` ADR when reversing or evolving a decision. Create a new ADR referencing `Supersedes ADR-NNNN`, and update the old ADR's status strictly to `Superseded by ADR-MMMM` (plus a link in the ADR index).

### ADR Mode Exit Gate
- [ ] Existing repository ADR location, numbering, and template conventions are respected.
- [ ] Context is factual and neutral; at least two viable options with honest trade-offs are compared.
- [ ] Positive consequences, negative trade-offs, and concrete compliance checks are documented.
- [ ] Superseded ADRs (if any) and the ADR index (if present) are cross-linked accurately.

---

## Mode 3: Architecture Design & Boundary Evolution Mode

Design clean, evolutionary structural boundaries for new subsystems or complex refactors before implementation begins.

### Actions
1. **Clarify Drivers & Constraints**: Capture domain capabilities, scale/latency/consistency requirements, trust boundaries, and deployment constraints.
2. **Define Modules, Ownership & Contracts**:
   - Assign each module a single cohesive responsibility and exclusive ownership of its internal state/schema.
   - Define narrow public interfaces/contracts and strict dependency direction rules (acyclic, pointing toward stable domain/core contracts).
   - Isolate volatile external dependencies (databases, network clients, third-party SDKs, clocks, filesystems) behind adapter seams.
3. **Compare Structural Alternatives**: Evaluate simpler vs. more decoupled designs against current requirements (apply YAGNI to unnecessary layers or distributed boundaries).
4. **Plan Incremental Migration (Existing Codebases)**: Define safe, buildable transition steps (e.g., interface extraction, adapter wrapping, expand-contract migration) rather than risky big-bang rewrites.
5. **Emit Artifacts & Handoff**:
   - Produce a concise **Architecture Design Specification** ([resources/architecture-templates.md](./resources/architecture-templates.md)).
   - Record key cross-cutting choices via **Mode 2 (ADR Mode)**.
   - Hand off implementation slices to `dev-workflow` (`Plan -> Design -> Execute -> Test`) when ready to build.

### Design Mode Exit Gate
- [ ] Module responsibilities, data ownership, and allowed dependency directions are explicit and acyclic.
- [ ] External I/O and volatile third-party dependencies are isolated behind testable boundaries.
- [ ] Failure modes, migration steps, and rejected alternatives are documented.
- [ ] Significant structural decisions are captured (or proposed) as ADRs.

---

## References & Templates

- **Audit Rubric & Smell Heuristics**: [references/audit-rubric.md](./references/audit-rubric.md) — 6-dimension scoring guide, language-agnostic architectural smell indicators, and severity classification matrix.
- **ADR Authoring & Lifecycle Guide**: [references/adr-guide.md](./references/adr-guide.md) — ADR threshold checklist, status lifecycle transitions, numbering rules, and architectural fitness checks.
- **Architecture & ADR Templates**: [resources/architecture-templates.md](./resources/architecture-templates.md) — copy-ready templates for Architecture Audit Reports, MADR & Nygard ADRs, ADR Index, and Architecture Design Specs.
