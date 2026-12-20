<!-- wiki-meta: repo=zeroclaw | commit=dff74b425 | built=2026-12-20 | dialect=ASD-STE100-condensed -->
# ZeroClaw - CI Gates, Generators, i18n & Verification Deep Dive

Satellite page of [WORKFLOW-META.md](../WORKFLOW-META.md) and [DIAMONDS.md](../DIAMONDS.md).
Load when modifying CI workflows, `xtask` generators, docs, translations, evals, or fuzz targets.

<meta-data>
## 1. `xtask` Single-Source Generators (`.cargo/config.toml`, `xtask/`)
Cargo aliases: `cargo generate`, `cargo mdbook`, `cargo fluent`, `cargo web`.

| Generator | Anchor | Tracked / Generated Surfaces | Drift Check |
|---|---|---|---|
| `cargo generate installers` | `xtask/src/generate/mod.rs`, `xtask/src/generate/spec.rs` | 22 surfaces: `install.sh`, `setup.bat`, `README.md`, `Containerfile`, `Dockerfile*`, `apps/zerorelay/Dockerfile`, AUR `PKGBUILD`/`.SRCINFO`, Scoop, `flake.nix`, `release-stable-manual.yml`, `generated_locales.rs`, `tools.ftl`, `generated_themes.rs` | `--check` |
| `cargo generate features` | `xtask/src/generate/mod.rs` | Canonical feature strings from `[package.metadata.zeroclaw]` in `Cargo.toml` | Consumed live by Docker/CI |
| `cargo generate review-docs` | `xtask/src/generate/review_docs.rs` | Splices `const POLICY: ReviewCiPolicy` across `.claude/skills/github-pr-review-session/SKILL.md`, `pr-review-protocol.md`, `how-to.md`, `reviewer-playbook.md` | `--check` |
| `cargo generate openrpc` | `xtask/src/generate/mod.rs` | `docs/book/src/architecture/zeroclaw-rpc.openrpc.json` from `zeroclaw-rpc-proto` | `--check` |
| `cargo generate sop-syntax` | `xtask/src/generate/sop_syntax.rs` | SOP syntax docs from `parse_steps` + `ConditionOp::catalog()` | `--check` |
| `cargo web gen-api` | `xtask/` | `target/openapi.json` (build output) -> `web/src/lib/api-*.ts` (generated) | `web/` `check:generated` |

## 2. Bespoke Self-Tested CI Gates (`scripts/ci/`)
Registry with provenance and retirement conditions: `.github/workflows/README.md`.

| Gate Script | Enforced Invariant |
|---|---|
| `scripts/ci/comment_hygiene_gate.py` | 7-language lexer blocks `#NNNN`, review chatter, planning labels, and stale repo paths in comments (verified via `git ls-files`) |
| `scripts/ci/orphan_rust_sources_gate.py` | Parses `rustc` `.d` dep-info files; fails on uncompiled `**/src/**/*.rs` and stale `ALLOWED` entries |
| `scripts/ci/dead_path_rules_gate.sh` | Verifies every `.github/labeler.yml` glob and `.github/CODEOWNERS` pattern matches >=1 tracked file |
| `scripts/ci/unused_i18n_keys_gate.py` | Verifies every `web/src/lib/i18n.ts` key and dynamic prefix is actively referenced |
| `scripts/ci/advisory_diff_gate.py` | Head-first then detached-worktree base `cargo deny` + `cargo audit`; fails only on newly introduced advisories |
| `scripts/ci/rust_quality_gate.sh` | `fmt`, `clippy`, and `ProviderDispatch`-only call gate across `#[cfg(test)]` boundaries |
| `scripts/ci/cli_only_ratchet.sh` | `cargo tree` + `nm -C` proves `cli-only` binary links zero `zeroclaw-gateway`/`include_dir` symbols |
| `scripts/ci/zerocode_no_zeroclaw_dep_gate.sh` | Proves `apps/zerocode/Cargo.toml` depends only on `zeroclaw-api` |
| `scripts/ci/container_build_inputs_gate.sh` | Proves every container stage building root `zeroclaw` copies root `build.rs` |
| `scripts/ci/common_ancestor_guard.sh` | Rejects PRs lacking a common ancestor with `master` |
| `scripts/ci/docs_quality_gate.sh` | Diff-scoped `markdownlint-cli2` + prose em-dash ban outside code spans/fences |
| `scripts/ci/parallel_runtime_test_gate.sh` | Runs `zeroclaw-runtime` + `zeroclaw-channels` tests 3x16 threads (300s cap) to expose non-nextest races |
| `scripts/ci/plugin_artifact_smoke.sh` | End-to-end WASM release smoke: default-off, approval, digest/WIT/signature, secret isolation |
| `scripts/ci/mutants_report.py` | Advisory diff-scoped `cargo-mutants` runner with `--budget 40` sharding and graceful `SIGINT` flush |
| `scripts/ci/windows_test_scope.py` | Cargo-package-driven Windows CI job selector; fails closed to all jobs on ambiguity |

