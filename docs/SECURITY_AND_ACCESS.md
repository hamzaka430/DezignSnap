# DOCUMENT 3 — SECURITY & ACCESS DOCUMENT

## System: DezignSnap Extension & Showcase Platform
**Author**: Senior Security Engineer  
**Security Model**: Zero-Trust Browser Sandbox & Bring-Your-Own-Key (BYOK) Isolation  
**Version**: 2.1.2  

---

### 1. Authentication Method Best Suited for DezignSnap

DezignSnap implements a **Decentralized Bring-Your-Own-Key (BYOK) Client-Side Key Management** model.

#### Architectural Rationale
1. **Elimination of Centralized Credential Thefts**: Traditional extensions that store user passwords on a central server represent high-value targets for database credential stuffing and ransomware attacks. DezignSnap eliminates this entire attack surface by having no central user database.
2. **Cryptographic Chrome Origin Sandboxing**: All user API credentials (Groq, Gemini, OpenAI, OpenRouter) are saved directly in Chrome's local storage (`chrome.storage.local`). Chrome cryptographically isolates this storage so that only code executing within the extension’s unique extension ID origin can read or write these keys.
3. **Zero Host Page Credential Exposure**: The extension background service worker handles all outbound AI HTTP calls. The injected content script running on untrusted host webpages **never receives, handles, or stores API keys**. Even if a malicious webpage executes arbitrary JavaScript, it has zero mechanism to read the user's API credentials.

---

### 2. User Roles & Permission Matrix

Because DezignSnap is a client-side utility running within the user's local operating system profile, access control is governed by **Contextual Execution Boundaries**:

| Context / Role | Capabilities & Scope | Strict Boundaries & Restrictions |
| :--- | :--- | :--- |
| **End User (Local Profile Owner)** | Input API keys; configure prompt presets; trigger area snips; export PDF reports; submit support tickets. | Has physical ownership of their browser profile and keys. Keys are not synced to external servers. |
| **Extension Background Service Worker** (`background.js`) | Call Chrome Tab capture APIs (`captureVisibleTab`); read API keys from `chrome.storage.local`; initiate HTTPS requests to AI endpoints; write session history. | Runs in an isolated background thread. Cannot directly manipulate host page DOM without messaging. |
| **Injected Content Script** (`content.js`) | Render floating HUD; detect user mouse drags for snipping; display AI response text in panel; receive keyboard shortcuts. | **Zero access to API keys.** Isolated from background storage. Protected against host-page clickjacking via `e.isTrusted` checks. |
| **Host Webpage (Untrusted Third-Party)** | Any website the user visits (e.g., bank, portal, forum). | **Zero access to extension internal state.** Cannot dispatch synthetic click events to extension HUD (`e.isTrusted` enforcement). Cannot inspect extension storage. Cannot intercept screenshots. |

---

### 3. Data Storage Security & Access Rules (Client-Side RLS Equivalent)

In a serverless MV3 extension, standard server SQL Row-Level Security (RLS) translates into **Origin and Boundary Isolation Rules**:

1. **Origin Sandbox Isolation**: All reads and writes to `chrome.storage.local` are restricted exclusively to the extension's execution context. Webpages, iframes, and cross-extension messages cannot read `chrome.storage.local`.
2. **Cross-Extension Messaging Firewall**: `manifest.json` does **NOT** declare `"externally_connectable"`. This prevents third-party websites or other browser extensions from sending messages via `chrome.runtime.sendMessage(EXTENSION_ID, ...)` to trigger unauthorized screenshot captures.
3. **Safe Protocol Sanitization for Image Data URLs**: In `session.js`, screenshot rendering is strictly validated against `isSafeImageDataUrl()`. Any data URL that does not strictly match `data:image/png;base64,`, `data:image/jpeg;base64,`, or `data:image/webp;base64,` is rejected, preventing `javascript:` URI injection in `<a href>` and `<img src>` elements.
4. **Output Text Encoding & Zero `innerHTML` for AI Text**: In `content.js`, all streaming AI answers and user messages are appended using `element.textContent` rather than `element.innerHTML`, guaranteeing that model outputs containing raw `<script>` tags, event handlers (`onload=`), or synthetic markup cannot trigger stored XSS.

---

### 4. Comprehensive Error Handling Guide for Major Failure Points

| Failure Point | Root Cause | System Response & User Recovery |
| :--- | :--- | :--- |
| **HTTP 401 Unauthorized** | Invalid or revoked user API key | Displays actionable error banner: *"Invalid API key. Please check your key in Settings."* Automatically preserves active chat history so the user can save a valid key and retry without losing their place. |
| **HTTP 429 Rate Limit Exceeded** | Quota exhaustion on provider | Exponential backoff algorithm automatically retries up to 3 times (1s, 2s, 4s). If all retries fail, user is notified: *"Rate limit exceeded by provider. Please wait a moment or switch to another engine in Settings."* |
| **HTTP 404 Model Not Found (API Deprecation)** | LLM provider deprecated model name | Automated model auto-discovery fallback. For Groq: checks model listing and seamlessly switches to the latest active vision model. For Gemini: invokes `ModelService.discover()` to bind to the latest Flash version. |
| **Black / DRM Screenshot** | Protected streaming video (Netflix, Prime) or restricted Chrome page | Mathematical pixel analysis inspects captured canvas. If >85% of pixels are solid `#000000`, warning banner is appended: *"Notice: Screenshot appears black or DRM-protected. The AI cannot see DRM-protected video streams."* |
| **Extension Context Invalidation** | Developer reloads extension or silent browser update occurs | `content.js` wraps all messaging in `isContextValid()` checks. If context is lost, orphaned MutationObservers and polling intervals are instantly unmounted via `teardownOrphanedScript()`, preventing console spam and instructing user to refresh the page (F5). |
| **FormSubmit Network Blocker / AdBlock** | Browser ad-blocker blocks `formsubmit.co` | Automatic client-side fallback: seamlessly triggers `composeMailtoUrl()` and launches the user's default desktop mail client with pre-filled subject, diagnostics, and body. |

---

### 5. Pre-Launch Security & Edge-Case Checklist

- [x] **No Hardcoded Secrets**: All source files scanned; zero API keys or developer credentials committed to version control.
- [x] **Clickjacking Immunity**: All button triggers (`onSolveClick`, `startRegionSelection`, `sendFollowup`) enforce `if (e && !e.isTrusted) return;` so malicious page scripts cannot programmatically trigger screen captures.
- [x] **Shadow DOM Encapsulation**: HUD is attached using Shadow Root where supported to prevent host page stylesheet and script bleeding.
- [x] **Screen Share Stealth Mode**: WebRTC `getDisplayMedia` interception hides UI elements automatically when sharing screen, plus emergency `Alt+H` shortcut and `Escape` dismiss.
- [x] **Safe Protocol Enforcement**: `isSafeImageDataUrl` ensures only legitimate image data URLs are rendered into session export views.
- [x] **Zero Telemetry Leakage**: No external Google Analytics, Mixpanel, or third-party trackers injected into extension code.
