# Reachability Verification & Strict Confidential Hygiene Guide

Use this reference during **Pillar 2 (Reachability & Exploit Path)** and **Pillar 3 (Strict Confidential Hygiene)** to calibrate severity accurately and enforce zero-leak secret handling.

---

## 1. Reachability & Precondition Evaluation (`Pillar 2`)

Never assign severity from a sink signature alone. Walk the full call chain and evaluate four gates:

1. **Entrypoint Exposure**:
   - *External Unauthenticated* -> Highest exposure (public web/API routes, webhooks without signature checks, public file parsers).
   - *Authenticated Standard / Multi-Tenant User* -> High exposure (cross-tenant or privilege-escalation surface).
   - *Privileged Admin / Internal Operator* -> Constrained exposure (assess blast radius if admin boundary is crossed).
   - *Build / Test / Dead Code* -> Not runtime-reachable in production.
2. **Control-Flow & Middleware Guards**:
   - Verify route-level and handler-level middleware (authentication, CSRF, signature verification, rate limits, feature flags).
   - Check for route registration discrepancies (e.g., an endpoint mounted before auth middleware is attached).
3. **Type & Domain Narrowing**:
   - If an input is parsed into a strict primitive (`int`, `UUID`, `boolean`, closed enum) *before* reaching the sink—and parse errors abort execution—string-injection sinks downstream are neutralized at runtime (classify as `Latent / Defense-in-Depth` if local parameterization is still missing).
4. **Third-Party Dependency Reachability**:
   - When auditing vulnerable dependency versions, check whether the project imports the affected package *and* invokes the affected symbol/feature along an active call path.

### Reachability -> Severity Calibration Guide

| Reachability Tier | High-Impact Sink (Exec / Authz Bypass / Secret Leak / Cross-Tenant Data) | Moderate-Impact Sink (Scoped Disclosure / Logic Abuse / DoS) |
| :--- | :--- | :--- |
| **`Confirmed Reachable`** (Unauthenticated or low-priv) | **Critical / High** | **Medium** |
| **`Conditionally Reachable`** (Non-default config or privileged role) | **High / Medium** | **Low / Medium** |
| **`Latent / Defense-in-Depth`** (Blocked upstream, fragile sink) | **Low / Informational** | **Informational** |
| **`Unreachable / Dismissed`** (Dead code, static constant, test-only) | *Exclude from active vulnerabilities (note under Dismissed if requested)* | *Exclude* |

> **Defensive Boundary**: Express reachability strictly as a **code call-path trace** (`Entrypoint [file:line] -> Handler [file:line] -> Sink [file:line]`) plus preconditions and missing defensive checks. Never construct functional exploit payloads or attack scripts.

---

## 2. Strict Confidential Hygiene Checklist (`Pillar 3`)

### A. Codebase Secret & Sensitive Data Audit Targets

| Confidential Asset Class | High-Risk Exposure Sinks to Inspect | Defensive Standard |
| :--- | :--- | :--- |
| **Credentials & Keys** (API keys, DB passwords, private keys, JWT/HMAC secrets, OAuth secrets) | Committed source/config files, `.env*` tracked in repo, CI logs, Docker build args/layers, hardcoded fallback defaults | Load exclusively from secret manager or untracked runtime env; fail closed if unset; enforce pre-commit secret scanning |
| **Session & Auth Material** (Bearer tokens, cookies, reset codes, MFA seeds, raw `Authorization` headers) | URL query parameters, request/error logs, browser `localStorage`, unhashed DB token columns, missing `HttpOnly`/`Secure`/`SameSite` flags | Transmit in headers or hardened `HttpOnly`+`Secure` cookies; hash persistent reset/API tokens at rest; scrub auth headers in logging middleware |
| **Personal & Regulated Data (PII / Financial / Health)** | Full-struct logging (`log.info(user)`), verbose stack traces/500 responses, unredacted analytics/telemetry payloads, shared public caches | Use explicit allowlist response DTOs and field-redacting log serializers; return generic client error IDs mapped to internal server logs |
| **Cryptographic Operations** | Non-cryptographic PRNGs for tokens/nonces, weak/deprecated hashes for passwords, hardcoded IVs/salts, non-constant-time secret comparison | Use OS CSPRNG, dedicated memory-hard password hashing, unique nonces, and constant-time MAC/token comparisons |

### B. Mandatory Zero-Read & Zero-Leak Auditor Rules

1. **Zero-Read Denylist (Protect the AI Context Window)**:
   - **Never** invoke file-reading tools (`read_file`, `cat`, `head`, `tail`, `less`) or environment dumps (`env`, `printenv`, `set`) on dedicated secret, key, or credential files:
     - **Environment & Local Configs**: `.env`, `.env.local`, `.env.production`, `.env.development`, `.env.*` *(only dummy `.env.example` / `.env.sample` may be read if needed, or inspect key names only)*.
     - **Cryptographic Keys & Certificates**: `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.jks`, `*.keystore`, `*.asc`, `id_rsa*`, `id_ed25519*`, `id_ecdsa*`.
     - **Cloud, Package & Service Credentials**: `*credentials*.json`, `*service-account*.json`, `*secret*.yaml` (e.g., raw Kubernetes `Secret` manifests), `.npmrc`, `.pypirc`, `.netrc`, `.docker/config.json`, `.aws/credentials`, `.kube/config`, `*.tfstate*`.
   - **How to Audit Denylisted Files Safely**:
     - Check **existence & path location** (directory listing / filename search only).
     - Check **ignore coverage** by reading `.gitignore`, `.dockerignore`, and packaging exclude lists to verify secret files cannot be committed or bundled into images.
     - If variable names in `.env` must be compared against `.env.example`, extract **only key names before `=`** (stripping everything from `=` onward before stdout) so values never enter tool logs.

2. **Pre-Redacted Scanning on Source & Config Files**:
   - When searching code for hardcoded credentials or tokens, do not print full raw matching lines from high-entropy secret hits into terminal output. Emit `file:line`, matched rule/variable name, and value length only.

3. **Zero Raw Secret Reproduction (Fallback Output Redaction)**:
   - If you incidentally encounter a real or realistic secret literal while reading regular source code, **never** paste the value (or partial prefix/suffix capable of narrowing entropy) into your response, artifacts, or test files.
   - Format evidence strictly as: ``path/to/file:42` — `STRIPE_SECRET_KEY` assigned hardcoded literal `<REDACTED:type=api_secret,len=32>``.

4. **Remediation Priority for Exposed Secrets**:
   - Always prescribe **1. Rotate/Revoke compromised credential immediately**, **2. Purge from active configuration & history**, and **3. Migrate to runtime secret injection with fail-closed startup validation**.
