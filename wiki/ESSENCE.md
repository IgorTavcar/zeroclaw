<!-- wiki-meta: repo=zeroclaw | commit=dff74b425 | built=2026-12-20 | dialect=ASD-STE100-condensed -->
# ZeroClaw - Essence

<essence>
## Core Thesis
ZeroClaw is a Rust 2024 microkernel runtime for autonomous AI agents.
It compiles one size-optimized binary for targets from 1 GB edge boards to multi-agent servers.
It enforces security, attribution, and architectural boundaries in the compiler and CI, not in prose.

## Why This Repo Matters (Superpowers)
- **Compiler-enforced microkernel migration**: Strangles a monolith into 30 layered crates around `crates/zeroclaw-api` with zero rewrites (`docs/book/src/foundations/fnd-001-intentional-architecture.md`).
- **Executable architecture tests**: 12 integration tests in `tests/test_architecture.rs` block duplicate auth caches, forbidden crate edges, auth misplacement, and bare CLI literals.
- **Fail-closed multi-layer containment**: Combines `cap-std` no-follow handles, 5 OS sandboxes, RFC 7141 private memory, HMAC receipts, and WASI 0.2 plugins (`crates/zeroclaw-security/`, `crates/zeroclaw-plugins/`).
- **Blind mTLS relay**: `apps/zerorelay` forwards client-to-daemon mTLS traffic without holding decryption keys.
- **Total structured attribution**: `clippy.toml` bans raw `tracing::*`, `log::*`, `anyhow::anyhow!`, and `tokio::spawn`. Code uses `zeroclaw-log` and `zeroclaw-spawn` everywhere.
- **Single-source generation across 22 surfaces**: `xtask` generates installers, Dockerfiles, AUR/Scoop/Nix packages, OpenRPC, SOP docs, and review policies from Rust specs (`xtask/src/generate/mod.rs`).
- **Edge-to-fleet hardware span**: Runs on 1 GB RAM boards (`opt-level = "z"`, fat LTO, `codegen-units = 1`, `panic = "abort"` in `Cargo.toml`) and bridges ESP32/Nucleo/Arduino/Pico firmware (`firmware/zeroclaw-fw-protocol/`).
- **Prompt-to-execution coherence**: `RuntimeAdapter::shell_dialect()` drives shell validation, `has_shell_access()`, and system-prompt `ShellProfile` guidance from one enum (`crates/zeroclaw-api/src/runtime_traits.rs`).

## Non-Negotiable Trade-Offs & Anti-Goals
| Decision | Chosen Path | Rejected Alternative | Reason |
|---|---|---|---|
| Config state | Live resolution via `LiveConfigAuthority` | Long-lived struct snapshots | Prevents live-reload drift (`AGENTS.md`) |
| Default posture | Fail-closed (`Supervised`, loopback, pairing) | Open defaults or opt-in auth | Blocks accidental public or privilege exposure |
| Tool scoping | Sealed `ScopedToolRegistry::assemble` | Raw `Vec<Box<dyn Tool>>` in turn loop | Makes unscoped tool turns a compile error |
| Plugin runtime | Direct `wasmtime` WASI 0.2 WIT components | Extism (ADR-003 superseded by ADR-009) | Fine-grained capability imports and resource limits |
| Logging & spawn | `zeroclaw_log::record!` + `zeroclaw_spawn::spawn!` | Raw `tracing::*`, `anyhow!`, `tokio::spawn` | Preserves `Attributable` spans across async tasks |
| Docs localization | English Markdown + gettext `.po` submodule | Hand-edited per-locale Markdown files | Eliminates 6-locale contributor tax (`FND-002`) |
| Recovery model | Durable metadata, fail-closed `Lost`/`Failed` | Blind automatic restart of interrupted side effects | Prevents duplicate external actions after crash |

## 30-Second Mental Model
```text
Ingress (30+ Channels | Gateway HTTP/WS | Webhook | RPC/ZeroCode | ACP | Cron | SOP | CLI)
  -> Fail-Closed Auth & Admission (Pairing | mTLS | OIDC | PeerCred | Allowlist | Webhook Proof)
  -> Kernel Turn Engine (crates/zeroclaw-kernel/src/agent/turn/)
       |-- LiveConfigAuthority (epoch+seq) & ResolvedAgentExecution
       |-- Memory Inject (TurnOrigin-gated -> SQLite FTS5+Vector Hybrid / Qdrant / PG / MD)
       |-- ProviderDispatch -> RouterModelProvider -> ReliableModelProvider -> Stream Guard
       |-- ScopedToolRegistry -> ApprovalGate -> Parallel/Seq Exec -> Sandbox -> HMAC Receipt
       |-- ExecutionTreeBudget + LoopDetector + Whole-Turn HistoryTrim + SummaryCompaction
  -> Unified Telemetry (zeroclaw-log JSONL + EventBus + SubscriptionHub + OTLP + Prometheus)
  -> Durable State (SQLite sessions, brain.db, jobs.db, runs.db, control_plane.db, plugin-state.db)
```

## Canonical Boundaries
- **In scope**: Agent runtime, provider routing, hybrid memory, 30+ channels, HTTP/WS/RPC gateway, SOP/cron/delegation control plane, OS/WASM sandboxes, peripherals, companions.
- **Out of scope**: Silent auto-replay of side effects. Implicit long-term memory writes from prompts or logs. Unauthenticated remote admin. Edge logic inside `zeroclaw-api` or `zeroclaw-rpc-proto`.
</essence>
