<div align="center">

<img src="docs/hero-banner.svg" alt="MovieBox Cloud Home Theater PWA Banner" width="100%" />

<br />
<br />

<a href="https://moviebox-cloud.vercel.app">
  <img src="https://img.shields.io/badge/LIVE_THEATER-moviebox--cloud.vercel.app-13131b?style=for-the-badge&logo=vercel&logoColor=ef4444&labelColor=09090d" alt="Live MovieBox Cloud" />
</a>
<a href="https://demiurge-opus-pranshu125.vercel.app/projects/moviebox-cloud">
  <img src="https://img.shields.io/badge/SHOWCASE-Demiurge.Opus-13131b?style=for-the-badge&labelColor=09090d&color=cbd5e1" alt="Inspect on Demiurge.Opus" />
</a>
<img src="https://img.shields.io/badge/Runtime-Node.js_18%2B-13131b?style=for-the-badge&logo=nodedotjs&logoColor=ef4444&labelColor=09090d" alt="Node 18+" />
<a href="LICENSE-APACHE">
  <img src="https://img.shields.io/badge/License-Apache_2.0_%2F_MIT-13131b?style=for-the-badge&labelColor=09090d&color=ef4444" alt="Apache 2.0 / MIT" />
</a>

<br />

**[Live Web App](https://moviebox-cloud.vercel.app) &nbsp;&middot;&nbsp; [Vercel Deployment Guide](VERCEL-DEPLOY.md) &nbsp;&middot;&nbsp; [Architecture on Demiurge.Opus](https://demiurge-opus-pranshu125.vercel.app/projects/moviebox-cloud)**

</div>

---

## Overview

**MovieBox Cloud** transforms media discovery and streaming into a dual-mode local Node.js server (`server.js`) and Vercel serverless Progressive Web Application (`api/`, `ui/`, `public/`, `vercel.json`). Built with zero heavyweight framework lock-in, it pairs an interactive home-theater interface with unified catalog indexing (`unified-data.js`) and local media launcher utilities (`Launch-MovieBox-UI.bat`).

---

## Core Architecture

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **Serverless API Layer** | `api/` | Cloud request handlers deployed cleanly via `vercel.json` rewrites. |
| **Local Runtime Server** | `server.js` | Standalone Node.js HTTP runtime for instant desktop streaming and PWA serving. |
| **Glass Theater Interface** | `ui/`, `public/` | Custom responsive client UI, icons, and web assets. |
| **Unified Data Layer** | `unified-data.js` | Consolidated catalog and provider resolution module. |
| **Deployment Automation** | `VERCEL-DEPLOY.md`, `Deploy-To-Vercel.bat` | One-command Vercel cloud setup alongside local background launchers. |

---

## Quick Start

### Run Locally

```bash
git clone https://github.com/Pranshu125/moviebox-cloud.git
cd moviebox-cloud
npm start
```

Requirements: **Node.js >= 18.0.0**.

### Deploy to Vercel

See [VERCEL-DEPLOY.md](VERCEL-DEPLOY.md) or deploy directly with:

```bash
npx vercel --prod
```

---

## Licensing

Dual-licensed under [Apache License 2.0](LICENSE-APACHE) and [MIT License](LICENSE-MIT). Includes adapted upstream concepts from MovieBox-TUI extended for web PWA and serverless Vercel execution.
