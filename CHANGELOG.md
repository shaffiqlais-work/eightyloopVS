# Changelog — eightyloopVS

All notable changes to **eightyloopVS** are documented in this file by version.

---

## [v2.0.1] — 2027-01-02 (Automatic Video Prompt & Pipeline Inspector, Universal Project Auto-Sync & AI Director Attribution)

- **Automatic `✦ Video Prompt` Full Pipeline & Spec Inspector (`video-prompt-spec.mjs`, `server.mjs`, `index.html`, `studio.css`, `app.js`):** Added the **Video Prompt** button across Studio Editor, Projects Gallery cards, and the Full Video Player modal (`GET /api/projects/:slug/video-prompt` + client fallback). Automatically reads `project.eloop.json`, embedded Wan2GP MP4 `format.tags.comment` JSON via bundled `ffprobe`, QC reports, reference sheets, and keyframe chains to display AI Director attribution, PC/GPU hardware specs, full model/pipeline parameters, shot chain table, post-processing/LUFS stats, complete copy-paste prompts, full Markdown export, and 1-click **Watch Full Video**.
- **Universal Automatic Project & Render Sync (`schema.mjs`, `media-lab-tools.mjs`, `orchestrator.mjs`, `universal-compiler.mjs`, `eightyloop-mcp.mjs`):** Preserves `meta.importedRender`, `meta.importedDurationSec`, `meta.aiDirector`, and `meta.generationSpec` during schema normalization; auto-registers MP4 outputs written by `trim_transform`, `enhance_60fps`, `concat_or_mux`, `generate_media`, and `import_media(role="final-render")`; auto-extracts missing scene posters and preview audio; auto-embeds imported/rendered MP4s into preview when scenes have no clips; and upgrades preview playback (`syncPreviewVideos`, `loadedmetadata` seek retry, upcoming prefetch).
- **Auto-Open Studio Editor, Smart Render Priority & AI Director Attribution (`server.mjs`, `eightyloop-mcp.mjs`, `app.js`):** Clicking Studio Editor with no project selected automatically opens your latest project; background sync detects newly created/overwritten renders; strictly newer renders automatically supersede stale `importedRender`/`*-dm.mp4` previews; real video/QC frames beat reference sheets for gallery thumbnails; and both MCP handshakes (`clientInfo` + optional `aiDirector` arg) and in-app chat/project creation automatically record AI Director attribution.
- **Verified:** **109/109 automated tests passing** (`project-auto-sync.test.mjs` 27/27, `director-full-control.test.mjs` 30/30, `scene-model-hints.test.mjs` 24/24, `universal-24-tools-and-bugs.test.mjs` 28/28).

---

## [v2.0.0] — 2027-01-02 (LTX 2.5 22B INT8 Native Audio Cinema Stack, Control Video Guides & Structured Prompt Support)

- **LTX 2.5 22B INT8 Native Audio Stack (`hardware-profiler.mjs`, `video-gen-wan2gp.mjs`, `app.js`):** Added `ltx2_25_22B` (Dev 22B INT8) and `ltx2_25_22B_distilled` (Distilled 22B INT8) model specs, `ltx25-int8-action` download pack for 15 GB+ BF16 RTX GPUs, strict all-required-files cache validation, distilled 8-step ancestral solver presets (`1280×704` / `704×1280` / `1024×1024`, 121 frames), and automatic optimal-stack selection once cached.
- **End-to-End `controlVideoPath` Support (`schema.mjs`, `orchestrator.mjs`, `media-lab-tools.mjs`, `eightyloop-mcp.mjs`, `video-gen-wan2gp.mjs`):** Wired `controlVideoPath` through scene normalization, cache signatures, Media Lab, and MCP schemas into Wan2GP `video_prompt_type: 'V'` + `video_guide`.
- **Multiline Structured `rawPrompt` Preservation (`video-gen-wan2gp.mjs`):** Preserves multiline structured prompt blocks (`subject_definitions:`, `summary:`, `integrated_multimodal_description:`) verbatim when `rawPrompt` is enabled instead of collapsing newlines into a single line.
- **Standalone Resumable LTX 2.5 Downloader (`tools/ltx25_setup_download.py`):** Added resumable `curl.exe` weight downloader verifying exact Hugging Face file sizes for all 23 LTX 2.5 INT8 / Gemma4 / VAE / upscaler / IC-LoRA files.

