<p align="center">
  <a href="https://openkino.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/wordmark-light.svg">
      <img alt="OpenKino" src="./assets/wordmark-light.svg" height="56">
    </picture>
  </a>
</p>

<p align="center">
  <strong>The open-source AI film studio &amp; local-first desktop video editor.</strong>
</p>

<p align="center">
  <a href="https://openkino.app">Website</a> ·
  <a href="https://openkino.app/ai-film-maker/">AI Film Maker</a> ·
  <a href="https://openkino.app/alternatives/capcut-open-source/">OpenKino vs CapCut</a> ·
  <a href="mailto:hello@openkino.app">Contact</a>
</p>

<p align="center">
  <a href="https://openkino.app">
    <img src="./assets/og-social-card.png" alt="OpenKino — The open-source AI film studio &amp; video editor" width="760">
  </a>
</p>

---

### What is OpenKino?

**OpenKino** combines an infinite 2D media canvas, a multi-track timeline video editor, offline local media tools, model-agnostic BYOK AI generation, and native MCP agent collaboration inside one fast desktop app.

No forced cloud uploads, no watermarks, and no vendor lock-in. Your projects live on disk as portable `.canvas.json` files alongside a local `.assets/` folder.

### Core Capabilities

- **Infinite 2D Canvas & Multi-Track Timeline**: Storyboard, branch takes, lock character/style references, and cut directly on a multi-track timeline with native FFmpeg export.
- **100% Offline Local Media Tools (Free, Zero Upload)**:
  - Word-timed speech captions via local Whisper `large-v3-turbo` (`Q5_0`, 574 MB, MIT) with automatic Base fallback.
  - Local smart scene-cut detection (up to 30 minutes / 64 shots per clip).
  - Local face-tracking smart reframe (`9:16`, `1:1`, `4:5`).
  - Local portrait video matting exporting ProRes 4444 alpha (`.mov`) or green-screen MP4.
  - Local video/audio denoising, frame-accurate trimming, and exact frame capture.
- **Model-Agnostic BYOK + Optional Cloud Gateway**:
  - Plug in your own API keys (e.g. `fal.ai` for GPT Image 2, Seedance 2.0, Kling, FLUX) with ordered multi-reference inputs and dependency-ordered group execution.
  - Explicit native confirmation before every paid submission — zero silent charges, zero auto-resubmission on restart.
  - Optionally connect to [PopShot Cloud](https://popshot.ai) for unified multi-model credits without managing separate provider accounts.
- **Human & AI Agent Parity (MCP Native)**:
  - Every canvas and timeline action runs through validated shared commands, so humans, the built-in Agent, Claude Code, Codex, and external MCP clients can collaborate on the exact same project safely.

### Launch Roadmap

- [x] Brand, architecture, and official site live at [openkino.app](https://openkino.app)
- [ ] Clean open-source desktop extraction & license audit (`openkino/openkino`)
- [ ] First public release & macOS Apple Silicon build
- [ ] Open MCP tool spec, BYOK provider adapters, and community skills

Follow this organization to get notified when the first public repository drops.

---

<sub>OpenKino is an independent open-source project. Optional cloud credits &amp; unified model gateway powered by <a href="https://popshot.ai">PopShot</a>. Questions or security reports: <a href="mailto:hello@openkino.app">hello@openkino.app</a>.</sub>
