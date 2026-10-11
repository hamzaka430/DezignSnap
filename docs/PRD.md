# DOCUMENT 1 — PRODUCT REQUIREMENTS DOCUMENT (PRD)

## Product Name: DezignSnap — Visual AI Screen Assistant & MCQ Solver
**Author**: Senior Product Team (PM, Architect, Security Engineer, Lead Designer, Eng Lead)  
**Version**: 2.1.2  
**Status**: Ready for Production / Chrome Web Store Submission  

---

### 1. Problem Statement
Knowledge workers, software developers, UI designers, students, and certification candidates spend dozens of hours every week reading complex web layouts, deciphering visual bugs, locating hidden interactive UI buttons, and answering tricky multiple-choice certification questions. 

Existing solutions fail in three major ways:
1. **Lack of Visual Grounding & Context Loss**: Standard chat models (ChatGPT, Claude web interface) require users to constantly alt-tab, copy-paste text fragments, or upload uncropped full-desktop screenshots manually, breaking deep focus.
2. **AI Sycophancy & Confirmation Bias**: When presented with an image containing an already-selected radio button, checkbox, or flawed human guess, standard vision models habitually defer to whatever option is visually highlighted on screen ("As shown in the screenshot, option C is marked..."), giving incorrect, sycophantic validation rather than objective truth.
3. **Privacy Concerns & Data Centralization**: Traditional AI helper extensions route entire browsing sessions and sensitive screen data through opaque proprietary proxy backend servers, storing session logs without transparency and exposing users to data breaches.

---

### 2. Target Users & Personas

| Persona | Core Needs | Primary Workflow |
| :--- | :--- | :--- |
| **The Certification Candidate & Student** (e.g., AWS, PMP, Medical, Coding Quizzes) | 100% independent evaluation of questions; zero agreement with pre-checked false answers; clear breakdown of *why* choices are wrong. | Presses `Alt+S` to drag-select an exam question; gets immediate 1-click first-principles breakdown. |
| **The Frontend Engineer & QA Tester** | Visual bug detection, CSS layout misalignment debugging, DOM inspection guidance, and API error identification. | Drags over misrendered UI; receives exact CSS fix recommendations and element hierarchy analysis. |
| **The Enterprise Knowledge Worker & Executive** | Fast tabular data extraction, executive summarization, and step-by-step task navigation across complex SaaS platforms. | Uses "Interactive Task Co-Pilot" to be told which exact button or menu to click next on foreign enterprise portals. |
| **The Privacy-Conscious Professional** | Zero third-party telemetry, offline capability, Bring-Your-Own-Key (BYOK) billing with no middleman margins. | Uses personal Groq/Gemini/OpenAI API keys or local offline Ollama models. |

---

### 3. Product Vision
DezignSnap is the definitive, privacy-first visual co-pilot for the web browser. It transforms the screen into an intelligent, interactive workspace where users can question, inspect, analyze, and solve anything visible on their monitor in under 1.5 seconds, while maintaining 100% control over their data, API keys, and privacy.

---

### 4. Core Features

#### Must-Have (v1 / Current Production Scope)
- **High-Speed Area Snipping (`Alt+S`)**: Drag-to-select marquee with sub-pixel cropping and 1.4x–2.5x smart upscaling via `OffscreenCanvas`.
- **Full Page Solve (`Alt+A`)**: Instant active tab viewport capture and structured visual reasoning.
- **Direct AI Chat (Zero Screenshot Required)**: Conversational text assistant with full follow-up memory.
- **Zero-Sycophancy First-Principles Problem & MCQ Solver**: Evaluates all options from scratch; never assumes marked/checked buttons on screen are correct; strictly prohibits "cannot verify" evasions.
- **Multi-Engine BYOK Architecture**: Direct, serverless client integration with Groq (`qwen/qwen3.8-27b`), Google Gemini (`gemini-2.5-flash`), OpenAI (`gpt-4o`), OpenRouter, and local offline Ollama (`llama3.2-vision`).
- **50-Turn Continuous Memory with Vision Isolation**: Rolling 8-turn context window with single active vision snapshot sent to LLM to prevent memory conflation, while retaining all 50 turns locally for user review.
- **Screen Share Stealth & Anti-Capture Shield**: Real-time WebRTC `getDisplayMedia` interception + `Alt+H` panic shortcut to ensure HUD and side panels never appear in Google Meet, Zoom, or Teams screen shares.
- **Session History & Client-Side PDF Export**: Offline generation of formatted A4 reports with embedded high-resolution screenshots via bundled `jsPDF`.
- **Shadow DOM Isolation**: Closes the extension DOM from host page CSS bleeding and prevents site stylesheets from corrupting the HUD.
- **Direct Support Ticket Desk**: In-settings ticket submission delivering directly to `hamzaka@dezignwise.com` with automatic `mailto:` fallback and diagnostics.

