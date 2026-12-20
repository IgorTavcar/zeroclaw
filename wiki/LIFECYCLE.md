<!-- wiki-meta: repo=zeroclaw | commit=dff74b425 | built=2026-12-20 | dialect=ASD-STE100-condensed -->
# ZeroClaw - Component & Process Lifecycles

<lifecycle>
## Lifecycle Index
| Lifecycle | Trigger | Owner | Durable? | Canonical Anchor |
|---|---|---|---|---|
| Request / Turn | Any surface calling `run_tool_call_loop` | `zeroclaw-kernel` | Session only | `crates/zeroclaw-kernel/src/agent/turn/mod.rs` |
| Provider Routing | Post-agent turn call | `zeroclaw-providers` + `kernel` | Usage ledger only | `crates/zeroclaw-providers/src/reliable.rs` |
| Channel Runtime | Listener event or webhook POST | `zeroclaw-channels` / `gateway` | Session + optional receipt | `crates/zeroclaw-channels/src/orchestrator/mod.rs` |
| Tool Execution | Model emits tool calls | `zeroclaw-kernel` + `security` | Audit + session only | `crates/zeroclaw-kernel/src/agent/tool_execution.rs` |
| Background Work | Cron / SOP / `delegate` / `spawn_subagent` | `runtime` + `kernel` | Metadata only (no auto-resume) | `crates/zeroclaw-kernel/src/control_plane/task_registry.rs` |
| Memory & Payloads | Turn recall / explicit store / tool result | `zeroclaw-memory` + `kernel` | Explicit writes only | `crates/zeroclaw-kernel/src/agent/memory_inject.rs` |
| Config & Reload | Boot, CLI/RPC/HTTP edit, `/admin/reload` | `zeroclaw-config` + `kernel` | `config.toml` atomic | `crates/zeroclaw-kernel/src/live_config_authority.rs` |
| Logging & Events | `zeroclaw_log::record!` | `zeroclaw-log` + `observability` | Best-effort JSONL | `crates/zeroclaw-log/src/writer.rs` |
| Sessions & State | Process boot, turn run, JSONL migration | `zeroclaw-infra` + `kernel` | SQLite WAL | `crates/zeroclaw-infra/src/session_sqlite.rs` |

## 1. Request & Turn Lifecycle
- **Trigger**: Channels, CLI, cron, gateway WS, RPC/ZeroCode, ACP, or embedded `Agent` invokes `run_tool_call_loop`.
- **Flow**: `InboundAdmit -> TurnOriginMemoryInject -> PreCallWindow -> ProviderStream -> StreamGuard -> ParseResponse -> [ToolGate -> ToolExec -> Receipt -> HistoryAppend]* -> FinalReply -> PersistSession`.
- **Memory injection invariant** (`crates/zeroclaw-kernel/src/agent/memory_inject.rs`): Nested sub-turns never inject memory. Scheduled origins and unscoped user origins exclude `Conversation` category. Default caps: 5 recall limit, 4 entries, 800 chars/entry, 4,000 total chars.
- **Cancel / Recovery**: Cooperative `CancellationToken` halts between steps/streams. Active SSE streams end on terminal provider event, not TCP EOF.

## 2. Provider Routing & Replay Lifecycle
- **Construction**: `crates/zeroclaw-providers/src/factory.rs` flattens profile graph depth-first: effective primary model -> profile `fallback_models` (only if pinned) -> recursive `fallback` profiles. Primary target is always pinned; unpinned non-primary profiles receive route model and skip `fallback_models`.
- **Non-streaming flow**: `Candidate[i] -> Attempt(1..=retries+1) -> [Retryable: Backoff | 429: ProfileCooldown & Advance | ContextWindow: EarlyReturn | Ok: Commit]`.
- **Streaming flow**: `PickFirstCapable -> OpenStream -> [PreOutputErr: NonStreamRecovery | PostImmutableOutputErr: StreamInterruptedAfterOutput | Cancel: AbortOrKeepForwarded | SemanticEmpty: 1xRecovery | Final: Commit]`.
- **Invariants**:
  - **No-replay wall**: Once text, reasoning, or pre-executed tool events reach an immutable sink, interruption never replays (`crates/zeroclaw-kernel/src/agent/turn/stream_consume.rs`).
  - **Drop cost settlement**: `NativeIncompleteHandoff` settles abandoned Anthropic incomplete usage in `Drop` on outer timeout (`crates/zeroclaw-kernel/src/agent/turn/execution.rs`).
  - **Cooldown sharing**: Primary and `fallback_models` on one profile share a single 429 cooldown key.

