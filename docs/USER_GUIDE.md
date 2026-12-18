# Pi Story Studio — User Guide

Pi Story Studio is a local-first Windows desktop writing studio for long-form fiction.
Manuscript editing, story bible, narrative planning, context and memory, continuity checks,
writing workflows, novel production, export, version history and verified backups all run on
this computer.

AI authoring uses an **installed Pi agent runtime** and **your own local model**. Optional
speech recognition (Whisper) and speech synthesis (CosyVoice 2) are **disabled by default** and
are not required for any core feature.

Pi Story Studio is proprietary freeware, available free of charge for personal and commercial use. The application is distributed in binary form. See LICENSE.txt and THIRD_PARTY_NOTICES.md for details.

The original application is proprietary and not open-source software; third-party components
remain under their own licences.

---

## 1. Installation

1. Run the Windows setup executable, for example `Pi_Story_Studio_0.13.0-rc.3_x64_Setup.exe`.
2. Installation is **per user** by default (`%LOCALAPPDATA%\Pi Story Studio`). No
   administrator rights are required for installation or normal use.
3. The installer creates a **Start Menu shortcut** and a **Desktop shortcut**.
4. The application is registered in Windows *Installed apps* with an uninstaller.

Windows 11 and current Windows 10 x64 include **Microsoft Edge WebView2**, which the interface
needs. The installer embeds the WebView2 bootstrapper: if WebView2 is missing on an older
machine, the installer needs network access to fetch it once. It never needs network access
after that for local writing.

The release is **unsigned** unless stated otherwise in the release notes. Windows SmartScreen
may show a warning for an unsigned installer; choose *More info → Run anyway* only if you
obtained the installer from a source you trust and its SHA-256 checksum matches the published
`SHA256SUMS.txt`.

### System requirements

- Windows 10 (1903 or later) or Windows 11, x64. The release was built and exercised on
  Windows 10 Pro build 19045 x64; other Windows versions were not separately verified.
- Microsoft Edge WebView2 (included with Windows 11 and current Windows 10).
- ~150 MB free disk space for the application, plus space for your projects, backups, exports
  and (if used) local models.
- Optional AI authoring: an installed Pi agent runtime (1.10.x tested) and a configured local
  model provider (for example a local llama.cpp server).
- Optional speech: an existing local Python environment with `openai-whisper` and/or
  CosyVoice 2. Not installed or bundled by Pi Story Studio.
- Hardware requirements (memory, GPU/VRAM, disk) depend primarily on the language model you
  choose to run. The application itself is a desktop shell and text editor; no particular GPU
  or memory size is required for text-only use or for AI authoring with a small model.

The installed application does **not** require Node.js, npm, Rust, Cargo, Visual Studio build
tools, Git or Python. Python is needed only if you enable optional speech features.

---

## 2. First launch

On first launch a short **setup assistant** appears. It runs only read-only, non-generative
checks and reports:

- whether the **Pi runtime** was found;
- whether **local models** are configured in Pi's `models.json` (read only);
- whether optional **speech** features are enabled (off by default);
- where projects and application settings are stored.

The assistant **never** starts inference, downloads models, installs packages, edits global Pi
configuration, starts or stops servers, or enables speech. You can:

- **Create a new story**;
- **Open an existing project**;
- open **Model Management**;
- **Skip — use text-only mode**.

Skipping or finishing stores your choice; the assistant is not shown again automatically. You
can reopen it at any time from **Settings → Setup & diagnostics**. The **About** dialog
(sidebar footer or Settings) shows version, build, platform, data directory and log path.

---

## 3. Core concepts

| Term | Meaning |
| --- | --- |
| **Accepted manuscript** | Saved scene prose in the project folder. This is the authoritative text. |
| **Provisional draft** | Generated prose kept in a workflow or Novel Production run. Never part of the manuscript until you approve it. |
| **Pending proposal** | A proposed manuscript, story-bible or planning change waiting for your explicit approval. |
| **Established canon** | Story-bible entries with status `canon` (character facts, world rules, events, relationships, knowledge). |
| **Derived memory** | Compact summaries of accepted prose. Derived, reviewable, rebuildable; never canon. |

Only you can approve proposals. The language model has no approval, overwrite or deletion tool.

