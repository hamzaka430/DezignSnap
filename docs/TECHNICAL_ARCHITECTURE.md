# DOCUMENT 2 — TECHNICAL ARCHITECTURE DOCUMENT

## System: DezignSnap Extension & Showcase Platform
**Author**: Lead Software Architect  
**Architecture Pattern**: Client-Side Manifest V3 Edge Architecture (BYOK Serverless)  
**Version**: 2.1.2  

---

### 1. Recommended Tech Stack & Architectural Rationale

| Layer | Technology Choice | Architectural Justification |
| :--- | :--- | :--- |
| **Runtime Environment** | Google Chrome Extension (Manifest V3) | Native access to browser-level tab captures (`chrome.tabs.captureVisibleTab`), hotkeys (`chrome.commands`), isolated storage (`chrome.storage.local`), and cross-origin fetch capabilities without CORS pre-flight blocks. |
| **Core Languages** | Vanilla HTML5, CSS3, Modern ES2022+ JavaScript | Zero build tool dependencies, zero bundling overhead, sub-millisecond initialization, zero Webpack/Vite runtime bloat, and total immunity from dependency supply-chain attacks. |
| **DOM Isolation Layer** | Closed Web Components & Shadow Root | Encapsulates the extension's HUD and chat modal inside an isolated DOM tree, completely shielding injected styles from the host page's CSS rules and preventing host scripts from tampering with the UI. |
| **Image Processing Engine** | `OffscreenCanvas` & Native 2D Context | High-speed, non-blocking cropping and bilinear interpolation upscaling (1.4x–2.5x) inside the service worker, avoiding expensive external WASM or image processing libraries. |
| **PDF Compilation Engine** | `jsPDF` v2.5.1 (Standalone local bundle `lib/jspdf.umd.min.js`) | 100% offline, client-side PDF document compilation with native A4 page coordinate mapping, custom typography, and embedded high-resolution Base64 JPEG/PNG thumbnails. Zero network calls or external printer servers. |
| **AI Integration Layer** | Native `fetch` with Server-Sent Events (SSE) Streaming | Direct HTTP/2 connections to OpenAI, Groq, Google Gemini, and OpenRouter endpoints with chunked text decoding via `ReadableStream` and `TextDecoder`. |
| **Storage Engine** | `chrome.storage.local` with `unlimitedStorage` permission | Asynchronous, quota-exempt key-value storage engine strictly sandboxed to the extension's cryptographic origin ID. Webpages and foreign scripts cannot read or inspect this data. |
| **Static Web Showcase** | Static HTML5 / CSS3 / Vanilla JS on GitHub Pages | Ultra-fast global CDN delivery, zero server maintenance costs, automated CI/CD pipeline via GitHub Actions, and custom apex domain binding via CNAME. |

---

### 2. Complete File and Folder Structure

```
page-helper-extension/
├── extension/                  # Production Chrome Extension Package (Load in chrome://extensions)
│   ├── manifest.json           # MV3 configuration: permissions, commands, background, content scripts
│   ├── background.js           # Core service worker: AI API adapters, tab capture, rate limiters, memory
│   ├── content.js              # Injected content script: HUD toolbar, selection overlay, answer modal
│   ├── content.css             # Injected styles: Aubergine/Cream design tokens, pill buttons, responsive layout
│   ├── popup.html              # Action bar toolbar popup: quick launcher, engine switch, direct query
│   ├── popup.js                # Toolbar popup controller & state synchronizer
│   ├── styles.css              # Action bar popup stylesheet
│   ├── options.html            # Settings & configuration portal: API keys, custom prompts, support desk
│   ├── options.js              # Settings controller: key validation, preset CRUD, FormSubmit ticket dispatcher
│   ├── options.css             # Settings portal stylesheet
│   ├── session.html            # Session history review & PDF report export viewer
│   ├── session.js              # Session controller: transcript renderer & jsPDF document generator
│   ├── welcome.html            # First-install onboarding manual & quick-start guide
│   ├── privacy-policy.html     # Legal privacy policy document for Web Store compliance
│   ├── icons/                  # Application raster icons: 16px, 32px, 48px, 128px PNGs + banner
│   ├── assests/                # Vector brand assets: SVG wordmarks, lettermarks, pictorial marks
│   └── lib/
│       └── jspdf.umd.min.js    # Standalone offline jsPDF compiler library
├── web/                        # Public Showcase & Installer Portal (Deployed to GitHub Pages)
│   ├── index.html              # Interactive landing page with live zero-sycophancy MCQ simulator
│   ├── styles.css              # Complete responsive showcase stylesheet
│   ├── app.js                  # Simulator interactivity, scenario rendering, and clipboard utilities
│   ├── privacy-policy.html     # Web-hosted privacy policy mirror
│   ├── google06dbbd3fb24702e7.html # Google Search Console site ownership verification token
│   ├── CNAME                   # Domain pointer: dezignsnap.dezignwise.com
│   ├── icons/                  # Web icons
│   └── assests/                # Web branding SVGs
├── docs/                       # Engineering & Product Documentation Hub
│   ├── PRD.md                  # Product Requirements Document
│   ├── TECHNICAL_ARCHITECTURE.md # Technical Architecture Document (this file)
│   ├── SECURITY_AND_ACCESS.md  # Security, Threat Modeling & Access Control Document
│   ├── FRONTEND_SPECIFICATION.md # Design System, Styling Tokens & API Integrations
│   ├── FEATURE_TICKETS.md      # Engineering Feature Tickets for AI Coding Tools
│   ├── PROJECT_CONTEXT.md      # Master context & architectural reference
│   ├── STORE_LISTING.md        # Chrome Web Store copy, permissions justification & store checklist
│   ├── design.md               # Visual design tokens & palette specification
│   └── TODO.md                 # Completed feature milestones & release backlog
├── dist/                       # Release Artifacts
│   ├── dezignsnap-v2.1.1.zip   # Packaged CWS submission archive
│   └── .gitkeep
├── scripts/                    # Automation & Tooling
│   └── build-zip.ps1           # 1-click extension packager (zips extension/ into dist/)
├── tasks/                      # Active Task Plans & Tracking
│   ├── plan.md
│   └── todo.md
├── .github/workflows/
│   └── deploy-pages.yml        # GitHub Actions automated deployment for web/
├── .gitignore                  # Git ignore rules (*.zip, .env, scratch/, OS files)
├── CNAME                       # Apex domain fallback
├── index.html                  # Root fallback redirect to web/index.html
├── AGENT.md                    # Agentic developer directives
├── GEMINI.md                   # Master workspace configuration
└── README.md                   # Repository overview & setup manual
```

