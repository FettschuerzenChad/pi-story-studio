# Pi Story Studio — Troubleshooting

All checks below are local and non-generative unless stated otherwise. Pi Story Studio never
starts model inference, downloads models, installs Python packages or edits global Pi
configuration from a diagnostics action.

## The application hangs or shows a blank window at startup

Pi Story Studio writes startup diagnostics before the window and WebView2 initialize to
`%APPDATA%\com.pistorystudio.desktop\logs\startup.log`.

First aid, without reinstalling or deleting data:

1. Wait up to about 30 seconds. The built-in startup watchdog records
   `STARTUP_WATCHDOG_TIMEOUT` and closes a stuck startup so you can relaunch.
2. If the window is blank because the WebView2 GPU process failed, the liveness monitor logs
   `WEBVIEW2_PROCESS_LOST` and closes the instance after about 10 seconds. The next launch
   automatically uses compatibility (software) rendering.
3. Launch `pi-story-studio.exe --safe-mode` to skip automatic project restoration, AI
   connection, dependency discovery and background backups while you open a project manually.
4. Force compatibility rendering for one launch with `pi-story-studio.exe --software-rendering`.
   After a driver or WebView2 update you can retry hardware rendering with
   `--hardware-rendering`.
5. The persistent setting under **Settings → Appearance → Rendering** lets you choose
   *Compatibility* so the application always starts with software rendering on this computer.

**Do not** launch with `--no-sandbox` or any flag that disables browser sandbox protections;
those are not supported and are not a remedy. Do not disable antivirus protection to make the
application start. See `STARTUP_RECOVERY.md` for the full step-by-step procedure and how to
collect readable diagnostics manually.

If the problem persists after a Windows restart and current WebView2 runtime and graphics driver
updates, collect `startup.log` and contact the maintainer through the repository issue tracker.
Logs never contain manuscript prose, prompts or credentials, but review them before sharing.

## The application starts but AI authoring says Pi is unavailable

- Open **Settings → Setup & diagnostics** (or the **About** dialog) to see the Pi runtime
  check.
- Install Pi for the current user, or select the Pi executable (`pi.cmd` / `pi.exe`) in
  *Settings → Pi agent*.
- Verify Pi runs from a terminal: `pi --version`.
- Manual writing, story bible, planning, export, version history and backups work without Pi.
  You can continue in text-only mode.

## A Pi version warning appears

Pi Story Studio is qualified against Pi 1.10.x (managed installation). Older or newer versions
may work, but the RPC protocol is only supported inside the tested compatibility range shown in
the extension status. Prefer the managed installation if an older global npm copy appears first
on `PATH`.

## No local models are listed in Model Management

- **Model Management** reads Pi's `models.json` (`~/.pi/agent/models.json`, or
  `PI_CODING_AGENT_DIR` if set) read-only. Pi Story Studio never edits it.
- Configure your local provider (for example `llama.cpp` at `http://127.0.0.1:<your port>/v1`)
  in Pi's model configuration, then reopen Model Management.
- Loopback endpoints are authorized by default. Other endpoints need explicit authorization in
  Model Management.

## Readiness check says provider unreachable / model loading / model unavailable

- **Provider unreachable**: the configured server is not running or the URL/port is wrong.
  Start your local inference server yourself; Pi Story Studio does not start or restart it.
- **Model loading**: the server is still loading the model. Wait and recheck.
- **Model unavailable**: the model id configured in Pi does not exist on that server. Compare
  the configured alias with the server's model list.
- **Model identity mismatch**: the server reports a different served model than configured.
  This is reported honestly; review your configuration.
- Diagnostics never generate text or load models.

## A workflow or production run is waiting for a model

The run paused before inference because the assigned model was not ready. Nothing was lost:
completed phases are kept. Fix the provider, then use **Recheck** / **Resume**. Runs never
resume inference automatically after an application restart.

## A production run stopped on budget

The production budget (tokens, requests, inference time or specialist executions) was reached.
The run is preserved in a stopping state. Extend the budget explicitly or reconcile unresolved
conservative usage in Novel Production, then resume. Interrupted or cancelled attempts are
accounted conservatively and never silently refunded.

## A manuscript scene shows an external modification conflict

The scene file changed on disk after it was loaded. Pi Story Studio did not overwrite it.
Choose **Reload from disk** (discards unsaved edits) or **Overwrite with my version** (keeps a
recovery copy of the previous content).

## My project does not open / needs migration or repair

The project list shows a status and message. Use the offered migration, adoption or repair
action; the original files are preserved through explicit migration safeguards. If the last
opened project is missing, you get a warning and the application continues normally.

## Optional speech (Whisper / CosyVoice) is unavailable

Speech features are disabled by default and not needed for text-only work.

- Recognition needs an existing local Python environment with `openai-whisper` and a local
  `.pt` model.
- Synthesis needs an existing local CosyVoice 2 installation/model/wetext and an NVIDIA CUDA
  GPU.
- Check the paths and click the backend check in *Settings → Voice & Audio*. Backend checks
  are non-generative availability probes.
- Audio workers load models lazily and are released when they finish. A GPU audio job waits if
  the application inference scheduler is busy with chat or a workflow.
- Pi Story Studio never installs Python packages, downloads models or modifies environments.

## Audio playback is silent

- Check Windows volume mixer for Pi Story Studio and the selected output device.
- Generated narration is cached; try **Replay** or regenerate a segment.
- Export a WAV from the narration panel to confirm the file plays in another player.

## Export fails or PDF glyph warnings appear

- Make sure no other program locks the destination file; the exporter writes to a temporary
  file and then finalizes.
- PDF export embeds a local Windows Unicode TrueType font. Missing-glyph warnings list
  characters the chosen font cannot render (for example rare symbols or emoji); the document
  still exports. Choose a font that covers your language if needed.
- Export of a selection requires at least one scene. Accepted exports never include pending
  proposals.

## Backup restore was interrupted

On next start the application automatically recovers an interrupted restore from its journal
and records the outcome in the log. Open **Project History & Backups** to see the restore
recovery status. Automatic backups and in-place restore require no active inference workflow
or production run.

## Application data, logs and privacy

- Application settings and logs: `%APPDATA%\com.pistorystudio.desktop` (shown in the About
  dialog and Settings).
- Logs are local and redact authentication tokens; prompts and manuscript content are not
  logged by default.
- Uninstalling never removes project folders, backups or global Pi configuration.

## Windows SmartScreen warning

Release builds are not code-signed unless a release notes entry states otherwise. Windows may
show a SmartScreen warning for an unsigned installer. Verify the SHA-256 checksum against the
published `SHA256SUMS.txt` before running it.

## Getting more detail

- **Settings → Diagnostics** shows recent log entries and the log path.
- **Model Management** shows configured providers, models, readiness results and recent
  diagnostics.
- For a reproducible problem, note the app version (About dialog), the exact error message and
  the relevant diagnostics excerpt.