## 3. Channel Runtime & Webhook Lifecycle
- **Listener flow**: `Connected -> [RetryableErr: ExpBackoff -> Reconnect | NonRetryableErr: StopAndSurface | Cancel: Shutdown]`.
- **Durable ingress** (`crates/zeroclaw-api/src/channel.rs`): `Admitted -> BoundToAgentHistory -> Returned` (or `ControlReturned`). Crash leaves state `Unknown`; never blindly replayed.
- **Fail-closed webhooks** (`crates/zeroclaw-gateway/src/webhook_ingress.rs`): `RawHTTP -> authenticate(MESSAGE_DISPATCHING_WEBHOOKS) -> VerifiedWebhookIngress (!Clone) -> parse_messages -> VerifiedWebhookMessages -> dispatch`. Zero optional-auth mode; missing credential returns `401` before body parse.
- **Checkpoint & reload**: Timeout/cancel gives max 5s closeout; tool rows persist before outbound hooks run. Config save does NOT reload running listeners; daemon `/admin/reload` cancels and rebuilds listeners (standalone gateway needs restart).
- **Speculative voice**: Only runs when zero hook handlers are installed; finalization checks exact match against authorized final text.

## 4. Tool Execution Lifecycle
- **Flow**: `ScopedAssemble -> ParseCalls -> before_tool_callHook -> ClearCallerApprovedFlag -> ApprovalGate (flush_barrier + select! cancel) -> ParallelOrSeqExec -> ScrubEgress -> OptionalHmacReceipt -> after_tool_callHook -> Truncate(max_tool_result_chars) -> HistoryAppend`.
- **Cancellation**: Sequential dispatch halts remaining calls; parallel dispatch preserves finished siblings and marks unfinished calls interrupted. Spawned subtasks must capture `ToolExecutionContext` before spawning (task-locals do not cross spawns). Cancellation drops local HTTP futures without undoing remote effects or sending MCP/WASM cancel frames.

## 5. Background Work Lifecycle (Cron, SOP, Delegation, Subagents)
**Core invariant**: Durable metadata does NOT equal durable execution. Interrupted work settles as `Lost`, `Failed`, or `TimedOut`, never auto-re-executed.

- **Cron** (`crates/zeroclaw-runtime/src/cron/scheduler.rs`, `data/cron/jobs.db`): `Due -> Claimed -> Running -> BoundedOutput -> [Recurring: Reschedule | AutoDeleteOneShot+Ok: Delete | OtherOneShot: Disable]`. Startup clears stale claims; catch-up-off skips overdue jobs.
- **SOP** (`crates/zeroclaw-runtime/src/sop/engine.rs`, in-memory default or `data/sop/runs.db`): `Pending -> Running <-> WaitingApproval/PausedCheckpoint -> CancelRequested -> Completed|Failed|Cancelled`. Approval timeout fails closed (escalates and waits). Memory audit rows are observability-only, never state authority.
- **Background delegation** (`crates/zeroclaw-kernel/src/tools/delegate.rs`, `data/control_plane.db`):
  - **Two-phase terminal settlement**: Write SHA-256 intent (`task_id`, `owner_pid`, `owner_boot_id`, digest). Atomic fsync `<workspace>/delegate_results/<id>.json`. Single SQLite CAS txn updates `TaskRecord` and deletes intent.
  - **Recovery & reaper** (`crates/zeroclaw-kernel/src/control_plane/reaper.rs`): Processes intents BEFORE `Lost` sweep. Acts only after proving owner PID absent or reused (`owner_pid` + `owner_boot_id`; ambiguous probes fail closed). Corrupt/missing artifact settles `Failed`, never `Completed`. `TimedOut` applies only to heartbeating delegates (>=1/min flusher), not subagents.
- **Subagents** (`crates/zeroclaw-kernel/src/tools/spawn_subagent.rs`): Synchronous; inherits parent security boundary (narrow-only) and action-budget tracker; best-effort row in `data/control_plane.db`.
- **Goal mode** (`crates/zeroclaw-kernel/src/control_plane/goal_task.rs`): Schema/APIs exist (ADR-008); not yet wired end-to-end.