---

### 3. Database & Storage Schema (Plain English)

Because DezignSnap follows a privacy-first BYOK client-side model, persistent data is stored in the browser's sandboxed `chrome.storage.local` engine with zero external database dependencies.

#### Entity 1: Provider Credentials (`activeProvider`, `*ApiKey`)
- **`activeProvider`** (String, default: `"groq"`): The identifier of the AI engine currently active for queries. Allowed values: `"groq"`, `"gemini"`, `"openai"`, `"openrouter"`, `"ollama"`.
- **`groqApiKey`** (String): The user's secret API key for Groq Cloud (begins with `gsk_`).
- **`geminiApiKey`** (String): The user's secret API key for Google Gemini AI Studio (begins with `AIza`).
- **`openaiApiKey`** (String): The user's secret API key for OpenAI (begins with `sk-`).
- **`openrouterApiKey`** (String): The user's secret API key for OpenRouter (begins with `sk-or-v1-`).
- **`ollamaEndpoint`** (String, default: `"http://localhost:11434"`): The local HTTP URL where the user's private Ollama daemon is running.
- **`ollamaModel`** (String, default: `"llama3.2-vision"`): The name of the local vision model installed in Ollama.

#### Entity 2: Instruction Presets (`instructionPresets`, `activePresetId`)
- **`activePresetId`** (String, default: `"task_copilot"`): The unique UUID/string identifier of the currently active custom persona.
- **`instructionPresets`** (Array of Objects): A list of available persona prompts.
  - **`id`** (String): Unique identifier (e.g., `"task_copilot"`, `"quiz_solver"`, `"bug_hunter"`).
  - **`name`** (String): Human-readable title displayed in dropdowns (e.g., `"Interactive Task Co-Pilot & Workflow Guide"`).
  - **`text`** (String): The system prompt sent to the LLM detailing instructions, output formats, and behavioral rules.

#### Entity 3: Session History Transcript (`sessionHistory`)
- **`sessionHistory`** (Array of Objects): Chronological log of Q&A interactions across tabs, used for reviewing history and exporting to PDF.
  - **`id`** (String): Unique timestamp-based ID (`"sh_" + timestamp`).
  - **`timestamp`** (Number): Epoch milliseconds when the query was initiated.
  - **`pageTitle`** (String): Document title of the active tab at the moment of capture.
  - **`pageUrl`** (String): Webpage URL of the active tab.
  - **`provider`** (String): Name of the AI provider used for that specific answer.
  - **`screenshot`** (String | null): High-resolution Base64 data URL (`data:image/png;base64,...`) of the cropped snip or viewport (up to 1600px width @ 0.92 quality).
  - **`thumbnail`** (String | null): Compact Base64 data URL for fast gallery listing.
  - **`turns`** (Array of Objects): Complete multi-turn dialogue history for this specific session item:
    - **`role`** (String): `"user"` or `"assistant"`.
    - **`text`** (String): Question prompt or AI generated answer.
    - **`confidence`** (String | optional): Model self-reported confidence rating (`"High"`, `"Medium"`, `"Low"`).

#### Entity 4: UI & Accessibility Preferences (`hudPosition`, `hudCollapsed`, `aiMode`)
- **`hudPosition`** (String, default: `"right"`): Visual docking position of the floating toolbar. Values: `"right"`, `"center"`, `"left"`.
- **`hudCollapsed`** (Boolean, default: `false`): Whether the floating toolbar is collapsed to a flush screen-edge toggle tab.
- **`aiMode`** (String, default: `"direct"`): Active reasoning mode. Values: `"direct"` (instant answers) or `"thinking"` (shows collapsible thought processes).

---

### 4. Environment Variables & Configuration Notes

Since DezignSnap is a BYOK extension without build-time compilation, it requires **zero `.env` secrets committed to or embedded in client binaries**.

| Configuration | Target File | Default Value | Notes |
| :--- | :--- | :--- | :--- |
| `manifest_version` | `extension/manifest.json` | `3` | Chrome Manifest V3 standard |
| `version` | `extension/manifest.json` | `"2.1.1"` | Matches published Chrome Web Store version |
| `permissions` | `extension/manifest.json` | `["storage", "activeTab", "unlimitedStorage", "contextMenus"]` | Minimal necessary browser permissions |
| `host_permissions` | `extension/manifest.json` | Specific provider URLs + `<all_urls>` | Required for direct cross-origin API calls to Groq, Google, OpenAI, OpenRouter, and local Ollama |
| `Support Destination` | `extension/options.js` | `hamzaka@dezignwise.com` | Configured endpoint for FormSubmit ticket delivery |
| `CNAME` | `web/CNAME` | `dezignsnap.dezignwise.com` | Custom apex/subdomain for GitHub Pages |
