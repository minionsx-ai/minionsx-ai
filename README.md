<p align="center">
  <img src="assets/profile-banner.svg" alt="Hi, I'm Link — Software &amp; Infrastructure Engineer. Rust systems and tooling, cloud infrastructure, and applied AI." width="1200">
</p>

**I build systems and developer tools that are repeatable to build, safe to operate, and straightforward to verify.**

My work spans Rust systems & developer tooling, cloud and blockchain infrastructure, and applied AI workflows — from native desktop tools and musl build environments to multi-agent delivery pipelines and deterministic telemetry engines.

<p>
  <a href="#public-work"><img src="assets/chip-public.svg" alt="Public work" height="28"></a>&nbsp;
  <a href="#applied-ai--private-systems"><img src="assets/chip-ai.svg" alt="Applied AI &amp; private systems" height="28"></a>&nbsp;
  <a href="#work-with-me"><img src="assets/chip-work.svg" alt="Work with me" height="28"></a>&nbsp;
  <a href="mailto:link@messagebox.link"><img src="assets/chip-email.svg" alt="link@messagebox.link" height="28"></a>
</p>

## Public work

### <img src="assets/icon-binnacle.svg" alt="" width="20" height="20"> [Binnacle](https://github.com/binnacle-app/Binnacle) — Local-first native desktop workbench for Cloudflare D1, R2, and KV

A macOS desktop client built in Rust with GPUI for inspecting D1 tables, running SQL queries, browsing R2 buckets, and editing KV keys locally with your own Cloudflare API token — without a hosted control plane or browser tab maze.

<p>
  <img src="assets/badge-rust.svg" alt="Rust" height="24">
  <img src="assets/badge-gpui.svg" alt="GPUI" height="24">
  <img src="assets/badge-cf-storage.svg" alt="Cloudflare D1 / R2 / KV" height="24">
  <img src="assets/badge-macos.svg" alt="macOS" height="24">
</p>

