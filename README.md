<div align="center">

<img src="./assets/hero-banner.svg" alt="Opifex Banner" width="100%" />

<br />

<p>
  <img src="https://img.shields.io/badge/Platform-Windows%2011-0f0c29?style=for-the-badge&logo=windows&logoColor=b9adff" alt="Windows 11" />
  <img src="https://img.shields.io/badge/Electron-Desktop-0f0c29?style=for-the-badge&logo=electron&logoColor=b9adff" alt="Electron" />
  <img src="https://img.shields.io/badge/React%20Flow-Visual%20Canvas-0f0c29?style=for-the-badge&logo=react&logoColor=b9adff" alt="React Flow" />
  <img src="https://img.shields.io/badge/Opifex-Ecosystem-0f0c29?style=for-the-badge&color=7c6cff" alt="Opifex Ecosystem" />
</p>

**Design architectures visually on an infinite node canvas, collaborate with AI agents, and generate production-ready Discord bots, websites, and full-stack projects from a single desktop studio.**

</div>

---

## Overview

**Opifex** is the flagship visual studio of the **Opifex Technologies** ecosystem. It combines a drag-and-drop React Flow architecture canvas, an AI-native IDE (Monaco Editor, multi-tab terminal, Git panel, autonomous agent mode), a 3D & vector asset studio, and a complete 7-stage client delivery pipeline — turning ideas and client briefs into verified, ready-to-ship projects.

### Key Highlights

- **Visual Node Canvas (React Flow)** — Drag commands, events, systems, and folders onto an interactive canvas with readiness scoring, auto-arrange, sticky notes, freehand drawing, and instant split-view sync with code.
- **Multi-Provider AI Engine & Agent Mode** — Connect Claude Subscription, Antigravity (`agy`), or direct API keys with smart model routing, pre-flight token estimation, diff approval, and automatic checkpoints.
- **Built-in IDE Mode** — File explorer, tabbed Monaco Editor, Git diff/commit panel, integrated multi-tab terminal, and two-way Canvas ↔ Code synchronization.
- **End-to-End Client Delivery Pipeline** — Manage freelance and studio projects across 7 structured stages (`Brief → Proposal → Design → Generate → Verify → Delivery → Paid`) with AI-linked project briefs.
- **3D & Visual Asset Studio** — Generate vector icons/banners, mockups, Discord server visual packs, and interactive 3D models (`.glb` / `.stl` & Three.js showcases).
- **Security-First Desktop Shell** — Strict Electron sandbox, Windows DPAPI encrypted secrets vault, pre-delivery secret scanner, and rotating local backups.

---

## Visual Tour

### Visual Node Canvas (Pro Mode)
Build complex bot and app architectures visually with drag-and-drop templates, folder grouping, live readiness scores, and an integrated AI Assistant panel.

<img src="./assets/visual-canvas.png" alt="Opifex Visual Node Canvas" width="100%" />

---

### Pre-Flight AI Code Generation
Validate readiness and estimate token usage before generating a complete, runnable project folder — preserving manual edits automatically.

<img src="./assets/code-generation.png" alt="Opifex Code Generation Dialog" width="100%" />

---

### Client Jobs Kanban Board
Track every client project from initial lead to paid delivery in one calm, focused board.

<img src="./assets/jobs-board.png" alt="Opifex Jobs Board" width="100%" />

---

### 7-Stage Job Delivery Pipeline
Structured project workflow (`Brief → Proposal → Design → Generate → Verify → Delivery → Paid`) where the client brief feeds directly into the AI project context.

<img src="./assets/job-pipeline.png" alt="Opifex Job Pipeline" width="100%" />

---

### Global Command Palette
Jump anywhere, create new projects, switch modes, or run studio actions instantly via `Ctrl+K`.

<img src="./assets/command-palette.png" alt="Opifex Command Palette" width="100%" />

---

### Multi-Provider AI & Theme Gallery
Switch seamlessly between AI providers (`Claude Subscription`, `Antigravity (agy)`, `API Key`), interface languages (`English / Türkçe`), and curated dark/light themes (`Night`, `Purple night`, `Minimal light`, `High contrast`).

<img src="./assets/settings-themes.png" alt="Opifex Settings and Themes" width="100%" />

---

## Architecture

```mermaid
flowchart LR
    Canvas["Visual Node Canvas\n(React Flow + Templates)"] <-->|Two-Way Sync| IDE["Built-in IDE\n(Monaco + Terminal + Git)"]
    Brief["Client Job Pipeline\n(7-Stage Workflow)"] -->|Context| AI["Multi-Provider AI Engine\n(Claude · Antigravity · API)"]
    Canvas --> AI
    AI -->|Pre-Flight + Verify| Output["Production Project\n(Discord Bot · Website · Full-Stack)"]
    Output -->|Manage & Monitor| Kovan["Opifex Kovan\n(Desktop Process Orchestrator)"]
```

---

## Tech Stack

- **Desktop & UI:** Electron, electron-vite, React 19, TypeScript, Tailwind CSS v4, React Flow (`@xyflow`), Zustand, Lucide Icons
- **Editor & Tools:** Monaco Editor, xterm.js, Three.js (3D Studio), Simple Git, Windows DPAPI Secrets Vault
- **Design System:** Opifex Dark (`#08080d` base, `#7c6cff` violet accent, Inter + JetBrains Mono)

---

<div align="center">
  <sub>Built by <a href="https://github.com/jalixreal">Jalix</a> · <strong>Opifex Technologies</strong> · Companion app: <a href="https://github.com/jalixreal/opifex-kovan">Opifex Kovan</a></sub>
</div>
