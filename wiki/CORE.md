<!-- wiki-meta: repo=zeroclaw | commit=dff74b425 | built=2026-12-20 | dialect=ASD-STE100-condensed -->
# ZeroClaw - Core Algorithms & Mechanics

<core>
## 1. Unified Agent Turn Loop & Tool Execution
- **Anchor**: `crates/zeroclaw-kernel/src/agent/turn/mod.rs`, `crates/zeroclaw-kernel/src/agent/tool_execution.rs`, `crates/zeroclaw-kernel/src/agent/dispatcher.rs`.
- **Sealed tool surface**: `ScopedToolRegistry::assemble` (`crates/zeroclaw-kernel/src/tools/scoped.rs`) is the sole production constructor. `ResolvedAgentExecution` only accepts `&ScopedToolRegistry`. Native tools shadow supplied/WASM guest names (`retire_supplied_names`).
- **Live context limits**: `ContextLimitsResolver` resolves per-`(provider, model)` limits from live `Config` on every turn step.
- **Dual protocol dispatchers**:
  - `NativeToolDispatcher`: Structured `ToolCall` / `ToolResultMessage` with `tool_call_id` and explicit attachment carriers (`render_native_attachments`).
  - `XmlToolDispatcher`: Strips `<think>...</think>` (`zeroclaw_tool_call_parser`), parses `<tool_call>{...}</tool_call>`, formats `<tool_result>`.
- **Parallel eligibility predicate** (`should_execute_tools_in_parallel` in `crates/zeroclaw-kernel/src/agent/tool_execution.rs`):
  Runs `join_all` unless ANY condition forces sequential execution:
  1. `tool_calls.len() <= 1`.
  2. Batch contains `tool_search` (prevents deferred MCP activation race in `ActivatedToolSet`).
  3. Batch contains `file_edit` paired with another `file_edit` or `file_write` (blocks stale read-modify-write; two `file_write`s stay parallel).
  4. Any call requires approval (`ApprovalManager::needs_approval`).
- **Stack & boundary hygiene**: `execute_one_tool_with_provenance` heap-boxes futures (`Box::pin`) to avoid 2 MiB stack overflow. It scrubs credentials at model-visible egress (`scrub_credentials`) while preserving raw output for trusted in-process SOP capture.
- **Invariants**:
  - **INV-TURN-01**: Ordered result vector keeps 1 slot per model call across denials, dedup, and parallel completion.
  - **INV-TURN-02**: `before_tool_call` hooks run before parallel eligibility check and approval gate.
  - **INV-TURN-03**: Model-visible denial text never prints config hints (`auto_approve`, `level = "full"`) (`crates/zeroclaw-kernel/src/agent/turn/approval_gate.rs`).

## 2. Cryptographic Tool Receipts (Anti-Hallucination)
- **Anchor**: `crates/zeroclaw-kernel/src/agent/tool_receipts.rs` (`ReceiptGenerator`, `ReceiptScope`, `TOOL_LOOP_RECEIPT_CONTEXT`).
- **Mechanics**:
  1. Session mints ephemeral 256-bit key via `ring::rand::SystemRandom` (never shown to model).
  2. Each successful tool call computes `HMAC-SHA256(key, "{tool_name}|{args_json}|{result}|{unix_ts}")`.
  3. Output format: `zc-receipt-{timestamp}-{base64url_nopad}` appended in-band.
  4. Foreground delegates inherit parent key + collector; detached delegates use `detached_scope` (same key, fresh collector).
- **Limit**: Ephemeral in-memory key rotates on restart; receipts prove execution only, not durable audit or approval.

## 3. Streaming Guards, Loop Detection & Execution-Tree Budget
- **Three-stage stream pipeline** (`crates/zeroclaw-tool-call-parser/src/stream_guard.rs`, `crates/zeroclaw-kernel/src/agent/turn/stream_consume.rs`):
  1. `StreamThinkTagStripper`: Strips `<think>...</think>` across chunk boundaries.
  2. `StreamTerminalMarkerStripper`: Holds longest partial prefix of `TERMINAL_MARKERS` across deltas; flushes prose on `finish()`.
  3. `StreamTextGuard`: Buffers split tool-call envelopes; releases inert quoted JSON tool-result examples after prose while withholding call-shaped keys.
