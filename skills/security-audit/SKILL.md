---
name: security-audit
description: >-
  Guides language-agnostic, defensive codebase security audits focused on three
  pillars: Source-to-Sink data-flow tracing, Reachability & Exploit Path
  verification, and Strict Confidential Hygiene. Use this skill when auditing
  repositories, modules, pull requests, or dependencies for vulnerabilities,
  secret leaks, sensitive data exposure, and defensive remediations.
---

# Security Audit (`Source-to-Sink`, `Reachability`, & `Confidential Hygiene`)

Perform rigorous, evidence-based, defensive security audits across any programming language, framework, or system architecture by centering every inspection on three pillars:

1. **Source-to-Sink Data-Flow Tracing**
2. **Reachability & Exploit Path Verification**
3. **Strict Confidential Hygiene**

```text
[1. Surface & Hygiene Scan] ──> [2. Source-to-Sink Trace] ──> [3. Reachability & Path Check] ──> [4. Redacted Report & Fixes]
   Secrets, PII & Entrypoints      Untrusted Input -> Sink       Guards, Auth & Preconditions       Defensive Patch Guidance
```

## Core Principles & Defensive Guardrails

1. **Language & Framework Agnostic**: Audit security invariants (trust boundaries, input parameterization, canonical path containment, authorization enforcement, secret isolation) from actual source code and manifests rather than relying on framework-specific assumptions.
2. **Data Flow Over Keyword Grep**: A dangerous-looking function call is not a vulnerability unless untrusted or confidential data can reach it without proper context-specific neutralization.
3. **Reachability Before Severity**: Eliminate false positives by proving whether an external or lower-privilege actor can reach the vulnerable sink through real entrypoints, middleware, and type constraints.
4. **Zero-Read & Zero-Leak Confidential Hygiene**: Protect the LLM context window and audit outputs alike—**never open or dump dedicated secret/key files** (audit them by metadata and ignore rules only), run pre-redacted scans on code, and strictly redact any secret incidentally encountered in source files.
5. **Strictly Defensive Output**: Document code-level call paths, missing guards, impact, and defensive patches. **Never** generate weaponized exploit payloads, functional attack scripts, offensive execution commands, or data-exfiltration code.

---

## Pillar 1: Source-to-Sink Analysis (`Source -> Transform/Guard -> Sink`)

Trace how untrusted external data enters the application, transforms across call boundaries, and interacts with security-sensitive operations.

### Actions
1. **Enumerate Untrusted Sources**:
   - Locate all external input boundaries: HTTP/RPC/GraphQL/WebSocket parameters, headers, cookies, multipart uploads, CLI flags/stdin, environment/config files from untrusted contexts, message queues/webhooks, IPC payloads, and unvalidated third-party API or database values.
2. **Map Sensitive Sinks**:
   - Identify high-impact execution, query, rendering, storage, and access-control sinks across the target scope using [references/source-to-sink-matrix.md](./references/source-to-sink-matrix.md) (query construction, OS process invocation, filesystem paths, HTML/template rendering, outbound network clients, deserialization/reflection, authentication/authorization checks, cryptographic primitives).
3. **Evaluate Intermediate Transforms & Neutralizers**:
   - Trace assignments, wrapper helpers, DTO mappers, and async state handoffs between source and sink.
   - Verify **context-matching neutralization**:
     - Parameterized/bound statements (not manual string escaping) for queries.
     - Argument arrays without shell invocation + strict allowlists for process execution.
     - Canonicalized real-path resolution + base-directory prefix containment for file paths.
     - Context-aware output encoding / safe auto-escaping templates for HTML/DOM sinks.
     - Host/IP allowlisting + post-DNS private-range blocking for outbound URLs.
   - Flag flawed sanitizers (e.g., blocklist regexes, single-pass `"../"` stripping, client-side-only validation, or type checks bypassed by union/dynamic types).

---

## Pillar 2: Reachability & Exploit Path Verification

