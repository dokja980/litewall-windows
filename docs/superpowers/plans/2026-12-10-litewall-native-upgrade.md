# Litewall Native Upgrade Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Upgrade Litewall into a lightweight native Windows wallpaper app with a settings UI, custom still-image library, performance controls, branded icons, and a verified Windows release.

**Architecture:** Preserve the existing Rust 2021 + Win32 + OpenGL 1.1 renderer. Add a native settings window, WIC-based image decoding, a small persisted settings model, and a narrow message/state boundary between UI and wallpaper rendering.

**Tech Stack:** Rust 2021, Win32 APIs, OpenGL 1.1, Windows Imaging Component (WIC), GitHub Actions on Windows.

**Spec:** `docs/superpowers/specs/2026-12-10-litewall-native-upgrade-design.md`

## Global Constraints
- Keep Rust 2021 and native Win32/OpenGL 1.1.
- Prefer WIC; do not add a browser runtime.
- Preserve `--fps` and `--quit`.
- Do not commit build output or executables.
- Verify Windows-specific behavior on a Windows runner.

## Review Focus
- Missing or deleted image paths at startup must not crash the app; test config restoration with missing files.
- Corrupt, unsupported, and very large image files must fail safely; test decoder errors and dimension/size limits.
- Paths containing spaces and non-ASCII characters must import and persist correctly; test Unicode paths.
- Closing the settings window must not terminate the wallpaper unless the user explicitly quits; test window lifecycle behavior.
- Hidden/covered rendering and low FPS must not spin a busy loop; test scheduler/state transitions and inspect CPU behavior on Windows.

---

### Task 1: Establish testable settings and wallpaper models

**Files:**
- Inspect and modify: `litewall/src/main.rs`
- Create as justified by source layout: `litewall/src/config.rs`, `litewall/src/wallpaper.rs`
- Create tests in the module files or `litewall/tests/`

**Interfaces:**
- Produce `AppSettings` with `fps: u32`, `pause_when_covered: bool`, `launch_at_startup: bool`, `selected_wallpaper: Option<PathBuf>`, and `wallpapers: Vec<PathBuf>`.
- Produce validation helpers for FPS (5–60) and supported extensions (png, jpg, jpeg, bmp).

- [ ] Write tests for default settings, FPS bounds, supported extensions, and missing selected wallpaper.
- [ ] Run `cargo test --manifest-path litewall/Cargo.toml`; confirm the new behavior tests fail for the expected missing API.
- [ ] Implement the settings model and pure validation helpers with minimal dependencies.
- [ ] Run the focused tests, then the complete Cargo test suite.
- [ ] Commit the settings-model change.

### Task 2: Persist settings safely

**Files:**
- Modify: `litewall/src/config.rs`
- Modify: `litewall/Cargo.toml` only if a serialization dependency is justified.

**Interfaces:**
- Provide `load_settings() -> Result<AppSettings, ConfigError>`.
- Provide `save_settings(settings: &AppSettings) -> Result<(), ConfigError>`.
- Store versioned configuration under the current user's local application data directory.

- [ ] Write tests for round-trip persistence, absent config, malformed config, and missing image paths.
- [ ] Run the focused tests and confirm expected failures.
- [ ] Implement atomic save (temporary file then replace) and tolerant load with safe defaults.
- [ ] Run focused tests and the full Cargo test suite.
- [ ] Commit the persistence change.

### Task 3: Decode and render custom wallpapers

**Files:**
- Create: `litewall/src/image_loader.rs`
- Modify: `litewall/src/main.rs` and renderer module(s) identified during implementation.

**Interfaces:**
- Provide `load_wallpaper(path: &Path) -> Result<DecodedImage, ImageLoadError>`.
- `DecodedImage` contains width, height, and renderer-ready pixel data.
- Use WIC on Windows; validate dimensions and overflow before allocation.

- [ ] Write tests for supported extensions, invalid dimensions, and error mapping; add Windows integration tests for WIC decoding of fixture PNG/JPEG/BMP files.
- [ ] Run tests and confirm the new decoder behavior is absent.
- [ ] Implement WIC decoding and texture replacement only when the selected image changes.
- [ ] Run all portable tests and Windows integration tests on a Windows runner.
- [ ] Commit custom image decoding/rendering.

### Task 4: Add the native settings window and wallpaper library

**Files:**
- Create: `litewall/src/settings_window.rs`
- Modify: `litewall/src/main.rs`, config and wallpaper modules.

**Interfaces:**
- Provide a settings-window entry point that exposes import, select, apply, remove, FPS, pause-when-covered, and startup settings.
- Communicate changes to the renderer without blocking its render loop.

- [ ] Define and test pure state transitions for import/select/apply/remove and settings updates.
- [ ] Verify those tests fail before implementation.
- [ ] Implement a dark violet-blue native Win32 settings window with file picker, preview area, wallpaper list, and controls.
- [ ] Verify window lifecycle, Unicode paths, and renderer communication on Windows.
- [ ] Commit the settings UI.

### Task 5: Implement performance and startup behavior

**Files:**
- Modify: renderer scheduling and settings modules; add a focused Windows startup helper module if needed.

**Interfaces:**
- FPS setting is clamped to 5–60.
- Pause-when-covered stops unnecessary rendering while preserving responsiveness.
- Startup setting enables/disables per-user launch and can be reversed.

- [ ] Add tests for FPS clamping and visibility/scheduler state transitions.
- [ ] Verify tests fail for missing behavior.
- [ ] Implement throttled rendering and reversible per-user startup registration.
- [ ] Verify CLI `--fps` overrides and `--quit` still work on Windows.
- [ ] Commit performance/startup behavior.

### Task 6: Add application branding

**Files:**
- Create: `assets/icons/litewall-full-color.png`
- Create: `assets/icons/litewall-monochrome-white.png`
- Create: `assets/icons/litewall-monochrome-dark.png`
- Create: `assets/litewall.ico`
- Create: `litewall/litewall.rc`, `litewall/build.rs` (or equivalent resource integration)
- Modify: `litewall/Cargo.toml`

- [ ] Verify each PNG has an alpha channel and transparent background at intended sizes.
- [ ] Generate a multi-resolution ICO from the full-color icon and embed it as the executable icon.
- [ ] Build on Windows and inspect executable metadata/icon.
- [ ] Commit branding assets and resource integration.

### Task 7: CI, documentation, and release

**Files:**
- Modify: `.github/workflows/build.yml`
- Modify: `README.md`
- Replace or retire the nested source ZIP as appropriate once the source tree is authoritative.

- [ ] Update CI to build and test on `windows-latest`, upload the x64 executable, and attach it to version tags.
- [ ] Update README with supported formats, importing, settings, performance behavior, install/use instructions, and limitations.
- [ ] Run `cargo fmt --check`, `cargo test`, and `cargo build --release` on the Windows runner.
- [ ] Verify the uploaded artifact and tagged release asset are present and non-empty.
- [ ] Commit documentation and workflow changes; publish a versioned release only after successful Windows verification.

## Self-review coverage
- All design goals map to Tasks 1–7.
- Missing/corrupt/oversized images map to Tasks 1–3 and Review Focus.
- Unicode paths and window lifecycle map to Tasks 2 and 4.
- Hidden rendering efficiency maps to Tasks 3 and 5.
- Windows-only APIs and packaging are explicitly verified on `windows-latest`.