#### Nice-to-Have (Planned for v2 / Scaling Phase)
- **OCR Text Selection Copy**: 1-click extraction of unselectable text from images and canvases to clipboard.
- **Automated Workflow Recording**: Multi-step action replays across consecutive pages.
- **Cloud Team Sync**: Shared team prompt presets and centralized BYOK key vault for engineering teams.
- **Multi-Monitor Extended Snipping**: Snipping beyond active Chrome viewport boundaries via desktop media capture.

---

### 5. Complete User Flow: Entry to Goal Completion

```
[User on Webpage]
       │
       ├── Presses Alt+S (or clicks HUD "Snip Area")
       │         │
       │         ▼
       │   [Crosshair Selection Overlay Appears]
       │   - Screen scroll locked to prevent jump
       │   - HUD auto-hides to avoid appearing in capture
       │         │
       │         ▼
       │   [User Drags Mouse over Target Box]
       │         │
       │         ▼
       │   [Image Processed via OffscreenCanvas]
       │   - Crop coordinates calculated relative to window.devicePixelRatio
       │   - Canvas upscaled 1.4x-2.5x for crisp OCR
       │         │
       │         ▼
       │   [Direct API Dispatch from Service Worker]
       │   - Active key fetched from chrome.storage.local
       │   - Payload sent via HTTPS to Groq / Gemini / OpenAI / Ollama
       │         │
       │         ▼
       │   [Streaming / Chunked Response Rendered]
       │   - Answer panel pops up at user's preferred position (Right/Center/Left)
       │   - Collapsible thinking accordion displays reasoning if in "Thinking" mode
       │   - Confidence badge (High / Medium / Low) calculated & displayed
       │         │
       │         ▼
       │   [Multi-Turn Follow-Up]
       │   - User types follow-up query in persistent input box
       │   - Query dispatched with rolling context memory
       │         │
       │         ▼
       │   [Session Finalization]
       │   - User clicks "End Session"
       │   - Formatted PDF compiled entirely client-side with high-res thumbnails
       │   - PDF downloaded to disk; user closes tab or resumes browsing
```

---

### 6. MVP Scope
The MVP encompasses the complete Manifest V3 Chrome Extension operating purely client-side with BYOK key management, local storage, Shadow DOM injection, and an accompanying static web showcase hosted on GitHub Pages (`dezignsnap.dezignwise.com`).

---

### 7. Success Metrics
1. **Response Latency**: End-to-end time from mouse release (`mouseup`) to first token streamed < 1,400ms on Groq and Gemini.
2. **First-Principles Accuracy**: Zero sycophancy test pass rate > 98% on tricky MCQ benchmark datasets with pre-checked false distractors.
3. **Capture Clarity**: 100% preservation of readable small fonts (down to 10px) in cropped snips via smart upscaling.
4. **Crash & Invalidation Rate**: 0 unhandled extension context invalidation errors during silent browser updates.
5. **Zero Telemetry Leakage**: 0 outbound analytics, tracking, or proxy requests outside of the user's chosen LLM endpoints.

---

### 8. What We Are NOT Building in v1
- ❌ **Centralized Backend User Database**: No user registration, password database, or remote server hosting in v1. All keys and sessions reside in browser storage.
- ❌ **Paid In-App Billing / Stripe Subscriptions**: BYOK architecture only in v1. Users bring their own free or paid API keys.
- ❌ **Autonomous DOM Click Automation**: The assistant advises and visually highlights where to click ("Click the purple 'Deploy' button on top-right"), but does not physically click host DOM elements autonomously, preventing unintended destructive mutations.
- ❌ **Cloud Conversation Storage**: Conversations are kept locally in memory and `chrome.storage.local`. No cloud synchronization in v1.
