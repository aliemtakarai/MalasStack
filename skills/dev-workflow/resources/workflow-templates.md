# Dev Workflow Templates (`Plan -> Design -> Execute -> Test`)

Use or adapt these language-agnostic templates to produce structured **Artifact Handoffs** across phases, sessions, subagents, or sibling skills.

## Choosing a Handoff Format

| Task Tier | Recommended Format | Where to Store | Pre-Execute Approval |
| :--- | :--- | :--- | :--- |
| **Small / Patch** | Inline chat summary (no files needed) | Conversation only | Auto-advance *(pause only if ambiguous/breaking)* |
| **Standard / Feature** | **Template 5: Single Rolling Handoff** (`task-handoff.md`), updated phase by phase | `.agents/handoffs/<task-slug>/task-handoff.md` | **Required before Execute** (`AWAITING_APPROVAL` -> `APPROVED` after Design) |
| **Large / Architectural** *(or Multi-Agent / Multi-Session)* | **Templates 1–4: Per-Phase Artifacts** (`01-plan.md`, `02-design.md`, `03-execute-handoff.md`, `04-verification.md`) | `.agents/handoffs/<task-slug>/` | **Required before Execute** (`02-design.md` must be `APPROVED`; `01-plan.md` early if high-impact) |

> **Storage, Approval & Hygiene Rule**: Save all file-based handoffs under `.agents/handoffs/<task-slug>/` (keep `.agents/handoffs/` in `.gitignore` unless the user explicitly asks to commit them). For **Standard** and **Large** tasks, pause after **Design** (`Status: AWAITING_APPROVAL`) until user approval (`Status: APPROVED`) before running **Execute** (`Execute -> Test` auto-advances). Never paste raw secrets, tokens, or sensitive PII into handoff artifacts—redact incidental literals as `<REDACTED:type=...,len=...>`. On feedback loops, update the affected upstream artifact in place (`Status: REVISED`) before re-running downstream phases (re-approve if scope or contracts change).

---

## 1. Plan Artifact Template (`01-plan.md`)

Consumed by **Phase 2 (Design)** and **Phase 4 (Test)**.

```markdown
# Plan: <Task Title>

> **Handoff Header**
> - **Task / Tier**: `<task-slug>` | `Small` / `Standard` / `Large`
> - **Phase & Status**: `1. Plan` | `READY` / `AWAITING_APPROVAL` / `APPROVED` / `REVISED` / `BLOCKED`
> - **Approved By**: `<N/A | Pending | User>` *(optional early alignment for high-impact Large tasks)*
> - **Upstream Refs**: <None, or links to ADR / Architecture Audit / Security Audit / Issue>
> - **Revision Note**: <Initial, or reason for revision during feedback loop>

## Objective
<1–3 sentences describing the problem or goal and why it matters.>

## Discovered Stack & Verification Commands
- **Languages / Runtime**: <discovered languages/versions>
- **Build / Compile**: `<command>`
- **Static Checks (Lint / Typecheck / Format)**: `<command>`
- **Targeted Test**: `<command>`
- **Full / Regression Test**: `<command>`

## Scope
- **In Scope**:
  - <deliverable 1>
  - <deliverable 2>
- **Out of Scope**:
  - <explicit exclusion 1>

## Constraints & Assumptions
- <compatibility, performance, security, ADR, or environment constraints>
- <explicit assumptions and approval status>

## Acceptance Criteria
- [ ] **AC-1**: <observable, testable behavior for primary flow>
- [ ] **AC-2**: <observable behavior for edge / boundary condition>
- [ ] **AC-3**: <observable error handling / failure behavior>

## Ordered Milestones
1. <Milestone 1>
2. <Milestone 2>
3. <Milestone 3>

## Handoff to Design
- **Open Decisions Resolved**: <Yes / list approved assumptions>
- **Key Risks to Address in Design**: <integration seam, data migration, security boundary, etc.>
```

---

## 2. Design Artifact Template (`02-design.md`)

