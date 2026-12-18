# Changelog

## 0.13.0-rc.4 — Generation limits, partial-draft recovery and provider diagnostics

- Revised role output defaults (Planner 2048, Writer 4096, Critic 2048, Editor 4096, Continuity Reviewer 2048, Memory Summarizer 2048), coherent provider ceilings and workflow budget.
- Configurable role generation limits in Model Management and workflow overrides with presets, effective-limit display and Reset to Defaults.
- Scene length compatibility preflight with conservative language-aware estimate and explicit author choice.
- Graceful Writer output-limit handling with preserved partial draft, explicit continuation without duplication, retry with increased limit and explicit partial proposal submission.
- Neutral non-reasoning provider diagnostics and deduplicated, human-readable error presentation.

All notable public changes to Pi Story Studio. Dates are UTC. Pi Story Studio is pre-release
software; release candidates retain a `-rc.N` suffix.

## 0.13.0-rc.4 — 2026-12-18

### Changed

- Proposals header: the pending-count indicator is now a compact, non-interactive, single-line
  `Pending: N` status badge that no longer wraps or overlaps header actions.
- Rendering settings: added a persistent rendering preference under **Settings → Appearance →
  Rendering** (Automatic, Hardware accelerated, Compatibility), stored independently of the
  WebView2 cache and read before WebView2 starts.
- Startup recovery: after a WebView2 interface-process failure, the recovery dialog can restart
  once in Compatibility Mode when the failed launch was hardware-rendered; compatibility launches
  that fail do not create a restart loop.
- Compatibility rendering now uses only `--disable-gpu` (plus the framework's standard
  feature-disable list). The previously shipped `--disable-gpu-sandbox` switch was removed; no
  sandbox-disabling flag is used.
- Version metadata synchronised across the executable, installer, portable archive, Tauri
  configuration, About dialog and documentation.
- Licensing: Pi Story Studio is distributed as proprietary, closed-source freeware under the
  Pi Story Studio Freeware License — Version 1.0 (`LICENSE.txt`), included in the repository,
  Windows installer, installed application directory and portable archive. The installer
  displays the license before installation. `THIRD_PARTY_NOTICES.md` now includes full upstream
  licence texts and component copyright notices, including MPL-2.0 source-availability
  information.
- Public documentation and screenshots updated for the English demonstration project
  *The Glass Harbor*.

### Known issues

- Unsigned release; SmartScreen may warn.
- WebView2 GPU-process startup instability can occur on affected Windows/GPU/WebView2/antivirus
  host states even with GPU acceleration disabled; automated startup verification of the
  sandbox-preserving configuration was not completed.
- DOCX/PDF visual rendering and the missing-WebView2 bootstrap download path remain unverified.
- The license text is prepared for owner approval; the copyright holder designation should be
  confirmed by the owner before public distribution.

## 0.13.0-rc.2 — 2026-12-18

### Changed

- Added early startup diagnostics (`%APPDATA%\com.pistorystudio.desktop\logs\startup.log`,
  rotated) with phase timings, single-instance lock information, watchdog and WebView2 liveness
  events; no prompts, manuscript text or credentials are logged.
- Added a bounded 30-second startup watchdog that clears a stuck startup instead of hanging.
- Added a Windows single-instance guard to prevent concurrent instances from conflicting over the
  WebView2 user-data directory.
- Added WebView2 process-liveness detection, automatic compatibility rendering fallback and safe
  startup mode (`--safe-mode`, `--software-rendering`, `--hardware-rendering`).
- Moved slow startup work off the user-interface thread (project open, manuscript load, scene
  read, session/proposal lists, extension status, settings, authoring profile, diagnostics) and
  added a 15-second timeout for last-project restoration.
- Added Windows Job Object containment for application-owned Pi and audio worker subprocesses.
- Updated Installation, Troubleshooting and Startup Recovery documentation.

### Notes

- `0.13.0-rc.2` compatibility rendering disabled the GPU sandbox. That configuration is a
  security-boundary reduction and is replaced by the sandbox-preserving configuration in
  `0.13.0-rc.4`.

## 0.13.0-rc.1 — 2026-12-17

First public Windows pre-release package.

### Highlights

- Manuscript editor, project/chapter/scene organisation and manuscript version history.
- Story bible, characters, relationships, timeline and narrative planning.
- Persistent derived story memory, dynamic context retrieval and Context Inspector.
- Specialist writing roles and Writing Studio workflows with author approval of proposals.
- Continuity checking and canon enforcement (deterministic and optional AI reviewer).
- Role-specific model management with local provider readiness checks and a shared inference
  scheduler.
- Novel Production for multi-scene drafting with durable budgets and conservative attempt
  accounting.
- Optional local Whisper-compatible speech recognition and CosyVoice 2 narration (disabled by
  default; not bundled).
- DOCX, EPUB 3, PDF, Markdown and plain-text export.
- Project snapshots, verified backups, restore and recovery.
- Per-user NSIS Windows installer with Start Menu/Desktop shortcuts, uninstaller, embedded
  WebView2 bootstrapper and bundled user documentation; portable ZIP archive.
- First-run setup assistant, grouped navigation, About dialog and application icon.

### Known issues

- Unsigned installer; possible SmartScreen warning.
- Release builds compile out test fixtures, provider payload capture and development bypasses.
