# Programer Malas Workflow

A modular collection of **language-agnostic AI coding agent skills** designed to turn ad-hoc prompting into disciplined, repeatable software engineering workflows.

Built around the standard `skills/<skill-name>/SKILL.md` specification with progressive disclosure, these skills work across any programming language, framework, build system, or monorepo without hardcoded ecosystem assumptions.

---

## Included Skills

### `dev-workflow` — `Plan -> Design -> Execute -> Test`

Location: [`skills/dev-workflow/`](./skills/dev-workflow/SKILL.md)

Guides an AI coding agent through four sequential, gated phases—**Plan**, **Design**, **Execute**, and **Test**—for implementing features, fixing bugs, refactoring modules, or bootstrapping greenfield projects.

```mermaid
flowchart LR
    P["1. Plan (What and Why)"] -->|"01-plan"| D["2. Design (How and Where)"]
    D -->|"02-design + Approval (Standard/Large)"| E["3. Execute (Build Incrementally)"]
    E -->|"03-execute-handoff"| T["4. Test (Verify and Harden)"]

    T -.->|"Implementation Defect"| E
    T -.->|"Contract or Architecture Flaw"| D
    T -.->|"Missing or Contradictory Requirement"| P
```

#### Workflow Phases at a Glance

| Phase | Focus | Key Activities | Exit Gate & Handoff |
| :--- | :--- | :--- | :--- |
| **1. Plan** | *What & Why* | Discover project stack & native commands (`build`, `lint`, `typecheck`, `test`, `run`), define scope (*In* vs *Out*), clarify ambiguities, write testable acceptance criteria. | Toolchain mapped, ambiguities resolved, every requirement has a testable criterion -> produces `01-plan`. |
| **2. Design** | *How & Where* | Align with existing architecture/idioms, specify data models & error contracts, map exact file creates/edits/deletions in dependency order, map tests to acceptance criteria. | Interfaces & error semantics defined, file change map ordered, test coverage planned -> produces `02-design` + **user approval before Execute** on `Standard`/`Large` tasks. |
| **3. Execute** | *Build Incrementally* | Implement slices in dependency order, match repository conventions, enforce strict scope discipline, run fast compile/type/syntax sanity checks after each slice. | All mapped changes implemented, clean build/parse, zero debug artifacts -> produces `03-execute-handoff` *(auto-advances to Test)*. |
| **4. Test** | *Verify & Harden* | Run targeted unit/integration/E2E tests (including bug-reproduction tests), run regression suites & static checks, smoke-test entrypoints, audit every acceptance criterion. | All relevant tests & static checks pass, every acceptance criterion verified with evidence -> produces `04-verification`. |

#### Key Capabilities

- **Truly Language-Agnostic**: Automatically discovers commands from task runners (`Makefile`, `justfile`, `Taskfile`), CI pipelines, documentation, and ecosystem manifests rather than assuming a specific stack.
- **Structured Artifact Handoffs & Pre-Execute Approval**: Passes explicit phase contracts (`01-plan` -> `02-design` -> `03-execute-handoff` -> `04-verification`, or rolling `task-handoff.md`) under `.agents/handoffs/<task-slug>/`, pausing for user approval after **Design** before modifying production code on **Standard** and **Large** tasks.
- **Proportional Complexity Scaling**: Adapts ceremony and handoff mode across **Small / Patch** (*inline*), **Standard / Feature** (*single rolling handoff*), and **Large / Architectural** (*per-phase artifact files*) while keeping all four phases intact.
- **Root-Cause Feedback Loops**: Routes failures back to the earliest affected phase (**Execute**, **Design**, or **Plan**) and revises upstream handoff artifacts before re-running downstream work.
- **Progressive Disclosure**: Keeps the core `SKILL.md` concise while separating deep reference checklists, discovery matrices, and artifact templates into on-demand files.

---

### `code-architecture` — `Audit Mode`, `ADR Mode`, & `Design Mode`

Location: [`skills/code-architecture/`](./skills/code-architecture/SKILL.md)

Guides language-agnostic architectural audits, **Architecture Decision Record (ADR)** authoring and lifecycle management, and structural boundary design across monoliths, modular workspaces, or distributed systems.

```mermaid
flowchart TD
    CA["code-architecture Skill"] --> AM["Mode 1: Audit Mode (Discover -> Map -> Evaluate -> Prioritize)"]
    CA --> ADRM["Mode 2: ADR Mode (Discover -> Compare -> Record -> Verify)"]
    CA --> DM["Mode 3: Design Mode (Drivers -> Boundaries -> Seams)"]

    AM -.->|"Strategic Findings Needing Decisions"| ADRM
    DM -.->|"Significant Trade-Offs"| ADRM
    DM -.->|"Implementation Slices"| DW["dev-workflow (Plan -> Design -> Execute -> Test)"]
```