---

## 4. Projects

- **New story** creates a project folder with a manifest, manuscript index and storage for
  bible, planning, proposals, history and derived data.
- **Open** selects an existing project folder.
- The **Project** selector lists recent projects. The most recently used project reopens on
  next start if it is still available; if it is missing or needs attention you get a clear
  warning instead of silent data loss.
- Older project formats are opened through Pi Story Studio's explicit migration/adoption/repair
  actions. Projects are never silently downgraded.

Your work is stored in **project folders you choose**. Application settings live separately in
`%APPDATA%\com.pistorystudio.desktop`. Uninstalling the application never deletes projects,
backups, exports or global Pi configuration.

---

## 5. Configuring Pi (for AI authoring)

AI authoring (Chat, Writing Studio, Novel Production, AI continuity review) needs the Pi agent
runtime.

- If Pi is installed (for example the managed Pi install or a global npm install on `PATH`),
  Pi Story Studio finds it automatically and shows the version in *Settings → Pi agent*.
- If Pi is elsewhere, pick the executable (`pi.cmd` / `pi.exe`) in *Settings → Pi agent*.
- If Pi is missing, the assistant says so honestly: **AI authoring is unavailable**, while
  manual writing, story bible, planning, export, version history and backups continue to work.
- Pi Story Studio never edits `~/.pi/agent/settings.json`, `models.json` or `auth.json`.

---

## 6. Configuring local models

Open **Model Management** in the sidebar:

1. **Configured providers and models** lists what Pi's `models.json` declares (read only).
   Endpoints are classified: loopback (local) is authorized by default; private-network and
   external endpoints need explicit authorization by you.
2. **Model profiles** let you create named configurations and **check readiness** without
   generating text. Readiness distinguishes "provider unreachable", "model loading", "model
   unavailable" and "ready". Configured aliases do not prove which model is loaded; the
   provider-reported served identity is shown and mismatches are reported.
3. **Role assignments** let you assign a profile to a specialist role (Writer, Planner, Critic,
   Editor, Continuity Reviewer, Memory Summarizer) globally, per project or per workflow.
   Single-model operation is the default; multiple endpoints are optional.
4. Context limits are derived from the assigned model's advertised/effective limit, not
   invented.

Pi Story Studio does not start, stop, load or unload models or servers, and does not invent
sampling controls that the provider does not support.

---

## 7. Manuscript editing

- **Manuscript** shows the volume/chapter/scene tree and the TipTap editor.
- Edits auto-save with a debounce. **Saved** is shown only after the backend persisted the
  scene. Unsaved changes show as unsaved.
- The assistant (right panel) can be hidden or shown with **Hide assistant / Assistant**.
- If a scene file is changed on disk after loading, you get an explicit conflict dialog:
  reload the disk version or overwrite with your version (a recovery copy is kept).
- Deleted chapters/scenes go to **Recently deleted manuscript items** and can be restored.
- **Distraction-free** mode hides the side panels; editor font size, line height and width are
  in *Settings → Projects and appearance*.

### Version history

The Manuscript workspace includes **Version history**. Every explicit save, accepted proposal,
restoration and periodic checkpoint adds a version (identical content is stored once). You
can preview, annotate, pin/protect and restore a version. Restoring asks for confirmation,
keeps the current text as a protected pre-restore version, and invalidates dependants such as
pending proposals, continuity findings and workflows.

---

## 8. Story bible and planning

- **Characters**, **Story Bible** and **Timeline** manage entries: characters, locations,
  organizations, objects, world rules, events, canon and knowledge records, with provenance,
  statuses (`idea`, `planned`, `canon`, `disputed`, `superseded`, `archived`) and histories.
  Character knowledge, reader knowledge and objective canon are distinct.
- **Plot Outline** manages vision, planning preferences, structure units, plot arcs, threads,
  foreshadowing setups and payoffs, milestones, chapter plans, scene plans, outline,
  corkboard, thread overview and progress. Planning records can be linked to real manuscript
  chapters/scenes; creating a chapter from a plan requires an explicit action and writes no
  prose.
- Changes requested from the assistant arrive as **Proposals** for your approval.

---

## 9. Proposals and author approval

