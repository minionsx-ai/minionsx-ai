<p align="center">
  <img src="assets/profile-banner.svg" alt="Hi, I'm Link — Software &amp; Infrastructure Engineer. Developer tools, infrastructure, and applied AI." width="1200">
</p>

**I build tools that make complex systems easier to build, operate, and verify.**

My work spans native Rust build environments, blockchain tooling, and AI-assisted automation. I'm interested in the practical details that make software useful: repeatable builds, clear failure modes, and controls that let people understand what the system is doing.

[Explore my projects](#selected-work) · [My engineering approach](#how-i-work) · [Earlier work](https://github.com/messagebox-link)

## Selected work

### [Statix](https://github.com/minionsx-ai/Statix) — Untangling native Rust builds

Shipping a static Rust binary gets harder when C/C++ libraries enter the picture. Statix brings a musl toolchain and native dependencies into a repeatable Docker build environment.

- **Engineering focus:** toolchain consistency, static linking, and runtime verification.
- **Evidence:** published validation notes and a v0.1.0 source release. Currently early public tooling.

`Rust` `Docker` `musl` `C/C++ toolchains`

[Source & quick start](https://github.com/minionsx-ai/Statix) · [Validation](https://github.com/minionsx-ai/Statix/blob/main/docs/VALIDATION.md)

### [ChatSieve](https://github.com/minionsx-ai/ChatSieve) — Moderation with operator control

Community moderation needs both automation and oversight. ChatSieve combines deterministic rules with AI-assisted review in a self-hosted Telegram bot, with dry-run mode and optional audit logs.

- **Engineering focus:** selective AI use, inspectable decisions, and operator-controlled enforcement.
- **Evidence:** public source, architecture, and deployment guides. Currently an early MVP.

`TypeScript` `Cloudflare Workers` `Workers AI` `D1`

[Source & setup](https://github.com/minionsx-ai/ChatSieve) · [Architecture](https://github.com/minionsx-ai/ChatSieve/blob/main/docs/ARCHITECTURE.md) · [Self-hosting](https://github.com/minionsx-ai/ChatSieve/blob/main/docs/SELF_HOSTING.md)

## How I work

**Start with the failure mode.** Understand where builds, workflows, or operations become fragile.

**Make the result checkable.** Use repeatable environments, validation fixtures, and observable decisions.

**Keep operators in control.** Make automation understandable and give people a way to inspect it before enabling enforcement.

I'm also exploring **agent orchestration and independent review**: how to turn AI-assisted development into software delivery with verifiable results.

## Let's build something useful

I'm interested in **engineering roles, technical partnerships, and open-source collaboration** around developer tools, infrastructure, and practical AI automation.

**Have a build, infrastructure, or automation problem to work through?** Tell me about the workflow, constraints, and what a useful result would look like: **[link@messagebox.link](mailto:link@messagebox.link)**.

For project questions or contributions, start with an issue in [Statix](https://github.com/minionsx-ai/Statix/issues) or [ChatSieve](https://github.com/minionsx-ai/ChatSieve/issues).

---

Earlier work: [Wall-Echain](https://github.com/messagebox-link/Wall-Echain), a Rust library for Ethereum JSON-RPC queries. Historical projects remain at [messagebox-link](https://github.com/messagebox-link); this account is my main home for current work.
