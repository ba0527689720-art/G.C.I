# Windows Specifics (`scripts/pc.cjs` -> `cua-driver v0.84.0`)

Use alongside [AGENTS.md](../AGENTS.md) and [WORKFLOW.md](WORKFLOW.md) when controlling a Windows host.

## 1. Live WGC Capture & Background Delivery (`delivery_mode`)

- In packed `apps` + `computer` mode, `cua-driver` uses **Windows Graphics Capture (WGC)** to stream live window changes with non-blocking cursor motion.
- All pointer/keyboard window actions (`click`, `double_click`, `right_click`, `drag`, `scroll`, `press_key`, `hotkey`, `type_text`) accept `delivery_mode`:
  - `"background"` (DEFAULT): Never fronts or raises the target window (`cua-driver` uses UIA hit-testing/Invoke, coordinate-injected pen/touch on visible targets, and PostMessage for Win32). Keep this as default so the user can keep working uninterrupted.
  - `"foreground"`: SendInput with brief `SetForegroundWindow` + restore. Use `--foreground` ONLY when a background route refuses (`background_unavailable`) or a surface (occluded windows, Chromium DOM mouse/key combos, GTK buttons, WPF drag, terminals, canvas) requires real foreground input and visible control is authorized.
- If a background pixel click refuses with `background_unavailable`, first check `get_window_state` / `computer` for a semantic control (`element_token`, `set_value`, `invoke_menu`) before falling back to foreground.
- In `v0.81.1+`, background `double_click` followups work properly even when `WS_EX_NOACTIVATE` keeps the previous foreground window active; in `v0.84.0+`, background `set_value` on occluded Chromium windows is safeguarded. However, `apps --launch` and `launch_app` without `start_minimized: true` still open a restored window visibly on top of the screen (especially UWP/packaged apps via Windows Activation Broker). For truly silent background launch, always pass `start_minimized: true` (`node scripts/pc.cjs launch_app "<name>"` sets it by default); if Windows does not hold the foreground lock, `cua-driver` cleanly refuses with `background_unavailable` instead of popping over the user's window.

## 2. UIA, Window Pixels, UWP/Store Apps (`app_pid`) & Elevation

- On Windows, `computer` and `get_window_state` read Win32/UIA trees. Prefer `row`/`name` (in `computer`) or `element_token` (`<snapshot_id>:N`) over raw coordinates.
- **Pixel coordinates**: When semantics cannot reach a control, read `x, y` pixels directly off a fresh `computer`, `get_window_state`, or `zoom` capture and target that exact window (`target: {"kind":"window","pid":...,"window_id":...}`). Only target `{"kind":"desktop","display_id":"primary"}` when full-display visible control is authorized.
- **UWP / Packaged Apps (AUMID & `app_pid`)**: Modern Windows 11 apps (Calculator, Notepad, Settings, Photos, etc.) use an `App UserModel ID` (e.g. `Microsoft.WindowsCalculator_8wekyb3d8bbwe!App`) and are framed by `ApplicationFrameHost.exe`. Pass the AUMID or app name to `apps --launch` / `launch_app` (never spawn stub executables blindly). Note that `launch_app` returns `pid` (the frame host that `get_window_state` expects) AND `app_pid` (the hosted app's own process ID, added in `v0.81.1`).
- **Administrator / UAC Programs**: `launch_app` intentionally drops elevation and cannot click UAC secure-desktop prompts. If an elevated app is needed, ask the user first, launch via `Start-Process "<path>" -Verb RunAs` after approval, and note Windows UIPI requires `cua-driver` itself to report `elevated: true` (`check_permissions`) to drive elevated windows.

## 3. Windows Process, Shell & Path Rules

- For local file edits, shell commands, and background servers on Windows, follow [ADK_FILES.md](ADK_FILES.md):
  - Always pass `--cwd` or explicit Windows paths (`C:\Users\...`).
  - Use `exec_async` (not `exec`) for dev servers, watchers, or anything long-running, and stop/inspect with `manage_task`.
  - When passing multi-line or complex JSON arguments from the Linux container to Windows via `scripts/pc.cjs`, prefer `read_file`/`edit_file`/`write_file` or raw JSON payloads (`node scripts/pc.cjs '{"action":...}'`) to avoid `cmd.exe` quoting mangling.
- Windows video recording uses host `ffmpeg` (`gdigrab`) inside the interactive desktop session; see [RECORDING.md](RECORDING.md).
