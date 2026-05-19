# Rust Starter — Learn by Doing

A pre-configured Rust environment for the [Learn by Doing](https://learnbydoing.io) Rust course. Spins up in ~30 seconds on GitHub Codespaces — no local toolchain setup required.

## Quick start (Codespaces)

1. Open a Rust lesson on Learn by Doing.
2. Click **Open in Codespaces** in the lesson's environment bar.
3. Wait for the container to build (~30s first time, cached after).
4. Edit `src/main.rs` as the lesson guides you.
5. **Run your code** — pick whichever you like:
   - `Ctrl+Shift+B` (Mac: `Cmd+Shift+B`) → builds and runs (default build task).
   - `F5` → builds and runs with the debugger attached (set breakpoints in the gutter).
   - `cargo run` in the integrated terminal.

## What's in the box

- **Rust stable** on Debian (`mcr.microsoft.com/devcontainers/rust:latest` image) — `rustc`, `cargo`, `rustfmt`, `clippy` all pre-installed.
- **rust-analyzer** — language server for autocomplete, inline errors, and refactoring.
- **CodeLLDB** — LLDB-based debugger that handles breakpoints, watch expressions, and step-through.
- **Even Better TOML** — syntax highlighting for `Cargo.toml`.
- **GitHub CLI** pre-installed for pushing your work to a fork.
- A minimal binary crate named `playground` — start in `src/main.rs`.

`edition = "2021"` keeps things stable while you learn. Bump to `"2024"` later when you want the newer language features.

## Working locally instead

- **macOS / Linux:** install via [rustup.rs](https://rustup.rs/) — one shell command.
- **Windows:** install [Rustup for Windows](https://rustup.rs/), or use WSL2 + the Linux instructions.

Then `cargo run` in the project root.

## Using this as a template

This repo is published as a GitHub Template. To make your own copy:

1. Click **Use this template** at the top of the repo page.
2. Give your copy a name and create it.
3. Open the new repo in Codespaces (or clone locally).

The `codespaces.new` link on Learn by Doing handles step 1 and 2 automatically — it provisions a fresh Codespace from this template every time.