- **Loop detection** (`crates/zeroclaw-kernel/src/agent/loop_detector.rs`):
  - Sliding `VecDeque<ToolCallRecord>` (window 20).
  - Detects exact repeats (`max_repeats = 3`, escalates `Warning -> Block -> Break` at `max + 2`), ping-pong `A->B->A->B` (`MIN_CYCLES = 4`), and no-progress streaks (`no_progress_min_calls = 5`).
  - Uses zero-clone streaming canonical JSON hashing (`hash_value_into`) sorting only `Vec<(&String, &Value)>` key refs and preserving `0` vs `0.0` vs `-0.0`.
- **Execution-tree budget** (`crates/zeroclaw-kernel/src/agent/execution_tree_budget.rs`):
  - Shared `Arc<AtomicUsize>` across root and delegates via `ACTIVE_EXECUTION_TREE_BUDGET`.
  - CAS `reserve` maps `(Child, 1) => Err(Exhausted)` and `(Root, 1) => Ok(FinalCompletion)`. Subagents can never starve root final synthesis.

## 4. Whole-Turn History Trimming & Summary Compaction
- **Anchor**: `crates/zeroclaw-kernel/src/agent/history_trim.rs`, `crates/zeroclaw-kernel/src/agent/turn/context_recovery.rs`, `crates/zeroclaw-kernel/src/agent/turn/summary_compaction.rs`.
- **Whole-turn invariants**:
  - Always retain leading `system` rows, owner-tracked breadcrumb slot (never text-matched), and newest complete turn.
  - Never split `tool_use` / `tool_result` pairs.
  - Remap `MemoryPreamble.index` on prefix drop (`remap_memory_after_trim`).
- **Reactive overflow recovery**: On `is_context_window_exceeded`, trims oldest whole turns to `tokens_now * 2 / 3`, inserts breadcrumb, emits `TurnEvent::HistoryTrimmed`, retries.
- **Proactive summary compaction**: At `threshold_ratio`, calibrates `tail_budget * estimated / used`, escapes `<conversation>` / `<previous-summary>` tags against injection, summarizes via active model, splices into breadcrumb slot.
- **Per-route image quarantine**: `ProviderImageState` tracks bounded LRU `VecDeque`s (8 routes, 32 IDs) to omit provider-rejected images without mutating canonical history.

