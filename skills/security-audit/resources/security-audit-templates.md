# Security Audit Report Templates

Use these defensive, strictly redacted templates when reporting findings from **`security-audit`**. Never include raw secret values or functional exploit payloads.

---

## 1. Full Security Audit Report Template

```markdown
# Security Audit Report: <Target Repo / Module / Scope>

- **Date**: <YYYY-MM-DD>
- **Audit Scope**: <Directories, services, entrypoints, and manifests reviewed>
- **Redaction Policy**: Strict zero-leak masking applied (`<REDACTED:type=...,len=...>`)

## Executive Summary
<2–4 sentences summarizing overall security posture, exposed attack surface, confidential hygiene status, and top reachable risks.>

## Attack Surface & Trust Boundaries Mapped
- **External Entrypoints (Sources)**: <Public routes, CLI/IPC inputs, webhooks, file parsers>
- **Privilege Tiers**: <Unauthenticated, authenticated user, tenant admin, internal worker>
- **High-Value Assets & Sinks**: <Databases, credential stores, filesystem/process sinks, external APIs>

## Confidential Hygiene Summary (`Pillar 3`)
| Check Area | Status (`Pass` / `Action Required`) | Redacted Evidence (`path/to/file:line`) |
| :--- | :--- | :--- |
| Secret & Key File Isolation (`Zero-Read` Metadata / `.gitignore` / `.dockerignore`) | <status> | `<filename>` (existence & ignore-rule status; contents unread) |
| Hardcoded / Committed Secrets in Source | <status> | `<file:line>` (`<VAR_NAME>` = `<REDACTED:type=...,len=...>`) or "None found" |
| Sensitive Data in Logs / Errors / URLs | <status> | `<file:line>` (<fields exposed>) |
| Secret Loading & Cryptographic Hygiene | <status> | `<file:line>` (<fail-closed / algorithm notes>) |

## Verified Findings Register
| ID | Severity | Reachability Tier | Risk Domain | Source -> Sink Summary |
| :--- | :--- | :--- | :--- | :--- |
| **SEC-01** | Critical / High / Medium / Low | Confirmed / Conditional / Latent | <High-level domain> | `<source file:line>` -> `<sink file:line>` |

## Detailed Findings

### SEC-01: <Concise Defensive Finding Title>
- **Severity**: <Critical | High | Medium | Low | Informational>
- **Reachability Tier**: <Confirmed Reachable | Conditionally Reachable | Latent / Defense-in-Depth>
- **Source-to-Sink Trace (`Pillar 1`)**:
  1. **Source**: `<path/to/entrypoint:line>` — <untrusted input parameter/field>
  2. **Propagation**: `<path/to/service:line>` — <how data transforms or crosses boundaries>
  3. **Missing / Weak Guard**: <why current validation/escaping/authz check is insufficient>
  4. **Sink**: `<path/to/sink:line>` — <sensitive operation reached>
- **Reachability & Preconditions (`Pillar 2`)**:
  - **Caller Privilege Required**: <Unauthenticated | Standard User | Admin | Local>
  - **Runtime Preconditions**: <Default configuration, or specific flag/state required>
- **Security Impact**:
  <Concise conceptual impact on confidentiality, integrity, or availability.>
- **Defensive Remediation**:
  <Concrete code-level fix—e.g., parameterized query, canonical path containment check, server-side tenant ownership guard, or secret-manager injection.>
- **Verification Strategy**:
  <Safe automated unit/integration test asserting unauthorized or malformed inputs are rejected cleanly.>

## Dismissed / Unreachable Candidates (False-Positive Log)
- `<path/to/file:line>` (<Candidate pattern or dependency CVE>): Dismissed as **Unreachable** because <e.g., compile-time constant input / upstream strict integer parse / unused dependency symbol>.

## Prioritized Remediation Plan
1. **Immediate Credential Rotation & Hygiene**: <Any exposed secret rotation + redaction fixes>
2. **Confirmed Reachable Fixes (`Critical` / `High`)**: <Execute via `dev-workflow` with regression tests>
3. **Boundary & Defense-in-Depth Hardening**: <Structural trust-boundary fixes / ADRs via `code-architecture`>
```

---

## 2. Pull Request / Diff Security Audit Template

```markdown
# Change Security Review: <PR / Change Summary>

- [ ] **Pillar 1 (Source-to-Sink)**: All new or modified untrusted inputs use context-specific parameterization, canonical containment, or allowlist validation before reaching sinks.
- [ ] **Pillar 2 (Reachability & Authz)**: Every new or modified entrypoint enforces authentication and object/tenant-level authorization along all reachable branches.
- [ ] **Pillar 3 (Strict Confidential Hygiene)**: Zero hardcoded secrets, fallback credentials, unredacted PII/token logs, or raw error stack leaks introduced.

## Findings
<None, or SEC-XX cards using redacted `file:line` traces and defensive fixes.>
```
