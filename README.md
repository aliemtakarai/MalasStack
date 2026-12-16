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
    P["1. Plan (What and Why)"] -->|"Scope and Criteria Ready"| D["2. Design (How and Where)"]
    D -->|"Contracts and Map Ready"| E["3. Execute (Build Incrementally)"]
    E -->|"Builds Cleanly"| T["4. Test (Verify and Harden)"]

    T -.->|"Implementation Defect"| E
    T -.->|"Contract or Architecture Flaw"| D
    T -.->|"Missing or Contradictory Requirement"| P
```

#### Workflow Phases at a Glance

| Phase | Focus | Key Activities | Exit Gate |
| :--- | :--- | :--- | :--- |
| **1. Plan** | *What & Why* | Discover project stack & native commands (`build`, `lint`, `typecheck`, `test`, `run`), define scope (*In* vs *Out*), clarify ambiguities, write testable acceptance criteria. | Toolchain mapped, ambiguities resolved, every requirement has a testable criterion. |
| **2. Design** | *How & Where* | Align with existing architecture/idioms, specify data models & error contracts, map exact file creates/edits/deletions in dependency order, map tests to acceptance criteria. | Interfaces & error semantics defined, file change map ordered, test coverage planned. |
| **3. Execute** | *Build Incrementally* | Implement slices in dependency order, match repository conventions, enforce strict scope discipline, run fast compile/type/syntax sanity checks after each slice. | All mapped changes implemented, clean build/parse, zero debug artifacts or unintended diffs. |
| **4. Test** | *Verify & Harden* | Run targeted unit/integration/E2E tests (including bug-reproduction tests), run regression suites & static checks, smoke-test entrypoints, audit every acceptance criterion. | All relevant tests & static checks pass, every acceptance criterion verified with evidence. |

#### Key Capabilities

- **Truly Language-Agnostic**: Automatically discovers commands from task runners (`Makefile`, `justfile`, `Taskfile`), CI pipelines, documentation, and ecosystem manifests rather than assuming a specific stack.
- **Proportional Complexity Scaling**: Adapts ceremony across **Small / Patch**, **Standard / Feature**, and **Large / Architectural** tasks while keeping all four phases intact.
- **Root-Cause Feedback Loops**: Routes failures back to the earliest affected phase (**Execute**, **Design**, or **Plan**) instead of piling workarounds onto broken designs.
- **Progressive Disclosure**: Keeps the core `SKILL.md` concise while separating deep reference checklists, discovery matrices, and artifact templates into on-demand files.

---

## Repository Structure

```text
programer-malas-workflow/
├── README.md
└── skills/
    └── dev-workflow/
        ├── SKILL.md                          # Core Plan -> Design -> Execute -> Test instructions
        ├── references/
        │   ├── stack-discovery.md            # Heuristics for discovering build/lint/test commands in any stack
        │   └── phase-checklists.md           # Deep gate audits, anti-patterns, and feedback-loop matrix
        └── resources/
            └── workflow-templates.md         # Copy-ready Plan, Design, and Verification markdown templates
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
ln -s /absolute/path/to/programer-malas-workflow/skills/dev-workflow \
      /path/to/your-project/.agents/skills/dev-workflow

# Global (Antigravity)
mkdir -p ~/.gemini/config/skills
ln -s /absolute/path/to/programer-malas-workflow/skills/dev-workflow \
      ~/.gemini/config/skills/dev-workflow
```

*(Use `cp -r` instead of `ln -s` if you want to vendor a standalone snapshot into your repository's version control.)*

### Option 3: Define in `AGENTS.md` (Always-On Project Rule & Universal Compatibility)

If you want to enforce the workflow automatically across every coding task—or use an AI agent that reads `AGENTS.md` without native `skills/` discovery—add a workflow section to your project's `AGENTS.md`:

- **On-Demand Pointer (Universal & Token-Efficient)**:
  ```markdown
  ## Development Workflow

  For all feature implementations, bug fixes, refactors, and new modules:
  1. Read and follow the `dev-workflow` skill at `.agents/skills/dev-workflow/SKILL.md`.
  2. Execute phases strictly in order: `Plan -> Design -> Execute -> Test`.
  3. Do not write production code until **Plan** and **Design** exit gates are satisfied.
  ```

- **Inline Include (Antigravity `@[label](path)` expansion)**:
  ```markdown
  ## Development Workflow

  Always follow the mandatory development workflow below for engineering tasks:

  @[dev-workflow](.agents/skills/dev-workflow/SKILL.md)
  ```

---

## Usage Examples

Once installed, the agent activates `dev-workflow` automatically on development tasks, or you can invoke it explicitly in your prompt:

- **Feature Implementation**:
  > *"Use `dev-workflow` to add rate-limiting middleware to our API endpoints with configurable burst limits."*
- **Bug Fix**:
  > *"Follow `dev-workflow` to diagnose and fix the off-by-one pagination bug when the query result count equals the page size."*
- **Refactoring**:
  > *"Apply `dev-workflow` to extract the payment gateway client behind a clean interface without changing external behavior."*
- **Greenfield Project**:
  > *"Use `dev-workflow` to bootstrap a CLI tool that validates JSON/YAML config files against a schema, starting with a reviewed Plan and Design."*

---

## Adding New Skills

To add another workflow skill to this repository:

1. Create a hyphenated folder under `skills/<skill-name>/`.
2. Add `SKILL.md` starting with `name` and third-person `description` YAML frontmatter stating **what** the skill does and **when** to activate it.
3. Keep `SKILL.md` focused on core execution steps and gates; place detailed tables, templates, or helper scripts under `references/`, `resources/`, or `scripts/` using relative links.