---

## [v1.1.13] — 2027-01-02 (GPU-First Neural Cinema Rule, Clean Cut Audio & Fixed RTX 50XX Stage B Benchmark)

- **GPU-First Neural Cinema Rule (`eightyloop-mcp.mjs`):** Removed the Three.js story recommendation from `eightyloop_get_3d_api` and added `CRITICAL NO-SLIDESHOW & GPU-FIRST CINEMA RULE` to MCP `initialize` `instructions` so AI Directors default to real Wan2GP `ai-video` neural cinema on Tier 2–4 GPUs instead of primitive blocky Three.js cubes.
- **Clean Scene Transitions (`schema.mjs`):** Changed default scene transition SFX from `whoosh-anamorphic-fast` on every cut to `'none'` (keeping `impact-cinema-braam` on scene 1).
- **Fixed Stage B Benchmark Runner (`pc-benchmark.mjs`):** Wired Stage B to our proven `generateKeyframeBibleBatchAsync` + `generateWan2gpVideoAsync` runners so RTX 50XX flagship models (`flux2_klein_9b` + `minimax_h3_fasth3_omni_nvfp4`) benchmark cleanly without exiting with code 1.

---

## [v1.1.12] — 2027-01-01 (True Silent 1-Click Auto-Updates)

- **Silent 1-Click In-App Auto-Updates (`electron-main.cjs`):** Changed `autoUpdater.quitAndInstall(false, true)` to `autoUpdater.quitAndInstall(true, true)` across all update triggers so clicking **Restart & Update** upgrades silently in the background and relaunches `eightyloopVS` automatically without popping up the NSIS Setup Wizard.

---

## [v1.1.11] — 2027-01-01 (Fixed PC Benchmark Tier/GPU Detection, Multi-Tier Stage B Models & Clearer RTX 50XX Tier Labels)

- **Fixed PC Benchmark Tier & NVIDIA Detection (`pc-benchmark.mjs`, `server.mjs`):** Fixed `hw.quality.tier` / `hw.gpu.vendor` lookup so NVIDIA GPUs report their true Tier 2–4 and unlock full Stage B Neural GPU benchmarking instead of falling back to `tier-1` Core mode.
- **Multi-Tier Stage B Model Auto-Selection (`pc-benchmark.mjs`, `app.js`, `workers/benchmark-relay`):** Automatically benchmarks the PC's best already-cached keyframe + video specialist models (e.g. `flux2_klein_9b` + `minimax_h3_fasth3_omni_nvfp4` on RTX 50XX 16 GB+ with `0 GB` extra download) and reports the exact model IDs tested.
- **Clearer RTX 50XX 16 GB NVFP4 & Tier 3/4 UI (`hardware-profiler.mjs`, `index.html`):** Clarified Tier 3 (`10–19 GB`) vs Tier 4 (`20 GB+` or `RTX 50XX 16 GB NVFP4`), removed the false `19 GB+` offload warning on RTX 5070 Ti/5080 NVFP4 packs, and styled benchmark action buttons to match the studio theme.

---

## [v1.1.10] — 2027-01-01 (Hard Anti-Slideshow Motion Gate, RTX 50XX 4K60 Stall Fix & Redesigned Pixel-Studio Update UI)

- **Hard Anti-Slideshow Gate (`eightyloop-mcp.mjs`, `media-lab-tools.mjs`):** `eightyloop_render_video` now blocks static still-image slideshows (`user-image` / `ai-art` without code animation) by default and instructs AI Directors to animate scenes with real Wan2GP I2V motion (`mediaType: "ai-video"` + `initImagePath`) or 60FPS `procedural-2d` / `procedural-3d` / `blender-custom` animation; `eightyloop_generate_media(kind="image", attachSceneIndex=...)` now sets `mediaType = 'ai-video'` automatically.
- **Fixed Tier 3/4 (RTX 40XX / 50XX) 4K60 Scratch-Disk & Encoding Stalls (`orchestrator.mjs`):** Auto-selects fast native `1080p60` when free disk `< 45 GB` or timeline `> 25s`, switches 4K frame capture from uncompressed `png` to `jpeg` (10× smaller scratch space), and raises the render inactivity watchdog to `360s`.
- **Redesigned Pixelated Bayer-Dithered "What's New" Modal (`index.html`, `studio.css`, `app.js`, `public/assets/whats-new-hero.jpg`):** Added custom Bayer-dithered obsidian-indigo cinema hero artwork, live 3D rotating pixelated `∞` logo canvas (`mountLoop3D`), numbered feature cards, and direct GitHub release notes link.