**Proposals** shows pending changes with a structured before/after comparison (line diff for
prose, field-level diffs for bible and planning). You can accept or reject, open the target
scene, or copy text. Approval re-validates base revisions and structure: stale proposals
cannot overwrite newer edits. Rejecting leaves accepted data unchanged. All accepted changes
are journaled with rollback on failure.

---

## 10. Writing Studio

**Writing Studio** runs a deterministic director around specialist Pi roles:

- **Presets**: Quick (Writer), Standard (Writer, Critic, conditional Editor), Detailed
  (conditional Planner, Writer, Critic, Editor), Custom.
- **Tasks**: write scene, write unplanned scene, continue scene, rewrite passage, rewrite
  scene, review prose (no proposal), revise prose.
- **Instructions**: author instructions, word target, output limits, revision limit (0–3),
  continuity review (optional, off by default).
- Each role runs sequentially in an isolated Pi subprocess with a restricted tool group. One
  context package is assembled and reused; mandatory-context overflow stops before inference.
- **Phase stream** shows real phases, drafts, critiques and the final proposal. Nothing is
  written to the manuscript automatically: the result is a pending Proposal.
- If the assigned model is not ready, the workflow pauses in **Waiting for model** and
  continues only after you recheck/resume.
- An interrupted workflow is kept with checkpoints after restart and **never resumes
  inference automatically**.

---

## 11. Novel Production

**Novel Production** drives multi-scene drafting on top of Writing Studio:

- **Scope**: selected scene plans, chapters, a structure unit, a volume, the entire outline
  or an ordered queue, with start/end and maximum scene limits.
- **Modes**: supervised (one scene, then review), batch (configured scene count, then review)
  and autonomous draft (runs until a checkpoint/budget stop).
- Budgets: generated tokens, inference requests, elapsed inference time, specialist
  executions, per-role output limits. When a budget is reached the run stops and asks you.
- Provisional context: earlier drafts and provisional summaries of the same run can inform
  later scenes. They are labelled as provisional and never become canon. If an upstream
  draft/proposal is rejected or a source changes, downstream drafts are marked stale and
  cannot be applied until reviewed.
- Memory Summarizer produces a validated structured summary per scene; promotion into derived
  memory requires your explicit approval.
- Inference attempts are reserved durably before a role starts. Failed, cancelled or
  interrupted attempts are accounted conservatively (reserved or known usage, whichever is
  larger) and can be reconciled with measured evidence. Budgets are never silently restored.
- A production run never resumes inference automatically after restart.

---

## 12. Context and memory

- **Context** (Context Inspector) shows how the context package for a request is assembled:
  task/scope, retrieved story records, temporal and viewpoint/knowledge filters, token budget,
  included/omitted sources and provenance. You can rebuild the derived retrieval index.
- **Memory** lists derived summaries with freshness, authority and source references. You can
  review, edit, refresh, archive, recoverably delete and propose summaries for review. Memory
  is derived data: authoritative manuscript, bible and plans always take precedence.

---

## 13. Continuity checking

**Continuity** runs deterministic checks over structured data (chronology, character state and
ownership, relationships, knowledge, world-rule exceptions, thread and setup/payoff
obligations, stale realization evidence, stale memory, concealment conflicts) and an optional
AI reviewer phase. Findings show severity, confidence, origin, evidence and freshness. You can
resolve, dismiss or override findings; decisions are invalidated when the underlying sources
change.

Enforcement modes: **advisory** (default) reports findings; **strict** blocks proposal
application/finalization for confirmed deterministic critical findings relevant to the target;
**off** disables checks. AI allegations never become blocking automatically.

---

## 14. Optional speech: Whisper and CosyVoice 2

Both features are **disabled by default**. Text-only operation needs no Python, no models and
no microphone. Enable them only in **Settings → Voice & Audio** when you already have:

- **Recognition**: a local Python environment with `openai-whisper` and a local Whisper model
  file, plus a working microphone for recording.
- **Synthesis**: a local Python environment with CosyVoice 2, its model and wetext, and an
  NVIDIA CUDA GPU; reference audio for voice profiles.

What you can do when enabled:

- Record from the microphone (explicit start/stop/cancel, bounded duration) or import a
  selected local WAV for transcription. Transcripts go to the composer for review; nothing is
  auto-submitted by default.