[Source & demo](https://github.com/binnacle-app/Binnacle) · [Releases](https://github.com/binnacle-app/Binnacle/releases)

### <img src="assets/icon-statix.svg" alt="" width="20" height="20"> [Statix](https://github.com/minionsx-ai/Statix) — Static musl Rust builds with native C/C++ dependencies

Packages a source-built musl GCC toolchain, CMake, LLVM/`libclang`, and static libraries (`OpenSSL`, `RocksDB`, `PostgreSQL/libpq`, `SQLite`, `librdkafka`) into a reproducible Docker builder for `x86_64-unknown-linux-musl`. Includes a smoke-tested `v0.1.0` GHCR image, a runtime-passed native-dependency matrix, and an Alpine-verified static-PIE `snarkOS v4.6.3` stress test.

<p>
  <img src="assets/badge-rust.svg" alt="Rust" height="24">
  <img src="assets/badge-docker.svg" alt="Docker" height="24">
  <img src="assets/badge-musl.svg" alt="musl" height="24">
  <img src="assets/badge-cmake.svg" alt="CMake" height="24">
  <img src="assets/badge-llvm.svg" alt="LLVM / libclang" height="24">
</p>

[Source & quick start](https://github.com/minionsx-ai/Statix) · [Validation report](https://github.com/minionsx-ai/Statix/blob/main/docs/VALIDATION.md) · [Project page](https://minionsx-ai.github.io/Statix/)

### <img src="assets/icon-chatsieve.svg" alt="" width="20" height="20"> [ChatSieve](https://github.com/minionsx-ai/ChatSieve) — Self-hosted Telegram moderation with operator control

Runs on Cloudflare Workers: deterministic rules handle clear spam cheaply, escalating only gray-area messages to Workers AI (or any OpenAI-compatible endpoint) with automatic rules-only fallback. Ships `dry_run`-first rollout, `/explain` routing inspection, hash-by-default D1 audit logs, an operator dashboard, and a labeled-dataset evaluation harness (`npm run eval`).

<p>
  <img src="assets/badge-typescript.svg" alt="TypeScript" height="24">
  <img src="assets/badge-cf-workers.svg" alt="Cloudflare Workers" height="24">
  <img src="assets/badge-workers-ai.svg" alt="Workers AI" height="24">
  <img src="assets/badge-d1.svg" alt="D1" height="24">
</p>

[Source & setup](https://github.com/minionsx-ai/ChatSieve) · [Architecture](https://github.com/minionsx-ai/ChatSieve/blob/main/docs/ARCHITECTURE.md) · [Self-hosting](https://github.com/minionsx-ai/ChatSieve/blob/main/docs/SELF_HOSTING.md) · [Evaluation](https://github.com/minionsx-ai/ChatSieve/blob/main/eval/README.md)

### <img src="assets/icon-collider.svg" alt="" width="20" height="20"> [Satoshi Collider](https://notyet.messagebox.link/en/) — Browser secp256k1 benchmark in Rust/WASM (95× speedup)

Interactive cryptography visualizer comparing naive scalar multiplication (`6.2k keys/s`), JS incremental point addition with Montgomery batch inversion (`190k keys/s`, 30.5×), and Rust `k256` compiled to `wasm32` (`592k keys/s`, 95×), deployed on Cloudflare Workers + Durable Objects.

<p>
  <img src="assets/badge-rust.svg" alt="Rust" height="24">
  <img src="assets/badge-wasm.svg" alt="WebAssembly" height="24">
  <img src="assets/badge-k256.svg" alt="k256" height="24">
  <img src="assets/badge-workers-do.svg" alt="Workers + Durable Objects" height="24">
</p>

[Live demo (EN)](https://notyet.messagebox.link/en/) · [中文版](https://notyet.messagebox.link/)

## Applied AI & private systems

Alongside public repositories, much of my recent engineering work runs in private production and internal systems:

### <img src="assets/icon-agents.svg" alt="" width="20" height="20"> Multi-agent software delivery runner &nbsp;<img src="assets/tag-private-ai.svg" alt="Private · Applied AI" height="20">

Autonomous delivery orchestrator that runs coding and verification tasks inside isolated `git worktree` sandboxes with quota-aware scheduling, automated check gates, and **independent review passes** — turning AI-assisted development into auditable, verifiable software delivery instead of unchecked prompt output.

<p>
  <img src="assets/badge-typescript.svg" alt="TypeScript" height="24">
  <img src="assets/badge-worktrees.svg" alt="Git Worktrees" height="24">
  <img src="assets/badge-agents.svg" alt="Agent Orchestration" height="24">
  <img src="assets/badge-review.svg" alt="Independent Review" height="24">
</p>

### <img src="assets/icon-intel.svg" alt="" width="20" height="20"> Internet infrastructure intelligence engine &nbsp;<img src="assets/tag-private-systems.svg" alt="Private · Systems &amp; Data" height="20">

Deterministic Rust collection and scoring pipeline paired with Cloudflare Workers queue/storage workers and browser technology fingerprinting. Maps and scores DNS, CDN, TLS, email security, and RPC infrastructure beneath digital platforms (starting with crypto DEX benchmarks), emitting hashed, replayable stage reports.

<p>
  <img src="assets/badge-rust.svg" alt="Rust" height="24">
  <img src="assets/badge-cf-workers.svg" alt="Cloudflare Workers" height="24">
  <img src="assets/badge-sqlite-d1.svg" alt="SQLite / D1" height="24">
  <img src="assets/badge-scoring.svg" alt="Deterministic Scoring" height="24">
</p>

## How I work

<p><img src="assets/icon-failure.svg" alt="" width="16" height="16">&nbsp; <strong>Start with the failure mode.</strong> Pin down where builds, workflows, or operations actually break before adding abstraction.</p>

<p><img src="assets/icon-check.svg" alt="" width="16" height="16">&nbsp; <strong>Make the result checkable.</strong> Favor reproducible environments, labeled evaluation sets, hashed stage reports, and independent review gates.</p>

<p><img src="assets/icon-control.svg" alt="" width="16" height="16">&nbsp; <strong>Keep operators in control.</strong> Ship dry-run paths, inspectable decisions, and safe fallbacks before turning on enforcement.</p>

## Work with me

I'm open to **full-time engineering roles** as well as **technical collaboration and advisory work**:

- **Backend & infrastructure** — operational services, telemetry/blockchain tooling, and reliable build/release pipelines.
- **Rust & developer tooling** — native desktop/CLI apps, musl build environments, WASM performance, and reproducible workflows.
- **Applied AI engineering** — multi-agent orchestration, evaluation harnesses, independent review gates, and operator-controlled pipelines.

Whether you're hiring for a team or working through a build, infrastructure, or AI-automation problem, send a short note with context on the scope and constraints: **[link@messagebox.link](mailto:link@messagebox.link)**.

For project questions or contributions, open an issue in [Binnacle](https://github.com/binnacle-app/Binnacle/issues), [Statix](https://github.com/minionsx-ai/Statix/issues), or [ChatSieve](https://github.com/minionsx-ai/ChatSieve/issues).

---

Earlier work includes [Wall-Echain](https://github.com/messagebox-link/Wall-Echain) (published on crates.io, a Rust Ethereum JSON-RPC client). Historical repositories remain at [messagebox-link](https://github.com/messagebox-link); this account is my home for current work.