---

## [v1.1.9] — 2027-01-01 (In-App PC Benchmark & 1-Click Community Proof Leaderboard)

- **In-App Two-Stage PC Benchmark (`pc-benchmark.mjs`, `server.mjs`, `index.html`, `studio.css`, `app.js`):**
  - **Stage A (Studio Core · ~20s · 0 GB):** Measures real FFmpeg `1080p60 libx264` encode speed (`fps` + wall time) and `Kokoro-82M` offline voice synthesis on any PC (Tier 1–4).
  - **Stage B (Neural GPU · Optional):** Runs fixed-seed `Flux 2 Klein 4B` keyframe + `Wan 2.2 5B FastWan` clip while sampling live `nvidia-smi` telemetry (peak VRAM, GPU utilization, max temperature).
  - **Missing-Model Popup:** Prompts users with exact missing GB and offers **Download & Auto-Start Benchmark** (reusing existing PC weights) or **Run Studio Core Only**.
- **1-Click Community Submission & Auto-Updating Leaderboard (`workers/benchmark-relay`, `.github/workflows/benchmark-approve.yml`):**
  - Submits strictly sanitized hardware + timing metrics (zero usernames, file paths, or API keys) in 1 click via Cloudflare Worker (`eightyloopvs-bench`) — no GitHub login required — with automatic fallback to pre-filled GitHub Issue, **Copy Markdown**, and **Save JSON**.
  - Maintainer adds the `approved` label on GitHub to automatically publish the verified row to the public `README.md` Community Benchmarks leaderboard and `benchmarks.json`.

---

## [v1.1.8] — 2027-01-01 (Built-In Automatic Visual Self-QC Loop, 1-Call Key-Scenes Preview & Real In-App Vision Eyes)

- **Automatic Inline 12-Frame QC Sheet on Render Completion (`eightyloop-mcp.mjs`, `job-worker.mjs`):** `eightyloop_render_video` and `eightyloop_get_render_status` now automatically attach the compressed 12-frame QC contact sheet JPEG + `visualReviewChecklist` + active `recommendedNextStep` (`includeQcImage: true` by default) so vision AIs immediately see their finished video with zero extra tool calls.
- **1-Call Key-Scenes Multi-Preview + Live DOM Layout Audit (`director-toolbox.mjs`, `eightyloop-mcp.mjs`):** Calling `eightyloop_preview_scene({ slug })` without `sceneIndex` automatically samples up to 4 key scenes across the timeline in **one** 3s browser launch (also supports explicit `sceneIndices: [0, 3, 7]`) and runs live DOM checks (`layoutWarnings`, `frameDiagnostics`) for clipped/overflowing text, broken `<img>`, and unready `<video>` elements — benefiting both vision and text-only models.
- **Real Multimodal Vision Eyes for In-App 24-Tool Agent (`llm-harness.mjs`):** Upgraded `runInAppMcpAgentTurn` (`maxSteps: 14`) so In-App Gemini, OpenAI, Anthropic Claude, Qwen-VL, and OpenRouter actually receive inline preview/QC images instead of discarded text placeholders, with automatic text-only safety for DeepSeek/non-vision models and HTTP 400 vision auto-fallback.
- **Built-In Default Quality Workflow Everywhere (`eightyloop-mcp.mjs`, `llm-harness.mjs`, `app.js`):** Baked the automatic pre-render preview + post-render QC loop into MCP `initialize` `instructions`, active `recommendedNextStep` nudges on `set_world_2d` / `set_scene_animation` / `set_scene_3d` / `set_scene_blender` / `prepare_media` / `render_video`, the In-App 24-Tool Agent system prompt, and the 1-click **Copy HTTP Agent Guide**.
- **Verified:** **81/81 E2E assertions passing** (`universal-24-tools-and-bugs.test.mjs` 27/27 including real Anthropic/OpenAI vision forwarding + DeepSeek text-only guard, `director-full-control.test.mjs` 30/30, `scene-model-hints.test.mjs` 24/24).

