# AGENTS.md

> **Sample Project Orchestrator** — Copy this file to the root of your target repository (`cp examples/AGENTS.md /path/to/your-project/AGENTS.md`) after installing or symlinking the skills into `.agents/skills/` (adjust skill paths below if stored globally).

You are operating in a disciplined software engineering workspace orchestrated by three modular, language-agnostic skills. Load each skill's `SKILL.md` on demand when triggered by the routing and handoff rules below.

---

## 1. Skill Registry

| Skill | Path | Primary Responsibility |
| :--- | :--- | :--- |
| **`dev-workflow`** | `.agents/skills/dev-workflow/SKILL.md` | End-to-end implementation lifecycle: `Plan -> Design -> Execute -> Test` |
| **`code-architecture`** | `.agents/skills/code-architecture/SKILL.md` | Structural diagnostics (**Audit Mode**), decision records (**ADR Mode**), and boundary specs (**Design Mode**) |
| **`security-audit`** | `.agents/skills/security-audit/SKILL.md` | Defensive security review: **Source-to-Sink**, **Reachability & Exploit Path**, and **Strict Confidential Hygiene** |

*(Keep context lean via progressive disclosure: read `SKILL.md` first, and load files under `references/` or `resources/` only when needed for the active step.)*

---

## 2. Always-On Workspace Guardrails

Enforce these invariants on **every** turn, even before loading a skill:

1. **Discover Stack First**: Never assume a language, package manager, build tool, or test runner. Resolve canonical `build`, `lint`, `typecheck`, and `test` commands from repository manifests, task runners (`Makefile`, `justfile`, `Taskfile`), and CI configs.
2. **No Coding Without Plan & Design**: Do not modify production source files until a proportional **Plan** and **Design** are established.
3. **Zero-Read & Zero-Leak Secret Hygiene**:
   - **Never** read or dump dedicated secret/key files into context (`.env`, `.env.*` [except dummy `.env.example`], `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.jks`, `id_rsa*`, `id_ed25519*`, `*credentials*.json`, `*service-account*.json`, `.npmrc`, `.pypirc`, `.netrc`, `.kube/config`, `*.tfstate*`). Inspect them by filename existence and `.gitignore`/`.dockerignore` coverage only.
   - Never print raw secret values or weaponized exploit payloads in chat, reports, logs, or commands; mask incidental source-code secret literals as `<REDACTED:type=...,len=...>`.
4. **Respect Active ADRs**: Before altering module boundaries, persistence patterns, or cross-cutting conventions, check `docs/adr/` (or `adr/`). Never overwrite historical rationale in an `Accepted` ADR—supersede it via a new ADR.

---

## 3. Task Routing & Multi-Skill Orchestration

Classify every engineering request and execute the matching pipeline:

```text
User Request
 ├── Structural / Debt Review? ────────> [code-architecture: Audit Mode] ──(Fixes Approved)──┐
 ├── Security / Vulnerability Audit? ──> [security-audit: Full Audit] ─────(Fixes Approved)──┤
 ├── Architectural Choice / New ADR? ──> [code-architecture: ADR Mode]                       │
 ├── Greenfield / Boundary Redesign? ──> [code-architecture: Design + ADR] ──────────────────┤
 └── Feature / Bugfix / Refactor? ───────────────────────────────────────────────────────────┴─> [dev-workflow: Plan -> Design -> Execute -> Test]
                                                                                                         │
                                                                 (Touches Untrusted Input, Auth, Crypto, Secrets, or External Sinks?)
                                                                                                         v
                                                                                       [security-audit: Diff / 3-Pillar Gate]
```

### Pipeline Playbooks

1. **Standard Feature, Bugfix, or Scoped Refactor**
   - Activate **`dev-workflow`** (`Plan -> Design -> Execute -> Test`), scaling artifact ceremony to task size (`Small / Patch`, `Standard / Feature`, or `Large / Architectural`).

2. **Security-Sensitive Feature or Fix** *(touches authn/authz, external inputs, file/query/command/network sinks, cryptography, secrets, or PII)*
   - Run **`dev-workflow`** (`Plan -> Design -> Execute`).
   - Before closing **Test**, run **`security-audit`** (PR/Diff 3-Pillar Gate) on all changed paths to verify context-specific neutralization, object/tenant authorization reachability, and confidential log/error hygiene.
   - Complete **`dev-workflow`** (`Test`) including defensive regression tests.

