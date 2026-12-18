# Pi Story Studio — Installation Guide

## Release files (0.13.0-rc.3)

| File | Purpose |
| --- | --- |
| `Pi_Story_Studio_0.13.0-rc.3_x64_Setup.exe` | Windows x64 per-user installer (NSIS) |
| `Pi_Story_Studio_0.13.0-rc.3_x64_Portable.zip` | Portable archive: executable + user documentation + portable notice |
| `SHA256SUMS.txt` | SHA-256 checksums for the release attachments |
| `pi-story-studio.exe` | Standalone release executable (application resources are embedded) |

The installer is also written by the build to `src-tauri/target/release/bundle/nsis/`.

Verify a download before use. Compare the value with `SHA256SUMS.txt`:

```powershell
Get-FileHash -Algorithm SHA256 "Pi_Story_Studio_0.13.0-rc.3_x64_Setup.exe"
Get-FileHash -Algorithm SHA256 "Pi_Story_Studio_0.13.0-rc.3_x64_Portable.zip"
```

## Requirements

- Windows 10 (version 1903 or later) or Windows 11, x64. The release was built and exercised
  on Windows 10 Pro build 19045 x64; Windows 11 is supported through the same WebView2 runtime
  but was not separately verified in this release cycle.
- Microsoft Edge WebView2 Runtime (included with Windows 11 and current Windows 10; the
  installer can bootstrap it if missing).
- Optional AI authoring: an installed Pi agent runtime and a configured local model provider.
- Optional speech: an existing local Python environment with Whisper or CosyVoice 2 and the
  corresponding local models.

Windows 10/11 x64 is the only supported platform for this release. 32-bit, ARM64, Linux and
macOS builds are not provided.

## Installing

1. Close any running Pi Story Studio instance.
2. Run `Pi_Story_Studio_0.13.0-rc.3_x64_Setup.exe`.
3. The installer is **per-user** (`%LOCALAPPDATA%\Pi Story Studio`). No administrator
   privileges are required for installation or normal use.
4. It registers the application in Windows *Installed apps* (with an uninstaller), creates a
   Start Menu folder **Pi Story Studio** and a Desktop shortcut.
5. Start Pi Story Studio from the Start Menu or desktop shortcut.

### WebView2 runtime

Windows 11 and current Windows 10 include Microsoft Edge WebView2. The installer embeds the
WebView2 bootstrapper: if the runtime is missing on an older machine, the installer needs
network access once to fetch it. This missing-runtime path was not exercised on a clean virtual
machine in this release cycle. After WebView2 is installed, the application works offline.

### Code signing

This release is **unsigned**. Windows SmartScreen may show a warning for an unknown publisher.
Only continue if you obtained the installer from a trusted source and its SHA-256 matches the
published checksum. No self-signed certificate is used to imply publisher trust.

## First launch

On first launch a short setup assistant runs read-only, non-generative checks (Pi runtime,
configured local models, optional speech — disabled by default) and lets you create or open a
project or continue in text-only mode. It never starts inference, downloads models, installs
packages, edits global Pi configuration or enables speech. It can be reopened at any time from
**Settings → Setup & diagnostics**.

## Portable archive

The portable ZIP contains the same self-contained executable plus the user documentation. It
does **not** contain Pi, language models, Whisper or CosyVoice models, Python, or any settings.
Without Pi and a configured local model, AI authoring is unavailable and the application runs
in text-only mode (manual writing, story bible, planning, export, version history and backups).
Portable runs store settings in `%APPDATA%\com.pistorystudio.desktop` like the installed build.

Using the portable archive does not install the application, create shortcuts or register an
uninstaller; running the installer afterwards can be used if you want a managed installation.

## Upgrading

Run the setup executable of the newer version. Existing settings, project paths, model
assignments, optional audio configuration, project data, backup destinations, workflow and
production history and manuscript version history are preserved. Project formats are never
silently downgraded. Close the running application before upgrading.

## Uninstalling

Use Windows *Installed apps → Pi Story Studio → Uninstall*, or run `uninstall.exe` from
`%LOCALAPPDATA%\Pi Story Studio`.

Uninstallation removes the application files, shortcuts and registration. It does **not**
delete manuscript projects, story bible, plans, version history, production drafts, backups,
exports, application settings (`%APPDATA%\com.pistorystudio.desktop`), global Pi configuration,
models, Python environments or audio reference files. Removing application settings is a manual
decision and outside the uninstaller. There is no broad recursive deletion of user-selected
project folders.

## Data locations

| Data | Location |
| --- | --- |
| Application binaries (installed build) | `%LOCALAPPDATA%\Pi Story Studio` |
| Application settings, logs, extension copy, audio cache | `%APPDATA%\com.pistorystudio.desktop` |
| Story projects (your choice) | Any local folder you select |
| Backups and exports | Destination folders you select |
| Pi configuration and models | Your Pi installation (`~/.pi/agent`), read-only to Pi Story Studio |
| Python / audio models | Your existing local installations, untouched |

## Startup, rendering compatibility and recovery

- Startup diagnostics log: `%APPDATA%\com.pistorystudio.desktop\logs\startup.log`
  (rotated; phases, timings, watchdog, rendering mode and WebView2 liveness events, no
  manuscript text, prompts or credentials).
- Safe mode: `pi-story-studio.exe --safe-mode` skips automatic last-project restoration,
  AI connection, dependency discovery and background backups, and uses compatibility rendering.
  Projects and settings are preserved; mandatory transaction recovery remains enforced.
- Rendering preference: **Settings → Appearance → Rendering** offers Automatic, Hardware
  accelerated and Compatibility. Compatibility rendering disables GPU hardware acceleration for
  the interface only (`--disable-gpu`); it does not disable the GPU sandbox or other security
  boundaries.
- Full procedure: see `STARTUP_RECOVERY.md` and `TROUBLESHOOTING.md`.

## License

Pi Story Studio is proprietary freeware, available free of charge for personal and commercial use. The application is distributed in binary form. See LICENSE.txt and THIRD_PARTY_NOTICES.md for details.

The application is not open-source software. The original application is governed by the Pi Story
Studio Freeware License — Version 1.0 (`LICENSE.txt`); bundled and separately installed
third-party components remain under their own licences (`THIRD_PARTY_NOTICES.md`).

## Security properties

- Local-only application: no cloud services, accounts or telemetry are built in.
- The language model receives only the 48 approved Story Studio tools (read/propose) — no
  shell, filesystem, network, approval or deletion tools.
- Project path confinement is enforced by the Rust storage layer. A working directory is not
  an operating-system sandbox.
- Release builds do not include test fixtures, test scripts, provider payload capture or
  development bypasses.
- Authentication tokens between the application and its project service are generated per
  runtime, passed only to the application-owned Pi process environment and never logged.
