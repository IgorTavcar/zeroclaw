<!-- wiki-meta: repo=zeroclaw | commit=dff74b425 | built=2026-12-20 | dialect=ASD-STE100-condensed -->
# ZeroClaw - Diamonds (High-Value Gems)

<diamonds>
High-signal, non-obvious assets extracted across architecture, algorithms, code, and meta-data.
Each diamond cites an exact anchor, exact mechanism, and concrete agent impact.

## [ARCH] Architecture Diamonds

- **D-ARCH-01 - Executable Architecture Tests as Cargo Gates**
  - **Anchor**: `tests/test_architecture.rs`, `tests/architecture/no_duplicate_state.rs`, `tests/architecture/rpc_proto_boundary.rs`, `tests/architecture/auth_boundary.rs`
  - **Mechanism**: 12 integration tests statically scan source trees, crate graphs, feature edges, and route placement during `cargo test`.
  - **Impact**: Enforces `AGENTS.md` SSOT and boundary rules without relying on human review memory.

- **D-ARCH-02 - Compile-Time Sealed `ScopedToolRegistry`**
  - **Anchor**: `crates/zeroclaw-kernel/src/tools/scoped.rs`, `crates/zeroclaw-kernel/src/agent/turn/execution.rs`
  - **Mechanism**: `ScopedToolRegistry::assemble` is the sole production constructor. `ResolvedAgentExecution` rejects raw tool slices at compile time (`from_raw_for_test` exists only under `test-util`).
  - **Impact**: Makes bypassing tool allowlists, risk profiles, or MCP scopes a compile error across all 6 turn paths.

- **D-ARCH-03 - Inverted Runtime Ports for Microkernel Isolation**
  - **Anchor**: `crates/zeroclaw-kernel/src/ports/`, `src/composition/mod.rs`
  - **Mechanism**: `zeroclaw-kernel` defines narrow port traits (`CronRuntimePort`, `SkillRuntimePort`, `SopRuntimePort`). `zeroclaw-runtime` installs implementations at startup via `install_default_ports()`.
  - **Impact**: Keeps the core turn kernel acyclic and testable without depending on cron, SOP, or daemon crates.

- **D-ARCH-04 - Blind mTLS Forwarder (`zerorelay`)**
  - **Anchor**: `apps/zerorelay/src/main.rs`, `crates/zeroclaw-relay-proto/src/lib.rs`
  - **Mechanism**: Standalone relay bridges remote clients to NAT-trapped daemons over `zeroclaw.relay.v1`. It never terminates or decrypts end-to-end client-daemon mTLS.
  - **Impact**: Gives zero-trust remote access even when the relay host is untrusted.

- **D-ARCH-05 - Single-Enum `ShellDialect` Prompt-to-Execution Coherence**
  - **Anchor**: `crates/zeroclaw-api/src/runtime_traits.rs`
  - **Mechanism**: `RuntimeAdapter::shell_dialect()` (`Posix`/`WindowsCmd`/`PowerShell`/`None`) drives shell availability, command building, policy checks, and prompt `ShellProfile` syntax guidance from one enum.
  - **Impact**: Eliminates prompt-vs-executor OS drift across Linux, macOS, and Windows.

- **D-ARCH-06 - Structural Proof Types for Fail-Closed Webhooks**
  - **Anchor**: `crates/zeroclaw-gateway/src/webhook_ingress.rs`
  - **Mechanism**: `VerifiedWebhookIngress` is a private, `!Clone` proof token created only after `MESSAGE_DISPATCHING_WEBHOOKS` succeeds. Message parsing refuses raw unauthenticated HTTP bodies.
  - **Impact**: Makes unauthenticated webhook parsing structurally unrepresentable in Rust.

## [ALGO] Algorithm Diamonds

- **D-ALGO-01 - Zero-Clone Streaming Canonical JSON Hash**
  - **Anchor**: `crates/zeroclaw-kernel/src/agent/loop_detector.rs::hash_value_into`
  - **Mechanism**: Streams type tags, length-prefixed strings, and exact numeric text (`0` vs `0.0` vs `-0.0`) straight into the hasher. Sorts only `Vec<(&String, &Value)>` key refs without cloning trees.
  - **Impact**: Detects exact, ping-pong, and no-progress tool loops at near-zero allocation cost on large tool arguments.

- **D-ALGO-02 - Starvation-Proof `ExecutionTreeBudget` CAS**
  - **Anchor**: `crates/zeroclaw-kernel/src/agent/execution_tree_budget.rs::ExecutionTreeBudget`
  - **Mechanism**: Shared `Arc<AtomicUsize>` across root and delegates maps `(Child, 1) => Err(Exhausted)` and `(Root, 1) => Ok(FinalCompletion)` in one atomic CAS loop.
  - **Impact**: Guarantees concurrent subagents can never consume the root agent's final summary iteration.

