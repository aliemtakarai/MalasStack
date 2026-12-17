# Code Architecture & ADR Templates

Use or adapt these language-agnostic templates for **Audit Mode**, **ADR Mode**, and **Architecture Design Mode**.

---

## 1. Architecture Audit Report Template (`Audit Mode`)

```markdown
# Architecture Audit Report: <Target Repo / Subsystem>

- **Date**: <YYYY-MM-DD>
- **Scope**: <Full repository | Specific modules/packages | Change set>
- **Languages & Topology**: <Discovered stack, build layout, deployable units>
- **Referenced ADRs / Docs**: <Existing ADRs or docs checked, or "None present">

## Executive Summary
<2–4 sentences summarizing overall structural health, primary architectural pattern observed in code, and top risks.>

## Architectural Health Scorecard
| Dimension | Rating (`Healthy` / `Needs Attention` / `At Risk` / `Critical`) | Key Observation |
| :--- | :--- | :--- |
| **D1. Modularity & Cohesion** | <rating> | <1-line evidence summary> |
| **D2. Coupling & Dependency Hygiene** | <rating> | <1-line evidence summary> |
| **D3. Boundary & Contract Integrity** | <rating> | <1-line evidence summary> |
| **D4. State, Concurrency & Data Flow** | <rating> | <1-line evidence summary> |
| **D5. Resilience, Security & Operability** | <rating> | <1-line evidence summary> |
| **D6. Testability & Evolutionary Fitness** | <rating> | <1-line evidence summary> |

## Actual Module & Dependency Map
<ASCII or Mermaid diagram showing real module boundaries, state ownership, and any cyclic or bypassed edges.>

## Architectural Strengths to Preserve
- **<Strength 1>**: <Concrete files/patterns working well>
- **<Strength 2>**: <Concrete files/patterns working well>

## Findings Register
| ID | Severity | Dimension | Smell / Issue | Concrete Evidence (`path/to/file`) | Horizon |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ARCH-01** | Critical / High / Medium / Low | <D1–D6> | <Concise issue title> | `<file_a>` -> `<file_b>` (<what leaks/breaks>) | Quick Win / Incremental / Needs ADR |

## Detailed High-Priority Findings (`Critical` & `High`)

### ARCH-01: <Title>
- **Evidence**: `<exact file paths, imports, or shared state references>`
- **Impact**: <Why this hurts correctness, security, velocity, or testability>
- **Recommended Remediation**: <Concrete boundary/contract change>

## Sequenced Remediation Roadmap
1. **Phase 1 — Quick Wins (Low Risk, Immediate Hygiene)**:
   - <Action referencing ARCH-XX>
2. **Phase 2 — Incremental Refactors (Seam Extraction & Cycle Breaking)**:
   - <Action referencing ARCH-XX>
3. **Phase 3 — Strategic Changes (Requires ADR First)**:
   - <Action referencing ARCH-XX + proposed ADR topic>
```

---

## 2. Full Architecture Decision Record Template (`ADR Mode` — MADR Style)

```markdown
# ADR-NNNN: <Short Imperative Decision Title>

- **Status**: Proposed | Accepted | Deprecated | Superseded by [ADR-MMMM](./MMMM-title.md)
- **Date**: <YYYY-MM-DD>
- **Scope**: <Subsystem, service, or repository-wide>
- **Supersedes**: <None, or link to prior ADR>
- **Related**: <Related ADRs, Audit finding IDs (e.g., ARCH-01), or issues>

## Context and Problem Statement
<Neutral, factual description of the technical/domain context, current pain points or scale constraints, and the specific architectural question to resolve.>

## Decision Drivers
- <Driver 1: e.g., latency, data consistency, zero external runtime dependency, team maintainability>
- <Driver 2>
- <Driver 3>

## Considered Options
1. **Option 1: <Option Name (e.g., Status Quo / Baseline)>**
2. **Option 2: <Option Name>**
3. **Option 3: <Option Name>**

### Option Analysis

#### Option 1: <Option Name>
- **Summary**: <How it works>
- **Pros**:
  - <Genuine advantage>
- **Cons / Risks**:
  - <Genuine limitation or failure mode>

#### Option 2: <Option Name>
- **Summary**: <How it works>
- **Pros**:
  - <Genuine advantage>
- **Cons / Risks**:
  - <Genuine limitation or cost>

#### Option 3: <Option Name>
- **Summary**: <How it works>
- **Pros**:
  - <Genuine advantage>
- **Cons / Risks**:
  - <Genuine limitation or cost>

## Decision Outcome
Chosen option: **Option <X>: <Option Name>**, because <concise justification tying directly back to the top Decision Drivers>.

## Consequences
- **Positive**:
  - <Expected improvement or unlocked capability>
- **Negative / Accepted Trade-Offs**:
  - <Added complexity, operational cost, or constraint accepted by this choice>
- **Follow-Up / Migration Tasks**:
  - <Concrete rollout or deprecation step>

## Compliance and Verification
- <Rule 1: e.g., boundary/import constraint enforceable via compiler visibility, linter, or CI check>
- <Rule 2: e.g., architectural test or Audit Mode check to detect future drift>
```

---

## 3. Lightweight ADR Template (`ADR Mode` — Nygard Style)

Use when the repository prefers compact ADRs or the trade-off space is straightforward:

```markdown
# ADR-NNNN: <Short Imperative Decision Title>

- **Status**: Proposed | Accepted | Superseded by [ADR-MMMM](./MMMM-title.md)
- **Date**: <YYYY-MM-DD>

## Context
<Forces, constraints, and alternatives considered.>

## Decision
We will <clear, active-voice architectural decision and boundary rule>.

## Consequences
<What becomes easier, what becomes harder or constrained, and how compliance will be verified.>
```

---

## 4. ADR Index Template (`docs/adr/README.md`)

```markdown
# Architecture Decision Records

This directory records significant architectural decisions for this project. Once an ADR is `Accepted`, its historical context remains immutable; future changes supersede prior records via a new ADR.

| ID | Title | Status | Date | Notes |
| :--- | :--- | :--- | :--- | :--- |
| [ADR-0001](./0001-example-decision.md) | Example Decision Title | Accepted | YYYY-MM-DD | Initial baseline |
```

---

## 5. Architecture Design Specification Template (`Design Mode`)

```markdown
# Architecture Design: <System or Subsystem Name>

## Drivers & Constraints
- **Functional Goal**: <Capability being introduced or restructured>
- **Quality & Operational Constraints**: <Throughput, consistency, security, runtime/deployment bounds>

## Module Decomposition & Data Ownership
| Module / Component | Single Responsibility | Owned State / Schema | Public Contract |
| :--- | :--- | :--- | :--- |
| `<module_a>` | <responsibility> | <owned data or "Stateless"> | `<interface / API>` |

## Dependency Direction Rules
- Allowed: `<outer_module>` -> `<core_module>`
- Forbidden: `<core_module>` -> `<transport_or_vendor_sdk>`

## External Integration Seams & Failure Modes
- **<External Dependency>**: Isolated behind `<Port/Interface>`; handles timeouts, retries, and errors via `<strategy>`.

## Incremental Migration Plan
1. <Step 1: Non-breaking contract/seam introduction>
2. <Step 2: Migrate callers / state safely>
3. <Step 3: Remove legacy coupling>

## Decisions Requiring ADRs
- <Decision 1 -> ADR-NNNN>
```
