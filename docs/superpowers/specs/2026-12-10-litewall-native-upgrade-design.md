# Litewall Native Upgrade Design

## Intent
Upgrade Litewall into a usable, lightweight Windows live-wallpaper application while preserving its existing Rust, Win32, and OpenGL 1.1 foundation.

## Goals
- Provide a modern dark violet-blue settings window.
- Import, preview, apply, and remove local wallpaper images.
- Support PNG, JPG/JPEG, and BMP through Windows Imaging Component (WIC).
- Persist the wallpaper library and selected wallpaper path across launches.
- Provide FPS, pause-when-covered, and startup controls.
- Retain low idle CPU usage by pausing or throttling rendering when the wallpaper is not visible.
- Add full-color, monochrome-white, and monochrome-dark transparent PNG icons plus a multi-resolution Windows ICO.
- Build and publish a Windows x64 executable through GitHub Actions.

## Non-goals
- No browser-based UI, Electron, Tauri, or bundled web runtime.
- No cloud wallpaper sync, accounts, wallpaper marketplace, video wallpapers, or multi-monitor management in this iteration.
- No replacement of the existing OpenGL renderer unless implementation evidence requires it.

## Constraints
- Keep Rust 2021 and native Win32/OpenGL 1.1.
- Prefer Windows-native image decoding via WIC to avoid a large image-decoding dependency.
- Preserve existing CLI behavior: `--fps` and `--quit`.
- Do not commit generated executables or build output.
- All Windows builds must be verified on a Windows GitHub Actions runner; a non-Windows source inspection is not a Windows build.

## Approaches
1. **Native Win32 + WIC (selected):** Keeps the application lightweight and aligned with its current architecture. UI and native interop require more careful Rust code, but no browser runtime is added.
2. **Tauri/WebView:** Makes a polished settings UI easier, but adds a web runtime and a larger packaging footprint that conflicts with Litewall's lightweight goal.
3. **Full renderer rewrite:** Offers flexibility but adds risk without being necessary for custom still-image wallpapers.

## Proposed design
Use a native settings window separate from the wallpaper surface. Keep wallpaper rendering on its existing thread/window model, and communicate settings changes through a small shared state/message boundary. Decode selected images through WIC, convert pixels to a renderer-compatible format, and upload/update the OpenGL texture only when the selected image changes. Persist settings in a small versioned configuration file under the user's local application data directory. Validate file paths and report missing or unsupported images without crashing.

The settings UI will expose a wallpaper library, import action, preview, apply/remove actions, FPS control, pause-when-covered toggle, and startup toggle. The startup option should use a per-user Windows startup mechanism and be reversible. The application icon will be embedded in the executable and supplied as separate transparent PNG variants.

## Acceptance criteria
- Existing animated wallpaper and CLI options continue to work.
- Supported local images can be imported, previewed, selected, applied, removed, and restored after restart.
- Invalid, missing, or unsupported files produce a useful error and do not crash the app.
- Rendering respects FPS and visibility settings and avoids unnecessary work while hidden.
- The three PNG icon variants have transparent backgrounds and matching visual identity; the ICO includes multiple standard sizes.
- GitHub Actions produces a Windows x64 executable, and a tagged release attaches it.
- README documents installation, controls, supported formats, settings storage, and known limitations.
