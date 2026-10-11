# DOCUMENT 4 — FRONTEND SPECIFICATION DOCUMENT

## System: DezignSnap UI/UX Design System & External API Specification
**Author**: Lead UI/UX Designer & Frontend Engineer  
**Aesthetic Standard**: Balanced Slack Aubergine & Clean Canvas (WCAG 2.1 AA Compliant)  
**Version**: 2.1.2  

---

### 1. Design System & Color Palette

The interface adheres to a refined, restrained Slack-inspired Aubergine palette. Aubergine is strictly reserved for primary CTA buttons, active state badges, and brand highlights, while backgrounds remain clean neutral white/canvas to ensure optimal contrast and readability.

```css
:root {
  /* Primary Brand Tokens */
  --primary: #4a154b;             /* Slack Aubergine — Primary Buttons, Active Accents */
  --primary-hover: #611f69;       /* Deep Aubergine — Hover States */
  --primary-subtle: #f9f0ff;      /* Mauve Tint — Selected Badges, Highlight Fills */
  --accent-border: #592466;       /* Focus Rings & Active Borders */

  /* Neutral Surface Tokens */
  --canvas-white: #ffffff;        /* Pure White — Cards, Modals, Popups */
  --canvas-bg: #f8f9fa;           /* Clean Off-White — Page Backgrounds, Inputs */
  --canvas-muted: #f3f4f6;        /* Subtle Grey — Disabled States, Dividers */

  /* Typography & Ink Tokens */
  --text-ink: #111827;            /* High-Contrast Charcoal Ink (WCAG AA > 7:1) */
  --text-mute: #6b7280;           /* Subdued Body & Secondary Labels */
  --border-subtle: #e5e7eb;       /* Neutral Hairline Borders (1px solid) */

  /* Semantic Feedback Tokens */
  --success-bg: #e6f4ea;          --success-text: #137333; /* High Confidence */
  --warning-bg: #fef7e0;          --warning-text: #b06000; /* Medium Confidence */
  --danger-bg: #fce8e6;           --danger-text: #c5221f;  /* Low Confidence / Error */

  /* Elevation & Border Radius */
  --radius-pill: 90px;            /* Strict Pill Shape for Buttons */
  --radius-card: 14px;            /* Modern Rounded Corners for Modals & Cards */
  --radius-sm: 8px;               /* Inputs & Form Controls */
  --shadow-elevation: 0 10px 30px rgba(0, 0, 0, 0.12); /* Floating HUD Shadow */
  --shadow-card: 0 4px 14px rgba(0, 0, 0, 0.05);       /* Surface Cards */
}
```

---

### 2. Typography Specification

- **Font Family**: `"Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`
- **Heading 1 (Hero / Titles)**: `28px` / Line Height: `1.25` / Weight: `800` (Bold)
- **Heading 2 (Card Titles)**: `18px` / Line Height: `1.35` / Weight: `700` (Semi-Bold)
- **Heading 3 (Section Labels)**: `14px` / Line Height: `1.4` / Weight: `600`
- **Body Regular**: `13px` / Line Height: `1.5` / Weight: `400`
- **Caption & Badges**: `11px` / Line Height: `1.3` / Weight: `600` (Uppercase tracking: `0.05em`)
- **Code & Prompts**: `12px` / `"SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace`

---

### 3. Component Styles

#### Buttons
- **Primary Action Button**:
  - `background-color: var(--primary);`
  - `color: var(--canvas-white);`
  - `border-radius: var(--radius-pill);`
  - `padding: 10px 22px;`
  - `font-size: 13px; font-weight: 600;`
  - `box-shadow: 0 2px 8px rgba(74, 21, 75, 0.25);`
  - Hover: `background-color: var(--primary-hover); transform: translateY(-1px);`
- **Ghost / Secondary Button**:
  - `background: transparent; color: var(--text-ink); border: 1px solid var(--border-subtle);`
  - `border-radius: var(--radius-pill); padding: 8px 18px;`
  - Hover: `background: var(--canvas-muted);`

#### Inputs & Form Controls
- **Text & Password Fields**:
  - `background: var(--canvas-white); border: 1px solid var(--border-subtle);`
  - `border-radius: var(--radius-sm); padding: 10px 14px; font-size: 13px;`
  - Focus Ring: `border-color: var(--primary); outline: 2px solid rgba(74, 21, 75, 0.2);`
