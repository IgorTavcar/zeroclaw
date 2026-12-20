<!-- wiki-meta: repo=zeroclaw | commit=dff74b425 | built=2026-12-20 | dialect=ASD-STE100-condensed -->
# ZeroClaw - Skeleton Architecture

<skeleton>
## Workspace & Module Topology
Root `Cargo.toml` coordinates 30 library crates (`crates/`), 3 standalone apps (`apps/`), `xtask/`, `tools/fill-translations/`, `web/`, `wit/v0/`, and `firmware/`.
Dependencies point strictly inward toward `crates/zeroclaw-api`.

| Layer | Crate / Dir | Owns | Key Internal Deps |
|---|---|---|---|
| L0 Kernel ABI | `crates/zeroclaw-api` | Core traits, wire types, `Attributable`, task-locals | None |
| L0 Leaf | `crates/zeroclaw-buildinfo`, `crates/zeroclaw-commands`, `crates/zeroclaw-dist`, `crates/zeroclaw-macros`, `crates/zeroclaw-relay-proto`, `crates/zeroclaw-sop-graph` | Build provenance, slash commands, dist targets, proc macros, relay wire frames, canonical SOP graph | None |
| L1 Telemetry/Net | `crates/zeroclaw-log`, `crates/zeroclaw-spawn`, `crates/zeroclaw-tls` | Single JSONL/broadcast log surface, span-propagating `spawn!`, shared TLS/mTLS | `api` (`log` -> `spawn`/`tls`) |
| L2 Foundation | `crates/zeroclaw-infra`, `crates/zeroclaw-config`, `crates/zeroclaw-i18n`, `crates/zeroclaw-tool-call-parser` | SQLite sessions, `net_guard`, `Config` schema v4, `LiveConfig`, `SecurityPolicy`, secrets, Fluent catalogs, multi-format tool parser | `api`, `log`, `spawn`, `macros` |
| L2 RPC Wire | `crates/zeroclaw-rpc-proto`, `crates/zeroclaw-rpc-client` | Daemon JSON-RPC `Method` contract + client; MUST NEVER depend on `zeroclaw-runtime` | `api`, `config`, `sop-graph` |
| L3 Capabilities | `crates/zeroclaw-providers`, `crates/zeroclaw-memory`, `crates/zeroclaw-observability`, `crates/zeroclaw-security`, `crates/zeroclaw-service`, `crates/zeroclaw-tunnel`, `crates/zeroclaw-tools`, `crates/zeroclaw-hardware`, `crates/zeroclaw-plugins` | 20+ LLM providers/router/reliable, SQLite/MD/Qdrant/PG memory, OTel/Prometheus observers, 5 OS sandboxes + auth + leak/prompt guards, OS services, tunnels, built-in tools, USB/GPIO/serial peripherals, Wasmtime WASI 0.2 plugin host | L0-L2 (+ narrow cross-L3) |
| L4 Kernel | `crates/zeroclaw-kernel` | Turn loop, `LiveConfigAuthority`, `RuntimeCapabilities`, inverted `ports/`, control plane, hooks, subagent, core tools, `ScopedToolRegistry` | L0-L3 (opt: `plugins`) |
| L4 Runtime | `crates/zeroclaw-runtime` | Re-exports `kernel`/`security`/`observability`/`tunnel`; owns `cron/`, `daemon/`, `heartbeat/`, `sop/`, `skills/`, `rpc/`, `relay/`, `enroll/`, `quickstart/`, `doctor/` | `kernel`, `commands`, `relay-proto`, `sop-graph`, `tls`, `tunnel` |
| L4 Edges | `crates/zeroclaw-channels`, `crates/zeroclaw-gateway`, `crates/zeroclaw-eval` | 30+ feature-gated channels + orchestrator, Axum HTTP/WS gateway + webhook ingress + dashboard, deterministic replay eval harness | `runtime`, `rpc-client`, L0-L3 |
| L5 Root | `src/main.rs`, `src/lib.rs`, `src/composition/mod.rs` | Composition root (`install()`), 39 CLI subcommands, `zeroclaw-acp-bridge` binary | All enabled workspace crates |
| Standalone | `apps/zerocode`, `apps/zerorelay`, `apps/tauri`, `web/`, `firmware/`, `wit/v0/` | RPC-only Ratatui TUI (`api` dep only), blind mTLS forwarder, Tauri desktop sidecar, React UI, 8 embedded targets, 14 WIT contracts | Minimal isolated deps |

