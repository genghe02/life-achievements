<div align="center">

# ⛏️ 人生成就系统 (Life Achievements)

**像 Minecraft 与 SkyFactory 4 的进度树一样，把人生里的每一个目标、习惯与里程碑点亮。**

[简体中文](./README.md) · [English](./README_EN.md) · [在线体验（国内直连）](https://hegeng.me/life-achievements/) · [GitHub Pages 镜像](https://genghe02.github.io/life-achievements/)

[![License: MIT](https://img.shields.io/badge/License-MIT-f3c84b.svg?style=flat-square)](./LICENSE)
[![Deploy](https://github.com/genghe02/life-achievements/actions/workflows/deploy.yml/badge.svg)](https://genghe02.github.io/life-achievements/)
[![E2E Tests](https://github.com/genghe02/life-achievements/actions/workflows/e2e.yml/badge.svg)](https://github.com/genghe02/life-achievements/actions/workflows/e2e.yml)
[![PWA Offline](https://img.shields.io/badge/PWA-Offline%20Ready-2ecc52.svg?style=flat-square)](#核心特性)

<img src="./docs/preview.svg" alt="人生成就系统界面预览" width="880" />

</div>

> **想在自己的个人主页 / 学术主页里直接嵌入一块静态轻量版「Minecraft 人生成就展板」？**  
> 请查看配套的零依赖主页组件仓库 👉 **[`genghe02/life-achievements-board`](https://github.com/genghe02/life-achievements-board)**（支持纯 HTML / Astro / Hugo / Jekyll / Hexo / AcademicPages / al-folio，实装效果见 [hegeng.me/misc](https://hegeng.me/misc/)）。

---

## ✨ 核心特性

- **SkyFactory 4 风格前置进度树** — 支持多节点前置依赖与跨领域网关解锁；所有前置进度达成后自动点亮后续分支，未解锁隐藏进度显示为 `???`。
- **7 大人生领域开箱即用** — 内置「🌱 起源 · ❤️ 体魄 · 📖 学识 · ⛏️ 技艺 · 🪙 财富 · 🌹 羁绊 · 🧭 远行」7 个领域共 **97 项精心设计的示例进度**，也支持从空白模板开始自由创建领域与节点。
- **可视化拖拽整理与自动防重叠布线** — 支持画布拖拽平移、缩放、网格吸附「整理模式」以及自动无冲突节点排布。
- **人生等级、经验球特效与绿宝石交易** — 完成任务/目标/挑战飞出像素经验球与音效（WebAudio 合成，可开关），积累绿宝石可在「交易」商店兑换自己设定的现实奖励。
- **100% 本地隐私优先 & 14 天自动快照** — 数据完全保存在你设备浏览器的 IndexedDB（Dexie）中，不上传任何服务器；内置最近 14 天每日自动快照及一键导出 / 导入 JSON 备份。
- **可安装离线 PWA** — 手机或电脑浏览器打开后点击「添加到主屏幕」，即可像原生 App 一样全屏离线运行。

---

## 🚀 在线体验

- **主站直连（Cloudflare Edge，中国大陆免翻墙秒开）**：https://hegeng.me/life-achievements/
- **GitHub Pages 镜像**：https://genghe02.github.io/life-achievements/

---

## 🛠️ 技术栈与本地开发

| 模块 | 选型 |
|---|---|
| 前端框架 | React 19 + TypeScript 5.9 + Vite 8 |
| 状态与本地持久化 | Zustand + Dexie (IndexedDB + `localStorage` 卸载兜底与 14 日快照) |
| 像素美术与音效 | 浏览器端程序化生成 16×16 像素图标/边框/材质 + WebAudio 8-bit 音效 + `Unifont` / `Fusion Pixel` 字体 |
| 离线支持 | `vite-plugin-pwa` + Workbox Service Worker |
| 质量保障 | Vitest 单元测试 + Playwright 桌面端（1366×768）与移动端（390×844）全流程 E2E 测试 |

### 本地运行（需 Node.js 22+）

```bash
git clone https://github.com/genghe02/life-achievements.git
cd life-achievements
npm ci

npm run dev        # 启动本地开发服务器
npm run check      # 运行 TypeScript 类型检查 + ESLint + Vitest 单元测试
npm run e2e        # 运行 Playwright 桌面端与手机端端到端测试
npm run build      # 生产构建至 dist/
```

完整的领域规则、连线几何约束与持久化设计说明请参阅 **[docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)**。

---

## 📄 开源协议

本项目代码基于 **[MIT License](./LICENSE)** 开源 © 2026 [耿赫 (He Geng)](https://hegeng.me)。  
内置像素字体子集（`Fusion Pixel` 与 `GNU Unifont`）遵循各自的 **SIL Open Font License 1.1**（详见 `public/fonts/` 目录下的协议文本）。
