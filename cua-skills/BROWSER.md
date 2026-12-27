# Browser Automation Skill (Direct CDP & Native Fallback — `cua-driver v0.84.0`)

Automates browser pages cleanly through `scripts/pc.cjs` (`cua-driver` CDP) and native window controls when targeting browser chrome or refused targets.

## Mode Selection

- **Direct Extension-less Chromium/Electron (`scripts/pc.cjs` -> `cua-driver`)**:
  - Works with Chrome, Edge, Brave, Electron apps, and (on macOS `v0.82.0+`) Dia.
  - Best for clean automation, file uploads via CDP (`browser_set_input_files`), downloads (`browser_download`), and isolated or debuggable sessions.
  - **Important Chrome 136+ Constraint**: Modern Chrome blocks remote-debugging attachment onto the default `User Data` directory when launched normally (`browser_wrong_target_refused`). For promptless extension-less control without touching the user's daily profile, use `isolated_new` or `isolated_named` via `browser_prepare`, OR launch a dedicated browser instance with its own `--user-data-dir` and `--remote-debugging-port=0`.

---

## Direct Browser Tools via `scripts/pc.cjs`

All page-aware commands bind an exact `(pid, window_id)` to a session-scoped `(target_id, tab_id)`. Never invent a `target_id`, `tab_id`, or `ref`.
You can invoke browser tools either via the **packed `browser` wrapper** (`node scripts/pc.cjs browser <tool> --json '<args>'`) or directly via the **`browser_*` CLI shortcuts** below.

### Canonical Loop
1. Optional named session: `node scripts/pc.cjs start_session browser-run-1`
2. Find browser window: `node scripts/pc.cjs list_windows` (or `node scripts/pc.cjs apps`)
3. Bind window:
   `node scripts/pc.cjs get_browser_state --pid <pid> --window-id <wid> --session browser-run-1`
   (Packed equivalent: `node scripts/pc.cjs browser get_browser_state --json '{"pid":<pid>,"window_id":<wid>,"session":"browser-run-1"}'`)
   - Continue to mutations only when `status: "ok"`, `binding_quality: "exact"`, and `mutation_allowed: true`.
4. If `get_browser_state` returns `browser_requires_setup` or `browser_consent_required`:
   - For isolated browser: `node scripts/pc.cjs browser_prepare --session browser-run-1 --allow-launch --profile-mode isolated_named --profile-name work`
   - Or follow `detail.next_call` with `browser_prepare` using `--strategy existing_profile --pid <pid> --window-id <wid>`. Attaching to the user's running browser presents an approval prompt in the desktop app and Windows notification, and once the user clicks Approve it automatically confirms the browser's remote-debugging consent dialog; let the user respond rather than trying to bypass it.
5. Snapshot semantic page refs:
   `node scripts/pc.cjs get_browser_state --target-id <tid> --tab-id <tab> --format semantic_v2 --session browser-run-1`
6. Act with typed browser commands:
   - `browser_navigate`: `--target-id <tid> --tab-id <tab> --url "<https://...>"`
   - `browser_click`: `--target-id <tid> --tab-id <tab> --ref "<ref>"`
   - `browser_type`: `--target-id <tid> --tab-id <tab> --ref "<ref>" --text "<text>" [--replace]`
   - `browser_select`: `--target-id <tid> --tab-id <tab> --ref "<ref>" --value "<val>"`
   - `browser_set_input_files`: `--target-id <tid> --tab-id <tab> --ref "<ref>" --files "<abs_path1>,<abs_path2>"`
   - `browser_dialog`: `--target-id <tid> --tab-id <tab> --accept|--dismiss [--prompt-text "<text>"]`
   - `browser_download` / `browser_pointer` / `browser_motion_policy` / `page` (use `node scripts/pc.cjs browser <tool> --json '{...}'`).
7. Re-snapshot with `get_browser_state` to verify and refresh refs.

### Native Fallback for Browser Chrome or Refused Attachment
- Browser chrome (address bar, OS file pickers, permission dialogs, download bars) are native OS controls — operate them with `computer` or `get_window_state` + `click` / `set_value` / `type_text`, NOT `browser_*`.
- If `browser_prepare` is refused in background on a consumer profile, interact via `computer` or `get_window_state` + `set_value` / `click` when accessible (re-read once if the first read shows only browser chrome).
