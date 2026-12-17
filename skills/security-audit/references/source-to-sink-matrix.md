# Language-Agnostic Source-to-Sink Audit Matrix

Use this matrix during **Pillar 1 (Source-to-Sink Analysis)** to trace untrusted inputs across transformations and verify whether security-sensitive sinks enforce proper context-specific neutralization.

---

## 1. Untrusted Source Taxonomy

Treat data originating from any boundary outside the current process's trusted static configuration as tainted until validated or parameterized:

- **Network & Transport Inputs**: HTTP/REST/GraphQL/gRPC request bodies, query parameters, route parameters, headers (`Host`, `X-Forwarded-*`, `Referer`, `User-Agent`), cookies, WebSocket frames, raw TCP/UDP sockets.
- **File, Archive & Media Inputs**: Uploaded filenames, MIME metadata, archive entry paths (zip/tar traversal & symlinks), parsed XML/YAML/JSON/CSV documents.
- **Local & IPC Inputs**: CLI arguments, standard input, IPC sockets, shared memory, untrusted environment variables or local config files in multi-user contexts.
- **Indirect / Second-Order Sources**: Database rows previously populated from user input, webhook payloads, message queue events, and third-party API responses.

---

## 2. Sensitive Sinks & Context-Specific Defenses

| High-Level Risk Domain | Sensitive Sinks to Inspect | Weak / Bypassable Guard (Red Flag) | Required Defensive Control |
| :--- | :--- | :--- | :--- |
| **Query & Command Execution** | SQL/NoSQL query execution, ORM raw fragments, OS process/shell runners, dynamic code evaluation (`eval`, template compilation) | String concatenation/interpolation, ad-hoc character blacklists, shell command string formatting | Bound parameterized queries; shell-less argument arrays with strict closed allowlists; eliminate dynamic code evaluation on user input |
| **Filesystem & Resource Paths** | File read/write/delete, archive extraction, dynamic module/template path loading | Stripping `"../"` once, trusting user-supplied filenames or `Content-Type`, unverified symlinks | Generate server-owned identifiers, or resolve canonical real path and assert strict containment inside an allowed base directory |
| **Rendering & Client Output** | HTML/DOM insertion, server template raw blocks, HTTP redirect targets, response header writes | Unescaped raw rendering directives, open redirect string concatenation, unvalidated newline characters in headers | Context-aware auto-escaping templates, strict DOM safe-sink APIs, relative-path or allowlisted redirect targets |
| **Outbound Network & Parsing** | HTTP/socket clients taking dynamic URLs, XML/YAML/object deserializers | Checking URL prefix with `startsWith` only, enabling external entities or polymorphic arbitrary-type deserialization | Parse URL -> allowlist scheme/host -> resolve DNS and block loopback/link-local/private ranges; use safe data-only parsers (`safe_load`, strict typed schemas) |
| **Access Control & State Mutation** | Record lookup/update/delete by ID, role/permission transitions, cryptographic verification, multi-step balance/state updates | Checking authentication ("logged in") without checking resource ownership/tenant scope; client-supplied role/price fields; non-atomic check-then-act | Enforce server-side object/tenant authorization on every mutating and reading sink; derive identity from verified session context; wrap state checks and mutations in atomic transactions |

---

## 3. Multi-Hop Taint Tracing Checklist

When following a value from `Source` to `Sink`:

1. **Follow Aliases & Struct Fields**: Track tainted strings/objects when copied into DTOs, maps, closures, or background job payloads.
2. **Inspect Second-Order Storage**: Check whether input saved cleanly into a database (via parameterized insert) is later read and concatenated unsafely into a shell command, raw query, or raw HTML template.
3. **Verify Collection & Batch Paths**: Ensure bulk/batch endpoints apply the exact same validation and per-item authorization checks as single-item endpoints.
4. **Check Error / Fallback Branches**: Confirm validation failures return/abort immediately rather than logging a warning and continuing to the sink.