## 6. Memory, Payloads & Ephemeral Local Diffs
- **Write boundary**: Long-term `Arc<dyn Memory>` accepts writes only from explicit tools (`memory_store`, `knowledge`) or configured autosave, never from prompts or logs. Backend choice locks once an agent writes data.
- **Attachment promotion**: Explicit `RenderedMarker` only (`attachments` native array or `[Tool attachments: N]`), never inferred by scanning tool output text.
- **Ephemeral `LocalFileDiff`**: Sent only to trusted local native ZeroCode sessions (never ACP, remote RPC, gateway, or channels). Requires native `file_read`, no-follow parent read, <=16 KiB / <=1,024 lines, no binary/credential filenames; dropped entirely if `scrub_credentials` alters either side; TTL 5 min.

## 7. Config & Live Reload Lifecycle
- **Boot order** (`crates/zeroclaw-config/src/schema.rs`, `crates/zeroclaw-config/src/env_overrides.rs`):
  1. Bootstrap env vars (`ZEROCLAW_CONFIG_DIR`, `ZEROCLAW_DATA_DIR`).
  2. Load `config.toml`, migrate in memory, decrypt `.secret_key`, flag malformed security sections as degraded.
  3. Apply schema-mirror `ZEROCLAW_<path>` (`__` -> `.`) env overrides (tracked in `env_overridden_paths`).
  4. Validate. Malformed security sections refuse serving unless `--allow-degraded-security`.
- **Write commit** (`LiveConfigAuthority::begin_config_commit` in `crates/zeroclaw-kernel/src/live_config_authority.rs`):
  `config_write_lock -> generation write lease -> allocate ConfigRevision(Epoch, seq+1) -> atomic save_dirty() (masks env_overridden_paths) -> LiveConfig::publish -> authz publish -> ConfigApplicationLedger (max 512 records)`.
- **Full reload** (`/admin/reload` or RPC `config/reload`): Run strict disk preflight and drain active generation. Re-read `config.toml` into fresh `LiveConfigAuthority` (new `ConfigEpoch`, `seq = 0`) and recreate subsystems in same PID. Remote reload requires `gateway.allow_remote_admin = true` AND pairing bearer token.
- **Durability caveats**: Env overrides never write to disk. First schema upgrade writes immutable `config.toml.v<ver>.backup` (warning: retains plaintext retired secrets). `save_dirty()` returns `Ok(())` on rename visibility even if post-rename dir-sync warns.

## 8. Logging, Subscriptions & Runtime Persistence
- **Log fan-out** (`crates/zeroclaw-log/src/writer.rs`): `record!` enters `LogCaptureLayer` (merges `zeroclaw.*` spans leaf->root). Fan-out targets: optional `Observer` bridge, optional OTLP batcher, `EventBus` (500-frame history -> SSE / `SubscriptionHub`), and bounded `sync_channel(1024)` to `zeroclaw-log-writer`.
- **Backpressure & rings**: Stalled writer (`>10s`) fast-drops and emits `LostEvents` warning on recovery. `SubscriptionHub` (`crates/zeroclaw-runtime/src/rpc/subscription.rs`) enforces 2,048 frames / 4 MiB per ring / 16 MiB shared cap; returns explicit `Read::Lagged` and resets `epoch` on reload.
- **Multi-segment pagination** (`crates/zeroclaw-log/src/reader.rs`): `rotating` merges archives by sequence number (rejects symlinks), re-checks archive set post-read, flags unreadable gaps as `incomplete: true`.
- **Startup session settlement**: `LiveConfigAuthority::new_owned` settles stale `running` SQLite sessions to `error` once at boot (preserving messages; never restarts). Same-PID reload preserves active turns.
- **JSONL -> SQLite migration** (`crates/zeroclaw-infra/src/session_sqlite.rs`): `*.jsonl -> *.jsonl.importing` (fsync) -> full-sync SQLite txn + SHA-256 `jsonl_import_receipts` -> `*.jsonl.migrated`. First committed receipt permanently deactivates JSONL mutations for that directory.
- **Viewer detachment**: `SessionActorQueue` serializes turns per session. Gateway WS and `continue_on_disconnect` webhooks are viewers (disconnect does not cancel turn; abort via `POST /api/sessions/{id}/abort`).
- **Plugin durable state** (`crates/zeroclaw-kernel/src/plugin_state.rs`): `data/plugin-state.db` encrypted with `.secret_key` (`enc2:` + keyed blind indexes, WAL + CAS); losing `.secret_key` permanently locks config secrets and plugin state.
</lifecycle>
