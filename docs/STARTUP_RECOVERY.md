# Pi Story Studio — Startup Diagnostics and Safe Recovery

This guide covers startup diagnostics, safe startup mode, rendering compatibility fallback and
recovery without restarting Windows. All steps are local and non-generative. None of them
starts model inference, downloads models, modifies global Pi configuration or deletes project
files. None of them disables browser sandbox protections.

## Diagnostic log locations

| Path | Purpose |
| --- | --- |
| `%APPDATA%\com.pistorystudio.desktop\logs\startup.log` | Low-level startup phases, attempt ids, timings, lock delays, subprocess events, window/frontend milestones, rendering mode, watchdog and WebView2 liveness events. Rotated (max 512 KiB per file, 4 backups). |
| `%APPDATA%\com.pistorystudio.desktop\logs\diagnostics.log` | General application diagnostics shown in Settings. Rotated (max 1 MiB per file, 5 backups). |
| `%APPDATA%\com.pistorystudio.desktop\logs\startup-marker.json` | Present while a startup attempt has not exited cleanly. Used to detect previous unclean shutdowns and interrupted restores. |
| `%APPDATA%\com.pistorystudio.desktop\rendering-preference.json` | Persistent rendering preference (`automatic`, `hardware` or `compatibility`). Independent of the WebView2 browser cache; read before WebView2 is initialized. |
| `%APPDATA%\com.pistorystudio.desktop\logs\startup-fallback.json` | Present when automatic compatibility (software) rendering fallback is active after a detected WebView2 failure. |
| `%LOCALAPPDATA%\com.pistorystudio.desktop\EBWebView\` | Application-owned WebView2 user data directory. Its `Crashpad\reports` folder can contain WebView2 crash dumps (dumps may contain sensitive data). |

The logs are created before WebView2 and window initialization, written with prompt flush, and
remain readable even if the application window never appears. Prompts, manuscript text,
credentials and provider payloads are never logged.

## Collecting diagnostics manually

While Pi Story Studio is hanging or showing a blank window, open Task Manager → Details and note:

- each running `pi-story-studio.exe` process id and executable path;
- any child `msedgewebview2.exe` / `node.exe` / `python.exe` processes that belong to it;
- whether the process is using CPU or is idle;
- the exact time the problem started.

Then copy these files to a separate folder for review (read-only, do not delete the originals):

- `%APPDATA%\com.pistorystudio.desktop\logs\startup.log`
- `%APPDATA%\com.pistorystudio.desktop\logs\diagnostics.log`
- `%APPDATA%\com.pistorystudio.desktop\logs\startup-fallback.json` (if present)
- `%APPDATA%\com.pistorystudio.desktop\rendering-preference.json` (if present)

Windows Event Viewer → *Windows Logs → Application* can also show recent application error or
hang entries for `pi-story-studio.exe`. Review logs before sharing them.

### Optional manual stack / dump collection

Only if the logs are not sufficient:

- **Wait chain**: Resource Monitor (`resmon.exe`) → CPU tab → select `pi-story-studio.exe` →
  right-click → *Analyze Wait Chain*. Or Sysinternals Process Explorer → process properties →
  Threads → Stack.
- **Memory dump**: Task Manager → Details → right-click `pi-story-studio.exe` → *Create dump file*.
  **Warning:** process dumps can contain manuscript text, prompts or credential data. Dumps are
  never created or transferred automatically. Review before sharing.

## Automatic startup protections

- **Bounded startup watchdog** — default threshold **30 seconds** per startup phase. If window
  creation/startup does not finish, the watchdog records `STARTUP_WATCHDOG_TIMEOUT`, shows a
  bounded message (auto-dismisses after 20 seconds) and exits with code `86` so relaunching
  works without a Windows restart.
- **Single-instance guard** — a per-session Windows named mutex prevents concurrent instances
  from racing over the same WebView2 user-data directory. A second launch waits up to 4 seconds
  for a closing instance, activates an existing responsive window, or reports an existing
  unresponsive instance explicitly without terminating it.
- **Previous unclean shutdown detection** — a startup marker is kept until a clean exit. The next
  launch logs `previousUncleanShutdown` and recovers only orphaned application-owned WebView2
  processes matching the exact application user-data directory.
- **Background restore recovery** — interrupted in-place backup restoration is recovered on a
  background thread. Affected projects are gated until recovery settles (bounded wait with an
  actionable error); unrelated projects and the main window are never blocked on an unavailable
  drive.
- **Job Object containment** — application-owned Pi and optional audio worker subprocesses are
  assigned to a Windows Job Object with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, so forced
  termination or crashes do not leave those owned children running.
- **Automatic backup monitor** — skipped in safe mode; the snapshot gate is released before
  writing an archive to an external/network backup destination.

## Rendering preference and compatibility fallback (WebView2 GPU failures)

A known failure mode on affected Windows/GPU/WebView2 conditions is repeated WebView2 GPU
process crashes (`exit_code=-536870904`, Chromium `FATAL: GPU process isn't usable. Goodbye.`)
which terminate the application's WebView2 processes while the window remains open, leaving a
blank window that looks hung.

Pi Story Studio exposes a persistent rendering preference under **Settings → Appearance**:

| Preference | Behaviour |
| --- | --- |
| **Automatic** | Hardware acceleration by default, with persistent compatibility fallback after a detected WebView2 failure or incomplete hardware startup. |
| **Hardware accelerated** | Explicit hardware rendering on every launch. Crash evidence is still recorded, but the choice is not silently changed. |
| **Compatibility** | Software rendering from the first launch. This choice is never silently overridden by automatic fallback logic or by a WebView2 runtime update. |

The configured preference and the effective rendering mode of the current launch are both shown
in Settings → Appearance. Changes apply after restarting Pi Story Studio.