---

## [v1.1.7] — 2027-01-01 (Universal 24-Tool AI Studio, Zero-Poll Token Saver & Zero-Duplicate PC Auto-Setup)

- **Universal 24-Tool MCP Engine + Local HTTP Bridge + In-App 24-Tool Agent (`eightyloop-mcp.mjs`, `media-lab-tools.mjs`, `llm-harness.mjs`, `server.mjs`, `mcp-connectors.mjs`):**
  - **2 New Specialist Tools (24 total):** `eightyloop_generate_media` (voice line with `exactDurationSec`, 1–4 candidate images across seeds, standalone Wan2GP clip, 4K/60fps `capture-ui.mjs`) and `eightyloop_media_tools` (`probe` with raw-grayscale luma + EBU R128 LUFS, `extract_frames`, `trim_transform`, `enhance_60fps`, `concat_or_mux`).
  - **100% Cross-Provider Strict Schemas & Dual Stdio Framing:** Audited every property across all 24 tools for Gemini, OpenAI/Codex, Anthropic, DeepSeek, and Qwen; fixed `chainKeyframe` type; stripped 204 KB duplicate icons from `tools/list` (`88.5%` smaller); added UTF-8 byte-accurate `Content-Length` + `\n` auto-detected stdio framing.
  - **Universal Access Everywhere:** Added Streamable HTTP MCP & REST API (`GET/POST /mcp`, `GET /api/mcp/tools`, `POST /api/mcp/call`) with 1-click **Copy HTTP Agent Guide**, In-App **`🛠️ 24-Tool Agent`** mode across Gemini/OpenAI/Claude/DeepSeek/Qwen/Groq/OpenRouter/Ollama, **Alibaba Qwen (DashScope)** provider card, and 1-click MCP connectors for **Qwen Code CLI, Cline, Roo Code, and Continue** (10 connectors total).
- **Zero-Poll Client-Aware Long-Hold (`eightyloop-mcp.mjs`):** Eliminates `get_render_status` polling token burn by holding `prepare_media`/`render_video` up to **240s–300s** (with 0-token progress heartbeats) on long-timeout MCP clients, HTTP `/mcp`, and In-App Agent, and **48s** (with ~75% smaller interim JSON) on Claude Desktop.
- **14 Workflow & Reliability Fixes:** Surgical `scenePatches`/`sceneOps` (zero field wipes on partial updates), imported audio auto-lock (`customAudioLocked` + `skipPrepare`/`skipVoice`), `draftMode` tier fix, `forceRegenerate`/`onlyScenes` in 2D/3D/Vision stages, `<video> seeked` preview fix, Stage 2B param cache hash, `replaceRunning` job override, `clone_project`/`delete_project`, and zero blocking `*Sync` calls in `mcp-connectors.mjs`.
- **Clean 2-Step ComfyUI-Style Setup & PC-Wide Zero-Duplicate Auto-Detection (`hardware-profiler.mjs`, `setup-wan2gp.mjs`, `setup-engines.mjs`, `image-gen.mjs`, `server.mjs`, `installer.nsh`, `index.html`, `studio.css`, `app.js`):** Streamlined installer launches into a branded full-screen setup view that scans drives & existing WanGP/ComfyUI/HuggingFace folders to reuse existing tools and weights automatically (`0 GB` re-downloaded).
- **Verified:** **95/95 automated tests passing** (`universal-24-tools-and-bugs.test.mjs` 23/23, `director-full-control.test.mjs` 30/30, `scene-model-hints.test.mjs` 24/24, reliability regression suite 18/18) + fresh `EIGHTYLOOP_PACKAGED=1` PC-wide auto-detection check.

---

## [v1.1.6] — 2027-01-01 (Full-Control AI Director Toolbox — 22 MCP Tools)