#### Operating Modes at a Glance

| Mode | Purpose | Key Activities | Primary Output |
| :--- | :--- | :--- | :--- |
| **Mode 1: Audit Mode** | Evidence-based architectural diagnostic | Trace actual vs. intended dependency graphs, detect cycles/layer leaks/God modules/ADR drift, score 6 architectural dimensions, sequence fixes. | Architecture Audit Report & prioritized remediation roadmap. |
| **Mode 2: ADR Mode** | Architecture Decision Record lifecycle | Auto-discover repo ADR conventions (`docs/adr/`, `adr/`), compare 2–3 viable options honestly, record consequences & compliance checks, supersede old ADRs cleanly. | Numbered ADR (`NNNN-title.md`) + synchronized ADR index. |
| **Mode 3: Design Mode** | Structural boundary & seam design | Define module responsibilities, state ownership, acyclic dependency rules, external adapter seams, and safe incremental migration steps. | Architecture Design Specification (+ ADRs for key choices). |

---

### `security-audit` — `Source-to-Sink`, `Reachability`, & `Strict Confidential Hygiene`

Location: [`skills/security-audit/`](./skills/security-audit/SKILL.md)

Guides defensive, language-agnostic codebase security audits focused on eliminating grep-based false positives, preventing secret/PII leakage, and prescribing actionable defensive remediations.

```mermaid
flowchart LR
    H["1. Surface and Confidential Hygiene"] -->|"Entrypoints and Assets Mapped"| S["2. Source-to-Sink Trace"]
    S -->|"Candidate Data Flows"| R["3. Reachability and Precondition Path"]
    R -->|"Verified Findings Only"| D["4. Redacted Report and Defensive Fixes"]
```

#### Three Focus Pillars at a Glance

| Pillar | Focus | Key Activities | Exit Requirement |
| :--- | :--- | :--- | :--- |
| **1. Source-to-Sink** | Untrusted data-flow tracing | Trace external/second-order sources across helpers and DTOs into sensitive query, command, path, rendering, network, and authz sinks; check context-specific parameterization. | All in-scope sources, transforms, and sinks evaluated beyond raw keyword grep. |
| **2. Reachability & Exploit Path** | False-positive elimination & call-path proof | Verify `Entrypoint -> Handler -> Sink` call chains, privilege gates, type narrowing, runtime flags, and dependency symbol invocation. | Every finding assigned a verified Reachability Tier (`Confirmed`, `Conditional`, or `Latent`) with `file:line` traces and zero offensive payloads. |
| **3. Strict Confidential Hygiene** | Secret/PII audit, Zero-Read & Zero-Leak | Audit secret file isolation (`.gitignore`/`.dockerignore`) **without reading secret files into context**, check token/PII leaks in logs/errors/URLs, and enforce `<REDACTED>` masking. | Dedicated secret/key files never opened; zero raw secrets echoed; exposed credentials flagged for immediate rotation. |

---

## Repository Structure

```text
programer-malas-workflow/
├── README.md
├── examples/
│   └── AGENTS.md                             # Ready-to-copy AGENTS.md orchestrating all 3 skills
└── skills/
    ├── code-architecture/
    │   ├── SKILL.md                          # Audit Mode, ADR Mode, and Architecture Design Mode
    │   ├── references/
    │   │   ├── audit-rubric.md               # 6-dimension audit rubric, smell catalog, severity matrix
    │   │   └── adr-guide.md                  # ADR threshold, lifecycle states, numbering, fitness checks
    │   └── resources/
    │       └── architecture-templates.md     # Audit Report, MADR/Nygard ADR, ADR Index, Design Spec templates
    ├── dev-workflow/
    │   ├── SKILL.md                          # Core Plan -> Design -> Execute -> Test workflow & artifact handoffs
    │   ├── references/
    │   │   ├── stack-discovery.md            # Heuristics for discovering build/lint/test commands in any stack
    │   │   └── phase-checklists.md           # Deep gate audits, handoff hygiene, anti-patterns, and recovery loops
    │   └── resources/
    │       └── workflow-templates.md         # Copy-ready per-phase handoff & single rolling handoff templates
    └── security-audit/
        ├── SKILL.md                          # 3-pillar defensive audit: Source-to-Sink, Reachability, Hygiene
        ├── references/
        │   ├── source-to-sink-matrix.md      # Untrusted sources, sensitive sinks, and defensive neutralizers
        │   └── reachability-and-hygiene.md   # Reachability tiers, severity guide, and strict redaction rules
        └── resources/
            └── security-audit-templates.md   # Redacted Security Audit Report and PR review templates
```

