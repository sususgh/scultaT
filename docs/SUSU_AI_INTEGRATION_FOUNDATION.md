# SuSu AI Integration Foundation

**Status:** Architecture proposal; no runtime integration is implemented by this document.  
**Target repository:** `sususgh/scultaT`  
**Upstream:** `wrong-nebula/sculta`  
**Related project:** `sususgh/Model-Training-Self-Learning`

## 1. Goal

Add an independently testable AI integration layer around Sculta. Local or remote models may propose Sculta-Pipe scripts; Sculta remains the deterministic geometry engine and the final authority on geometry validity.

The integration must not make the Sculta core depend on a model provider, training framework, database, or network service.

## 2. Findings from the current repository

- The workspace already separates `sculta-core`, `sculta-lang`, `sculta-mcp`, `sculta-server`, and `sculta-wasm`.
- `sculta-print` demonstrates the existing opt-in addon pattern: a domain workflow can be a separate crate rather than part of the small default build.
- The MCP server exposes transactional `eval`, `inspect`, `tx`, and `export` tools.
- The HTTP server exposes `/health`, `/spec`, `/v1/eval`, and `/v1/process`. Its evaluation path disables host filesystem imports and limits script statements.
- The root workspace uses Rust 2021, MSRV 1.82, and GPL-3.0-or-later. CI currently checks Clippy, Rust tests, WASM/npm smoke tests, local paths, and STEP exports.
- The current npm metadata and much of the documentation identify the upstream project. Preserve upstream attribution; add SuSu maintainer/integration information separately rather than rewriting original authorship.

## 3. Proposed architecture

Keep the geometry engine unchanged. Add an optional workspace crate, tentatively `crates/sculta-ai`, excluded from `default-members` until its dependencies and build impact are understood.

```text
Local / OpenAI-compatible model
            |
            v
     Model Provider Adapter
            |
            v
       Task Planner
            |
            v
    Sculta-Pipe Generator
            |
            v
  Sculta eval(strict=true)
            |
            v
   Inspect + geometry lint
            |
       pass / reject
            |
            v
   User-approved artifact
            |
            v
 Quality-gated learning record
            |
            v
 Model-Training-Self-Learning
```

### Components

| Component | Responsibility | Must not do |
|---|---|---|
| `provider` | Connect to local or OpenAI-compatible inference endpoints | Hard-code provider URLs or API keys |
| `planner` | Convert a user request into a typed modeling task | Execute arbitrary shell commands |
| `generator` | Produce Sculta-Pipe and explain assumptions | Mark its own output as verified |
| `engine` | Call Sculta through a supported boundary | Fork or duplicate the geometry kernel |
| `validator` | Run strict evaluation, inspect invariants, and lint | Silently downgrade failed validation |
| `export` | Export only validated scenes to requested formats | Write outside configured output roots |
| `learning` | Store approved prompts, scripts, metrics, and outcomes | Train on every generated attempt by default |

## 4. Integration boundaries

Preferred order:

1. **MCP adapter:** reuse the existing Sculta MCP tools for local agent workflows.
2. **HTTP adapter:** use the existing Sculta server for process-isolated or remote workflows. Bind to loopback by default; remote exposure requires explicit authentication and network policy.
3. **In-process Rust adapter:** consider only after the external contracts and tests are stable.
4. **WASM adapter:** optional browser-side preview or constrained client use; do not make it a prerequisite for model training.

The model provider interface should support:
- Local endpoints (including Ollama-compatible or other OpenAI-compatible local servers).
- User-configured OpenAI-compatible endpoints.
- Explicit model identifier, endpoint, timeout, and context limits.
- Secrets supplied at runtime through environment variables or a secret store; never committed to the repository or written to ordinary logs.

## 5. Validation and learning policy

A model response is an untrusted proposal, not a successful result.

A candidate artifact may advance only when:
- Sculta evaluation succeeds with strict manifold validation enabled.
- The result reports the expected scene/part structure.
- Geometry lint has no disallowed findings under the selected quality profile.
- Export succeeds and the output is inside an approved destination.
- The user accepts the result, or an explicitly configured unattended policy permits that exact class of action.

Rejected candidates should be recorded separately from accepted examples. Training data must include provenance, model/provider identifier, prompt, generated script, Sculta version, validation metrics, export status, and approval state. Do not mix failed attempts into positive training examples.

## 6. Security and reliability requirements

- Treat prompts, imported assets, model output, and MCP/HTTP payloads as untrusted input.
- Keep filesystem access disabled or restricted to explicit allowlisted roots. Never assume an empty MCP root list is a safe sandbox.
- Set request, output-size, execution-time, and geometry-complexity limits.
- Do not let generated scripts invoke shell commands or arbitrary network requests.
- Do not expose an unauthenticated HTTP listener to a LAN or public network.
- Redact credentials and sensitive prompt content from logs unless the user explicitly enables a protected audit mode.
- Make training-data writes append-only or versioned, with provenance and rollback.
- Keep deterministic geometry validation separate from subjective model scoring.

## 7. Implementation phases and acceptance criteria

### Phase 0 — Baseline audit (current)

- [x] Inspect repository structure, workspace boundaries, MCP, HTTP server, addon pattern, and CI definition.
- [x] Confirm the current repository main branch matches the inspected upstream commit at the time of audit.
- [ ] Run the complete CI-equivalent test suite on a clean checkout before code changes.

### Phase 1 — Integration contract

- [ ] Add a typed request/response contract for model providers and geometry jobs.
- [ ] Add configuration validation with safe defaults and secret redaction.
- [ ] Add mock-provider tests; tests must not require a live API key or network.
- [ ] Add a validator contract that reports strict-eval, lint, export, and approval states separately.

### Phase 2 — Minimal working adapter

- [ ] Implement one local OpenAI-compatible provider adapter.
- [ ] Implement one MCP-backed Sculta execution adapter.
- [ ] Generate a simple parametric part, validate it, and export GLB plus PNG preview.
- [ ] Demonstrate clear failure handling for malformed scripts, non-manifold geometry, timeout, and export-path violations.

### Phase 3 — Self-learning integration

- [ ] Define a versioned learning-record schema.
- [ ] Store only quality-gated examples with explicit provenance and approval state.
- [ ] Add dataset export/import without coupling Sculta core to a training framework.
- [ ] Add retention, deletion, and rollback controls for learning records.

### Phase 4 — Release readiness

- [ ] Add end-to-end tests, threat-model review, dependency/license review, and resource benchmarks.
- [ ] Verify native and optional builds on supported platforms.
- [ ] Document setup for local models and OpenAI-compatible endpoints.
- [ ] Publish only after CI passes and the integration is demonstrably functional.

## 8. Non-goals for the first release

- Replacing or rewriting the Sculta geometry kernel.
- Automatically fine-tuning model weights inside the Sculta process.
- Treating model-generated geometry as trusted without deterministic validation.
- Adding heavy AI dependencies to the default Sculta build.
- Changing upstream authorship, license notices, or contributor history.

## 9. License and attribution

The existing project declares **GPL-3.0-or-later**. Preserve the upstream copyright and license notices in derived work, document SuSu-specific additions separately, and review distribution obligations before publishing binaries or modified source. This document does not change the license or claim ownership of upstream contributions.
