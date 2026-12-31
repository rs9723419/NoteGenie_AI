<div align="center">

<a href="https://ais-pre-cwmkdwfn6amqr7yqdzjmx2-139233232935.asia-east1.run.app">
  <img src="./docs/banner.svg" alt="StudyNotes AI Banner" width="100%" />
</a>

<br />

<h3>Turn any topic into vibrant, diagram-rich, A4-ready study handouts in seconds.</h3>

<p>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.8" />
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 6" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Express-4.21-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Mermaid-11.13-FF3670?style=for-the-badge&logo=mermaid&logoColor=white" alt="Mermaid 11" />
  <img src="https://img.shields.io/badge/Gemini_API-Streaming-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini API" />
</p>

<p>
  <a href="#-features"><strong>Features</strong></a> ·
  <a href="#-creative-download--launch"><strong>Download &amp; Launch</strong></a> ·
  <a href="#-callout-box-system"><strong>Callout Boxes</strong></a> ·
  <a href="#-quick-start"><strong>Quick Start</strong></a> ·
  <a href="#-api-reference"><strong>API</strong></a> ·
  <a href="#-project-structure"><strong>Structure</strong></a>
</p>

<p><strong>Developed and managed by <a href="https://github.com/devankit624">@devankit624</a></strong></p>

</div>

---

## 🚀 Creative Download & Launch

<div align="center">

<img src="./docs/download-card.svg" alt="StudyNotes AI Export and Download Studio" width="100%" />

<br /><br />

<table>
  <tr>
    <td align="center" width="33%">
      <strong>Launch Live Web App</strong><br /><br />
      <a href="https://ais-pre-cwmkdwfn6amqr7yqdzjmx2-139233232935.asia-east1.run.app">
        <img src="https://img.shields.io/badge/Open_Live_App-Cloud_Run-2563EB?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Open Live App" />
      </a><br />
      <sub>Instant browser access · No install required</sub>
    </td>
    <td align="center" width="33%">
      <strong>Export Print-Ready PDF</strong><br /><br />
      <img src="https://img.shields.io/badge/Download_PDF-Light_%26_Dark_A4-059669?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Export PDF" /><br />
      <sub>Built-in A4 exporter with themed Mermaid SVGs</sub>
    </td>
    <td align="center" width="33%">
      <strong>Run Self-Hosted</strong><br /><br />
      <img src="https://img.shields.io/badge/Node.js-22+_Ready-D97706?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js 22+ Ready" /><br />
      <sub>Full-stack Express + Vite + Smart Offline Mode</sub>
    </td>
  </tr>
</table>

</div>

> **Tip:** Generate any handout inside StudyNotes AI, tweak its font style, resize diagrams independently, and export a **Light Paper A4 PDF** (for printing) or **Dark Study A4 PDF** (for OLED/night reading) directly from the preview toolbar.

---

## ✨ Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🧠 Streaming Online Generation + Smart Fallback</h4>
      <p>Streams rich educational notes and visual topic maps from the server via Server-Sent Events (SSE). Automatically tries search-grounded generation first, retries seamlessly online without grounding if search quota is reached, and switches to <strong>Smart Offline Mode</strong> only when all online models are unavailable.</p>
    </td>
    <td width="50%" valign="top">
      <h4>🎨 7 Semantic Color Callout Boxes</h4>
      <p>Highlights definitions, technical mechanics, examples, warnings, pro-tips, related resources, and key takeaways in distinct hand-drawn style boxes with live editing and resize handles.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📊 Mermaid 11 Diagrams &amp; Topic Flowcharts</h4>
      <p>Generates strict Mermaid 11.13.0 diagrams inside notes plus a one-click <strong>Summary Flowchart</strong> button that maps the entire topic onto a single structured diagram — with independent diagram zoom controls.</p>
    </td>
    <td width="50%" valign="top">
      <h4>💻 Code &amp; Logic Modes</h4>
      <p>Switch between concept-focused pseudocode, <strong>Full Code</strong> implementations, and modular <strong>From Scratch</strong> code blocks labeled by file or module name.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>✍️ 5 Handout Typography Styles</h4>
      <p>Style your study sheet instantly with <strong>Handwritten</strong>, <strong>Sketchy</strong>, <strong>Modern</strong>, <strong>Classic</strong>, or <strong>Technical</strong> fonts, independent font sizing, and lined-paper preview themes (Light &amp; Dark).</p>
    </td>
    <td width="50%" valign="top">
      <h4>🧩 Interactive Block Editor &amp; Quick Topics</h4>
      <p>Add manual notes, edit or delete generated blocks, drag-resize containers, cancel in-flight generations, or launch from built-in presets like <em>Photosynthesis</em>, <em>Binary Search</em>, <em>French Revolution</em>, and <em>Quantum Entanglement</em>.</p>
    </td>
  </tr>
</table>

---

## 🎨 Callout Box System

StudyNotes AI renders semantic markdown tags into vibrant, color-coded study cards:

