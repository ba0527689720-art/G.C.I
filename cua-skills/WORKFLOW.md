# Observe, Act, Verify Workflow (`scripts/pc.cjs` -> `cua-driver v0.84.0`)

## 1. Choose the Right Route

1. **Non-GUI Outcome**: If a task only mutates local files or runs builds/tests, use Google ADK tools (`read_file`, `edit_file`, `write_file`, `exec`, `exec_async`, `manage_task`) in [ADK_FILES.md](ADK_FILES.md).
2. **Packed App Control (Recommended Default for GUI)**: Use `apps` + `computer` (live WGC/XDamage/SCK window watcher + numbered rows + single-use `view` ID + up to 12 batched actions).
3. **Browser Pages**: Use [BROWSER.md](BROWSER.md) (`browser` packed wrapper or `browser_*` commands via `pc.cjs`).
4. **Granular Native Controls / Window Geometry / Menus**: Use `list_windows` -> `get_window_state` -> `run_steps` (with `element_token`) or `set_window_frame` / `invoke_menu`.
5. **Logic, Loops & Cross-Window Flows**: Use `run_script` (JavaScript over the `cua` API) when branching, looping, or retrying inside one call.

---

## 2. Packed Desktop Loop (`apps` + `computer` — v0.82+ Recommended)

The packed loop reduces token usage by ~56–76% and speeds up multi-step UI tasks by keeping a live native window capture stream and single-use `view` IDs:

1. **List or select an app (`apps`)**:
   - List apps with visible windows (frontmost first):
     `node scripts/pc.cjs apps`
   - Select an existing app by PID (ends any prior `view`):
     `node scripts/pc.cjs apps --select <pid>`
   - Launch and select an app by name, path, or AUMID (opens visibly on screen — use only when visible window is authorized; for silent background attempt use `launch_app "<Name>"` first):
     `node scripts/pc.cjs apps --launch "<Name>"`
2. **Observe the selected app (`computer`)**:
   - Capture screenshot + numbered controls + single-use `view` ID:
     `node scripts/pc.cjs computer [--query "text"] [--window <wid>] [--image-only]`
   - **Auto-chain immediately**: Always emit `view_file("/latest_pc_screenshot.png", waitForPreviousTools: true)` in the **exact same tool turn** right after `computer`, `computer --actions`, `zoom`, `get_desktop_state`, or `get_window_state` (unless `--no-screenshot` was passed) so the new image loads into context immediately with zero extra LLM round-trip.
3. **Execute batched actions (`computer --view <N> --actions '[...]'`)**:
   - Send up to **12 actions** in one call using the single-use `view` ID (and auto-chain `view_file("/latest_pc_screenshot.png", waitForPreviousTools: true)` in the same turn). A failed check or window change stops the batch before the next input, and returns fresh receipts + screenshot + new `view` ID:
     ```bash
     node scripts/pc.cjs computer --view 1 --actions '[
       {"set":{"row":3,"value":"Ada"}},
       {"set":{"name":"Last Name","value":"Lovelace"}},
       {"click":{"name":"Save"}},
       {"expect":"Saved"}
     ]' --wait-for change
     ```
   - Supported `computer` actions: `click`, `double_click`, `right_click` (each takes `row`, `name`, or `point: [x,y]`), `type`, `set` (`row` or `name` + `value`), `insert` (`value`), `key` (`enter`, `tab`, `escape`, `space`, `backspace`, `delete`, `home`, `end`, `pageup`, `pagedown`, `up`, `down`, `left`, `right`), `shortcut` (`find`, `select_all`, `save`, `undo`), `scroll` (`x`, `y`, `direction`, `amount`), `drag` (`[x1,y1,x2,y2]`), `hover` (`[x,y]`), `expect` (`"visible tree text"`).
   - Never reuse a consumed `view` ID; always use the latest returned `view`.
4. **Stop / clear selection**:
   - `node scripts/pc.cjs computer --stop`

---

## 3. Granular Observation & Actuation (`get_window_state`, `run_steps`, `run_script`)

Use the individual unlisted tools when you need explicit `session` isolation, `since: "latest"` tree diffs, `element_token` targeting, `invoke_menu`, `set_window_frame`, or `delivery_mode` control:

- **Discover targets**:
  - `node scripts/pc.cjs list_windows [--pid <p>] [--all-windows]`
  - `node scripts/pc.cjs list_apps`
  - `node scripts/pc.cjs launch_app "<name_or_path_or_aumid>"` (for Windows Store/UWP apps hosted by `ApplicationFrameHost.exe`, `pid` is the frame owner and `app_pid` is the app's own process).
- **Target object shape in JSON calls**:
  - Window target: `{"kind":"window","pid":844,"window_id":10725}`
  - Desktop target: `{"kind":"desktop","display_id":"primary"}`
  - Never mix `target` object with flat `pid`/`window_id` fields, and never pass deprecated `scope`, `capture_mode`, or `max_dimension` fields.
- **Observe (`get_window_state`, `zoom`, `get_desktop_state`)**:
  - `node scripts/pc.cjs get_window_state --pid <pid> --window-id <wid> [--query "text"] [--max-elements 250] [--max-depth 6] [--format markdown|elements|both] [--since latest] [--no-screenshot] [--no-tree] [--session <name>]`
  - Pass `--query "search"` on large windows (~2K chars vs ~42K full dump).
  - Pass `--since latest` for `+`/`~`/`-` diffs; pass `--no-tree` (`include_accessibility_tree: false`) to refresh only the screenshot without invalidating current `element_token` handles (never pass `--max-elements 1` or a junk query just for a picture).
  - Zoom at full resolution: `node scripts/pc.cjs zoom <window_id> <x1> <y1> <x2> <y2> [--pid <p>] [--session <name>]`
  - Full display capture (only when window capture cannot cover the task): `node scripts/pc.cjs get_desktop_state [--session <name>]`
- **Act by `element_token` (`<snapshot_id>:N`)**:
  - `click` / `double_click` / `right_click --token <snapshot_id:N> --pid <p> --window-id <w> [--foreground] [--session <name>]`
  - `set_value --token <snapshot_id:N> --value "<text>" --pid <p> --window-id <w>`
  - `type_text "<text>" [--token <snapshot_id:N>] [--pid <p> --window-id <w>] [--foreground]`
  - `press_key <key> [--pid <p> --window-id <w>]` / `hotkey <mod> <key> [...]`
  - `scroll <up|down|left|right> [amount] [--pid <p> --window-id <w>]` / `drag <x1> <y1> <x2> <y2> [--pid <p> --window-id <w>]`
  - `invoke_menu "<menu_path>" --pid <p> --window-id <w>` / `bring_to_front` / `set_window_frame`
  - Clipboard bridge (prefer over manual select+Ctrl+C): `clipboard_read` / `clipboard_write "<text>"`
- **Batch & Script (`run_steps`, `run_script`)**:
  - `run_steps --json '{"session":"run-1","pid":844,"window_id":10725,"steps":[...],"observe":{}}'` (up to 64 steps; supports `wait_for`, `expect`, and `foreground_fallback:true`).
  - `run_script --code "<js>"` (sandboxed async JS over `cua`: `getApp`, `launch`, `listApps`, `listWindows`, `sleep`, `getState`, `query`, `waitFor`, `verify`, `click`, `typeText`, `setValue`, etc.).

## 4. Verify at Checkpoints

- Verify after meaningful state changes and before reporting done (`verify_state --pid <p> --window-id <w> --expect "<text>"`, `computer`, or `get_window_state --since latest`). Never replay a partial, canceled, `unverifiable`, or `suspected_noop` action blindly without re-observing first.
