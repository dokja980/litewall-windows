# LiteWall Performance Validation

LiteWall is intended to remain lightweight while displaying a live wallpaper. Performance claims must be based on repeatable measurements on real Windows hardware, not estimates from CI virtual machines.

## Required scenarios

Record CPU usage, process memory (working set/private bytes), GPU engine activity, and observed frame rate for each scenario:

1. App running at the default 30 FPS with the wallpaper visible.
2. App running at the minimum supported 5 FPS.
3. App running at the maximum supported 60 FPS.
4. A maximized foreground application covers the wallpaper.
5. The desktop is idle for at least five minutes.
6. Start and stop the app repeatedly; check for leaked processes or steadily increasing memory.

## Measurement procedure

- Use Windows Task Manager (Details and Performance tabs) and Performance Monitor.
- Record Windows version, CPU, GPU, display resolution, power mode, LiteWall version, and test duration.
- Repeat each scenario three times after a short warm-up.
- Compare the median values; keep raw observations with the report.
- Test on physical hardware. Hosted CI runners are suitable for correctness/build checks, not representative GPU or idle-power benchmarks.

## Performance rules

- Keep the existing 5–60 FPS limit.
- Avoid busy-wait loops; use a waitable/timer-driven render schedule.
- Stop or substantially reduce rendering when the wallpaper is obscured.
- Decode and upload an image only when the selected wallpaper changes.
- Keep image decoding and settings UI work off the render loop.
- Treat any performance regression as unverified until measured on Windows hardware.

No benchmark numbers are published here yet. Add measurements only after running the scenarios above on identified hardware.
