---
name: dev-workflow
description: >-
  Guides software development tasks through a structured, language-agnostic
  Plan -> Design -> Execute -> Test workflow. Use this skill when implementing
  new features, fixing bugs, refactoring modules, or bootstrapping projects in
  any programming language, framework, or toolchain.
---

# Dev Workflow (`Plan -> Design -> Execute -> Test`)

Execute software engineering work through four sequential, gated phases—**Plan**, **Design**, **Execute**, and **Test**—without assuming any specific programming language, runtime, or framework.

```text
[1. Plan] ──(01-plan)──> [2. Design] ──(02-design [Approved*])──> [3. Execute] ──(03-execute-handoff)──> [4. Test] ──> (04-verification)
    ^                         ^                                        ^                                     │
    │                         │                                        └──────── Implementation Bug ─────────┤
    │                         └─────────────────── Contract / Architecture Flaw ─────────────────────────────┤
    └───────────────────────────────────────── Missing / Contradictory Requirement ──────────────────────────┘
  * User approval required before Execute on Standard and Large tasks.
```

## Core Principles

1. **Language & Toolchain Agnostic**: Never assume a language, package manager, build system, or test runner. Discover the project's native commands and conventions from the repository first (see [stack-discovery.md](./references/stack-discovery.md)).
2. **Gated Progression**: Satisfy each phase's **Exit Gate** before advancing to the next phase. Do not write production code before completing **Plan** and **Design**.
3. **Explicit Artifact Handoffs**: Pass a structured phase artifact across every transition (`Plan -> Design -> Execute -> Test`) so downstream phases, subagents, or resumed sessions consume verified state instead of ad-hoc chat recall.
4. **Proportional Depth**: Scale handoff format and documentation depth to task complexity while executing all four phases (see [Artifact Handoffs](#artifact-handoffs) and [Complexity Scaling](#complexity-scaling)).
5. **Root-Cause Feedback Loops**: When downstream work exposes an upstream flaw, return to the earliest affected phase and revise its artifact before re-executing rather than layering workarounds.
6. **Evidence-Based Completion**: A task is complete only when **Test** produces concrete verification evidence for every acceptance criterion defined in **Plan**.

---

## Phase 1: Plan (What & Why)

Establish clarity on the problem, repository context, constraints, acceptance criteria, and execution order before making technical design commitments.

### Actions

1. **Discover Stack & Project Conventions**:
   - Inspect repository manifests, task runners (`Makefile`, `Taskfile`, `justfile`, workspace configs), CI pipelines, and existing source/test directories to map canonical commands for `build`, `lint`, `typecheck`, `test`, and `run`.
   - Use [stack-discovery.md](./references/stack-discovery.md) when working in an unfamiliar or polyglot repository.
   - For greenfield workspaces with no existing files, confirm target language, runtime, and toolchain constraints from the request before proceeding.
2. **Define Problem, Scope & Constraints**:
   - State the objective, inputs/triggers, and expected outcomes.
   - Separate **In Scope** from **Out of Scope** to prevent scope creep.
   - Record non-functional constraints (backwards compatibility, performance, security, platform/runtime boundaries, dependency policies).
3. **Resolve Blocking Ambiguities**:
   - If requirements conflict or critical behavior is unspecified, ask concise clarifying questions *before* moving to **Design**.
4. **Establish Testable Acceptance Criteria & Milestones**:
   - Write concrete, observable acceptance criteria (including edge and failure conditions).
   - Break work into small, ordered milestones with clear dependencies.

### Exit Gate (Plan -> Design)

- [ ] Project language(s), conventions, and verification commands (`build`/`lint`/`test`) are identified.
- [ ] Blocking ambiguities are resolved (or explicit assumptions are stated and approved).
- [ ] Every requirement is captured as a testable acceptance criterion.
- [ ] For high-impact, multi-module, or breaking changes, user alignment on the plan is confirmed.
- [ ] **Handoff Produced**: Plan Artifact (`01-plan`, rolling section, or inline summary per task tier) records stack commands, scope, constraints, upstream ADR/audit links, and `AC-1..N` for **Design**.

---

## Phase 2: Design (How & Where)

Translate the approved plan into concrete interfaces, data contracts, file-level responsibilities, and verification cases before modifying production code.

### Actions

1. **Align with Existing Architecture**:
   - Inspect neighboring modules to match established architectural boundaries, dependency direction, naming conventions, and error-handling idioms.
   - Prefer extending existing abstractions cleanly over introducing parallel patterns.
2. **Specify Contracts & Data Models**:
   - Define public interfaces, function/type signatures, schemas, CLI/API payloads, configuration keys, and state transitions.
   - Explicitly specify invariants, boundary conditions, and error/failure behavior.
3. **Produce a File-Level Change Map**:
   - List exact files to **create**, **modify**, or **remove**, stating the single responsibility of each change and the dependency order between them.
4. **Design for Testability**:
   - Map every acceptance criterion from **Plan** to concrete test scenarios (happy path, boundary/edge cases, invalid inputs/error recovery).
   - Ensure external side effects (I/O, network, clock, filesystem, processes) have clean boundaries or seams for deterministic testing.
5. **Apply Simplicity Check (YAGNI)**:
   - Reject speculative abstractions, unnecessary dependencies, or premature optimizations not required by the **Plan**.

### Exit Gate (Design -> Execute)

- [ ] Data structures, interfaces, and error semantics are explicitly defined.
- [ ] Every planned file creation, edit, or deletion is mapped in dependency order.
- [ ] Each acceptance criterion from **Plan** maps to at least one concrete test or verification check.
- [ ] Design introduces no unresolved architectural conflicts with the existing codebase.
- [ ] **Handoff Produced**: Design Artifact (`02-design`, rolling section, or inline summary) links to **Plan** and locks contracts, file change map, and testability matrix for **Execute**.
- [ ] **Pre-Execute Approval Gate (`Standard` & `Large` tasks)**: Handoff artifact is presented to the user (`Status: AWAITING_APPROVAL`) and marked `Status: APPROVED` before writing production code.

---

## Phase 3: Execute (Build Incrementally)

Implement the design cleanly, idiomatically, and incrementally while keeping the codebase buildable at every step.

### Actions

1. **Implement in Dependency Order**:
   - Build bottom-up or contract-first according to the **Design** map (e.g., core types/contracts -> domain logic -> adapters/integrations -> entrypoints/wiring).
2. **Match Native Language & Repo Idioms**:
   - Follow the codebase's existing code style, module layout, visibility rules, resource management, logging, and error propagation conventions.
3. **Enforce Strict Scope Discipline**:
   - Change only what the **Design** specifies. Do not bundle unrelated refactors, formatting sweeps on untouched files, or unapproved dependencies.
4. **Run Fast Incremental Sanity Checks**:
   - After each logical slice, run fast compiler, interpreter, syntax, or static type checks to catch errors early before proceeding to the next slice.
   - Remove temporary scaffolding, debug prints, dead code, and placeholder values as slices stabilize.

### Exit Gate (Execute -> Test)

- [ ] All planned changes in the **Design** file map are implemented.
- [ ] The project compiles, parses, or builds cleanly with no syntax or type errors.
- [ ] No unintended diffs, hardcoded secrets, debug artifacts, or `TODO` stubs remain in shipped paths.
- [ ] **Handoff Produced**: Execution Handoff (`03-execute-handoff`, rolling section, or inline summary) lists actual changed files, any minor deviations from **Design**, fast sanity-check results, and risk/security hotspots for **Test**.

---

## Phase 4: Test (Verify & Harden)

Prove that the implementation satisfies every acceptance criterion, introduces no regressions, and passes project quality gates.

### Actions

1. **Implement & Run Targeted Automated Tests**:
   - Write or update unit, integration, or end-to-end tests using the project's native test framework.
   - Cover all scenarios designed in **Phase 2**: happy paths, boundary/edge values, and failure/error paths.
   - For bug fixes, ensure a test reproduces the original defect and passes with the fix.
2. **Run Regression & Quality Suites**:
   - Execute affected and neighboring test suites to detect regressions.
   - Run the project's native static checks (formatter check, linter, static analyzer, full build/packaging check).
3. **Perform Runtime / Behavioral Verification**:
   - Exercise real entrypoints where applicable (e.g., CLI invocation, service endpoint request, dry-run execution, artifact inspection).
4. **Audit Against Acceptance Criteria & Triage Failures**:
   - Verify each acceptance criterion from **Phase 1 (Plan)** with concrete command output or behavioral evidence.
   - When any check fails, apply the feedback loop:
     - **Implementation defect** -> Return to **Execute**, fix root cause, re-run **Test**.
     - **Interface or architectural flaw** -> Return to **Design**, revise contracts/map, then **Execute** and **Test**.
     - **Ambiguous or impossible requirement** -> Pause, report findings, and return to **Plan**.

### Exit Gate (Workflow Complete)

- [ ] All new and existing relevant tests pass.
- [ ] Native build, lint, and static analysis checks pass (or any environment restriction is explicitly documented with exact reproduction commands).
- [ ] Every acceptance criterion from **Plan** is verified with evidence.
- [ ] **Handoff Produced**: Verification Summary (`04-verification`, rolling section, or inline summary) records executed commands, per-criterion audit evidence, and any residual risks or environment limitations.

---

## Artifact Handoffs

Use structured artifact handoffs to preserve decisions across long contexts, session resumptions, subagent delegation, and cross-skill pipelines. Copy-ready formats live in [resources/workflow-templates.md](./resources/workflow-templates.md).

### Phase Handoff Contract

| Transition | Artifact | Must Carry Forward | Consumed By |
| :--- | :--- | :--- | :--- |
| **Upstream -> Plan** *(optional)* | ADR / Audit Report / Design Spec | Binding architectural boundaries, security findings, or constraints | **1. Plan** |
| **Plan -> Design** | `01-plan` | Canonical stack commands, In/Out scope, assumptions, `AC-1..N`, milestones | **2. Design** & **4. Test** |
| **Design -> Execute** | `02-design` | Data/interface contracts, error semantics, ordered file change map, `AC -> Test` matrix | **3. Execute** & **4. Test** |
| **Execute -> Test** | `03-execute-handoff` | Actual changed files vs. map, minor deviations, fast build/typecheck output, risk/security hotspots | **4. Test** *(or `security-audit` Diff Gate)* |
| **Test -> Complete** | `04-verification` | Command evidence, `AC-1..N` pass/fail audit, regression status, residual risks | User / PR / Downstream Handoff |

### Storage, Hygiene & Synchronization Rules

1. **Canonical Storage Location (`.agents/handoffs/`)**:
   - Store all file-based handoffs under `.agents/handoffs/<task-slug>/` in the target workspace (e.g., `.agents/handoffs/<task-slug>/task-handoff.md` for **Standard** tasks, or `01-plan.md`, `02-design.md`, `03-execute-handoff.md`, `04-verification.md` for **Large / Multi-Agent** tasks).
   - Ensure `.agents/handoffs/` is listed in `.gitignore` (or kept untracked) unless the user explicitly wants workflow handoff artifacts committed to version control.
2. **Pre-Execute Approval Gate (`Standard` & `Large` Tasks Only)**:
   - **Small / Patch**: Auto-advance across all phases with no extra approval pause (stop only for blocking ambiguities or destructive/breaking risks).
   - **Standard / Feature**: Complete **Plan** and **Design** in `.agents/handoffs/<task-slug>/task-handoff.md`, set `Status: AWAITING_APPROVAL`, and **pause for user approval** before entering **Phase 3 (Execute)**. Once approved (`Status: APPROVED`), auto-advance through `Execute -> Test`.
   - **Large / Architectural**: Require explicit user approval (`Status: APPROVED`) on `02-design.md` (and `01-plan.md` when high-impact scope needs early alignment) before entering **Phase 3 (Execute)**. Auto-advance from `Execute -> Test` once implementation builds cleanly.
   - **Explicit User Override**: Only skip the pre-Execute pause if the user explicitly asks to run end-to-end without stopping *and* no unexpected breaking or destructive risk surfaces (still write the handoff artifacts and record `Approved By: User Override`).
3. **Zero-Leak Hygiene**:
   - Never copy raw secrets, tokens, private keys, or sensitive PII into handoff artifacts; redact incidental literals as `<REDACTED:type=...,len=...>`.
4. **Resuming & Multi-Agent Delegation**:
   - When handing a phase to another agent/subagent or resuming in a fresh session, pass the active upstream artifact(s) (and `01-plan` acceptance criteria) as authoritative input so the receiver starts from verified state without re-running discovery.
5. **Stale-Artifact Invalidation & Re-Approval on Feedback Loops**:
   - Whenever a downstream failure loops back to an earlier phase, update that upstream artifact in place first (set `Status: REVISED` with a concise revision note) before advancing again so downstream phases never execute against stale contracts.
   - Looping back to **Execute** (local implementation bug) does **not** require re-approval. Looping back to **Plan** or **Design** with scope, contract, or architectural changes on **Standard** or **Large** tasks invalidates prior approval (`REVISED -> AWAITING_APPROVAL`) and requires user re-approval before re-entering **Execute**.

---

## Complexity Scaling

Keep all four phases intact, scaling ceremony, handoff format, and approval gates to match the task:

| Task Tier | Examples | Handoff Mode | Pre-Execute Approval | Plan Depth | Design Depth | Execute & Test Depth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Small / Patch** | Single-file bugfix, validation tweak, minor config update | **Inline** (concise phase notes in chat; no files) | **Auto-advance** *(pause only if ambiguous/breaking)* | Brief problem statement, root cause, 2–3 acceptance bullets | Affected function/signature note & regression test case | Surgical edit + targeted regression test & lint/build check |
| **Standard / Feature** | Multi-file feature, module refactor, endpoint/CLI command | **Single Rolling Handoff** (`.agents/handoffs/<task-slug>/task-handoff.md`, updated per phase) | **Required before Execute** *(1 approval covering Plan + Design)* | Scoped plan, assumptions, acceptance checklist, ordered tasks | Interface contracts, file change map, test matrix | Incremental slices + deviation note + unit/integration tests & suite check |
| **Large / Architectural** *(or Multi-Agent / Multi-Session)* | New subsystem, cross-cutting migration, greenfield project, delegated phases | **Per-Phase Artifacts** (`.agents/handoffs/<task-slug>/01-plan.md` .. `04-verification.md`) | **Required before Execute** *(`02-design.md` approved; `01-plan.md` aligned early if high-impact)* | Written plan artifact ([template](./resources/workflow-templates.md)) reviewed before coding | Written design artifact with boundaries, schemas, trade-offs, failure modes | Milestone-by-milestone execution handoffs + layered verification & smoke tests |

## References & Templates

- **Toolchain & Stack Discovery**: [references/stack-discovery.md](./references/stack-discovery.md) — heuristics for identifying build, lint, typecheck, and test commands across arbitrary languages and monorepos.
- **Phase Checklists & Anti-Patterns**: [references/phase-checklists.md](./references/phase-checklists.md) — detailed gate reviews, handoff hygiene, red flags, and recovery loops for each phase.
- **Workflow Artifact Templates**: [resources/workflow-templates.md](./resources/workflow-templates.md) — copy-ready templates for per-phase handoffs (`Plan`, `Design`, `Execute Handoff`, `Verification Summary`) and the `Single Rolling Handoff`.