- Dictate into the manuscript with preview and explicit confirmation.
- Read assistant answers aloud (visible answer text only), preview voice profiles, and
  narrate a selection, scene, chapter or several scenes/chapters with deterministic
  segmentation, caching and WAV export.
- GPU-heavy audio jobs share the application inference scheduler with chat/workflows and wait
  when it is busy. Audio workers are process-scoped: models load lazily and are released when
  the worker exits.

Pi Story Studio never installs Python packages, downloads models, scans drives or modifies
your Python environments or global Pi configuration.

---

## 15. Export

**Export** writes your accepted manuscript:

- **DOCX**, **EPUB 3**, **PDF**, **Markdown** and **UTF-8 plain text**.
- Sources: whole manuscript, selected chapters/scenes, or an explicit provisional draft
  version / production-run draft. Accepted and provisional sources are always labelled.
- Pending proposals, story-bible and planning data are never included in accepted exports.
- PDF uses embedded local Windows TrueType fonts and produces searchable Unicode text. Full
  font files are embedded in exported PDFs (no subsetting); check the font's licence if you
  distribute PDFs. Fonts are not bundled with the installer.
- TOC is static (no page numbers). There is no PDF/A, X-UA or print certification claim.
- Pending-proposal application and other mutation guards are respected; exports are written to
  a temporary file and finalized, and never overwrite an existing file without your explicit
  confirmation.

Conversions are implemented in Rust locally. Word, LibreOffice, Calibre or Python are not
required.

---

## 16. Backups and restoration

**Project History & Backups** creates a portable ZIP archive containing the project data with a
manifest listing every file, size, SHA-256 and category.

- **Included**: manifest, manuscript, story bible, planning, proposals, accepted history,
  production/workflow state and other project data needed to reopen the project.
- **Excluded**: derived retrieval indexes and diagnostics (rebuilt on demand), temporary files
  and transactions, global Pi configuration (`~/.pi/agent`), authentication, model weights,
  Python environments, audio caches, external audio reference files and unrelated files.
- Verify an archive before restoring. Restore defaults to a **new folder**; optionally as an
  independent copy with a new project id. **In-place restore** requires no active inference/
  workflow/production, creates a verified recovery backup first and is journaled so an
  interrupted restore is recovered on next start.
- Automatic backups are opt-in, local, and only write to a destination you configured for
  that project. A backup on the same drive does not protect against drive failure — keep an
  off-drive copy.
- Restoring on another computer/drive is supported: restore the ZIP to a new location and open
  that folder.
- Retention only prunes verified backups created by the application for that project and keeps
  the newest valid one.

---

## 17. Updating and uninstalling

- **Upgrade**: run the setup executable of the newer version. Settings, projects, model
  assignments, audio configuration, backup destinations, workflow/production history and
  manuscript version history are preserved. Project formats are never silently downgraded.
  Close the running application before upgrading.
- **Uninstall**: Windows *Installed apps → Pi Story Studio → Uninstall*. Uninstallation removes
  the application and shortcuts. It does **not** delete your project folders, backups, exports,
  application settings, Pi configuration, models, Python environments or audio reference files.
  To remove application settings you may delete `%APPDATA%\com.pistorystudio.desktop` manually
  after uninstalling — only if you are sure you no longer need them.

---

## 18. Privacy and security notes

- No cloud services, accounts or telemetry are used.
- No authentication secrets, prompts or manuscript content are logged by default; diagnostics
  are local and redact tokens.
- The language model receives only the 48 approved Story Studio tools (read/propose), never
  shell, filesystem, network or approval tools.
- Project paths are confined to the project folder by the Rust storage layer.
- A working directory is not an operating-system sandbox: a local model process runs with your
  user permissions like any other desktop program.

See `TROUBLESHOOTING.md` for help with common problems.

## License

Pi Story Studio is proprietary freeware, available free of charge for personal and commercial use. The application is distributed in binary form. See LICENSE.txt and THIRD_PARTY_NOTICES.md for details.

The Pi Story Studio application is licensed under the Pi Story Studio Freeware License —
Version 1.0 (`LICENSE.txt`). Third-party components remain under their own licences as listed
in `THIRD_PARTY_NOTICES.md`.