- **Zero Hidden Overrides (`schema.mjs`, `video-gen-wan2gp.mjs`, `orchestrator.mjs`, `universal-compiler.mjs`):** Added `directorOverride`, `keepVoiceExact`, `rawPrompt` (verbatim prompts without hidden suffixes/truncation), `negativePrompt`, `forceModel`, `keyframeModel` (`"none"` supported), `steps`, `guidanceScale`, `flowShift`, `resolution`, `videoLength`, `seed`, `chainKeyframe`, `initImagePath`, `refImagePaths`, `bible.keyframeAnchorMode`, `bible.customCss`, per-scene `customHtml`/`customCss`/`rawHtmlMode`, and `meta.preserveCustomIndexHtml`.
- **3 New Brain-Control MCP Tools (`director-toolbox.mjs`, `eightyloop-mcp.mjs` — 22 tools total):**
  - `eightyloop_preview_scene`: Fast 2–4s live headless Chrome/Edge frame inspection (inline JPEG frames + raw keyframe + JS/HTTP error diagnostics) without rendering a full MP4.
  - `eightyloop_system_control`: Live GPU VRAM/RAM/disk/process/log `diagnostics`, `free_vram`, `restart_studio`, `clear_cache`, `download_model`, and `check_project`.
  - `eightyloop_project_files`: Sandboxed `list`/`read`/`write`/`delete` inside `projects/<slug>/` with automatic `index.html` protection.
- **Fast Single-Scene Iteration (`prepare_media`, `job-worker.mjs`):** Supports `sceneIndex`/`sceneIndices`, `forceRegenerate`, `skipVoice`, `skipMedia`, and `skipKeyframeBible`.
- **Verified:** `director-full-control.test.mjs` (30/30 passed on dev + packaged `.exe`), `scene-model-hints.test.mjs` (24/24 passed), and reliability regression suite (18/18 passed).

---

## [v1.1.5] — 2027-01-01 (AI Brain Chooses Shot Role & Specialist Model)

- **Per-scene `shotRole` + `wanModel` via MCP (`eightyloop-mcp.mjs`, `core/scene-model-hints.mjs`):** `eightyloop_create_project` and `eightyloop_update_project` accept and validate both fields; unknown roles / models not installed on this PC fall back to the role default and are reported as `modelWarnings` / `validationWarnings` with a `modelPlan` showing the model that will run. `eightyloop_get_status` exposes `sceneModelOptions`.
- **Cache correctness (`orchestrator.mjs`):** a scene's explicit model is part of the media cache signature, so changing the model regenerates the clip.
- **Update popup (`electron-main.cjs`):** "Restart & Update / Later" dialog after an update downloads (deferred during active jobs).
- **Tests:** `eightyloopVS/tests/scene-model-hints.test.mjs` (24 checks incl. real MCP stdio).

---

## [v1.1.4] — 2026-12-31 (Zero-Error Font Compiler & Clean Pre-Prepare Audio Status)

- **Eliminated HyperFrames `font_family_without_font_face` Error (`universal-compiler.mjs`):** Copies and declares `@font-face` for all 4 bundled local fonts (`GaramondStudio`, `PressStart2P`, `PlusJakartaSans`, `IBMPlexMono`) and sanitizes undeclared OS font stacks (such as `Impact` / `Arial Black`), so `hyperframes check` passes with `lint.errorCount === 0` and `ok === true` on every compiled project.
- **Clear Pre-Prepare Audio Status (`eightyloop-mcp.mjs`):** `eightyloop_update_project` now returns `hasVoiceAudio` and a clear `nextStep` when `public/audio/voice.wav` has not been synthesized yet, preventing false "missing audio" confusion before `eightyloop_prepare_media`.

---

## [v1.1.3] — 2026-12-31 (Live AI Streaming, Silent Python Runtime & Full Cancel Coverage)