Consumed by **Phase 3 (Execute)** and **Phase 4 (Test)**.

```markdown
# Design: <Task Title>

> **Handoff Header**
> - **Task / Tier**: `<task-slug>` | `Standard` / `Large`
> - **Phase & Status**: `2. Design` | `AWAITING_APPROVAL` / `APPROVED` / `REVISED` / `BLOCKED`
> - **Pre-Execute Approval**: `Pending` / `Approved by User` / `User Override` *(must be Approved before Phase 3: Execute)*
> - **Upstream Artifact**: `01-plan.md` (+ any governing ADR/Design Spec)
> - **Revision Note**: <Initial, or contract change triggered by Execute/Test feedback loop>

## Architecture & Pattern Alignment
<How this change fits existing module boundaries, idioms, active ADRs, and dependency direction.>

## Contracts & Data Models
- **Types / Schemas**:
  - `<TypeOrSchemaName>`: <fields, invariants, constraints>
- **Interfaces / Signatures**:
  - `<function_or_endpoint_signature>` -> <inputs, outputs, side effects>
- **Error & Boundary Semantics**:
  - <invalid input behavior, failure modes, retry/rollback semantics>

## File-Level Change Map (In Dependency Order)
1. `[CREATE | MODIFY | DELETE]` `<path/to/file_1>` — <single responsibility>
2. `[CREATE | MODIFY | DELETE]` `<path/to/file_2>` — <single responsibility>
3. `[CREATE | MODIFY | DELETE]` `<path/to/test_file>` — <verification coverage>

## Testability & Traceability Matrix
| Criterion | Test Type (Unit / Integration / E2E / Smoke) | Scenario (Happy / Edge / Error) | Target Test Location |
| :--- | :--- | :--- | :--- |
| **AC-1** | <type> | <scenario> | `<path/to/test>` |
| **AC-2** | <type> | <scenario> | `<path/to/test>` |
| **AC-3** | <type> | <scenario> | `<path/to/test>` |

## Handoff to Execute
- **Approval Gate**: `AWAITING_APPROVAL` -> stop and confirm with user before modifying production files; proceed once marked `APPROVED`.
- **Build / Slice Order**: <slice 1 -> slice 2 -> slice 3>
- **Non-Negotiable Invariants**: <constraints Execute must not violate without looping back to Design>
```

---

## 3. Execution Handoff Template (`03-execute-handoff.md`)

Consumed by **Phase 4 (Test)** and, for security-sensitive diffs, the **`security-audit` Diff Gate**.

```markdown
# Execution Handoff: <Task Title>

> **Handoff Header**
> - **Task / Tier**: `<task-slug>` | `Standard` / `Large`
> - **Phase & Status**: `3. Execute` | `READY` / `REVISED` / `BLOCKED`
> - **Upstream Artifacts**: `01-plan.md`, `02-design.md`
> - **Revision Note**: <Initial, or fix applied after Test failure>

## Implemented Changes (Actual vs. Planned Map)
| Action | File Path | Summary of Change | Matches Design Map? |
| :--- | :--- | :--- | :--- |
| `CREATE` / `MODIFY` / `DELETE` | `<path/to/file_1>` | <concise summary> | Yes / Minor Deviation |
| `CREATE` / `MODIFY` / `DELETE` | `<path/to/file_2>` | <concise summary> | Yes / Minor Deviation |

## Deviations & Local Trade-Offs
- <`None` — or explain any minor local adjustment that preserved Design contracts. Architectural/contract shifts must loop back to `02-design.md` first.>

## Fast Sanity Check Results
| Check | Command Run | Outcome |
| :--- | :--- | :--- |
| Build / Parse | `<command>` | PASS |
| Typecheck / Fast Lint | `<command>` | PASS |

## Risk & Security Hotspots for Verifier
- **Untrusted Inputs / External Sinks Touched**: <`None`, or exact `file:line` paths requiring `security-audit` Diff Gate>
- **Tricky Edge Cases / State Transitions to Probe**: <concurrency, boundary values, rollback/error paths>

## Handoff to Test
- **Ready-to-Run Targeted Test Command**: `<command>`
- **Ready-to-Run Full / Regression Command**: `<command>`
- **Runtime / Smoke Verification Steps**: <CLI invocation, endpoint call, or N/A>
```

