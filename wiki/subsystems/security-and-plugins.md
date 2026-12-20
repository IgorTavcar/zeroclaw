<!-- wiki-meta: repo=zeroclaw | commit=dff74b425 | built=2026-12-20 | dialect=ASD-STE100-condensed -->
# ZeroClaw - Security & WASM Plugin Deep Dive

Satellite page of [CORE.md](../CORE.md) and [SKELETON.md](../SKELETON.md).
Load when editing policies, sandboxes, egress guards, secrets, or WASI 0.2 plugins.

<core>
## 1. Pairing, Autonomy & Policy Enforcement
- **Pairing (`crates/zeroclaw-config/src/pairing.rs`)**:
  - Default `PairingCodePolicy`: 32-char case-sensitive alphanumeric (~190.6 bits entropy; range `6..=128`), Crockford Base32 (`Unambiguous`), or `Numeric`.
  - Uses rejection sampling (`(u32::MAX / n) * n`) to remove modulo bias.
  - Limits: `MAX_PAIR_ATTEMPTS = 5`, `PAIR_LOCKOUT_SECS = 300`, `PAIRING_CODE_TTL_MAX_SECS = 600`, `MAX_TRACKED_CLIENTS = 10_000`.
- **Autonomy & Delegation (`crates/zeroclaw-config/src/autonomy.rs`)**:
  - `AutonomyLevel::{ReadOnly, Supervised, Full}` (default `Supervised`).
  - `DelegationMode::{Forbidden, Allow}` (default `Forbidden`).
  - `ApprovalRoute` defaults to `OnNoApprover::Deny` (fail-closed, 120s timeout).
- **Path & Command Guard (`crates/zeroclaw-config/src/policy.rs`)**:
  - Rejects `\0`, `..`, `%2f..`, `..%2f`, `~user`, and symlink cycles.
  - Specificity-based deny-before-allow (`forbidden_overrides_allow`): `forbidden_paths` entry at least as specific as an allowed root overrides allow; broad defaults do not block deeper explicit operator roots.
  - Three directional tiers: `allowed_roots`, `allowed_roots_read_only`, `allowed_roots_write_only`.
  - `is_file_read_pattern_allowed` rejects non-UTF-8 paths fail-closed (`require_literal_separator: true`).
  - `PerSenderTracker` + RAII `ActionReservation` (shared across cloned subagent policies; uncommitted drop releases slot).
- **Emergency Stop (`crates/zeroclaw-security/src/security/estop.rs`)**:
  - Supports `KillAll`, `NetworkKill`, `DomainBlock`, `ToolFreeze`, atomic `0600` persistence, fail-closed load, optional `OtpValidator` resume.
  - Note: `zeroclaw estop` CLI command intentionally refuses to run (`.claude/skills/zeroclaw/SKILL.md`).

## 2. Five OS & Container Sandbox Backends
Anchor: `crates/zeroclaw-security/src/security/detect.rs`.
Linux auto-order: `Landlock -> Firejail -> Bubblewrap` (Docker is never auto-selected).

| Backend | Anchor | Hardening Mechanics |
|---|---|---|
| Landlock | `crates/zeroclaw-security/src/security/landlock.rs` | Mirrors 3 root tiers; omits `Execute` on `/tmp`; excludes `/etc/ssl/private` and `/etc/pki/tls/private`; `leaked_rights` overlap check; posture tests real ruleset build |
| Firejail | `crates/zeroclaw-security/src/security/firejail.rs` | Probes `--seccomp`, `--caps.drop=all`, `--noroot`; rejects escape args (`--profile`, `--ignore`, `--private`, `--allow-debuggers`, `--join*`, `--chroot`) |
| Bubblewrap | `crates/zeroclaw-security/src/security/bubblewrap.rs` | `--unshare-all --die-with-parent`, RO system binds, `--cap-drop CAP_SYS_ADMIN --cap-drop CAP_SYS_PTRACE`, preserves shell identity |
| Seatbelt (macOS) | `crates/zeroclaw-security/src/security/seatbelt.rs` | Hardcodes `/usr/bin/sandbox-exec`, resolves symlinks (max 64 hops), escapes SBPL strings, emits `(vnode-type SYMLINK)` rules, cleans `.sb` in `Drop` |
| Docker | `crates/zeroclaw-security/src/security/docker.rs` | `--rm --memory 512m --cpus 1.0 --network none`, `:ro` workspace bind |