| Tag Syntax | Color | Preview Swatch | Best Used For |
| :--- | :--- | :---: | :--- |
| `[YELLOW_BOX]...[/YELLOW_BOX]` | Warm Amber | ` #fffbeb ` | Definitions & Core Concepts |
| `[GREEN_BOX]...[/GREEN_BOX]` | Soft Emerald | ` #ecfdf5 ` | Examples & Real-World Use Cases |
| `[BLUE_BOX]...[/BLUE_BOX]` | Sky Blue | ` #eff6ff ` | Technical Details, Mechanics & Syntax |
| `[RED_BOX]...[/RED_BOX]` | Soft Rose | ` #fef2f2 ` | Critical Warnings & Common Pitfalls |
| `[PURPLE_BOX]...[/PURPLE_BOX]` | Lavender | ` #f5f3ff ` | Summaries & Key Takeaways |
| `[ORANGE_BOX]...[/ORANGE_BOX]` | Peach | ` #fff7ed ` | Pro-Tips & Memory Tricks |
| `[TEAL_BOX]...[/TEAL_BOX]` | Mint Teal | ` #f0fdfa ` | Related Topics & Further Reading |

---

## ⚡ Quick Start

### 1. Download / Clone

```bash
git clone <your-repo-url>
cd study-notes-ai
npm install
```

### 2. Configure Environment

Copy `.env.example` to `.env` and fill in your environment variables:

```bash
cp .env.example .env
```

| Variable | Description |
| :--- | :--- |
| `GEMINI_API_KEY` | Server-side Gemini API key (configured via Secrets in hosted environments) |
| `APP_URL` | Hosted application URL injected at runtime |

### 3. Start the App

```bash
# Development (Express + Vite middleware on port 3000)
npm run dev

# Type-check & production build
npm run lint
npm run build

# Production server (serves built dist/ + API routes)
NODE_ENV=production npm start
```

Open `http://localhost:3000` in your browser.

---

## 🔌 API Reference

All Gemini calls run strictly server-side via Express routes using Server-Sent Events (SSE):

| Endpoint | Method | Body | Response |
| :--- | :---: | :--- | :--- |
| `/api/gemini/generate-notes` | `POST` | `{ topic, details?, includeDiagrams?, fullCode?, fromScratch? }` | SSE stream emitting `chunk`, `done`, or `error` events with `fullText`, `progress`, `model`, and `isOffline` |
| `/api/gemini/generate-flowchart` | `POST` | `{ topic, content }` | SSE stream emitting a single Mermaid `graph TD` summary flowchart |

### Resilience Pipeline

```mermaid
graph LR
  Req["Client Request"] --> Grounded["gemini-3.5-flash-lite (Google Search)"]
  Grounded -->|Quota/429| Fast["gemini-3.5-flash-lite (Online)"]
  Fast -->|Quota/503| Backup["gemini-helium (Online)"]
  Backup -->|All Unavailable| Offline["Smart Offline Generator"]
```

---

## 📂 Project Structure

```text
.
├── docs/
│   ├── banner.svg              # README hero banner
│   ├── download-card.svg       # README export & download studio card
│   └── logo.svg                # Brand logo emblem
├── src/
│   ├── services/
│   │   ├── gemini.ts           # SSE client wrapper + quota fallback bridge
│   │   └── offlineGenerator.ts # Domain-aware local notes & Mermaid generator
│   ├── App.tsx                 # Main UI, block editor, Mermaid & PDF exporter
│   ├── index.css               # Tailwind v4 styles, fonts & paper themes
│   └── main.tsx                # React 19 entry point
├── server.ts                   # Express API server & Vite/static hosting
├── index.html                  # App metadata & root mount
├── metadata.json               # App capability manifest
├── package.json                # Dependencies & scripts
├── tsconfig.json               # TypeScript configuration
└── vite.config.ts              # Vite build & plugin setup
```

---

## 🛠️ Available Scripts

| Command | Purpose |
| :--- | :--- |
| `npm run dev` | Runs `tsx server.ts` with live Vite middleware on port `3000` |
| `npm run build` | Builds the production frontend bundle into `dist/` |
| `npm start` | Starts the production Express server via `node server.ts` |
| `npm run lint` | Type-checks the project with `tsc --noEmit` |
| `npm run preview` | Previews the static Vite build |
| `npm run clean` | Removes the `dist/` build output |

---

## 🧰 Tech Stack

- **Frontend:** React 19, TypeScript, Tailwind CSS v4, Framer Motion (`motion`), Lucide Icons, `re-resizable`, `react-markdown`, `remark-gfm`, Mermaid 11.13
- **Backend:** Node.js 22+, Express 4, `@google/genai`, `dotenv`
- **Tooling:** Vite 6, `tsx`, TypeScript 5.8

---

## 👨‍💻 Maintainer

**[devankit624](https://github.com/devankit624)**

- GitHub: [github.com/devankit624](https://github.com/devankit624)
- Role: Developed and managed by **@devankit624**

---

<div align="center">

<img src="./docs/logo.svg" alt="StudyNotes AI Logo" width="56" />

<br />

<strong>StudyNotes AI</strong> — Crafted for fast learning, clean handouts, and effortless sharing.

<br />

<strong>Developed and managed by <a href="https://github.com/devankit624">@devankit624</a></strong>

<br /><br />

<a href="https://ais-pre-cwmkdwfn6amqr7yqdzjmx2-139233232935.asia-east1.run.app">
  <img src="https://img.shields.io/badge/Launch_StudyNotes_AI-Now-2563EB?style=flat-square&logo=googlecloud&logoColor=white" alt="Launch StudyNotes AI" />
</a>
&nbsp;
<a href="#-creative-download--launch">
  <img src="https://img.shields.io/badge/Export-A4_PDF_Light_%26_Dark-059669?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="Export A4 PDF" />
</a>

</div>