Separate real, actionable vulnerabilities from dead code, test-only helpers, or upstream-neutralized patterns by verifying the end-to-end call and precondition chain.

### Actions
1. **Trace the Call Graph (`Entrypoint -> Sink`)**:
   - Walk backward from a candidate sink (or forward from a public entrypoint) to record the exact `file:line` chain connecting them.
   - For third-party dependency advisories/CVEs, verify whether the application actually imports and invokes the affected function/method with caller-controlled data.
2. **Audit Preconditions & Security Gates Along the Path**:
   - **Exposure Boundary**: Is the entrypoint public/unauthenticated, authenticated standard user, privileged admin, internal service-to-service, or local CLI?
   - **Authentication & Authorization**: Are authentication *and* object/tenant-level authorization (IDOR/BOLA checks) enforced on every path reaching the sink, not just UI routes?
   - **Upstream Type & Schema Constraints**: Does strict upstream parsing (e.g., parsing into a numeric `UUID`/`int64` or closed enum before interpolation) completely prevent hazardous characters from surviving to the sink?
   - **Configuration & Runtime Guards**: Does reachability depend on specific feature flags, debug modes, CORS/CSRF settings, or deployment topology?
3. **Classify Reachability Tier** (see [references/reachability-and-hygiene.md](./references/reachability-and-hygiene.md)):
   - **`Confirmed Reachable`**: Unbroken path from untrusted source to sink with missing or bypassable guards.
   - **`Conditionally Reachable`**: Reachable only under non-default configuration, elevated role compromise, or secondary state precondition.
   - **`Latent / Defense-in-Depth`**: Currently blocked by an upstream constraint, but the sink itself uses an unsafe pattern that breaks if reused elsewhere.
   - **`Unreachable / Dismissed`**: Dead code, compile-time constants only, or isolated test fixtures.
4. **Document the Defensive Path Trace**:
   - Record the structural trace (`Source [file:line] -> Hop [file:line] -> Missing Guard -> Sink [file:line]`), required preconditions, and realistic security impact—staying strictly within defensive code analysis without crafting functional attack payloads.

---

## Pillar 3: Strict Confidential Hygiene

Protect secrets, credentials, cryptographic keys, and sensitive personal/business data across **both** the audited codebase and the audit process itself.

### A. Codebase Confidential Hygiene Audit
1. **Committed & Hardcoded Secrets**:
   - Inspect source files, config defaults, sample files, shell/CI scripts, container definitions, and test fixtures for hardcoded API keys, private keys, signing secrets, database credentials, tokens, or connection URIs.
2. **Sensitive Data Flow (`Confidential Source -> Exposure Sink`)**:
   - Trace confidential data (passwords, tokens, session cookies, API keys, PII, financial/health attributes, raw auth headers) to accidental exposure sinks:
     - Application logs, structured traces, crash reporters, and debug dumps.
     - Verbose HTTP/RPC error responses or serialized domain objects missing field redaction/DTO filtering.
     - URL query strings (leaking into access logs and `Referer` headers), browser `localStorage`, unencrypted temp files, or client-side bundles.
3. **Secret & Key Lifecycle Hygiene**:
   - Verify secrets load from dedicated secret managers or restricted runtime environment variables, fail closed when missing (no insecure fallback default like `"changeme"` or `"secret"`), use constant-time comparison where required, and apply strong modern cryptographic algorithms.