## 3. Compiler & Dependency Bans
- **`clippy.toml`**: Bans `tracing::{trace,debug,info,warn,error}`, `log::*`, `std::dbg`, `anyhow::anyhow!`, `tokio::spawn`, and `std::env::set_current_dir`.
- **`deny.toml`**: `multiple-versions = "deny"`, `wildcards = "deny"`, `unknown-registry = "deny"`, exact-version `[[bans.skip]]` ratchets with issue links.
- **`.cargo/config.toml`**: `rustdocflags = ["-D", "warnings"]`, static musl linking, `+crt-static` on Windows MSVC, 8 MiB stack on musl/Windows/Android.

## 4. Dual Localization & Generated Docs Pipeline
- **Shared registry**: `locales.toml` (`en`, `fr`, `ja`, `es`, `zh-CN`). Only primary locale (`en`) builds full-text search index.
- **Mozilla Fluent (in-repo)**: Runtime CLI (`crates/zeroclaw-i18n/locales/en/cli.ftl`), tools (`crates/zeroclaw-tools/locales/en/tools.ftl`), `zerocode` (`apps/zerocode/locales/en/zerocode.ftl`). Embedded English base + optional disk overlay (`zeroclaw locales fetch`). Commands: `cargo fluent fill|check|scan|stats`.
- **gettext mdBook (submodule)**: `docs/book/po/` pinned per release via `scripts/release/refresh-translations.sh`. `cargo mdbook sync` extracts `messages.pot` (no fuzzy merge); `cargo mdbook check` rejects LLM prompt leakage, corrupted literals, and host paths. `docs-deploy.yml` builds pinned submodule with zero LLM calls.
- **`cargo mdbook build` order** (`xtask/src/cmd/mdbook/build.rs`):
  1. Generate `reference/{cli,config}.md` via `markdown-help`/`markdown-schema`.
  2. Build workspace rustdoc -> `docs/book/book/api/` (build output).
  3. Materialize feature-matrix, hardware, plugin, keymap, theme, and lang-switcher snippets.
  4. Render HTML per locale (`docs/book/book.toml` preprocessors: peer-groups, links, Mermaid, gettext).
  5. Re-run primary English with in-tree `llms` backend -> `llms.txt` + `llms-full.txt` (raw Mermaid preserved).
  6. Validate primary-locale links.

## 5. Five-Level Test Pyramid, Evals, Fuzz & Benchmarks
- **Test pyramid** (`docs/book/src/contributing/testing.md`): Unit (`#[cfg(test)]`) -> Component (`tests/component/`) -> Integration (`tests/integration/`, real SQLite) -> System (`tests/system/`, `TraceLlmModelProvider`) -> Live (`tests/live/`, `#[ignore]`, `ZEROCLAW_TEST_*`).
- **Pre-push hook**: `.githooks/pre-push` runs `rust_quality_gate.sh`, `firmware_protocol_gate.sh`, tests, and `parallel_runtime_test_gate.sh`.
- **Anti-tautology evals (`evals/README.md`, `evals/regression/`)**: 8 CI-gated JSON fixtures (100% pass). Grades every case against an empty run and requires >=1 failure to kill vacuous assertions; forbids `response_contains` for round-trip checks.
- **Evidence folder**: `.pr-evidence/` stores SHA-256 translation receipts and visual user-boundary proof screenshots.
- **Benchmarks & Fuzz**: `benches/agent_benchmarks.rs` runs Criterion over `Agent`, dispatchers, and memory. `fuzz/` has 5 targets (only `fuzz/fuzz_targets/fuzz_command_validation.rs` hits real `SecurityPolicy`; other 4 hit raw `toml`/`serde_json`).
</meta-data>