- **D-ALGO-03 - Poll-Owned `ProviderDispatch` Accounting & Witnessed `CapCursor`**
  - **Anchor**: `crates/zeroclaw-providers/src/dispatch.rs`, `crates/zeroclaw-providers/src/dispatch/accounting.rs`
  - **Mechanism**: Counts leaf provider attempts only when polled (`POLL_STACK`). Separates rejected-attempt cost from context fill. Records hop edges (`CapCursor`) so truncated Anthropic streams replay exact routes or fail closed (`CapRouteMismatch`).
  - **Impact**: Prevents double billing, silent route drift, and unbilled timeout drops (`NativeIncompleteHandoff` `Drop` guard).

- **D-ALGO-04 - Modality-Fair Hybrid Fusion & Order-Aware Shingle MMR**
  - **Anchor**: `crates/zeroclaw-memory/src/vector.rs::hybrid_merge`, `crates/zeroclaw-memory/src/rerank.rs`
  - **Mechanism**: Fuses normalized BM25 and cosine scores by `weighted_score / present_weight` so single-modality hits suffer no penalty. Filters eligibility before order-aware shingle dedup (`"Alice manages Bob" != "Bob manages Alice"`) and `O(n^2)` MMR.
  - **Impact**: Preserves hybrid recall across partial embeddings without collapsing asymmetric relational facts.

- **D-ALGO-05 - Three-Stage Split-Delta Stream Protocol Guard**
  - **Anchor**: `crates/zeroclaw-tool-call-parser/src/stream_guard.rs`, `crates/zeroclaw-kernel/src/agent/turn/stream_consume.rs`
  - **Mechanism**: Chains `StreamThinkTagStripper -> StreamTerminalMarkerStripper -> StreamTextGuard` across arbitrary token deltas. Releases inert quoted JSON results after prose while withholding call envelopes and blocking replay after visible output.
  - **Impact**: Eliminates leaked raw `<tool_call>` JSON in user streams without stalling live prose streaming.

- **D-ALGO-06 - Two-Phase Crash-Safe Delegation Settlement**
  - **Anchor**: `crates/zeroclaw-kernel/src/tools/delegate.rs`, `crates/zeroclaw-kernel/src/control_plane/reaper.rs`
  - **Mechanism**: Persists SHA-256 intent (`owner_pid`, `owner_boot_id`, digest), fsyncs output-only artifact, then commits via SQLite CAS. Reaper settles intents before `Lost` sweep only after proving PID absence and verifying SHA-256.
  - **Impact**: Prevents phantom `Completed` records, corrupt partial outputs, and premature reaping on PID reuse.

## [CODE] Code & Systems Diamonds

- **D-CODE-01 - Pinned Happy Eyeballs (RFC 8305) Anti-Rebinding Dialer**
  - **Anchor**: `crates/zeroclaw-plugins/src/egress.rs`, `crates/zeroclaw-plugins/src/wasi_http.rs`, `crates/zeroclaw-infra/src/net_guard.rs`
  - **Mechanism**: Validates DNS results against IANA, IPv6, RFC 6052 NAT64, and cloud-metadata rules once. Dials pinned `SocketAddr`s with 250ms family-interleaved stagger (max 8 addrs, 4 in-flight, drop-safe) and hostname TLS verification.
  - **Impact**: Eliminates DNS rebinding SSRF in WASM plugins while keeping fast dual-stack connection setup.

- **D-CODE-02 - Landlock `leaked_rights` Overlap Detector & Seatbelt Symlink Guard**
  - **Anchor**: `crates/zeroclaw-security/src/security/landlock.rs`, `crates/zeroclaw-security/src/security/seatbelt.rs`
  - **Mechanism**: Landlock checks that additive rules (like `/tmp`) cannot widen narrower tiers and builds real rulesets for posture checks. Seatbelt hardcodes `/usr/bin/sandbox-exec`, escapes SBPL literals, and pins `(vnode-type SYMLINK)` metadata rules.
  - **Impact**: Prevents silent sandbox weakening where permissive base rules override narrow workspace tiers.

- **D-CODE-03 - Non-Generic Span & Wake-Depth Propagating `spawn!`**
  - **Anchor**: `crates/zeroclaw-spawn/src/lib.rs`, `clippy.toml`
  - **Mechanism**: `#![forbid(unsafe_code)]` macro captures call-site `module_path!`/`file!`/`line!` and logs lifecycle via non-generic helpers. It propagates tracing spans and `ACTIVE_PLUGIN_WAKE_DEPTH` to halt infinite wake loops.
  - **Impact**: Keeps every background task attributed, bounded, and free of monomorphization bloat.

