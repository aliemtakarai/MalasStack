# Architecture Decision Record (ADR) Authoring & Lifecycle Guide

Use this guide during **Mode 2 (ADR Mode)** to determine when a decision warrants an ADR, follow repository conventions, write balanced trade-off analyses, and manage the ADR lifecycle cleanly.

---

## 1. ADR Significance Threshold ("Should This Be an ADR?")

Create an ADR when a choice is **structurally consequential, cross-cutting, or costly to reverse**:

| Write an ADR For | Skip ADRs For (Use PR/Code Comments or Style Docs Instead) |
| :--- | :--- |
| Module, package, or service boundary decomposition and dependency rules | Local variable/function naming or single-function algorithmic tweaks |
| Primary data models, state ownership, persistence engines, or caching strategies | Routine bug fixes that do not alter contracts or architectural invariants |
| Inter-module or inter-service communication protocols (sync RPC/REST vs. async events) | Formatting rules already enforced deterministically by a committed linter/formatter config |
| Cross-cutting strategies: error handling, authentication/authorization, concurrency, observability | Temporary local scaffolding removed before merging |
| Adopting, replacing, or banning a core language, runtime, framework, or major dependency | Trivial version bumps with no contract or operational impact |
| Deliberately accepting architectural debt or making an exception to an established rule | Repeating a pattern already governed by an existing `Accepted` ADR |

---

## 2. Repository Convention Discovery & Numbering

Always inspect the workspace before creating a new ADR file:

1. **Discovery Order**:
   - Check `.adr-dir` (standard `adr-tools` pointer file) or explicit paths mentioned in `AGENTS.md` / `README.md`.
   - Check existing directories: `docs/adr/`, `docs/decisions/`, `doc/architecture/decisions/`, `architecture/decisions/`, `adr/`.
2. **Adopt Existing Conventions**:
   - Match the existing filename pattern (e.g., `0004-use-sqlite-for-local-index.md`, `ADR-004-title.md`, or `20261217-title.md`).
   - Match the existing status vocabulary and frontmatter/header layout.
   - Update any existing index file (`README.md` or `index.md` inside the ADR directory).
3. **Default Layout for Repositories Without ADRs**:
   - Directory: `docs/adr/`
   - Filename: `NNNN-short-imperative-noun-phrase.md` using 4-digit zero-padded sequential IDs (`0001-...`, `0002-...`).
   - Index: Create or update `docs/adr/README.md` listing ID, Title, Status, and Date.

---

## 3. ADR Status Lifecycle

```text
[Proposed] ──(Approved)──> [Accepted] ──(Context Changed / Replaced)──> [Superseded by ADR-MMMM]
    │                           │
    └──(Declined)──> [Rejected] └──(Phased Out Without Direct Replacement)──> [Deprecated]
```

- **`Proposed`**: Drafted with full context and options; awaiting stakeholder/user confirmation or validation spike.
- **`Accepted`**: Active architectural rule governing current and future code in its scope.
- **`Rejected`**: Option set was evaluated and explicitly declined; kept so teams do not re-litigate the same dead end without new facts.
- **`Deprecated`**: Decision no longer applies (e.g., subsystem retired), with guidance on sunsetting remaining usages.
- **`Superseded by ADR-MMMM`**: Replaced by a newer `Accepted` ADR (`ADR-MMMM`).

### Immutability & Superseding Procedure
1. **Do not rewrite history**: Once an ADR is `Accepted`, preserve its original Context, Options, and Rationale intact (fix only minor typos or broken links).
2. To change an active decision:
   - Create a new ADR (e.g., `0007-adopt-event-outbox-pattern.md`).
   - Reference the prior ADR in the new ADR's header/links (`Supersedes: [ADR-0003](./0003-synchronous-dual-writes.md)`) and explain *what changed in context or scale* since `ADR-0003`.
   - Update **only** the `Status` field (and optional `Superseded-by` note) of `0003` to `Superseded by [ADR-0007](./0007-adopt-event-outbox-pattern.md)`.
   - Update `docs/adr/README.md` so both statuses stay synchronized.

---

## 4. Writing High-Signal ADRs (Quality Rules)

1. **Neutral Context**: Describe forces, constraints, scale metrics, and pain points objectively before mentioning the preferred solution.
2. **Honest Alternatives (No Strawmen)**: Compare at least 2–3 credible choices—including *"Keep current design / Do nothing"* when modifying an existing system. State each option's genuine strengths alongside its weaknesses.
3. **Explicit Negative Consequences**: Every real architectural choice trades something away (added latency, extra operational component, stricter boilerplate, eventual consistency). State accepted costs openly.
4. **Actionable Compliance / Fitness Functions**: Specify how adherence will be verified over time—for example:
   - Package/visibility rules or import linter checks (e.g., *"Packages under `domain/` must never import `transport/` or `infra/`"*).
   - Automated architectural or contract tests.
   - Code review / **Audit Mode** inspection criteria.
