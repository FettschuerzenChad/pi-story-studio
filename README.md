<p align="center">
  <img src="assets/application-icon.png" alt="Pi Story Studio icon" width="128" height="128" />
</p>

<h1 align="center">Pi Story Studio</h1>

<p align="center"><strong>Your stories. Your models. Your computer.</strong></p>

<p align="center">
  <a href="../../releases"><img src="https://img.shields.io/badge/Release-0.13.0--rc.4-orange?style=for-the-badge" alt="Release 0.13.0-rc.4" /></a>
  <a href="#system-requirements"><img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=for-the-badge" alt="Windows 10 and 11 x64" /></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/License-Freeware-2EA44F?style=for-the-badge" alt="Proprietary freeware license" /></a>
  <a href="#privacy"><img src="https://img.shields.io/badge/AI-Local--first-8B5CF6?style=for-the-badge" alt="Local-first AI" /></a>
  <a href="https://tauri.app/"><img src="https://img.shields.io/badge/Built%20with-Tauri-FFC131?style=for-the-badge&logo=tauri&logoColor=white" alt="Built with Tauri" /></a>
</p>

<p align="center">
  A local-first AI-powered novel-writing environment for Windows, built around the Pi agent harness.
</p>

![Pi Story Studio manuscript editor](screenshots/manuscript-dark.png)

