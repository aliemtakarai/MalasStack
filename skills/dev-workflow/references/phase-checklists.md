# Phase Gate Checklists, Anti-Patterns & Recovery Loops

Use these detailed checklists to audit transitions across `Plan -> Design -> Execute -> Test` and diagnose when to loop back to an earlier phase.

---

## Phase 1: Plan — Deep Checklist

### Gate Audit
- [ ] **Problem Clarity**: Can the goal and trigger/root cause be stated in 1–3 sentences without vague terms ("improve", "fix stuff", "make faster")?
- [ ] **Toolchain Mapped**: Are canonical build, static check, and test commands known from repository files?
- [ ] **Scope Boundaries**: Are both *in-scope* deliverables and *out-of-scope* exclusions explicit?
- [ ] **Acceptance Criteria**: Is every criterion observable and falsifiable (e.g., given X input/state, when Y runs, Z outcome/error occurs)?
- [ ] **Risk & Compatibility**: Have backwards-compatibility, migration, security, and performance constraints been checked?
- [ ] **Handoff Ready**: Are upstream references (ADRs, audit reports) linked and the **Plan Artifact** (`01-plan`, rolling section, or inline summary) ready for **Design**?

### Anti-Patterns to Avoid
- Editing source files "just to explore" and keeping unreviewed hacks.
- Guessing user intent on destructive, breaking, or high-ambiguity requirements instead of asking.
- Writing acceptance criteria that describe implementation internals rather than observable behavior.

---

## Phase 2: Design — Deep Checklist

### Gate Audit
- [ ] **Idiom Fit**: Does the design follow existing module boundaries, naming patterns, and error-handling conventions in this codebase?
- [ ] **Explicit Contracts**: Are inputs, outputs, types/schemas, invariants, null/empty behaviors, and error states defined?
- [ ] **Change Map Completeness**: Is every file to create, modify, or delete identified with a clear responsibility and build order?
- [ ] **Test Matrix Coverage**: Does the test plan cover happy paths, boundary values, malformed/error inputs, and concurrency/state edge cases where relevant?
- [ ] **Minimal Complexity**: Could any new layer, wrapper, or dependency be eliminated while still meeting every acceptance criterion?
- [ ] **Handoff Ready**: Does the **Design Artifact** (`02-design`, rolling section, or inline summary) reference the active **Plan** and give **Execute** an unambiguous slice order and invariant list?
- [ ] **Pre-Execute Approval (`Standard` & `Large` tasks)**: Has the user approved the Plan + Design handoff (`Status: APPROVED`) before **Execute** modifies production code?

### Anti-Patterns to Avoid
- Inventing a new architectural pattern or helper utility when the repository already has one.
- Designing code with hidden global state or tightly coupled I/O that makes automated testing brittle or impossible.
- Leaving error handling ("what happens if this fails?") undecided until coding time.
- Jumping straight into **Execute** on a **Standard** or **Large** task while the Design handoff is still `AWAITING_APPROVAL`.

---

## Phase 3: Execute — Deep Checklist

### Gate Audit
- [ ] **Ordered Slices**: Were foundational contracts/types implemented and verified before higher-level callers and entrypoints?
- [ ] **Clean Compilation/Parsing**: Do fast compiler, interpreter, or type-check runs succeed cleanly?
- [ ] **Diff Hygiene**: Does every changed line trace directly to the **Design** file map?
- [ ] **Production Readiness**: Are temporary logs, commented-out code blocks, placeholder values, and hardcoded credentials completely absent?
- [ ] **Handoff Ready**: Does the **Execution Handoff** (`03-execute-handoff`, rolling section, or inline summary) record actual changed files, any minor deviations, sanity-check output, and security/risk hotspots for **Test**?

### Anti-Patterns to Avoid
- Writing hundreds of lines across many files before running a single compile, syntax, or type check.
- Mixing opportunistic style cleanups or unrelated refactors into functional changes.
- Silently swallowing errors or returning dummy fallback values to make compilation pass.
- Silently changing contracts or adding unmapped files without recording deviations or looping back to **Design**.

---

## Phase 4: Test — Deep Checklist

### Gate Audit
- [ ] **Defect Reproduction (Bugfixes)**: Was the bug reproduced via an automated test (or deterministic check) that failed before the fix and passes after?
- [ ] **Acceptance Traceability**: Has every acceptance criterion from **Phase 1 (Plan)** been verified with a concrete test or command?
- [ ] **Edge & Failure Coverage**: Are invalid inputs, boundary values, and error paths tested—not just the happy path?
- [ ] **Regression Safety**: Do existing test suites in affected and neighboring modules pass?
- [ ] **Static & Build Health**: Do native linters, formatters, type checkers, and build targets pass cleanly?
- [ ] **Handoff Audit & Summary**: Were all hotspots and deviations from the **Execution Handoff** independently verified (not taken on faith), and is the **Verification Summary** (`04-verification`, rolling section, or inline summary) complete?

### Anti-Patterns to Avoid
- Testing mocks instead of real logic, leaving integration boundaries completely unverified.
- Modifying or deleting an existing failing test to make the suite green without proving the old assertion was obsolete by design.
- Claiming completion based on code inspection alone when executable verification tools exist in the workspace.
- Trusting **Execute** claims without running the actual verification commands and inspecting diffs against **Plan** ACs.

---

## Handoff Hygiene & Stale-Artifact Checks

Apply these checks whenever using rolling or per-phase handoff files:

- [ ] **Canonical Storage & Git Hygiene**: File-based handoffs are saved under `.agents/handoffs/<task-slug>/` and `.agents/handoffs/` is gitignored (not accidentally staged in `git status`) unless explicitly requested.
- [ ] **Pre-Execute Approval Enforced**: For **Standard** and **Large** tasks, production code edits did not start until the Design handoff reached `Status: APPROVED` (or an explicit user override was recorded with no breaking surprises).
- [ ] **Zero-Leak Redaction**: No raw credentials, tokens, private keys, or PII appear in any handoff artifact.
- [ ] **Single Source of Truth**: Downstream phases reference the latest revision of upstream artifacts rather than relying on superseded chat messages.
- [ ] **Proportional Ceremony**: Small single-file patches stay inline and auto-advance; full 4-file handoffs are reserved for large, architectural, multi-session, or multi-agent work.

---

## Feedback Loop Decision Matrix

When an obstacle surfaces mid-workflow, route back to the earliest affected phase and synchronize its handoff artifact before moving forward:

| Symptom Discovered | Root Cause Category | Target Phase | Required Action & Artifact Sync |
| :--- | :--- | :--- | :--- |
| Typo, off-by-one error, missing edge guard, syntax/type error | Implementation defect | **3. Execute** | Fix root cause in code, re-run fast checks, update `03-execute-handoff` (`Status: REVISED` + fix note), then repeat **4. Test** *(no re-approval needed)*. |
| Circular dependency, awkward signature, untestable side effect, missed file impact | Design / contract flaw | **2. Design** | Update `02-design` contracts/map first (`Status: REVISED` + reason). On **Standard** / **Large** tasks with contract/architectural changes, mark `AWAITING_APPROVAL` and re-approve before applying in **3. Execute** and verifying in **4. Test**. |
| Contradictory requirements, unexpected breaking change, missing external capability | Scope / requirement gap | **1. Plan** | Pause coding, surface findings/options to the user, revise `01-plan` (`Status: REVISED -> AWAITING_APPROVAL`) and re-approve scope/design before re-syncing `Execute -> Test`. |
