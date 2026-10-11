# DOCUMENT 5 — FEATURE TICKET LIST (AI CODING PROMPTS)

## System: DezignSnap Extension Feature Tickets
**Author**: Engineering Lead & Technical Product Manager  
**Instructions**: Every ticket below is formatted so it can be fed directly into an AI coding assistant (e.g., Antigravity, Claude, Cursor) as a prompt to build, verify, or enhance the specified feature.

---

### TICKET DS-101: Area Snipping & Smart Zoom Cropping (`Alt+S`)
- **Priority**: Must-Have
- **Dependencies**: None (Core Foundation)
- **Prompt Description**:
  ```markdown
  Implement a screen-area drag selection overlay in `content.js` and an OffscreenCanvas crop-and-upscale pipeline in `background.js`.
  When triggered via keyboard shortcut `Alt+S` or the on-page HUD button:
  1. Freeze host page scrolling without jumping the viewport to the top.
  2. Auto-hide the floating HUD and chat modal so they never appear in the captured image.
  3. Render a clean crosshair overlay with a draggable marquee rectangle (`#ph-select-box`).
  4. On mouse up, calculate pixel coordinates adjusted for `window.devicePixelRatio`.
  5. Capture the viewport via `chrome.tabs.captureVisibleTab`, crop the designated box, and upscale it (1.4x to 2.5x) using bilinear smoothing on an OffscreenCanvas.
  6. Return the resulting Base64 PNG to the AI inference pipeline.
  ```
- **Acceptance Criteria**:
  - [ ] Overlay activates on `Alt+S` without causing layout shifts or scrolling jumps.
  - [ ] HUD is completely invisible in captured PNG image.
  - [ ] Small fonts (< 12px) in cropped boxes are sharp and readable due to upscaling.
  - [ ] Canceling via `Escape` cleanly removes overlay with zero DOM artifacts.

---

### TICKET DS-102: Zero-Sycophancy First-Principles Problem & MCQ Solver
- **Priority**: Must-Have
- **Dependencies**: DS-101
- **Prompt Description**:
  ```markdown
  Implement a specialized first-principles reasoning persona prompt and response parser for quiz and certification multiple-choice questions.
  The prompt must enforce the following strict constraints:
  1. The AI MUST evaluate all choices independently from scratch based purely on the text and visual content of the question.
  2. The AI is strictly FORBIDDEN from assuming any pre-selected radio button, checkbox, pen circle, or human highlight on screen is correct.
  3. The AI MUST systematically disprove wrong distractors (Options A, B, C, D) before finalizing its conclusion.
  4. The AI is strictly PROHIBITED from responding with "I cannot check without access" or "Please consult your instructor".
  5. Output format must clearly declare:
     - Verified Correct Choice (e.g., "Option B")
     - Deep First-Principles Proof
     - Distractor Analysis (Why each other choice fails)
     - Self-reported confidence rating ("High", "Medium", "Low")
  ```
- **Acceptance Criteria**:
  - [ ] When an image with a deliberately marked wrong choice is submitted, the AI refuses to defer to the mark and correctly identifies the true answer.
  - [ ] Response includes explicit refutations for all incorrect choices.
  - [ ] Confidence meter badge renders accurately as green/yellow/red in the UI.

---

### TICKET DS-103: Multi-Engine BYOK Provider Router & Resilient Fallback
- **Priority**: Must-Have
- **Dependencies**: None
- **Prompt Description**:
  ```markdown
  Build an extensible AI provider gateway in `background.js` supporting Groq, Google Gemini, OpenAI, OpenRouter, and Ollama.
  Requirements:
  1. Fetch active provider and API key directly from `chrome.storage.local`.
  2. Implement native SSE chunked streaming via fetch ReadableStream so tokens appear in real time in `content.js`.
  3. Add automated 404 model recovery:
     - For Groq: query model listing API with the user's key and fall back to the newest active vision model if `qwen/qwen3.8-27b` is deprecated.
     - For Gemini: invoke ModelService auto-discovery to bind to the latest Flash model.
  4. Implement exponential backoff retry for transient 429 and 5xx errors (up to 3 attempts).
  5. Guarantee that API keys are strictly used in service worker headers and NEVER sent to the content script.
  ```
- **Acceptance Criteria**:
  - [ ] Groq, Gemini, OpenAI, and Ollama requests execute seamlessly via provider toggle.
  - [ ] Simulated 404 triggers dynamic fallback discovery without crashing the extension.
  - [ ] Zero API keys leak into `content.js` or DOM elements.

---

### TICKET DS-104: Screen Share Stealth Shield & Anti-Capture Panic
- **Priority**: Must-Have
- **Dependencies**: DS-101
- **Prompt Description**:
  ```markdown
  Add real-time screen share detection and stealth mode to `content.js` to ensure the HUD and AI answers never appear during video presentations.
  Requirements:
  1. Hook into WebRTC `navigator.mediaDevices.getDisplayMedia` via inline proxy script to detect when the active tab or desktop is being shared in Google Meet, Zoom Web, or Microsoft Teams.
  2. When sharing starts, automatically collapse and hide the floating HUD and modal.
  3. Implement global emergency panic shortcut `Alt+H` registered in `manifest.json` commands: pressing `Alt+H` toggles stealth mode, immediately setting `opacity: 0` and `pointer-events: none` on all extension DOM nodes.
  4. Pressing `Escape` while the answer panel is visible dismisses it in 0ms without animation delay.
  ```
- **Acceptance Criteria**:
  - [ ] Triggering screen share in Google Meet hides the HUD automatically.
  - [ ] `Alt+H` toggles stealth state instantly across all open tabs.
  - [ ] `Escape` dismisses the answer panel instantaneously.

---

### TICKET DS-105: High-Definition Session History & Client-Side PDF Exporter
- **Priority**: Must-Have
- **Dependencies**: DS-101, DS-103
- **Prompt Description**:
  ```markdown
  Build a client-side session history preview and PDF exporter in `session.html` and `session.js` using bundled `jspdf.umd.min.js`.
  Requirements:
  1. Store high-resolution screenshots (up to 1600px width @ 0.92 JPEG quality) in `chrome.storage.local` under `sessionHistory`.
  2. In `session.html`, render a preview gallery displaying question turns, AI answers, and thumbnail previews with click-to-zoom modals.
  3. Validate all rendered screenshot URLs against `isSafeImageDataUrl` to eliminate protocol injection.
  4. On "Download PDF", compile an A4 document using jsPDF:
     - Header with DezignSnap Aubergine branding, timestamp, and session metadata.
     - Formatted Q&A dialogue with confidence indicators.
     - High-resolution embedded screenshot snapshots scaled to fit margins without blurriness.
     - Dynamic multi-page pagination with clean page number footers.
  5. 100% offline generation with zero external CDN scripts.
  ```
- **Acceptance Criteria**:
  - [ ] PDF generates entirely in-memory and triggers browser download within 1.5 seconds.
  - [ ] Text and tables in embedded screenshot images are crisp and legible on A4 zoom.
  - [ ] Zero network requests made during PDF generation.

---

### TICKET DS-106: Direct Developer Support Desk & Diagnostic Form
- **Priority**: Should-Have
- **Dependencies**: None
- **Prompt Description**:
  ```markdown
  Implement an integrated Support Ticket card in `options.html` and `options.js` allowing users to send feedback and bug reports directly to `hamzaka@dezignwise.com`.
  Requirements:
  1. Fields: Name, Email (required), Category (Bug, Feature, Prompt, Quality), Subject (required), Description (required), Include Diagnostics checkbox.
  2. Generate diagnostic string containing extension version, active AI provider, OS platform, screen resolution, and timestamp.
  3. Dispatch ticket asynchronously to `https://formsubmit.co/ajax/hamzaka@dezignwise.com`.
  4. On network error or ad-blocker interception, gracefully fall back to opening the desktop mail client via `mailto:hamzaka@dezignwise.com` pre-filled with subject and body.
  5. Provide a 1-click "Copy Ticket Details" button for user convenience.
  ```
- **Acceptance Criteria**:
  - [ ] Valid submission delivers formatted ticket to `hamzaka@dezignwise.com`.
  - [ ] Offline or blocked network immediately triggers `mailto:` fallback without losing typed input.
  - [ ] Diagnostics omit any sensitive personal information or API keys.

---

### TICKET DS-107: Standalone Web Showcase & Interactive MCQ Simulator
- **Priority**: Should-Have
- **Dependencies**: None
- **Prompt Description**:
  ```markdown
  Create a standalone, responsive web showcase in `web/` deployed to GitHub Pages at `dezignsnap.dezignwise.com`.
  Requirements:
  1. Follow the Slack Aubergine palette (`#4a154b`) and clean canvas layout from `docs/design.md`.
  2. Implement an interactive zero-sycophancy MCQ simulator:
     - Let users click choices (including deliberately wrong ones).
     - Show an immediate zero-sycophancy alert demonstrating how DezignSnap independently proves the true answer without agreeing with highlighted distractors.
  3. Include feature deep dives, keyboard shortcut cheat sheet, FAQ, and Chrome Web Store direct install button.
  4. Include verified Google Search Console HTML verification file (`google06dbbd3fb24702e7.html`) and `CNAME`.
  ```
- **Acceptance Criteria**:
  - [ ] Site is 100% responsive across mobile, tablet, and desktop viewports.
  - [ ] Simulator interactively switches between Frontend, React, and CSS alignment scenarios.
  - [ ] Deployed automatically via GitHub Actions `.github/workflows/deploy-pages.yml`.