## 3. Secrets, Leak Detection & Prompt Guard
- **Secret Store (`crates/zeroclaw-config/src/secrets.rs`)**:
  - ChaCha20-Poly1305 AEAD (`enc2:<hex(12B_nonce || ct || 16B_tag)>`), 256-bit key in `.secret_key` (`0600`), opened via `open_no_follow`, zeroized on stack (`key.fill(0)`).
  - `KeySource::with_key` verifies exactly-once callback execution. Supports `op://` (10s timeout) and HKDF blind-index subkeys (`KEYED_DIGEST_SUBKEY_INFO`).
- **Leak Detector (`crates/zeroclaw-security/src/security/leak_detector.rs`)**:
  - Scans full content (including inside `protected_spans`) for deterministic secrets (Stripe, OpenAI, Anthropic, Groq, Google, GitHub, Slack `xoxe.xoxb-`, AWS, PEM, JWT, DB URLs).
  - Applies `protected_spans` only to high-entropy heuristic (`ENTROPY_TOKEN_MIN_LEN = 24`) to prevent link/path false positives without hiding real tokens.
- **Prompt Guard (`crates/zeroclaw-security/src/security/prompt_guard.rs`)**:
  - Scores 6 attack categories (`system_override`, `role_confusion`, `tool_injection`, `secret_extraction`, `command_injection`, `jailbreak_attempts`).
  - Threshold: `max_score > (1.4 - sensitivity)`; modes: `Warn | Block | Sanitize`.

## 4. SSRF Guard & WASI 0.2 WASM Plugin Host
- **Unified SSRF Guard (`crates/zeroclaw-infra/src/net_guard.rs`)**:
  - Shared by `zeroclaw-tools`, `zeroclaw-channels`, `zeroclaw-plugins`.
  - Blocks IANA IPv4 special ranges (`0/8`, RFC 1918, loopback, link-local, CGNAT `100.64/10`, multicast, `>=240`). Defaults non-`2000::/3` IPv6 closed. Decodes embedded IPv4 from mapped, 6to4, `64:ff9b::/96`, and operator `Nat64Prefix`.
  - Unconditionally blocks cloud metadata (`169.254.0.0/16`, `100.100.100.200`, `168.63.129.16`, `fd00:ec2::/64`, `fd20:ce::254`, plus IPv6-embedded forms) even when private networks are opted in.
- **WASM Plugin Host (`crates/zeroclaw-plugins/`, `wit/v0/`)**:
  - 14 WIT v0 contracts (`wit/v0/*.wit`) gated behind `plugins-wit-v0`. Contracts remain unfrozen while `.frozen` is absent from `wit/v0/`.
  - Manifest signature (`crates/zeroclaw-plugins/src/signature.rs`): Ed25519 over canonical `toml_edit::DocumentMut` stripping only root `signature`/`publisher_key`, plus SHA-256 WASM digest pin.
  - Intent vs grant: `PluginManifest::egress` is attestation only; effective egress comes solely from operator `plugins.entries[].egress_hosts`. Grammar forbids `*`, ports, URLs, single-label wildcards (`*.com`), and wildcard-to-IP matches.
  - Pinned Happy Eyeballs (`crates/zeroclaw-plugins/src/egress.rs`, `crates/zeroclaw-plugins/src/wasi_http.rs`): Resolves policy live per call. Dials validated `SocketAddr`s with 250ms family-interleaved stagger (max 8 addrs, 4 in-flight, drop-safe) and hostname TLS verification. Returns masked `DENIED_MESSAGE` to guest; logs shell-quoted `zeroclaw config set` remedy to host.
  - Secrets & limits (`crates/zeroclaw-plugins/src/component_limits.rs`, `crates/zeroclaw-plugins/src/runtime.rs`): Strips `x-secret: true` fields into scoped WIT secrets import. Guests fetch secrets at use time. `PluginResourceLimiter` enforces non-refundable store memory ceilings and per-call fuel. `inject_host_args` strips spoofed `__config` and caller-alias args.
</core>