## Dependency DAG
```text
src/main.rs (composition root)
  |-- zeroclaw-gateway --+--> zeroclaw-rpc-client --> zeroclaw-rpc-proto (NO runtime dep!)
  |-- zeroclaw-channels -+--> zeroclaw-runtime (cron, sop, daemon, rpc, skills, quickstart)
  |                             | (implements inverted ports: Cron/Skill/SopRuntimePort)
  |                             v
  |                           zeroclaw-kernel (turn loop, LiveConfigAuthority, control_plane, ScopedToolRegistry)
  |                             |-- zeroclaw-providers, zeroclaw-memory, zeroclaw-tools, zeroclaw-plugins
  |                             |-- zeroclaw-security, zeroclaw-observability, zeroclaw-hardware
  |                             v
  |                           zeroclaw-config, zeroclaw-infra, zeroclaw-i18n, zeroclaw-tool-call-parser
  |                             v
  |                           zeroclaw-spawn --> zeroclaw-log --> zeroclaw-api (L0 pure ABI)
```

## Trait / Interface Spine
| Trait | Canonical Anchor | Contract |
|---|---|---|
| `Attributable` | `crates/zeroclaw-api/src/attribution.rs` | Closed `Role` taxonomy, `alias()`, `ToolProvenance::{Native, Extension}` |
| `ModelProvider` | `crates/zeroclaw-api/src/model_provider.rs` | Chat/stream calls, `CallSampling`, `ToolRoundPolicy`, `ThinkingLevel` |
| `Channel` | `crates/zeroclaw-api/src/channel.rs` | `listen`, `send`, `send_final`, durable ingress (`admit_inbound`), `listener_health`, approvals |
| `Tool` | `crates/zeroclaw-api/src/tool.rs` | Schemas, `param_domains`, `execute_with_context`, `requires_unrestricted_principal` |
| `Memory` | `crates/zeroclaw-api/src/memory_traits.rs` | Shared agent plane + fail-closed RFC 7141 private principal plane (`*_for_principal`) |
| `Observer` | `crates/zeroclaw-api/src/observability_traits.rs` | Non-blocking `record_event(&ObserverEvent)` and `record_metric` |
| `RuntimeAdapter` | `crates/zeroclaw-api/src/runtime_traits.rs` | `ShellDialect` SSOT (`Posix`/`WindowsCmd`/`PowerShell`/`None`), fail-closed `build_shell_command*` |
| `Sandbox` | `crates/zeroclaw-security/src/security/traits.rs` | `wrap_command`, `wrap_shell_command`, `check_initialization`, `is_available` |
| `AuthProvider` | `crates/zeroclaw-security/src/security/auth_provider/mod.rs` | Pairing, peercred, OIDC+PKCE, refresh grants |
| `Tunnel` | `crates/zeroclaw-tunnel/src/lib.rs` | `start`, `stop`, `public_url`, `publish_tcp_services` (raw TCP for self-TLS) |
| `Peripheral` | `crates/zeroclaw-api/src/peripherals_traits.rs` | Board lifecycle (`connect`/`disconnect`/`health_check`) exposing `Vec<Box<dyn Tool>>` |
| `HookHandler` | `crates/zeroclaw-api/src/hook.rs` | Priority-ordered void and modifying (`Continue`/`Cancel`) lifecycle hooks |
| Kernel Ports | `crates/zeroclaw-kernel/src/ports/` | Inverted `CronRuntimePort`, `SkillRuntimePort`, `SopRuntimePort` installed by `zeroclaw-runtime` |
| Composition Sources | `crates/zeroclaw-kernel/src/composition.rs` | `ProviderSource`, `MemorySource`, `ToolSource`, `ChannelSource` resolved per agent and config generation |