- **Floating HUD Toolbar**:
  - `position: fixed; z-index: 2147483647;`
  - `background: var(--canvas-white); border: 1px solid var(--border-subtle);`
  - `border-radius: 90px; padding: 6px 10px; display: inline-flex; align-items: center; gap: 6px;`
  - `box-shadow: var(--shadow-elevation);`

#### Answer & Chat Modal
- `width: 380px; max-width: 90vw; max-height: min(600px, 80vh);`
- `background: var(--canvas-white); border-radius: var(--radius-card); border: 1px solid var(--border-subtle);`
- `display: flex; flex-direction: column; overflow: hidden;`
- Internal scrolling with sticky footer input for follow-up turns.

---

### 4. Spacing & Layout Rules

- **Base Spacing Grid**: Multiples of `4px` (`4px`, `8px`, `12px`, `16px`, `24px`, `32px`).
- **Card Padding**: `20px` internal padding for settings cards and session entries.
- **HUD Edge Offsets**:
  - Docked Right: `bottom: 24px; right: 24px;`
  - Docked Left: `bottom: 24px; left: 24px;`
  - Docked Center: `bottom: 24px; left: 50%; transform: translateX(-50%);`
  - Collapsed Side Tab: `bottom: 30px; right: 0; border-radius: 90px 0 0 90px;`

---

### 5. Third-Party API & Integration Specifications

#### 1. Groq Cloud (Qwen 3.8 27B Vision / Auto-Discovery)
- **Purpose**: Ultra-fast vision and multimodal MCQ reasoning (< 1.2s response time).
- **Endpoint**: `POST https://api.groq.com/openai/v1/chat/completions`
- **Headers**:
  - `Authorization: Bearer <groqApiKey>`
  - `Content-Type: application/json`
- **Request Payload**:
  ```json
  {
    "model": "qwen/qwen3.8-27b",
    "messages": [
      {
        "role": "user",
        "content": [
          { "type": "text", "text": "<system instruction + user prompt>" },
          { "type": "image_url", "image_url": { "url": "data:image/png;base64,..." } }
        ]
      }
    ],
    "temperature": 0.0,
    "stream": true
  }
  ```
- **Expected Response**: Chunked SSE stream (`data: {"choices":[{"delta":{"content":"..."}}]}`).

#### 2. Google Gemini API (Gemini 2.5 Flash)
- **Purpose**: High-fidelity multimodal visual analysis and fallback reasoning.
- **Endpoint**: `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:streamGenerateContent?key=<geminiApiKey>`
- **Headers**: `Content-Type: application/json`
- **Request Payload**:
  ```json
  {
    "contents": [
      {
        "role": "user",
        "parts": [
          { "text": "<system instruction + user prompt>" },
          { "inlineData": { "mimeType": "image/png", "data": "<base64_data_without_prefix>" } }
        ]
      }
    ],
    "generationConfig": { "temperature": 0.0 }
  }
  ```
- **Expected Response**: JSON SSE stream containing `{ "candidates": [{ "content": { "parts": [{ "text": "..." }] } }] }`.

#### 3. OpenAI API (GPT-4o)
- **Purpose**: Industry-standard visual grounding and complex logic verification.
- **Endpoint**: `POST https://api.openai.com/v1/chat/completions`
- **Headers**:
  - `Authorization: Bearer <openaiApiKey>`
  - `Content-Type: application/json`
- **Request Payload**: Standard OpenAI Chat Completions payload with multimodal `image_url` object and `stream: true`.

#### 4. FormSubmit Support Desk API
- **Purpose**: Delivers user support tickets and system diagnostics directly to `hamzaka@dezignwise.com`.
- **Endpoint**: `POST https://formsubmit.co/ajax/hamzaka@dezignwise.com`
- **Headers**:
  - `Content-Type: application/json`
  - `Accept: application/json`
- **Request Payload**:
  ```json
  {
    "_subject": "[DezignSnap Ticket DS-ABC123 - Bug Report] Cannot snip on canvas",
    "ticketId": "DS-ABC123",
    "name": "Jane Doe",
    "email": "jane@example.com",
    "category": "Bug Report",
    "subject": "Cannot snip on canvas",
    "message": "The crosshair does not capture WebGL 3D elements.",
    "diagnostics": "Extension: DezignSnap v2.1.1\nEngine: groq\nOS: Windows",
    "_captcha": "false"
  }
  ```
- **Expected Response**: `{ "success": "true", "message": "Form submitted successfully" }`. On failure, client automatically falls back to `mailto:hamzaka@dezignwise.com`.