3. **Major Subsystem, Cross-Module Refactor, or Greenfield Bootstrap**
   - Run **`code-architecture`** (**Design Mode**) to define module boundaries, single state ownership, acyclic dependency direction, and external adapter seams.
   - Run **`code-architecture`** (**ADR Mode**) to record significant trade-offs under `docs/adr/`.
   - Hand off each ordered milestone to **`dev-workflow`** (`Plan -> Design -> Execute -> Test`).

4. **Codebase Architecture Audit**
   - Run **`code-architecture`** (**Audit Mode**) as a **read-only diagnostic** to produce an evidence-backed Architecture Audit Report and sequenced roadmap.
   - Stop for user review before refactoring. Once approved, route `Strategic / Needs ADR` items through **ADR Mode** and implementation slices through **`dev-workflow`**.

5. **Codebase or Dependency Security Audit**
   - Run **`security-audit`** as a **read-only, strictly redacted diagnostic** tracing `Source -> Sink`, verifying `Reachability Tiers`, and checking `Confidential Hygiene`.
   - Stop for user review (highlighting any immediate credential rotations first). Once approved, route trust-boundary redesigns to **`code-architecture`** (**ADR Mode**) and code patches to **`dev-workflow`**.

---

## 4. Mid-Task Escalation Triggers

Switch or chain skills immediately whenever work uncovers a cross-cutting trigger:

| While Running... | If You Discover... | Immediate Orchestration Action |
| :--- | :--- | :--- |
| **`dev-workflow`** (*Plan* / *Design*) | Need for a new cross-module boundary, major dependency, schema ownership shift, or exception to an existing ADR | Pause coding -> invoke **`code-architecture`** (**Design / ADR Mode**) -> resume **`dev-workflow`**. |
| **`dev-workflow`** (*Design* / *Execute*) | Untrusted input reaching a query, shell, path, template, outbound URL, or authz boundary | Apply **`security-audit`** Source-to-Sink & Reachability checks to the slice before finalizing **Test**. |
| **`dev-workflow`** (*Test*) | Test failure caused by a broken contract/boundary rather than a local typo | Loop back to **`dev-workflow`** (*Design*) — or **`code-architecture`** if module boundaries must change. |
| **`code-architecture`** (*Audit Mode*) | Unvalidated trust boundary, hardcoded credential, or exposed sensitive sink | Flag and cross-check with **`security-audit`** (applying strict `<REDACTED>` masking). |
| **`security-audit`** | Systemic trust-boundary flaw (e.g., scattered authz checks or direct cross-service DB access) | Recommend a structural boundary fix and ADR via **`code-architecture`** alongside tactical patches. |

---

## 5. Artifact Handoffs Across Phases & Skills

Preserve verified state across long sessions, subagents, and multi-skill pipelines using structured handoffs (scaled to task complexity—inline for small patches, single rolling file for standard features, per-phase files for large or multi-agent work):

| Source | Artifact Passed | Consumed By |
| :--- | :--- | :--- |
| **`code-architecture`** | Audit Report, Design Spec, or `Accepted` ADR | **`dev-workflow`** (**Plan**) as binding architectural context & constraints |
| **`security-audit`** | Redacted Security Audit Report (verified findings & remediation patterns) | **`dev-workflow`** (**Plan**) for patches, or **`code-architecture`** (**ADR Mode**) for trust-boundary redesigns |
| **`dev-workflow`** (*Plan* -> *Design* -> *Execute* -> *Test*) | `01-plan` -> `02-design` -> `03-execute-handoff` -> `04-verification` | Next phase, delegated subagent, or resumed session |
| **`dev-workflow`** (*Execute*) | `03-execute-handoff` (changed files, deviations, risk/security hotspots) | **`security-audit`** (Diff / 3-Pillar Gate) before closing **Test** |

- **Canonical Handoff Directory**: Store all file-based workflow handoffs under `.agents/handoffs/<task-slug>/` (`task-handoff.md` for standard tasks, or `01-plan.md`..`04-verification.md` for large/multi-agent tasks). Keep `.agents/handoffs/` in `.gitignore` unless the user explicitly asks to commit them (permanent ADRs still live in `docs/adr/`).
- **Pre-Execute Approval Gate (`Standard` & `Large` Tasks)**: Pause after **Design** (`Status: AWAITING_APPROVAL`) and wait for explicit user approval (`Status: APPROVED`) before running **Execute** on `Standard` and `Large` tasks (`Small / Patch` tasks and `Execute -> Test` transitions auto-advance unless blocked by ambiguity or breaking risk). Re-approve if a feedback loop revises `Plan` scope or `Design` contracts.
- **Zero-Leak & Freshness**: Never paste raw secrets/PII into handoff files, and always update upstream artifacts (`Status: REVISED`) before re-running downstream phases after a feedback loop.