## Entry Points & Feature Taxonomy
- **Root composition**: `src/composition/mod.rs::install` registers `zeroclaw_runtime::install_default_ports()` and process-wide `ConfigBackedFactory` (`OnceLock`).
- **Default features** (`Cargo.toml`): `agent-runtime`, `default-channels` (ACP, webhook, email, telegram, discord, filesystem), `acp-bridge`, `gateway`, `observability-prometheus`, `schema-export`.
- **Foundation build** (`--no-default-features`): Compiles config + providers + memory + minimal CLI without runtime, gateway, channels, tools, or i18n.
- **WASM 3-flag taxonomy**: `plugins-wasm` + backend (`plugins-wasm-runtime-only` | `plugins-wasm-cranelift` | `plugins-wasm-pulley`).
- **Feature SSOT**: `[package.metadata.zeroclaw]` in `Cargo.toml` defines distribution rows, exclusions (e.g., no Cranelift on 32-bit ARM/Android), and `cli-only` exclusions.

## Trust Boundaries
| Boundary | Untrusted Input | Gatekeeper | Anchor |
|---|---|---|---|
| Channel/Webhook ingress | Platform payloads, HTTP POST | `MESSAGE_DISPATCHING_WEBHOOKS` proof type (`VerifiedWebhookIngress`), pairing, allowlists | `crates/zeroclaw-gateway/src/webhook_ingress.rs` |
| Gateway & Daemon RPC | HTTP/WS/IPC clients | Loopback default (`127.0.0.1:42617`), pairing, mTLS `cert_ledger`, OIDC, `MethodAuthzExt`, no unauth `initialize` | `crates/zeroclaw-gateway/src/lib.rs`, `crates/zeroclaw-runtime/src/rpc/dispatch.rs` |
| Filesystem & Commands | Model tool args | `SecurityPolicy`, `cap-std` no-follow handles, 5 OS sandboxes, `ApprovalManager` | `crates/zeroclaw-config/src/policy.rs`, `crates/zeroclaw-security/src/security/` |
| Cross-agent & Principal | Multi-tenant/RPC calls | `ScopedToolRegistry::assemble`, `requires_unrestricted_principal`, RFC 7141 `PrincipalPlaneMemory` | `crates/zeroclaw-kernel/src/tools/scoped.rs`, `crates/zeroclaw-memory/src/principal_plane.rs` |
| WASM Plugins | Guest bytecode & manifests | Ed25519 signature, SHA-256 pin, operator `egress_hosts` (manifest egress is intent-only), `x-secret` split | `crates/zeroclaw-plugins/src/egress.rs`, `crates/zeroclaw-plugins/src/signature.rs` |
| External Content | Web/channel text | `external_content` framing, `PromptGuard`, `LeakDetector`, `TOOL_LOOP_LINK_PROVENANCE` | `crates/zeroclaw-security/src/security/leak_detector.rs`, `crates/zeroclaw-api/src/lib.rs` |

## Single Source of Truth (SoT) Map
| Fact / Policy | Canonical Owner | Consumers | Forbidden Duplication |
|---|---|---|---|
| Live runtime config | `LiveConfigAuthority` (`crates/zeroclaw-kernel/src/live_config_authority.rs`) | Turn engine, gateway, channels, RPC | Long-lived struct snapshots (`LiveConfigHandle` only) |
| Peer authorization lists | `Config::peer_groups` (`crates/zeroclaw-config/src/schema.rs`) | Channel adapters | Caching `allowed_users`/`allowed_senders` on channel handles (CI-blocked) |
| Model route metadata | `ModelRouteResolver` (`crates/zeroclaw-providers/src/router.rs`) | `RouterModelProvider`, `Agent` | Separate route lookup tables |
| Shell capabilities & prompt | `RuntimeAdapter::shell_dialect()` (`crates/zeroclaw-api/src/runtime_traits.rs`) | `SecurityPolicy`, `ShellProfile` | Divergent OS-check branches |
| Task lifecycle status | `TaskRecord.status` in `data/control_plane.db` (`crates/zeroclaw-kernel/src/control_plane/task_registry.rs`) | Delegation, reaper, RPC | Embedded status in result JSON artifacts |
| Pairing valid tokens | `PairingGuard` hashes in `config.toml` (`crates/zeroclaw-config/src/pairing.rs`) | Gateway auth | Treating `data/devices.db` as auth authority |
| Feature release rows | `[package.metadata.zeroclaw]` (`Cargo.toml`) | `xtask`, `install.sh`, Dockerfiles, CI | Hardcoded feature lists in scripts |
| SOP visual graph | `crates/zeroclaw-sop-graph/src/lib.rs` | Web UI, `zerocode` TUI, gateway schema | Per-UI graph layout models |
</skeleton>