> **Release status: pre-release (`0.13.0-rc.4`).** This is a release candidate for Windows 10/11
> x64, distributed as unsigned binaries. It is not yet a stable 1.0 release. Pi Story Studio is proprietary freeware, available free of charge for personal and commercial use. The application is distributed in binary form. See LICENSE.txt and THIRD_PARTY_NOTICES.md for details.
> Source code is not published; this repository distributes release binaries, documentation and
> release notes. See [Known limitations](#known-limitations) and [License](#license).

## Download

Release files are published on the [GitHub Releases page](../../releases).

| File | Description |
| --- | --- |
| `Pi_Story_Studio_0.13.0-rc.4_x64_Setup.exe` | Windows x64 per-user installer (no administrator rights required) |
| `Pi_Story_Studio_0.13.0-rc.4_x64_Portable.zip` | Portable archive: executable plus documentation, no installation |
| `SHA256SUMS.txt` | SHA-256 checksums for the release files |

The installer and portable archive include `LICENSE.txt` and `THIRD_PARTY_NOTICES.md`. The
installer displays the Pi Story Studio Freeware License for review before installation.

After downloading, verify the checksum before running anything (Windows PowerShell):

```powershell
Get-FileHash -Algorithm SHA256 ".\Pi_Story_Studio_0.13.0-rc.4_x64_Setup.exe"
Get-FileHash -Algorithm SHA256 ".\Pi_Story_Studio_0.13.0-rc.4_x64_Portable.zip"
```

Compare the output with the matching line in `SHA256SUMS.txt`.

> **Unsigned installer.** The release binaries are not code-signed, so Windows SmartScreen may
> warn about an unknown publisher. Only run a file obtained from this repository's Releases page
> and only if its SHA-256 checksum matches. No self-signed certificate is used to imply publisher
> trust.

More detail: [Installation Guide](docs/INSTALLATION.md) · [User Guide](docs/USER_GUIDE.md) ·
[Troubleshooting](docs/TROUBLESHOOTING.md) · [Startup Recovery](docs/STARTUP_RECOVERY.md).

## Features

- **Rich manuscript editor** — TipTap-based editor with Markdown persistence, autosave with
  recovery drafts, external-modification handling, find and replace, distraction-free mode and
  configurable typography.
- **Project, chapter and scene organisation** — projects live in ordinary folders you choose;
  volumes, chapters and scenes have stable identifiers and your accepted manuscript is always the
  files in your project folder.
- **Story bible** — characters, locations, organisations, objects, world rules, events, canon
  facts, knowledge records and ideas, with canon/provenance status, entity histories and
  manuscript evidence.
- **Character and relationship management** — distinct objective canon, character knowledge and
  reader knowledge, relationship beliefs and histories, temporal anchors and query support.
- **Narrative planning and timelines** — story vision, planning preferences, structure, plot arcs,
  plot threads, foreshadowing setups and payoffs, milestones, chapter and scene plans, outline,
  corkboard, thread overview and progress.
- **Persistent story memory** — derived scene, chapter, volume, story-so-far, character and thread
  summaries that are reviewable, rebuildable and never treated as canon until you approve them.
- **Dynamic context retrieval** — task- and scope-aware context packages with deterministic
  lexical retrieval, entity/alias resolution, temporal and viewpoint/knowledge filtering,
  concealment constraints, token budgets and provenance, inspectable in the Context Inspector.
- **Specialist AI writing roles** — Planner, Writer, Critic, Editor, Continuity Reviewer and
  Memory Summarizer run sequentially in isolated Pi processes with restricted tool groups.
- **Role-specific model assignments** — assign a model profile to each role globally, per project
  or per workflow; single-model operation remains the default and explicit fallbacks are optional.
- **Automated writing, reviewing and revision** — Writing Studio presets (Quick, Standard,
  Detailed, Custom), tasks for scene writing, continuation, rewriting, reviewing and revision,
  bounded revision loops, pause/stop/cancel/resume/retry controls and staged proposals.
- **Continuity and canon enforcement** — deterministic checks over structured data plus an
  optional AI Continuity Reviewer, evidence validation, freshness tracking, advisory and strict
  enforcement modes and author-managed resolutions.
- **Autonomous multi-scene drafting** — Novel Production drives ordered scene queues in
  supervised, batch or autonomous-draft modes with durable budgets, conservative accounting of
  interrupted attempts, provisional run-scoped context and review boundaries.
- **Optional local speech recognition** — Whisper-compatible transcription from an existing local
  Python environment, disabled by default.
- **Optional local speech synthesis and narration** — CosyVoice 2 synthesis from an existing local
  installation, with voice profiles, segmented manuscript narration, caching and WAV export,
  disabled by default.
- **Export** — DOCX, EPUB 3, PDF, Markdown and UTF-8 plain text, with editable presets, preview,
  explicit handling of provisional sources, overwrite confirmation and cancellation safety.
- **Manuscript version history** — deduplicated per-scene versions, notes, pinning, comparison and
  restoration that preserves the current text as a protected pre-restore version.
- **Project snapshots and verified backups** — portable `.pssbackup.zip` archives with per-file
  SHA-256 verification, restore to a new location, protected in-place restore with recovery
  journal, and opt-in local automatic backups.
- **Dark and light themes** — consistent styling across all workspaces.

## Screenshots

All screenshots were captured at 1920 × 1080 from the built `0.13.0-rc.4` Windows application
using the same original English demonstration project, *The Glass Harbor*. They are not real
inference results and contain no personal data. The demonstration project is not bundled with
the installer or portable archive.

| Manuscript (dark) | Manuscript (light) |
| --- | --- |
| ![Manuscript editor dark](screenshots/manuscript-dark.png) | ![Manuscript editor light](screenshots/manuscript-light.png) |

| Writing Studio | Novel Production |
| --- | --- |
| ![Writing Studio](screenshots/writing-studio-dark.png) | ![Novel Production](screenshots/novel-production-dark.png) |

| Proposals | Story Bible |
| --- | --- |
| ![Proposals](screenshots/proposals-dark.png) | ![Story Bible](screenshots/story-bible-dark.png) |

| Plot Outline | Continuity |
| --- | --- |
| ![Plot Outline](screenshots/plot-outline-dark.png) | ![Continuity](screenshots/continuity-dark.png) |

| Export | Voice & Audio settings (both features disabled by default) |
| --- | --- |
| ![Export](screenshots/export-dark.png) | ![Voice and Audio settings](screenshots/voice-audio-disabled-dark.png) |

## System requirements

### Core application

- Windows 10 (version 1903 or later) or Windows 11, x64.
- The release was built and exercised on Windows 10 Pro build 19045 x64. Windows 11 uses the same
  WebView2 runtime and is expected to work, but was not separately verified during this release
  cycle. 32-bit Windows, Windows on ARM, Linux and macOS are not supported.
- Microsoft Edge WebView2 Runtime (included with Windows 11 and current Windows 10; the installer
  embeds the WebView2 bootstrapper for machines where it is missing).
- A few hundred megabytes of free disk space for the application, projects, backups and exports.

### AI authoring (optional)

- An installed **Pi agent runtime** (tested with Pi 1.10.x). Pi Story Studio does not bundle Pi.
- A configured **local inference provider** and language model, for example a local `llama.cpp`
  server. Pi Story Studio does not start, stop, load or unload models or servers, and does not
  bundle model weights.
- Hardware requirements depend primarily on the model you choose to run. The application itself
  is a desktop shell and text editor; no particular GPU or memory size is required for text-only
  use or for AI authoring with a small model. Larger models require correspondingly more memory
  and, ideally, a suitable GPU.

### Optional voice features

- **Speech recognition:** an existing local Python environment with `openai-whisper` and a local
  Whisper model file; a microphone for recording.
- **Speech synthesis:** an existing local Python environment with CosyVoice 2, its models and
  `wetext`, and an NVIDIA CUDA GPU; reference audio for voice profiles.
- Neither Python nor any audio models are bundled or required for text-only operation.

## Getting started

1. **Install Pi Story Studio.** Run the setup executable (per-user, no administrator rights) or
   extract the portable archive and run `pi-story-studio.exe`.
2. **Install or configure a compatible Pi runtime** if you want AI authoring. Install Pi for your
   user or select `pi.cmd` / `pi.exe` under **Settings → Pi agent**. Manual writing, story bible,
   planning, export, version history and backups work without Pi.
3. **Configure a compatible local inference provider** in Pi's own configuration (for example a
   local `llama.cpp` server endpoint in Pi's `models.json`). Pi Story Studio reads Pi's
   configuration without modifying it. Endpoints are classified in Model Management; loopback
   endpoints are authorized by default and other endpoints require your explicit authorization.
4. **Start the language model** with your own local runtime. Pi Story Studio never starts,
   restarts or stops model servers.
5. **Create or open a story project.** Projects are ordinary folders you choose; your accepted
   manuscript, story bible, plans and history stay there.
6. **Connect the Writing Assistant** when you want AI assistance. You can reopen **Settings →
   Setup & diagnostics** at any time to check the detected Pi runtime and model configuration.

Manual manuscript editing, story bible, planning, export, version history and backups remain
available without any AI inference, Python or network connection.

## Optional voice features

Speech recognition and speech synthesis are independent, optional components. Both are disabled by
default, and neither is required for startup or core functionality.

- Enable them only under **Settings → Voice & Audio** when you already have a compatible local
  Python environment and models installed.
- No audio models, Python environments or package downloads are bundled with the installer or
  portable archive.
- Transcription results are shown for review and are never inserted into your manuscript without
  explicit confirmation; transcripts are not auto-submitted by default.
- Speech synthesis and GPU-bound recognition jobs coordinate with the application's inference
  scheduler instead of competing with active chat or writing workflows.

## Privacy

Pi Story Studio is local-first:

- Story projects, manuscript, story bible, planning records, version history and backups are stored
  in local folders you choose. Application settings and logs are stored locally under
  `%APPDATA%\com.pistorystudio.desktop`.
- There are no built-in accounts, cloud storage or telemetry, and no cloud dependency is required.
- AI authoring uses an installed Pi runtime and the provider you configure. With a local provider
  (for example a local `llama.cpp` server on loopback), inference stays on your computer. If you
  configure an external provider in Pi, whichever data that provider receives is governed by that
  provider's terms; Pi Story Studio does not itself upload your work anywhere.
- The language model receives only the application's approved Story Studio tools (read and
  propose); it has no approval, deletion, shell, filesystem or network tools.
