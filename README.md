# LiteWall

LiteWall is a lightweight native Windows live-wallpaper manager written in Rust. The app uses Win32, Windows Imaging Component (WIC), and OpenGL 1.1; it does not bundle a browser runtime or a heavyweight UI framework.

## Features

- Import, preview, select, apply, and remove local PNG, JPG/JPEG, and BMP wallpapers.
- Native dark Settings window with a wallpaper library and image preview.
- Versioned settings saved atomically under `%LOCALAPPDATA%\LiteWall\settings.ini`.
- Adjustable 5–60 FPS cap (30 FPS by default).
- Optional pause while a maximized or full-screen foreground app covers the desktop.
- Optional, reversible per-user Windows startup entry.
- WIC decoding with image-dimension and memory limits; corrupt images fail safely.
- OpenGL textured wallpaper rendering, with the animated gradient as a fallback.
- Embedded multi-resolution app icon and three transparent PNG icon variants.
- Existing `--fps` and `--quit` commands retained; `--background` and `--settings` added.

## Run

Run `litewall.exe` to start the wallpaper and open Settings. Choose **Add wallpaper**, select an image, and apply the settings. Closing Settings keeps the wallpaper running. Launch LiteWall a second time to reopen Settings.

```powershell
.\litewall.exe                 # start wallpaper and open Settings
.\litewall.exe --background    # start without opening Settings
.\litewall.exe --settings      # open Settings in the running instance
.\litewall.exe --fps 24        # override FPS for this launch (5–60)
.\litewall.exe --quit          # stop the running wallpaper
```

Settings and wallpaper paths are restored on subsequent launches. With no custom wallpaper selected, LiteWall uses its built-in animated gradient.

## Build on Windows

Install stable Rust for the MSVC target and Visual Studio Build Tools with the Windows SDK resource compiler. From the repository root:

```powershell
Expand-Archive -LiteralPath litewall-source.zip -DestinationPath . -Force
cargo fmt --all --manifest-path litewall/Cargo.toml
cargo test --locked --release --manifest-path litewall/Cargo.toml
cargo clippy --locked --all-targets --release --manifest-path litewall/Cargo.toml -- -A clippy::approx_constant
cargo build --locked --release --manifest-path litewall/Cargo.toml
```

The executable is written to `litewall/target/release/litewall.exe`. The Windows GitHub Actions workflow runs tests, Clippy, and the optimized x64 build. A new release should be treated as verified only after that workflow passes.

## Settings and performance

Settings use a versioned file and an atomic replace operation. The selected image is decoded once and shared by the Settings preview and renderer. The render loop is timer-paced rather than busy-spinning, and the pause-when-covered option reduces rendering while another application obscures the desktop.

LiteWall currently targets the primary desktop surface. Video wallpapers, cloud sync, a marketplace, accounts, and per-monitor selection are outside the current scope. See [PERFORMANCE.md](PERFORMANCE.md) for a repeatable hardware measurement procedure.

## Source and design

The authoritative Rust source and WIC test fixtures are distributed in [litewall-source.zip](./litewall-source.zip). It expands to the `litewall/` project directory.

- [Native upgrade design](docs/superpowers/specs/2026-12-10-litewall-native-upgrade-design.md)
- [Native upgrade implementation plan](docs/superpowers/plans/2026-12-10-litewall-native-upgrade.md)

## Links

- [GitHub Releases](https://github.com/dokja980/litewall-windows/releases)
- [Windows CI builds](https://github.com/dokja980/litewall-windows/actions)
- [Security policy](SECURITY.md)