---

## Installation & Setup

### Option 1: Register via `skills.json` (Antigravity — Recommended)

Reference this repository's `skills/` directory directly so updates take effect automatically without copying files.

- **Global (all projects on your machine)** — add to `~/.gemini/config/skills.json`:
  ```json
  {
    "entries": [
      {
        "path": "/absolute/path/to/programer-malas-workflow/skills"
      }
    ]
  }
  ```

- **Workspace-local (inside this repository)** — add to `.agents/skills.json`:
  ```json
  {
    "entries": [
      {
        "path": "skills"
      }
    ]
  }
  ```

### Option 2: Symlink or Copy into Your Agent's Skills Directory

For project-scoped or global discovery across `SKILL.md`-compatible coding agents:

```bash
# Project-level (Antigravity / standard .agents discovery)
mkdir -p /path/to/your-project/.agents/skills
ln -s /absolute/path/to/programer-malas-workflow/skills/* \
      /path/to/your-project/.agents/skills/

# Global (Antigravity)
mkdir -p ~/.gemini/config/skills
ln -s /absolute/path/to/programer-malas-workflow/skills/* \
      ~/.gemini/config/skills/
```

*(Use `cp -r` instead of `ln -s` if you want to vendor a standalone snapshot into your repository's version control.)*

### Option 3: Define in `AGENTS.md` (Always-On Project Rule & Universal Compatibility)

If you want to enforce and orchestrate all three skills automatically across every coding task—or use an AI agent that reads `AGENTS.md` without native `skills/` discovery—copy the complete orchestrator template from [`examples/AGENTS.md`](./examples/AGENTS.md) into your target project root, or add one of the snippets below:

- **On-Demand Pointer (Universal & Token-Efficient)**:
  ```markdown
  ## Engineering Workflows

  - **Development (`Plan -> Design -> Execute -> Test`)**: For features, bug fixes, and refactors, read and follow `.agents/skills/dev-workflow/SKILL.md`. Do not write production code until **Plan** and **Design** exit gates are satisfied.
  - **Architecture & ADRs**: When auditing codebase structure, modifying module boundaries, or recording architectural trade-offs, read and follow `.agents/skills/code-architecture/SKILL.md`.
  - **Security Audits**: When reviewing code or dependencies for vulnerabilities and secret hygiene, read and follow `.agents/skills/security-audit/SKILL.md` (strictly redacting any discovered secrets).
  ```

- **Inline Include (Antigravity `@[label](path)` expansion)**:
  ```markdown
  ## Engineering Workflows

  Always follow the mandatory engineering workflows below:

  @[dev-workflow](.agents/skills/dev-workflow/SKILL.md)
  @[code-architecture](.agents/skills/code-architecture/SKILL.md)
  @[security-audit](.agents/skills/security-audit/SKILL.md)
  ```

---

## Usage Examples

Once installed, the agent activates the matching skill automatically, or you can invoke one explicitly in your prompt:

- **Security Audit (`security-audit`)**:
  > *"Run `security-audit` on `src/api/` and `src/auth/` focusing on source-to-sink flows, confirmed reachability from public endpoints, and strict confidential hygiene in logs and config files."*
- **Architecture Audit (`code-architecture` — Audit Mode)**:
  > *"Run `code-architecture` in Audit Mode on `src/` to map dependency cycles, layer bypasses, and shared-state risks, and produce a prioritized remediation roadmap."*
- **Architecture Decision Record (`code-architecture` — ADR Mode)**:
  > *"Use `code-architecture` to write an ADR evaluating in-process background queues vs. Redis-backed workers for webhook delivery, and supersede `ADR-0002` if needed."*
- **Feature Implementation (`dev-workflow`)**:
  > *"Use `dev-workflow` to add rate-limiting middleware to our API endpoints with configurable burst limits."*
- **Bug Fix (`dev-workflow`)**:
  > *"Follow `dev-workflow` to diagnose and fix the off-by-one pagination bug when the query result count equals the page size."*
- **End-to-End Refactor (`code-architecture` + `dev-workflow`)**:
  > *"Audit the payment module with `code-architecture`, record an ADR for the target adapter boundary, then execute the first incremental refactor slice with `dev-workflow`."*

---

## Adding New Skills

To add another workflow skill to this repository:

1. Create a hyphenated folder under `skills/<skill-name>/`.
2. Add `SKILL.md` starting with `name` and third-person `description` YAML frontmatter stating **what** the skill does and **when** to activate it.
3. Keep `SKILL.md` focused on core execution steps and gates; place detailed tables, templates, or helper scripts under `references/`, `resources/`, or `scripts/` using relative links.
