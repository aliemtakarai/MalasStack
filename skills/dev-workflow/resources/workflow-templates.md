# Dev Workflow Templates (`Plan -> Design -> Execute -> Test`)

Use or adapt these language-agnostic templates when producing written phase artifacts for standard, large, or architectural tasks.

---

## 1. Plan Template

```markdown
# Plan: <Task Title>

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
- <compatibility, performance, security, or environment constraints>
- <explicit assumptions if any>

## Acceptance Criteria
- [ ] **AC-1**: <observable, testable behavior for primary flow>
- [ ] **AC-2**: <observable behavior for edge / boundary condition>
- [ ] **AC-3**: <observable error handling / failure behavior>

## Ordered Milestones
1. <Milestone 1>
2. <Milestone 2>
3. <Milestone 3>
```

---

## 2. Design Template

```markdown
# Design: <Task Title>

## Architecture & Pattern Alignment
<How this change fits existing module boundaries, idioms, and dependency direction.>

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
```

---

## 3. Execution & Test Verification Template

```markdown
# Verification Summary: <Task Title>

## Executed Changes
- `<path/to/file_1>`: <concise summary of implemented design>
- `<path/to/file_2>`: <concise summary of implemented design>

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

## Notes / Known Limitations
- <None, or explicit environment/scope notes>
```