---

## 4. Verification Summary Template (`04-verification.md`)

Final handoff to the user, PR description, or downstream workflow upon closing **Phase 4 (Test)**.

```markdown
# Verification Summary: <Task Title>

> **Handoff Header**
> - **Task / Tier**: `<task-slug>` | `Standard` / `Large`
> - **Phase & Status**: `4. Test` | `VERIFIED` / `FAILED (LOOPED BACK)`
> - **Upstream Artifacts**: `01-plan.md`, `02-design.md`, `03-execute-handoff.md`
> - **Security / Architecture Gates**: <`N/A`, or `PASS (security-audit Diff Gate)` / ADR link>

## Quality & Test Results
| Check Category | Command Executed | Result |
| :--- | :--- | :--- |
| Targeted Tests | `<command>` | PASS / FAIL |
| Regression Suite | `<command>` | PASS / FAIL |
| Static Analysis / Lint | `<command>` | PASS / FAIL |
| Build / Smoke Check | `<command>` | PASS / FAIL |

## Acceptance Criteria Audit
| Criterion | Status | Verification Evidence |
| :--- | :--- | :--- |
| **AC-1** | Verified | <test name or runtime check output> |
| **AC-2** | Verified | <test name or runtime check output> |
| **AC-3** | Verified | <test name or runtime check output> |

## Residual Risks & Known Limitations
- <`None`, or explicit environment/scope notes and exact reproduction commands for any skipped check>
```

---

## 5. Single Rolling Handoff Template (`task-handoff.md`)

Compact all-in-one artifact for **Standard / Feature** tasks when four separate files would add unnecessary overhead. Update each phase section as its Exit Gate passes.

```markdown
# Task Handoff: <Task Title>

- **Task / Tier**: `<task-slug>` | `Standard`
- **Active Phase**: `1. Plan` -> `2. Design` -> `[Approval Gate]` -> `3. Execute` -> `4. Test` *(update as you advance)*
- **Pre-Execute Approval**: `AWAITING_APPROVAL` | `APPROVED (User)` | `User Override` *(required after Design before starting Execute)*
- **Upstream Refs**: <None, or ADR / Audit Report / Issue>

## 1. Plan (`Status: READY | REVISED`)
- **Objective**: <1–2 sentences>
- **Commands**: build=`<cmd>` | check=`<cmd>` | test=`<cmd>`
- **Scope**: In: `<...>` | Out: `<...>`
- **Acceptance Criteria**:
  - [ ] **AC-1**: <criterion>
  - [ ] **AC-2**: <criterion>

## 2. Design (`Status: AWAITING_APPROVAL | APPROVED | REVISED`)
- **Contracts & Error Semantics**: <types, signatures, invariants, failure behavior>
- **File Map (Ordered)**:
  1. `[CREATE|MODIFY|DELETE]` `<path>` — <responsibility>
- **Test Map**: `AC-1 -> <test>` | `AC-2 -> <test>`
- **Pre-Execute Checkpoint**: Pause here for user approval before modifying production code; once approved, auto-advance `Execute -> Test`.

## 3. Execute Handoff (`Status: READY | REVISED`)
- **Actual Changed Files**: `<path_1>`, `<path_2>`
- **Deviations from Design**: <None / brief note>
- **Fast Checks**: `<cmd>` -> PASS
- **Hotspots for Test / Security Gate**: <None / risk notes>

## 4. Test Verification (`Status: VERIFIED | FAILED`)
- **Commands & Outcomes**: targeted=`PASS`, regression=`PASS`, lint/build=`PASS`
- **AC Evidence**: `AC-1`: <evidence> | `AC-2`: <evidence>
- **Residual Risks / Notes**: <None / limitations>
```