- Authentication tokens for the application's local project service are generated per runtime,
  passed only to the application-owned Pi process environment and never logged.
- Prompts, manuscript prose and provider payloads are not logged by default. Release builds do not
  include test fixtures, provider payload capture or development bypasses.
- A working directory is not an operating-system sandbox. A locally running model process has the
  same user permissions as any other desktop program.

## Known limitations

- **Pre-release software.** This is release candidate `0.13.0-rc.4`. Behaviour, project formats
  and interface details may still change before a stable release.
- **WebView2 rendering compatibility.** Pi Story Studio renders its interface with Microsoft Edge
  WebView2. On some combinations of Windows update state, graphics driver, antivirus and WebView2
  runtime, the WebView2 GPU process can crash during startup even when GPU hardware acceleration
  is disabled for the interface. Compatibility rendering uses only `--disable-gpu` (no sandbox
  is disabled) and is available under **Settings → Appearance → Rendering**; `--software-rendering`
  and `--safe-mode` are also available as per-launch switches. If the interface fails to start,
  update Windows, your graphics driver and the WebView2 runtime, then follow
  [Troubleshooting](docs/TROUBLESHOOTING.md) and [Startup Recovery](docs/STARTUP_RECOVERY.md).
  Automated startup verification of the sandbox-preserving configuration was not completed on
  the development workstation, although manual startup works.
