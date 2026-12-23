# 🎬 FastEncode Pro

**GPU-accelerated desktop video editor, FX suite, and encoding workstation for Windows & Linux.**

[License](https://www.google.com/search?q=https%3A%2F%2Fopensource.org%2Flicenses%2FApache-2.0)
[Python](https://www.google.com/search?q=https%3A%2F%2Fpython.org)

FastEncode Pro started as a GoPro/action-camera denoising tool and has grown into a full PyQt6 + OpenGL + `libmpv` + FFmpeg video editor with multi-track timelines, hardware-accelerated lossless encoding, FX Studio, Intro Studio, automated death/retry detection, accessibility controls, and live project auto-saving.

## ✨ Key Features

### Editing, Timeline & Audio

* **Multi-track timeline with magnetic snapping**: Drag-and-drop media pool, split clips at playhead, edge trimming, magnetic edge snapping (to `0.0s`, playhead, video edges, and audio edges) with visual snap guides.

* **Dual-track audio & Music Library**: Integrated Audio Mixer dock, Music Library browser, backward-compatible `in_point` trim persistence, and automatic audio trimming to video end on project load.

* **Voiceover recording**: Built-in microphone voiceover recording at playhead position (optional `sounddevice` + `scipy`).

* **Text overlays & transitions**: Add timed text overlays and apply transitions directly from the dockable workspace.

* **Live project auto-save & 50-step Undo/Redo**: Atomic debounced auto-save (`.tmp` + `os.replace`) with live timestamp status, flush on close, and 50-step snapshot Undo/Redo (`Ctrl+Z` / `Ctrl+Y`).

### FX Studio

* **Native-resolution GPU/FFmpeg compositing**: Effects render at full even-aligned export resolution (1080p, 1440p, 4K, 5K, 8K+) with `lanczos` scaling—no hard 960p cap.

* **Visual effects & straight-alpha compositing**: Sparkles, shooting stars, soft tint, glow/gradient/chain presets, and sub-LSB interleaved gradient dithering to minimize 8-bit banding and grain.

* **Interactive masking & crop clipping**: Explicit area/cut-out/face masks with automatic coordinate mapping so effects stay clipped inside portrait-on-landscape fitted frames without bleeding onto black bars.

* **OpenCV face protection**: Haar-cascade face tracking keeps sparkle effects off detected faces, with an always-visible one-click **Auto-Install Face Detection (OpenCV)** button and live status badge.

* **Accessible time range controls**: Separate `Hours`, `Minutes`, `Seconds`, and `Milliseconds` spinboxes with screen-reader `accessibleName` labels.

### Intro Studio

* **5-tab intro builder**: `Templates`, `Text & Fonts`, `Background & Logo`, `VFX`, and `Audio / SFX`.

* **Lossless NVENC export**: Encodes intros with `hevc_nvenc -preset p7 -tune lossless -rc constqp -qp 0` (automatic fallback to `libx264 -preset slow -crf 0`).

* **1:1 preview & export scaling**: Matches preview text sizing to export resolution, supports portrait/landscape orientation with `setsar=1`, interactive green dashed FX crop box, and real FX Studio sparkle rendering.

### AI Editing Engine

* **Natural-language timeline commands**: Type plain-English edits to cut, keep, or split timecode ranges, create timelapses at custom speeds, adjust clip/global volume, or apply color-grading presets.

* **Safe preview & undo**: Parses protected time ranges, shows a confirmation plan before touching the timeline, and records a one-click AI Undo snapshot before applying changes.

* **Clickable AI Commands Guide**: Built-in reference dialog showcasing supported prompt patterns.

### Smart Helpers & Accessibility

* **Death / Wasted Screen Analyzer**: Scans clips for game death screens (Wasted / You Died / desaturation / red flash / fade) and still/loading spans so you can review candidates before cutting.

* **Dwell Clicking (Accessibility)**: Built-in dwell-click eye-gaze support with quick toggle right on the left tool rail.

* **AI Commands Guide**: Clickable helper dialog for quick timeline commands.

* **Built-in Auto-Updater**: Check for updates directly from **`Help & Updates`** inside the app. When a new version is detected, FastEncode Pro downloads and updates itself automatically—no manual reinstalling required (also includes FFmpeg auto-update support).

### Hardware-Accelerated Export & Encoding

* **Multi-vendor GPU encoding**:

  * **NVIDIA NVENC**: H.264, H.265/HEVC, AV1 (including true lossless `constqp -qp 0`)

  * **AMD AMF**: H.264, H.265/HEVC, AV1

  * **Intel QSV**: H.264, H.265/HEVC, AV1

  * **Linux VAAPI**: H.264, H.265/HEVC

  * **CPU**: Apple ProRes (`prores_ks`)

* **Multi-GPU hardware auto-detection**: Queries physically installed Windows GPUs via `Win32_VideoController` (preserving multi-GPU NVIDIA + AMD setups while filtering out missing vendors).

* **Exact frame rate & resolution matching**: Includes **Source Match (Original FPS)** using exact fractional `avg_frame_rate` to prevent duplicate/frozen frames, plus presets from 1080p up to 8K, Ultrawide, and Instagram Square/Portrait (`23.976` to `120 fps`).

* **Audio codecs**: AAC, 24-bit PCM (`pcm_s24le`), FLAC, and Stream Copy.

* **In-app FFmpeg & Crash Logs viewer**: Open recent `ffmpeg_crash_*.log` files, `crash.log`, and `preview-debug.log` directly from the Render Progress dialog or `View → View FFmpeg / Crash Logs...` with one-click Copy and Open Folder.

* **Batch Export**: Dedicated dockable batch queue for multi-file encoding.

### Modern Dockable UI

* **Obsidian & cyan PyQt6 interface**: Custom sleek dock headers (keeping 100% drag, dock, float, tab, and resize functionality), crisp inline SVG vector icons via `QSvgRenderer`, unified scrollbars/sliders/tabs, and ambient glows.

* **Frameless Export & Render cards**: Integrated solid dark Export panel (draggable header, rate-control lockouts in Lossless/CQP modes) and centered Render Progress card with telemetry log.

* **Wired left tool rail**: Quick access to Select/Timeline, Split at Playhead, Text Overlay, FX Studio, Audio Mixer, Music Library, Inspector/Layers, Media Pool, and Dwell Clicking.

### Classic Denoise & Color Tools (Original Core)

* 6-level noise reduction (Light to NUCLEAR)

* LED / fluorescent deflicker

* Exposure adjustment (`-5` to `+5` stops)

* Sharpening & temporal smoothing

## 📸 Screenshots

&lt;img width=&quot;1918&quot; height=&quot;1038&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/e7957385-ca9d-4580-9a55-481eafa54f97&quot; /&gt;
&lt;img width=&quot;1918&quot; height=&quot;1038&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/e80250cf-5897-4e36-8af8-84ab49577f59&quot; /&gt;
&lt;img width=&quot;1918&quot; height=&quot;1038&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/fa04421e-bc18-4279-a42c-de5f84bb68ca&quot; /&gt;
&lt;img width=&quot;1918&quot; height=&quot;1038&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/9ae5cddc-02a0-45ff-a670-ccb2f1cf68a1&quot; /&gt;

## 📦 Installation

### Windows

Go to the **Releases** tab on GitHub and download the latest installer `.exe`. That's it—every required package and runtime library (including OpenCV for FX Studio face detection) is already bundled.

### Linux

Download the installation script directly from GitHub and run it in your terminal. It automatically downloads and installs everything for you—no manual package-install commands required.

### Updating

FastEncode Pro includes a built-in update checker under **`Help & Updates`**. When a new release is detected, click it to update automatically to the newest version—no reinstalling required.

---

## ⌨️ Shortcuts

* **`Ctrl+Z`** — Undo (up to 50 steps)

* **`Ctrl+Y`** — Redo

## 📄 License

Apache License 2.0

## 🙏 Acknowledgments

* Powered by **FFmpeg**, **NVIDIA NVENC**, **AMD AMF**, **Intel QSV**, **libmpv**, **OpenGL**, **OpenCV**, and **PyQt6**

* Built by **cpgplays**