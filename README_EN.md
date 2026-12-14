<div align="center">

# ⛏️ Life Achievements (人生成就系统)

**Turn your real-life goals, habits, and milestones into a Minecraft & SkyFactory 4-style advancement quest tree.**

[简体中文](./README.md) · [English](./README_EN.md) · [Live App (Global Edge)](https://hegeng.me/life-achievements/) · [GitHub Pages Mirror](https://genghe02.github.io/life-achievements/)

[![License: MIT](https://img.shields.io/badge/License-MIT-f3c84b.svg?style=flat-square)](./LICENSE)
[![Deploy](https://github.com/genghe02/life-achievements/actions/workflows/deploy.yml/badge.svg)](https://genghe02.github.io/life-achievements/)
[![E2E Tests](https://github.com/genghe02/life-achievements/actions/workflows/e2e.yml/badge.svg)](https://github.com/genghe02/life-achievements/actions/workflows/e2e.yml)
[![PWA Offline](https://img.shields.io/badge/PWA-Offline%20Ready-2ecc52.svg?style=flat-square)](#features)

<img src="./docs/preview.svg" alt="Life Achievements App Preview" width="880" />

</div>

> **Want to embed a lightweight, zero-dependency Minecraft Life Achievements showcase directly on your personal or academic homepage?**  
> Check out the companion widget repository 👉 **[`genghe02/life-achievements-board`](https://github.com/genghe02/life-achievements-board)** (works with plain HTML, Astro, Hugo, Jekyll, Hexo, AcademicPages, and al-folio; live showcase at [hegeng.me/misc](https://hegeng.me/misc/)).

---

## ✨ Features

- **Prerequisite Quest Trees** — Nodes unlock automatically once all parent advancements (including cross-area gateway quests) are completed. Hidden locked quests appear as `???`.
- **97-Quest Starter Template or Blank Slate** — Ships with 7 curated life areas (*Origin, Body, Mind, Craft, Wealth, Bond, Road*) containing 97 starter advancements, or start from scratch and build your own areas and nodes.
- **Interactive 2D Viewport & Snap-to-Grid Arrange Mode** — Pan, pinch-zoom, drag nodes onto a conflict-checked grid, and auto-route golden/stone bus connectors without overlapping wires.
- **XP Orbs, 8-Bit WebAudio SFX & Emerald Reward Shop** — Earn XP to level up your life rank and spend earned Emeralds on custom real-world rewards in the Villager-inspired Trade modal.
- **100% Local-First Privacy & 14-Day Rolling Snapshots** — All data lives locally in your browser's IndexedDB (via Dexie) with unload-safe fallback, 14 daily snapshots, and one-click JSON backup export/import.
- **Installable Offline PWA** — Add to your phone or desktop home screen and use completely offline.

---

## 🚀 Live Demo

- **Cloudflare Edge (Fast globally & direct access in mainland China)**: https://hegeng.me/life-achievements/
- **GitHub Pages Mirror**: https://genghe02.github.io/life-achievements/

---

## 🛠️ Tech Stack & Development

- **Frontend**: React 19, TypeScript 5.9, Vite 8
- **State & Storage**: Zustand + Dexie (IndexedDB with `pagehide` synchronous safety buffer)
- **Pixel Art & Audio**: Procedural 16×16 pixel sprite renderer, WebAudio synthesizer, and subsetted `Unifont` + `Fusion Pixel` fonts
- **PWA**: `vite-plugin-pwa` & Workbox
- **Testing**: Vitest (`fake-indexeddb`, `jsdom`) + Playwright E2E across desktop (`1366×768`) and mobile (`390×844`) viewports

### Run Locally (Node.js 22+)

```bash
git clone https://github.com/genghe02/life-achievements.git
cd life-achievements
npm ci

npm run dev        # Start local dev server
npm run check      # Typecheck + ESLint + Vitest unit tests
npm run e2e        # Run Playwright desktop & phone E2E test suite
npm run build      # Build production bundle into dist/
```

See **[docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)** for full details on tree geometry rules, connector routing, and persistence contracts.

---

## 📄 License

Released under the **[MIT License](./LICENSE)** © 2026 [He Geng (耿赫)](https://hegeng.me).  
Bundled pixel fonts (`Fusion Pixel` and `GNU Unifont`) are licensed under the **SIL Open Font License 1.1** (see `public/fonts/`).
