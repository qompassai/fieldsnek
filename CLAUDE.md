# CLAUDE.md — fieldsnek

`AGENTS.md` in this repository is the primary instruction file. Read it first and follow it; this file only adds Claude Code notes.

## What this repo is

Despite the repo name, the code here is OnTrack-rs: a field route optimizer (the README titles it "TDS Telecom Field Route Optimizer (Rust)"), the Rust implementation of OnTrack — same features, no Python runtime required. The Cargo workspace (version 0.2.0, edition 2021) has three members under `crates/`: `ontrack-core` (geocoding, distance matrix, TSP solver, exporter), `ontrack-desktop`, and `ontrack-mobile`. The README's crate table also describes a CLI (`ontrack`, commands `route`, `geocode`, `location`, `config`) and an egui GUI (`ontrack-gui`) — check the current crate layout against that table, as the names have moved.

The repo also carries the Android/packaging side: Gradle files (`build.gradle.kts`, `settings.gradle.kts`, `gradlew`), `fastlane/`, `fdroiddata/`, `playstore/`, a `Gemfile`, and `docs/` (including `PLAY_STORE.md`, `PRIVACY_POLICY.md`, `WEB.md`).

## Claude Code notes

- Build with Cargo: `cargo build --release` builds the workspace; the CLI runs as `./target/release/ontrack route stops.csv --open-maps` per the README. Toolchain is pinned by the `rust-toolchain` file.
- The Nix flake provides a dev environment with the Rust toolchain (rust-overlay, stable) plus clippy and rust-analyzer, and the Android targets/SDK — prefer it for Android work. Note the estate's known trap when building the Android app on primo: ring's C compiles can fail on an empty `SOURCE_DATE_EPOCH` arriving through the cargo-ndk/sccache chain; that is a host environment defect, not a tree defect.
- Company-name discipline: the README names the employer context, but keep the company name out of any guides or public surfaces you author unless the Owner says otherwise.
- Configuration comes from `.env` (see `.env.example`); never commit real credentials or API keys.
- Licence is Apache-2.0. Per `.ai/memory/current.md`, do not push code changes without the Owner's explicit direction.
