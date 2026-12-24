# Screen & Trajectory Recording Skill (`scripts/pc.cjs` -> `cua-driver v0.84.0`)

Record only when explicitly requested by the user. `cua-control-server` maintains a persistent MCP connection in `CuaDriverAdapter`, which keeps recording state cohesive across `scripts/pc.cjs` calls (including packed `computer` actions when started without a separate `session` label).

*(Note: `install_ffmpeg`, `replay_trajectory`, and `Computer History` were removed in `cua-driver v0.82.0`.)*

## Lifecycle

You can use either the packed `recording` wrapper (`node scripts/pc.cjs recording <action> --json '{...}'`) or the direct commands below:

1. Check current recorder state:
   `node scripts/pc.cjs get_recording_state`
2. Start recording (choose an unused directory; set `--video` explicitly when video is wanted):
   `node scripts/pc.cjs start_recording "<abs_output_dir>" [--video] [--session <label>]`
   - JSON form for extra fields (e.g. `state_timeout_ms`, `include_accessibility_tree: false`, `fps`):
     `node scripts/pc.cjs recording start_recording --json '{"output_dir":"...","record_video":true}'`
3. Verify `video_active` and `last_error` right after starting:
   `node scripts/pc.cjs get_recording_state`
   - If `record_video` was requested, `video_active: true` confirms video recording started; per-turn capture alone does not prove video recording succeeded.
4. Execute the requested workflow via `scripts/pc.cjs`.
5. Stop and inspect artifacts (before ending the session/connection):
   `node scripts/pc.cjs stop_recording`
   `node scripts/pc.cjs get_recording_state`

## Verification Before Claiming Success

- Do not assume success from status `"ok"` alone.
- Inspect `session.json`, `last_video_path`, and output turn folders (`turn-NNNNN/` containing `before_state.json`, `after_state.json`, `before.png`, `after.png`, `evidence.json`, `action.json`, and `click.png` / `click_source.png` for clicks).
- Confirm the output video/files exist via `read_file` (images and `.mp4`/`.webm` video files up to `30 MB` transfer automatically into `/latest_pc_media.<ext>` so you can inspect them directly with `view_file`).

## Platform Notes

- **Windows**: Video uses host `ffmpeg` (`gdigrab`) inside the interactive desktop session. Install `ffmpeg` directly on the host OS if missing (`winget install Gyan.FFmpeg` or similar).
- **macOS**: Video uses `ScreenCaptureKit` / `SCRecordingOutput` (macOS 15+) under the driver's Screen Recording grant.
- **Linux**: X11 uses host `ffmpeg` (`x11grab`); Wayland routes by compositor (`wf-recorder`, Shell helper, or `xdg-desktop-portal` + PipeWire).

## Repeating a Sequence

- Use the recording folder as evidence, then re-observe the live window (`apps` + `computer`, or `list_windows` + `get_window_state`) and execute fresh steps via `computer` or `run_steps`. Never replay stale coordinates or tokens blindly.