- **D-CODE-04 - Zero-Allocation `no_std` Serial Protocol & Single-Deadline Transport**
  - **Anchor**: `firmware/zeroclaw-fw-protocol/src/parse.rs`, `crates/zeroclaw-hardware/src/peripherals/serial.rs`
  - **Mechanism**: `#![no_std]` parser checks exact `i32::MIN`/`i32::MAX` bounds with zero heap allocation. Host `SerialTransport` wraps request plus up to 16 skipped corrupt frames in one outer `tokio::time::timeout`.
  - **Impact**: Prevents noisy microcontroller serial lines from hanging the host daemon indefinitely.

- **D-CODE-05 - Non-Refundable WASM Limiter & Canonical TOML Signing**
  - **Anchor**: `crates/zeroclaw-plugins/src/component_limits.rs`, `crates/zeroclaw-plugins/src/signature.rs`
  - **Mechanism**: `PluginResourceLimiter` tracks monotonic store-lifetime ceilings so failed allocations never refund quota. `signature.rs` edits `toml_edit::DocumentMut` to strip only root `signature`/`publisher_key` before Ed25519 verification.
  - **Impact**: Blocks Wasmtime memory-churn exploits and nested-table signature spoofing.

- **D-CODE-06 - Concurrent Embedder-Swap Cache Guard & `SeqCst` Recall Generation**
  - **Anchor**: `crates/zeroclaw-memory/src/sqlite.rs`, `crates/zeroclaw-memory/src/retrieval.rs`
  - **Mechanism**: Verifies `Arc::ptr_eq` on `EmbeddingProvider` inside `spawn_blocking` before caching vectors. `RetrievalPipeline` uses `AtomicU64` (`SeqCst`) generation check to discard stale read-miss fills after concurrent writes.
  - **Impact**: Eliminates cross-model vector corruption and stale recall cache races.

## [META] Meta-Data & Process Diamonds

- **D-META-01 - 22-Surface Single-Source Generator & Sentinel Policy Splicer**
  - **Anchor**: `xtask/src/generate/mod.rs`, `xtask/src/generate/review_docs.rs`
  - **Mechanism**: One typed Rust spec generates installers, Dockerfiles, AUR/Scoop/Nix packages, locales, and themes. `review_docs.rs` splices one `const POLICY: ReviewCiPolicy` into `.claude/skills/`, `pr-review-protocol.md`, `how-to.md`, and `reviewer-playbook.md`.
  - **Impact**: Guarantees zero drift between executable agent skills, human playbooks, and release artifacts.

- **D-META-02 - Multi-Language Comment Lexer & `rustc` `.d` Orphan Gate**
  - **Anchor**: `scripts/ci/comment_hygiene_gate.py`, `scripts/ci/orphan_rust_sources_gate.py`, `scripts/ci/dead_path_rules_gate.sh`
  - **Mechanism**: 7-language lexer catches stale cited repo paths and review chatter in comments. `.d` dep-info scanner fails on uncompiled `.rs` files and self-cleans stale allowlist entries.
  - **Impact**: Keeps codebase comments, `CODEOWNERS`, labels, and source files verifiably alive.

- **D-META-03 - Anti-Tautology Eval Empty-Run Kill Check**
  - **Anchor**: `evals/README.md`, `crates/zeroclaw-eval/`
  - **Mechanism**: Regression suite grades every gated eval case against an empty run and requires >=1 failure. It forbids grading round-trip fidelity with `response_contains` on scripted replay outputs.
  - **Impact**: Eliminates vacuous evals that pass even when the agent does nothing.

- **D-META-04 - Head-First Worktree Advisory Diff Gate**
  - **Anchor**: `scripts/ci/advisory_diff_gate.py`
  - **Mechanism**: Runs `cargo deny` and `cargo audit` on PR HEAD first, then on base via detached `git worktree`. Fails only on newly introduced advisories while avoiding mid-run DB drift false positives.
  - **Impact**: Blocks security regressions without breaking unrelated PRs on upstream advisory publications.

- **D-META-05 - Always-Running L2 Divergence Characterization Tests**
  - **Anchor**: `docs/book/src/contributing/agent-policy-parity-harness.md`
  - **Mechanism**: Encodes remaining legacy divergences as active (never `#[ignore]`) tests. Unifying a path immediately turns the test red, forcing conversion to a permanent positive parity assertion.
  - **Impact**: Turns multi-PR architectural migrations into self-ratcheting checkpoints.

- **D-META-06 - Built-In `llms.txt` / `llms-full.txt` mdBook Backend**
  - **Anchor**: `xtask/src/cmd/mdbook/build.rs`, `docs/book/src/architecture/generated-documentation-pipeline.md`
  - **Mechanism**: Re-runs primary English mdBook through an in-tree `llms` backend keeping raw Mermaid source. Publishes root `llms.txt` and `llms-full.txt` alongside HTML.
  - **Impact**: Gives external AI agents a canonical, version-synchronized documentation corpus automatically.
</diamonds>
