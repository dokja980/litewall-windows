# Litewall

Litewall is a lightweight Windows live wallpaper experiment written in Rust using raw Win32 APIs and OpenGL 1.1.

> **Project status:** The current source archive contains the existing animated wallpaper renderer. A native settings window, custom image wallpaper library, and related controls are planned in the upgrade design; they are not part of the current executable yet.

## Current capabilities

- Animated gradient wallpaper with floating light effects.
- Adjustable frame rate from 5 to 60 FPS (default: 30).
- Pauses rendering when the wallpaper is covered or the desktop is maximized.
- Command-line controls for frame rate and stopping the running instance.

## Run

Download `litewall.exe` from the [latest GitHub Release](https://github.com/dokja980/litewall-windows/releases).

The current command-line options are:

```text
litewall.exe           Start the wallpaper
litewall.exe --fps 24  Set the frame rate (5–60; default 30)
litewall.exe --quit    Stop the running instance
```

## Build on GitHub

The **build** workflow runs on pushes to `main`, version tags (`v*`), pull requests, and manual dispatch. It caches Rust build artifacts between runs to reduce repeat build time. It:

1. Extracts `litewall-source.zip` on a Windows runner.
2. Runs `cargo test --release`.
3. Builds the optimized Windows executable.
4. Uploads `litewall.exe` as the `litewall-windows-x64` artifact.
5. Attaches the executable to a GitHub Release when the workflow is triggered by a version tag.

To download a non-release build, open the repository's [Actions page](https://github.com/dokja980/litewall-windows/actions), select a successful **build** run, and download its `litewall-windows-x64` artifact. Workflow artifacts are temporary and expire after 14 days.

## Build locally on Windows

1. Install the [stable Rust toolchain](https://www.rust-lang.org/tools/install).
2. Extract `litewall-source.zip` in the repository root. It should create the `litewall/` directory.
3. Open PowerShell in the repository root and run:

```powershell
cargo test --release --manifest-path litewall/Cargo.toml
cargo build --release --manifest-path litewall/Cargo.toml
```

The executable is written to `litewall/target/release/litewall.exe`.

## Source layout

The complete Rust project is currently distributed in [litewall-source.zip](./litewall-source.zip). It contains the `litewall/` project folder, Cargo files, source code, and project configuration.

## Upgrade roadmap

The approved native-upgrade design and implementation plan are tracked here:

- [Native upgrade design](docs/superpowers/specs/2026-12-10-litewall-native-upgrade-design.md)
- [Native upgrade implementation plan](docs/superpowers/plans/2026-12-10-litewall-native-upgrade.md)

The planned upgrade keeps the lightweight Rust/Win32 architecture and adds a native settings interface, custom image wallpapers, persistent settings, startup controls, and application branding. These roadmap items should be considered planned until implemented and verified in a Windows build.

## Releases

Published versions are listed on the [GitHub Releases page](https://github.com/dokja980/litewall-windows/releases). To publish a version, create a release with a version tag such as `v1.0.0`; the Windows workflow will build the executable and attach it to that release.
