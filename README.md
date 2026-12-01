# Litewall

Windows live wallpaper written in Rust with raw Win32 APIs and OpenGL 1.1.

## Source

The complete source project is provided in [litewall-source.zip](./litewall-source.zip). It contains the `litewall/` project folder, Cargo files, source code, and project configuration.

## Build on GitHub

The **build** workflow runs on pushes to `main`, version tags (`v*`), or manual dispatch. It extracts the source archive and builds on a Windows runner.

To get the executable:
1. Open the repository's **Actions** tab.
2. Open the latest successful **build** run.
3. Download the `litewall-windows-x64` artifact, which contains `litewall.exe`.

## Build locally on Windows

Install the stable Rust toolchain and run:

```powershell
cargo build --release --manifest-path litewall/Cargo.toml
```

The executable is written to `litewall/target/release/litewall.exe`.

## Usage

```text
litewall.exe           Start the wallpaper
litewall.exe --fps 24  Set the frame rate (5–60; default 30)
litewall.exe --quit    Stop the running instance
```

Known limitations and implementation details are documented in the source archive's README.