The preference is stored in `%APPDATA%\com.pistorystudio.desktop\rendering-preference.json`,
independently of the WebView2 browser cache, and is read before the WebView2 environment is
created. It is preserved across normal exits, forced termination and application upgrades.
Compatibility rendering only affects the WebView2 interface process; local CUDA-based
language-model and speech inference are unaffected.

Security note: compatibility rendering disables GPU hardware acceleration only
(`--disable-gpu` plus wry's standard feature-disable list). The GPU sandbox and other WebView2
security boundaries remain enabled. No `--no-sandbox`, `--disable-gpu-sandbox`,
`--in-process-gpu` or `--single-process` switch is used. `--disable-gpu` is a Chromium/WebView2
browser switch rather than a stable WebView2 settings API; it is supplied through Tauri/wry's
supported `additional_browser_args` mechanism. CSP, Tauri permissions and authenticated IPC are
unchanged. On some combinations of Windows updates, graphics drivers, antivirus and the
WebView2 runtime, software rendering may still not prevent a WebView2 GPU process crash; in
that case update Windows, the graphics driver and the WebView2 runtime, and report the problem
with diagnostics rather than disabling sandbox protections.

Automatic fallback behaviour:

1. A WebView2 process liveness monitor detects when every application-owned WebView2 process exits
   while the window remains open. It logs `WEBVIEW2_PROCESS_LOST`, writes
   `logs/startup-fallback.json`, shows a recovery dialog and exits with code `87`.
2. On the next launch Automatic mode starts WebView2 with compatibility arguments and logs
   `renderMode selected mode=softwareCompatibility`.
3. A startup that never reached frontend-ready or that produced new WebView2 crash dumps also
   enables the fallback automatically on the next launch.
4. A clean hardware-rendered exit clears fallback state in Automatic/Hardware modes. Automatic
   fallback is **not** discarded automatically when the installed WebView2 runtime version
   changes; retrying hardware rendering is an explicit author action in Settings → Appearance.
5. The recovery dialog explains that the interface rendering process failed, that project data
   remains protected, that compatibility rendering has been selected for the next launch, and
   offers **Restart now in Compatibility Mode** when the current launch was hardware-rendered. The
   action settles application-owned operations, preserves manuscript recovery data, releases the
   single-instance mutex and relaunches once. If compatibility rendering itself fails, no
   automatic restart is offered, preventing a restart loop.

Explicit switches (per-launch overrides; they do not edit the stored preference):

```text
pi-story-studio.exe --software-rendering   Force compatibility rendering for this launch.
pi-story-studio.exe --hardware-rendering   Clear automatic fallback and try hardware for this launch.
pi-story-studio.exe --safe-mode            Recovery/diagnostic mode (see below).
```

`--software-rendering` is recommended for a machine whose GPU driver/WebView2 combination keeps
crashing. `--hardware-rendering` is intended for retrying GPU acceleration after a driver or
WebView2 update; it clears the automatic fallback state. The persistent Compatibility preference
in Settings → Appearance is the recommended durable workaround on affected hardware.

## Safe startup mode

```powershell
pi-story-studio.exe --safe-mode
```

Safe mode:

- skips automatic last-project restoration and automatic AI connection;
- skips optional dependency discovery in the first-run assistant until explicitly requested;
- skips the automatic backup monitor;
- does not start audio backends;
- uses compatibility (software) rendering for launch reliability;
- preserves all project, settings, model-profile, backup, history and production files;
- still enforces mandatory interrupted proposal/restore transaction recovery before an affected
  project is opened, and never bypasses security, path or revision validation.

Manual writing remains available; open a project explicitly from the welcome screen. Normal
functionality returns on the next launch without switches.

## Recovery without restarting Windows

Use this order; do not delete application data or project files as a first remedy.

1. **Collect diagnostics first** while the problem exists: copy the log files listed above and
   note the affected process ids in Task Manager.
2. **Try the normal automatic recovery path**:
   - If the startup watchdog triggers, it closes the stuck startup; start Pi Story Studio again. Compatibility
     rendering is enabled automatically when the previous startup was incomplete or WebView2
     crashed.
   - If the window is blank/unresponsive, wait about 10–12 seconds for the liveness monitor to
     close the instance automatically; then relaunch.
   - Launch with `pi-story-studio.exe --safe-mode` to open projects manually and inspect logs or
     Settings.
3. **Only if the affected instance remains stuck**, end **only that Pi Story Studio process**
   (Task Manager → Details → End task on the recorded process id). Never use broad
   executable-name kills for unrelated tools or `node.exe`. Application-owned Pi/audio children
   are contained by the job object; application-owned orphan WebView2 processes are recovered on
   the next launch by exact user-data-directory matching.
4. **Relaunch** Pi Story Studio (normal, `--software-rendering` or `--safe-mode`). A clean
   previous launch is not required.
5. **Preserve data**: manuscripts, story bible, plans, version history, backups, exports,
   production checkpoints, model profiles and settings are unchanged by these recovery steps. Do
   not delete `%APPDATA%\com.pistorystudio.desktop` or project folders. If a compatibility cache
   really must be reset, only `%LOCALAPPDATA%\com.pistorystudio.desktop\EBWebView` is an
   application-owned WebView2 cache (never authoritative project data); prefer letting the
   cleanup and fallback logic run first, and note that deleting it removes only local WebView
   cache state.

## Notes on blocking and responsiveness

- Startup filesystem and process work that can be slow runs off the user-interface thread:
  project open, manuscript load, scene read, session list, proposal list, extension status,
  settings, authoring profile and diagnostics.
- Interrupted-restore recovery runs in the background and gates only the affected project when
  it is opened.
- Application locks are short-lived and are not held across model inference, subprocess waits
  or backup destination writes.