- **Real-Time AI Director SSE Streaming (`llm-harness.mjs`, `server.mjs`, `app.js`):** Streams live token & reasoning progress for OpenAI, Anthropic, Gemini, DeepSeek, Groq, OpenRouter, and ChatGPT Codex over SSE (`?stream=1`) with automatic JSON fallback and instant **✕ Stop** abort.
- **Global Windows Silent Python Runtime (`eightyloopVS/core/py-runtime/sitecustomize.py`):** Automatically applies `subprocess.CREATE_NO_WINDOW` across bundled embedded Python, system Python, and upstream Wan2GP `.venv` Python so no third-party Python/FFmpeg/Git/HF subprocess flashes blank console windows on Windows.
- **100% Orchestrator & Lab Route Cancellation Coverage:** Threaded `AbortSignal` into all remaining Blender 3D, RIFE upstream enhance, Playwright web capture, and talking-avatar voice guide steps in `orchestrator.mjs`, plus `AbortController` teardown on `/api/image-gen`, `/api/video-gen`, `/api/engines/setup`, `/api/engines/wan2gp/setup`, and `/api/engines/wan2gp/prefetch`.
- **Focus-Safe Active-Project Live Reload (`app.js`):** Automatically reloads the currently open Studio Editor project when updated by Codex/Claude/MCP while deferring form redraws if you are actively typing in chat or Inspector inputs and preserving your selected scene.
- **Live CUDA Flux 2 Keyframe Bible Verification:** Verified on GTX 1660 Ti (`flux2_klein_4b`, 2-scene documentary test) that multi-subject scenes run in 1 pass (`anchoredCount=0`) with distinct, subject-accurate keyframes and zero Scene 1 subject leakage.

---

## [v1.1.2] — 2026-12-31 (Windows Auto-Updating Baseline Release)

> **Baseline Auto-Updater Release:** Users on `v1.1.0` or `v1.1.1` install `eightyloopVS-Setup-1.1.2.exe` once (all projects, settings, and downloaded models stay intact). From `v1.1.2` onward, future updates download silently in the background via `.blockmap` delta patches and install in **1 click ("Restart & Update")** inside the app.

### Commercial Desktop & 1-Click Auto-Updates (Tier A)
- **1-Click In-App Auto-Updater (`electron-updater` + GitHub Releases):** Silently checks GitHub Releases on launch & every 4 hours, downloads tiny `.blockmap` delta patches, and prompts to **Restart & Update** inside the Studio.
- **"What's New" Release Notes Modal:** Automatically shows version highlights once after upgrading.
- **Custom Frameless Windows 11 Dark Titlebar & Window Memory:** Dark studio header with native Windows 11 Snap Layouts plus automatic window size, position, monitor, and maximized state persistence.
- **Sleep-Proof Renders & Taskbar Progress:** Prevents Windows sleep (`powerSaveBlocker`) during renders/downloads, shows live green progress on the taskbar icon, and fires native Windows export toast notifications with **Show in Folder**.
- **Windows DPAPI Encrypted API Key Vault (`safeStorage`):** Encrypts saved BYOK API keys on disk via Windows DPAPI instead of plaintext JSON.
- **Clean Child-Process Tree Teardown:** Tracks FFmpeg, WanGP Python, Blender, RIFE, and worker subprocesses and force-cleans entire process trees (`taskkill /T /F`) on quit/cancel for zero zombie VRAM.
- **Rotating Local Logs & 1-Click Temp Cache Cleaner:** Writes 5 MB rotating logs to `%LOCALAPPDATA%\eightyloopVS\logs\main.log` with **Open Logs Folder**, plus 1-click **Clear Temp Cache** showing exact MB/GB reclaimed while protecting finished renders and AI models.

### Security Hardening, OS Power Features & Release Pipeline (Tier B)
- **Hardened Electron Sandbox, Navigation Guard & Strict CSP:** Enforces `sandbox: true` on all desktop windows, blocks unauthorized navigation via `will-navigate` guards, and sets `Content-Security-Policy` + `X-Content-Type-Options: nosniff`.
- **Windows Taskbar Jump Lists:** Right-click the taskbar icon for 5 instant actions (*New Video Creation*, *Open Projects Gallery*, *Connect AI Director*, *Open Projects Folder*, *Open Diagnostic Logs*).
- **Optional "Start with Windows" & Stable/Beta Channels:** Toggle Windows startup in Settings or the System Tray, and switch between **Stable (`latest`)** and **Beta (`beta`)** update channels.
- **GitHub Actions CI/CD & Winget Manifests:** Automated syntax & verification workflow (`.github/workflows/release.yml`, code-signing ready) plus Microsoft `winget-pkgs` manifests with real SHA-256 (`npm run winget:manifest`).