## 5. Provider Routing, Reliability & Poll-Owned Accounting
- **Anchor**: `crates/zeroclaw-providers/src/router.rs`, `crates/zeroclaw-providers/src/reliable.rs`, `crates/zeroclaw-providers/src/dispatch.rs`, `crates/zeroclaw-providers/src/stream_guard.rs`.
- **Routing**: `RouterModelProvider` shares `Arc<ModelRouteResolver>` with `Agent`. Resolves `hint:<name>` and `hint:cost-optimized` / `hint:cheapest` (filters vision/native-tools capability, ranks by `score_model`).
- **Reliability (`ReliableModelProvider`)**:
  - Round-robin `api_keys` via `AtomicUsize` on rate limits (caveat: global rotation tracked #9190).
  - Per-profile cooldown map (`rate_limit_cooldowns`): prefers `parse_stated_reset_ms` (cap 6h), then `parse_retry_after_ms` (cap 60s), else 10s. Skips cooled candidates when `eligible_provider_count() > 1`.
  - Overload backoff floor: `2_000 ms`; `Retry-After` backoff cap: `30s`; empty-completion cap: `10s`.
  - `PROVIDER_ATTEMPT_ALLOWLIST` task-local prevents local effort-routed turns from failing over to cloud.
- **Poll-owned dispatch accounting (`ProviderDispatch`)**:
  - Records physical leaf attempts only after future/stream polling (`POLL_STACK`), excluding composite wrappers.
  - Completeness lattice: `Complete < Missing < Invalid < OutcomeUnknown`. Tracks `RejectedAttempt` cost separately from context fill.
  - `CapCursor` records exact stream route hops so Anthropic `max_tokens` recovery replays witnessed path or fails closed (`CapRouteMismatch`).
- **Stream lifecycle**: `AbortOnDrop` aborts detached SSE parser task on stream drop. `finish_sse_stream` requires explicit `saw_completion` (EOF without completion is truncation error).
- **Auth & DPoP**: `AuthProfilesStore` (`crates/zeroclaw-providers/src/auth/profiles.rs`) uses lock-file + atomic `enc2:` storage; `DpopKeyPair` (`crates/zeroclaw-providers/src/auth/dpop.rs`) signs ES256 RFC 9449 `dpop+jwt` proofs.

## 6. Hybrid Memory Engine (SQLite + FTS5 + Vector + MMR)
- **Anchor**: `crates/zeroclaw-memory/src/sqlite.rs`, `crates/zeroclaw-memory/src/vector.rs`, `crates/zeroclaw-memory/src/decay.rs`, `crates/zeroclaw-memory/src/rerank.rs`, `crates/zeroclaw-memory/src/scanned.rs`.
- **Storage**: SQLite WAL (`synchronous = NORMAL`, `mmap_size = 8 MiB`, `cache_size = -2000`, `temp_store = MEMORY`). `memories_fts` stays synced via triggers. `embedding_cache` is SHA-256 LRU; `Arc::ptr_eq` check prevents stale embeddings caching after embedder swap.
- **Search & modality-fair fusion**:
  - Pushes agent/session/principal predicates inside FTS5 SQL so excluded rows do not skew BM25.
  - Computes `f64`-accumulated `cosine_similarity` over little-endian `f32` blobs (`[0, 1]`).
  - `hybrid_merge` normalizes BM25 by `max_kw` and fuses as `weighted_score / present_weight` (default `0.7` vector / `0.3` keyword) so single-modality hits are not penalized. Embedding failure degrades to BM25.
- **Decay, rerank & MMR**:
  - Exponential time decay (`DEFAULT_HALF_LIFE_DAYS = 7.0`); `MemoryCategory::Core` never decays.
  - Candidate pool capped at `MAX_CANDIDATE_POOL = 1024`.
  - Filters `is_eligible` BEFORE near-dedup (`threshold = 0.92`) using order-aware token shingles (`"Alice manages Bob" != "Bob manages Alice"`).
  - Optional `RerankStrategy::Mmr { lambda }` maintains incremental max-redundancy (`O(n^2)`).
- **Safety & caching**:
  - `ScannedMemory<M>` redacts secrets on write and re-scans on read with `READ_REFILL_MULTIPLIER = 4` over-fetch.
  - `PrincipalPlaneMemory` (`crates/zeroclaw-memory/src/principal_plane.rs`) enforces fail-closed RFC 7141 principal isolation.
  - `RetrievalPipeline` uses `AtomicU64` (`SeqCst`) generation guard against read-miss/write races. `ResponseCache` uses hot RAM + SQLite `SQLITE_OPEN_NOFOLLOW` keyed by `SHA-256(model|system|user)`.

## 7. Security Primitives Summary
Detailed specs live in [subsystems/security-and-plugins.md](./subsystems/security-and-plugins.md).

| Primitive | Mechanism | Anchor |
|---|---|---|
| Pairing codes | 32-char alphanumeric (~190.6 bits), rejection sampling, 5-attempt / 300s lockout | `crates/zeroclaw-config/src/pairing.rs` |
| Secrets | ChaCha20-Poly1305 (`enc2:`), `0600` `.secret_key`, `open_no_follow`, zeroized stack, HKDF blind indexes | `crates/zeroclaw-config/src/secrets.rs` |
| Path guard | Rejects `\0`/`..`/`%2f..`/`~user`, resolves symlink cycles, specificity-based deny-before-allow | `crates/zeroclaw-config/src/policy.rs` |
| Rate limit | `PerSenderTracker` + RAII `ActionReservation` (uncommitted drop releases slot) | `crates/zeroclaw-config/src/policy.rs` |
| Sandboxes | Auto: Landlock -> Firejail -> Bubblewrap; macOS Seatbelt; explicit Docker | `crates/zeroclaw-security/src/security/detect.rs` |
| SSRF / Egress | Full IANA + IPv6 + RFC 6052 NAT64 decoding + unconditional cloud metadata block + pinned Happy Eyeballs | `crates/zeroclaw-infra/src/net_guard.rs`, `crates/zeroclaw-plugins/src/egress.rs` |
| Leak / Prompt | Deterministic patterns scan full text; entropy (`>=24`) respects `protected_spans`; 6-category prompt guard | `crates/zeroclaw-security/src/security/leak_detector.rs`, `crates/zeroclaw-security/src/security/prompt_guard.rs` |
</core>
