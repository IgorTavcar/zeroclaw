<!-- wiki-meta: repo=zeroclaw | commit=dff74b425 | built=2026-12-20 | dialect=ASD-STE100-condensed -->
# ZeroClaw - Agent Wiki Index

Target reader: autonomous coding agent.
Read this file first. Follow the task router to load only needed pages.

## System Snapshot
- **Identity**: Rust 2024 microkernel runtime for autonomous AI agents (`Cargo.toml`, MSRV `1.96.0`, v0.9.1).
- **Scale**: 30 library crates in `crates/`, 3 standalone apps in `apps/`, 8 firmware targets in `firmware/`, React UI in `web/`, 14 WIT contracts in `wit/v0/`.
- **Entry points**: `src/main.rs` (`zeroclaw`), `src/bin/zeroclaw-acp-bridge.rs`, `apps/zerocode/src/main.rs`, `apps/zerorelay/src/main.rs`, `apps/tauri/src/main.rs`.
- **Core invariant**: Never duplicate policy or config state. Resolve canonical state from `LiveConfigAuthority` or `Config` at use time (`AGENTS.md`, `tests/architecture/no_duplicate_state.rs`).

## Core Pages

| Page | Tags | Read When |
|---|---|---|
| [ESSENCE.md](./ESSENCE.md) | `<essence>` | Need big picture, architectural bet, superpowers, anti-goals |
| [SKELETON.md](./SKELETON.md) | `<skeleton>` | Need 30-crate DAG, trait spine, entry points, trust zones, SoT map |
| [CORE.md](./CORE.md) | `<core>` | Need turn loop, provider routing, hybrid memory, security algorithms |
| [LIFECYCLE.md](./LIFECYCLE.md) | `<lifecycle>` | Need state machines, streaming replay, reload, persistence, recovery |
| [WORKFLOW-META.md](./WORKFLOW-META.md) | `<workflow>`, `<meta-data>` | Need commands, proof boundaries, ADRs, FNDs, skills, traps, drift |
| [DIAMONDS.md](./DIAMONDS.md) | `<diamonds>` | Need non-obvious code, algorithm, architecture, and meta-data gems |

## Satellite Pages

| Page | Scope | Read When |
|---|---|---|
| [subsystems/security-and-plugins.md](./subsystems/security-and-plugins.md) | Sandboxes, SSRF, secrets, leak/prompt guards, WASM/WIT v0 | Changing security policy, egress, secrets, sandboxes, or WASM plugins |
| [subsystems/ci-and-generators.md](./subsystems/ci-and-generators.md) | `xtask` SSOT generators, bespoke CI gates, i18n, mdBook, evals, fuzz | Changing CI, docs, installers, OpenRPC, Fluent/gettext, or evals |

## Task-to-File Fast Router

| Task | Load First | Load Second | Key Code Anchors |
|---|---|---|---|
| Edit agent turn loop or tools | [CORE.md](./CORE.md) | [LIFECYCLE.md](./LIFECYCLE.md) | `crates/zeroclaw-kernel/src/agent/turn/mod.rs`, `crates/zeroclaw-kernel/src/tools/scoped.rs` |
| Edit provider routing or streaming | [CORE.md](./CORE.md) | [LIFECYCLE.md](./LIFECYCLE.md) | `crates/zeroclaw-providers/src/router.rs`, `crates/zeroclaw-providers/src/reliable.rs`, `crates/zeroclaw-providers/src/dispatch.rs` |
| Add or edit messaging channel | [SKELETON.md](./SKELETON.md) | [LIFECYCLE.md](./LIFECYCLE.md) | `crates/zeroclaw-api/src/channel.rs`, `crates/zeroclaw-channels/src/orchestrator/mod.rs`, `crates/zeroclaw-gateway/src/webhook_ingress.rs` |
| Edit memory or session storage | [CORE.md](./CORE.md) | [LIFECYCLE.md](./LIFECYCLE.md) | `crates/zeroclaw-memory/src/sqlite.rs`, `crates/zeroclaw-infra/src/session_sqlite.rs` |
| Edit cron, SOP, delegation, subagents | [LIFECYCLE.md](./LIFECYCLE.md) | [DIAMONDS.md](./DIAMONDS.md) | `crates/zeroclaw-runtime/src/cron/scheduler.rs`, `crates/zeroclaw-runtime/src/sop/engine.rs`, `crates/zeroclaw-kernel/src/control_plane/task_registry.rs` |
| Edit security, sandbox, or WASM plugin | [subsystems/security-and-plugins.md](./subsystems/security-and-plugins.md) | [SKELETON.md](./SKELETON.md) | `crates/zeroclaw-config/src/policy.rs`, `crates/zeroclaw-security/src/security/detect.rs`, `crates/zeroclaw-plugins/src/egress.rs` |
| Edit config schema or live reload | [LIFECYCLE.md](./LIFECYCLE.md) | [WORKFLOW-META.md](./WORKFLOW-META.md) | `crates/zeroclaw-config/src/schema.rs`, `crates/zeroclaw-kernel/src/live_config_authority.rs` |
| Edit logging, spans, or telemetry | [LIFECYCLE.md](./LIFECYCLE.md) | [WORKFLOW-META.md](./WORKFLOW-META.md) | `crates/zeroclaw-log/src/writer.rs`, `crates/zeroclaw-spawn/src/lib.rs`, `clippy.toml` |
| Edit installers, docs, i18n, or CI | [subsystems/ci-and-generators.md](./subsystems/ci-and-generators.md) | [WORKFLOW-META.md](./WORKFLOW-META.md) | `xtask/src/generate/mod.rs`, `scripts/ci/`, `locales.toml` |
| Review PR or audit invariants | [WORKFLOW-META.md](./WORKFLOW-META.md) | [DIAMONDS.md](./DIAMONDS.md) | `tests/test_architecture.rs`, `.claude/skills/`, `docs/book/src/contributing/architecture-map.md` |