### B. Auditor Self-Discipline (Zero-Read Context Protection & Zero-Leak Redaction)
Follow all rules in [references/reachability-and-hygiene.md](./references/reachability-and-hygiene.md) whenever handling sensitive material during an audit:
- **Zero-Read on Secret & Key Files**: **Never** open, read, or dump dedicated secret-bearing files into context (`.env`, `.env.*` [other than verified dummy templates], `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.jks`, `id_rsa*`, `id_ed25519*`, `*credentials*.json`, `*service-account*.json`, `.npmrc`, `.pypirc`, `.netrc`, `.kube/config`, `*.tfstate*`). Audit them strictly by **file presence, permissions, `.gitignore`/`.dockerignore` coverage, or value-stripped key names**.
- **Pre-Redacted Code Scanning**: When scanning source/config files for hardcoded secrets, report or extract only `file:line` and variable/key names—avoid commands that dump raw secret values into stdout/tool logs.
- **Never Output Raw Secrets**: If a hardcoded secret literal is incidentally seen while reading regular source code, never echo, quote, or copy raw characters (or partial prefixes/suffixes) into audit reports, terminal commands, or chat replies.
- **Mask Deterministically**: Refer to discovered credentials strictly by `path/to/file:line`, variable/key identifier, and a redacted tag such as `<REDACTED:type=signing_key,len=64>`.
- **No External Exfiltration**: Never send workspace code, hashes, or secret fragments to external services.
- **Mandate Rotation**: Whenever a live-shaped credential is discovered in repository files, place **Immediate Credential Rotation** at the top of remediation steps—removing the string from source alone is insufficient.

---

## Audit Execution Workflow (`Scope -> Trace -> Verify -> Report`)

1. **Step 1: Scope & Trust-Boundary Mapping**
   - Identify target modules, tech stack, external entrypoints, privilege tiers, sensitive assets, and dependency manifests.
2. **Step 2: Confidential Hygiene Sweep**
   - Audit secret handling, redaction boundaries, logging/error serialization, and auth/crypto configuration first (applying strict auditor masking).
3. **Step 3: Source-to-Sink Taint & Authz Audit**
   - Trace untrusted inputs and authorization checks across all high-risk sinks within scope.
4. **Step 4: Reachability Filtering & Severity Calibration**
   - Prove call-chain reachability and preconditions for each candidate issue; downgrade or dismiss unreachable false positives.
5. **Step 5: Redacted Report & Defensive Remediation Plan**
   - Produce a structured **Security Audit Report** ([resources/security-audit-templates.md](./resources/security-audit-templates.md)) containing:
     - Redacted evidence (`file:line`), Source-to-Sink trace, Reachability tier, and Severity (`Critical` | `High` | `Medium` | `Low` | `Informational`).
     - Concrete defensive code remediation patterns and regression unit/integration test cases.
     - Handoff recommendations: route structural trust-boundary changes to `code-architecture` (ADR) and patch implementation slices to `dev-workflow` (`Plan -> Design -> Execute -> Test`).

### Security Audit Exit Gate
- [ ] All in-scope untrusted entrypoints (sources) and sensitive operations (sinks) are mapped.
- [ ] Every reported vulnerability has a verified **Reachability Tier** and explicit `file:line` call-path trace.
- [ ] Confidential data flows (secrets, tokens, PII -> logs, errors, responses, bundles) are audited.
- [ ] Dedicated secret/key files (`.env*`, `*.pem`, `*.key`, credential configs) were audited via **Zero-Read metadata & ignore-rule checks** without loading raw secret values into context.
- [ ] **Zero raw secrets or weaponized exploit payloads** appear anywhere in the report, tool commands, or conversation.
- [ ] Every finding includes a concrete defensive remediation and verification strategy.

---

## References & Templates

- **Source-to-Sink Vulnerability Matrix**: [references/source-to-sink-matrix.md](./references/source-to-sink-matrix.md) — language-agnostic catalog of untrusted sources, sensitive sinks, safe neutralizers, and flawed guard anti-patterns.
- **Reachability & Confidential Hygiene Guide**: [references/reachability-and-hygiene.md](./references/reachability-and-hygiene.md) — reachability decision tree, severity calibration matrix, confidential sink checklist, and mandatory redaction rules.
- **Security Audit Report Templates**: [resources/security-audit-templates.md](./resources/security-audit-templates.md) — copy-ready templates for Redacted Security Audit Reports, Source-to-Sink Trace Cards, and Confidential Hygiene Checklists.