- **Upstream WebView2 feature defaults.** Tauri/wry's default browser arguments disable the
  embedded Edge mini-menu, PDF OOUI and SmartScreen protection feature flags
  (`msWebOOUI`, `msPdfOOUI`, `msSmartScreenProtection`). These defaults originate from the
  upstream framework and are not sandbox changes; compatibility rendering repeats them because
  custom browser arguments replace the framework defaults.
- **Unsigned release.** The installer and executable are not code-signed, so Windows SmartScreen
  may show a warning. Verify SHA-256 checksums before running.
- **Model-dependent writing quality.** Output quality, speed, context length and memory use depend
  on the local model and provider you choose. No model is bundled or recommended as universally
  suitable, and Pi Story Studio does not benchmark model quality.
- **Audio backend limitations.** Whisper and CosyVoice 2 are optional adapters over existing local
  installations. They were verified on one workstation configuration, not across all Python,
  model, GPU or voice variants; subjective voice quality has not been broadly evaluated.
- **Export rendering verification.** DOCX and PDF exports are structurally validated, but were not
  visually compared in Microsoft Word or a PDF layout viewer in this environment. PDF export
  embeds full local Windows TrueType font files (no subsetting) and reports missing glyphs.
- **Autonomous drafting scope.** Novel Production has been verified with a short real two-scene
  local production run and with larger deterministic fixtures. It has not been demonstrated by
  generating and evaluating a complete novel through real inference.
- **Missing WebView2 bootstrap download.** The installer embeds the WebView2 bootstrapper, but
  the download path on a machine without WebView2 was not exercised on a clean virtual machine.
- **WebView2 runtime downloads.** The installer may need temporary network access once if
  WebView2 is missing on an older Windows installation. Normal operation after that works
  offline.

## Acknowledgements

Pi Story Studio builds on third-party and platform components. Their licences, copyright notices
and full upstream licence texts are provided in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

- [Pi agent harness](https://github.com/earendil-works/pi) ([pi.dev](https://pi.dev)) — the agent
  runtime and documented RPC protocol used for AI authoring. Pi is installed separately.
- [Tauri](https://tauri.app) and [Wry](https://github.com/tauri-apps/wry) — desktop shell, IPC and
  WebView2 integration.
- [TipTap](https://tiptap.dev) and [ProseMirror](https://prosemirror.net) — manuscript editor.
- [React](https://react.dev) — user interface rendering.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — common local inference provider (optional,
  not bundled).
- [OpenAI Whisper](https://github.com/openai/whisper) and
  [CosyVoice](https://github.com/FunAudioLLM/CosyVoice) — optional local speech components
  (installed separately, not bundled).
- Microsoft Edge WebView2 — embedded web runtime on Windows.

These projects are independent of Pi Story Studio. Their inclusion or mention does not imply
affiliation, endorsement or official sponsorship.

## License

Pi Story Studio is proprietary freeware, available free of charge for personal and commercial use. The application is distributed in binary form. See LICENSE.txt and THIRD_PARTY_NOTICES.md for details.

The original Pi Story Studio application is proprietary, closed-source freeware licensed under
the **Pi Story Studio Freeware License — Version 1.0**; it is not open-source software. The full
terms are in [LICENSE.txt](LICENSE.txt). In summary, the license permits free personal,
educational, professional and commercial use, installation on multiple computers, personal
backup copies, and commercial publication of manuscripts created with the application without
royalties. Pi Story Studio claims no ownership of user manuscripts or generated content. Resale,
redistribution of the application itself, and distribution of modified or rebranded versions are
prohibited without permission, subject to mandatory statutory rights.

Bundled and separately installed third-party components remain under their own licences and are
not governed by the Pi Story Studio Freeware License. See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the full component notices and licence texts.