### MCP Reliability, Live AI Streaming & Runtime Fixes
- **Process-Isolated MCP Workers & Live Progress Heartbeats (`job-worker.mjs`):** Heavy prepare/render jobs run in isolated worker processes with live progress heartbeats and instant cancellation (`eightyloop_cancel_job`), eliminating client timeouts across Claude Desktop, Codex, Cursor, Windsurf, and Antigravity.
- **Instant Media Sync (`eightyloop_import_media`) & Live Studio Auto-Reload:** External AI clients can import custom plates, audio, subtitles, or finished MP4s directly into any project with live Studio reload.
- **Zero Blank Console / HUD Flashes on Windows:** Hidden subprocess flags prevent FFmpeg, WanGP, Python, and floating HUD window flashes during rendering.
- **Live In-App AI Director Streaming, 429 Retries & Stop Buttons:** Real-time SSE token streaming, automatic HTTP 429/529 backoff, infinite-loop protection, and in-app **Stop** buttons.
- **Keyframe Bible Subject Lock Fix:** Multi-subject videos no longer repeat Scene 1 across later shots; Flux 2 subject chaining activates only when a shared character or uploaded product anchor applies.

---

## [v1.1.1] — 2026-12-31 (MCP Reliability & Diffusion Quality Update)

- **Garbled-Text & Comic-Panel Guard:** Automatically strips all-caps titles, quoted narration/VO lines, questions, `Scene N` labels, and `SFX:` tags before sending prompts to Flux / Wan2GP / SD, and strengthens negative prompts to prevent gibberish text and comic-panel splits.
- **Concurrent MCP JSON-RPC Dispatch:** `ping`, `get_project`, `update_project`, and `get_render_status` respond immediately even while GPU preparation or rendering is active.
- **Non-Blocking Background `prepare_media` + Job Reuse:** `eightyloop_prepare_media` returns a `jobId` + live progress without hitting client timeouts, and `eightyloop_render_video` automatically queues behind active prepare jobs instead of repeating GPU work.
- **Custom 2D/3D/Blender Preservation:** `eightyloop_update_project` and schema normalization preserve authored `customDrawJs`, `procedural-2d`, `procedural-3d`, and `blender-custom` scenes cleanly.
- **Google Antigravity / Gemini CLI MCP Card:** Added 1-click Antigravity / Gemini CLI local stdio MCP connector with live handshake loading status.

---

## [v1.1.0] — 2026-12-30 (Hardware-Adaptive Multi-Model Stack & AI Showcase)

- **Decoupled Hardware-Adaptive Neural Video Stack (`WanGP v24.11`):** Interactive NSIS installer tier picker (Auto / Base / Tier 2 / Tier 3 / Tier 4 / Full Stack + optional secondary drive), zero-Git portable `uv` + GPU-matched CUDA/PyTorch/Triton/NVFP4 installer, Flux 2 Klein 4B Keyframe Bible, Wan 2.2 TI2V 5B FastWan (`93f` native) + LiveVAE INT8, JoyAI-Echo 22B, LongCat-Avatar 1.6, LongCat-Video, Kandinsky 6 Lite, and MiniMax H3 FastH3 Omni.
- **Reliability & Finishing Upgrades:** Fixed WanGP I2V start-image conditioning (`image_prompt_type: "S"`), OOM VMM + Profile 5 tiled VAE fail-safe retry, partial-batch clip preservation, style-aware Vulkan upscaling (`ArtCNN` for 2D/anime, `ewa_lanczos` for photoreal), and Commercial-Safe (Apache-2.0 / MIT) stack profile.
- **Higgsfield-Style Showcase & Projects Galleries:** Curated Claude / ChatGPT / Gemini showcase videos with hover autoplay, fullscreen HD theater playback, and 1-click Recreate.
- **ElevenLabs × Splice Audio & Voice Lab:** 54 offline Kokoro-82M voices + FX presets, zero-key multilingual voices, 30 music genres, and 200+ studio Foley SFX.
- **Ultra-Slim Top-Flush Gaming HUD & Branded MCP `2025-11-25` Icons:** Always-on-top translucent render HUD when minimized/gaming plus embedded `eightyloopVS` icons across MCP server info and tools.

---

## [v1.0.0] — 2026-12-30 (Initial All-In-One Windows Desktop Studio)

- Initial standalone packaged Windows Electron desktop release of **eightyloopVS** bundling HyperFrames 60FPS, Blender 5.3.1, FFmpeg 9.0, RIFE v4.6 Vulkan, Kokoro-82M (54 voices), studio music stems, 200+ SFX, 3D desktop splash screen, local MCP server, and 1-click AI connectors.
